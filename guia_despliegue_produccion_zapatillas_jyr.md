# Guía de Despliegue en Entorno de Producción para Zapatillas JYR

**Autor:** jhon freddy
**Fecha:** 21 de Abril de 2026

## 1. Introducción

Este documento proporciona una guía detallada para el despliegue de la aplicación "Zapatillas JYR" en un entorno de producción. Se asume el uso de una arquitectura de microservicios con contenedores Docker y orquestación básica con Docker Compose, así como Nginx como proxy inverso y terminador SSL.

## 2. Preparación de la Infraestructura y Servidores

### 2.1. Selección del Proveedor de Cloud y Tipo de Servidor

Se recomienda utilizar un proveedor de servicios en la nube como AWS, Google Cloud Platform (GCP) o Microsoft Azure para la infraestructura de producción. Para el despliegue inicial, se puede optar por una o varias máquinas virtuales (VMs) con Ubuntu Server 22.04 LTS.

**Recomendaciones de Servidor (Mínimo):**
*   **CPU:** 2 vCPUs
*   **RAM:** 4 GB
*   **Almacenamiento:** 80 GB SSD
*   **Sistema Operativo:** Ubuntu Server 22.04 LTS

### 2.2. Configuración Inicial del Servidor

Una vez aprovisionada la VM, conéctese vía SSH y realice las siguientes configuraciones iniciales:

1.  **Actualizar el Sistema Operativo:**
    ```bash
    sudo apt update
    sudo apt upgrade -y
    sudo apt autoremove -y
    ```

2.  **Crear un Usuario No-Root con Privilegios Sudo:**
    Es una buena práctica de seguridad no operar como usuario `root` directamente.
    ```bash
    sudo adduser <nombre_usuario>
    sudo usermod -aG sudo <nombre_usuario>
    ```
    Cierre la sesión `root` y vuelva a iniciar sesión con el nuevo usuario.

3.  **Configurar Firewall (UFW):**
    Permita el tráfico SSH, HTTP y HTTPS.
    ```bash
    sudo ufw allow OpenSSH
    sudo ufw allow 'Nginx HTTP'
    sudo ufw allow 'Nginx HTTPS'
    sudo ufw enable
    sudo ufw status
    ```

4.  **Instalar Docker y Docker Compose:**
    Siga la guía oficial de Docker para la instalación, ya que los pasos pueden variar ligeramente.
    ```bash
    # Instalar Docker Engine
    sudo apt-get install ca-certificates curl gnupg
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg
    echo \
      "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    sudo apt-get update
    sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

    # Añadir el usuario actual al grupo docker para ejecutar comandos sin sudo
    sudo usermod -aG docker ${USER}
    # Es necesario cerrar y volver a iniciar sesión para que los cambios surtan efecto
    ```
    Verifique la instalación:
    ```bash
    docker --version
    docker compose version
    ```

5.  **Instalar Nginx:**
    ```bash
    sudo apt install nginx -y
    sudo systemctl start nginx
    sudo systemctl enable nginx
    ```

### 2.3. Configuración de DNS

Configure los registros DNS para su dominio (ej. `zapatillasjyr.com`) para que apunten a la dirección IP pública de su servidor de producción. Se necesitarán registros `A` para el dominio principal y subdominios (ej. `www`, `api`).

*   `zapatillasjyr.com` -> IP_PUBLICA_DEL_SERVIDOR
*   `www.zapatillasjyr.com` -> IP_PUBLICA_DEL_SERVIDOR
*   `api.zapatillasjyr.com` -> IP_PUBLICA_DEL_SERVIDOR


## 3. Despliegue de Microservicios y Base de Datos

### 3.1. Configuración de la Base de Datos PostgreSQL

Se recomienda tener una instancia de PostgreSQL dedicada para producción, ya sea gestionada por el proveedor de la nube (RDS en AWS, Cloud SQL en GCP) o instalada directamente en un servidor.

1.  **Instalación de PostgreSQL (si no es un servicio gestionado):**
    ```bash
    sudo apt install postgresql postgresql-contrib -y
    ```

2.  **Crear Usuario y Bases de Datos:**
    Para cada microservicio que requiera una base de datos separada, o para un esquema compartido:
    ```bash
    sudo -i -u postgres
    createuser --interactive # Siga las indicaciones para crear un usuario con contraseña
    createdb zapatillas_jyr_auth_db
    createdb zapatillas_jyr_catalog_db
    # ... crear bases de datos para cada microservicio según sea necesario
    psql -d zapatillas_jyr_auth_db -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO <nombre_usuario_db>;"
    # ... repetir para otras bases de datos
    exit
    ```

3.  **Configurar Acceso Remoto (si es necesario y seguro):**
    Edite `postgresql.conf` y `pg_hba.conf` para permitir conexiones desde la IP del servidor de aplicaciones. **Asegúrese de restringir el acceso solo a IPs de confianza.**

4.  **Ejecutar Migraciones de Base de Datos:**
    Desde el directorio de cada microservicio, ejecute los scripts de migración para crear las tablas y esquemas necesarios. Esto se puede integrar en el proceso de CI/CD.
    ```bash
    # Ejemplo con una herramienta de migración (ej. knex, TypeORM)
    npm run migrate up
    ```

### 3.2. Clonar Repositorios y Configurar Variables de Entorno

1.  **Clonar el Repositorio Principal:**
    En el servidor de producción, clone el repositorio que contiene los `docker-compose.yml` y los directorios de los microservicios.
    ```bash
    git clone https://github.com/ZapatillasJYR/main-repo.git /opt/zapatillas_jyr
    cd /opt/zapatillas_jyr
    ```

2.  **Configurar Variables de Entorno:**
    Cree un archivo `.env` en el directorio raíz del proyecto (donde se encuentra `docker-compose.yml`) con las variables de entorno para todos los microservicios. Estas variables serán inyectadas en los contenedores.
    ```dotenv
    # Variables de Entorno Globales
    NODE_ENV=production
    API_GATEWAY_URL=https://api.zapatillasjyr.com

    # Configuración de Base de Datos
    DB_HOST=<IP_O_HOSTNAME_DB>
    DB_PORT=5432
    DB_USER=<nombre_usuario_db>
    DB_PASSWORD=<contraseña_db>
    AUTH_DB_NAME=zapatillas_jyr_auth_db
    CATALOG_DB_NAME=zapatillas_jyr_catalog_db
    # ... otras bases de datos

    # Configuración de AWS S3 (para imágenes)
    AWS_ACCESS_KEY_ID=<su_access_key>
    AWS_SECRET_ACCESS_KEY=<su_secret_key>
    AWS_REGION=<su_region>
    AWS_S3_BUCKET_NAME=zapatillas-jyr-images-prod

    # Claves de API de Pasarelas de Pago
    STRIPE_SECRET_KEY=<su_stripe_secret_key>
    PAYPAL_CLIENT_ID=<su_paypal_client_id>
    PAYPAL_SECRET=<su_paypal_secret>

    # Claves de Notificaciones (ej. SendGrid, Twilio)
    SENDGRID_API_KEY=<su_sendgrid_api_key>
    TWILIO_ACCOUNT_SID=<su_twilio_account_sid>
    TWILIO_AUTH_TOKEN=<su_twilio_auth_token>
    TWILIO_PHONE_NUMBER=<su_twilio_phone_number>
    ```
    **¡Importante!** Nunca exponga directamente estas variables en el control de versiones. Utilice un sistema de gestión de secretos o cargue el archivo `.env` de forma segura en el servidor.

### 3.3. Construcción de Imágenes Docker

Aunque se recomienda que las imágenes Docker se construyan como parte de un pipeline de CI/CD y se almacenen en un registro de contenedores (ej. Docker Hub, AWS ECR), también se pueden construir directamente en el servidor de producción si es necesario.

```bash
cd /opt/zapatillas_jyr
docker compose build
```

### 3.4. Despliegue de Microservicios con Docker Compose

El archivo `docker-compose.yml` orquestará el despliegue de todos los microservicios y el frontend.

**Ejemplo de `docker-compose.yml` (simplificado):**

```yaml
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - REACT_APP_API_URL=${API_GATEWAY_URL}
    depends_on:
      - api-gateway

  auth-service:
    build: ./auth-service
    environment:
      - NODE_ENV=production
      - DB_HOST=${DB_HOST}
      - DB_PORT=${DB_PORT}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_NAME=${AUTH_DB_NAME}
    # No se expone directamente al exterior, solo a la red Docker

  catalog-service:
    build: ./catalog-service
    environment:
      - NODE_ENV=production
      - DB_HOST=${DB_HOST}
      - DB_PORT=${DB_PORT}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_NAME=${CATALOG_DB_NAME}
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
      - AWS_REGION=${AWS_REGION}
      - AWS_S3_BUCKET_NAME=${AWS_S3_BUCKET_NAME}

  # ... otros microservicios

  api-gateway:
    build: ./api-gateway # Suponiendo que el API Gateway es un microservicio también
    ports:
      - "80:80" # Nginx se encargará de esto en producción
    environment:
      - NODE_ENV=production
      # Variables para enrutar a los microservicios internos
      - AUTH_SERVICE_URL=http://auth-service:3001
      - CATALOG_SERVICE_URL=http://catalog-service:3002
      # ...
    depends_on:
      - auth-service
      - catalog-service
      # ...

volumes:
  db_data:
    driver: local
```

Para iniciar la aplicación:

```bash
cd /opt/zapatillas_jyr
docker compose up -d
```

Verifique que los contenedores estén corriendo:

```bash
docker ps
```

### 3.5. Configuración de Nginx como Proxy Inverso

Nginx actuará como el punto de entrada público, enrutando las solicitudes al API Gateway (o directamente al frontend y microservicios si no hay un API Gateway dedicado).

1.  **Crear Archivo de Configuración de Nginx:**
    Cree un archivo en `/etc/nginx/sites-available/zapatillas_jyr` (o el nombre de su dominio):
    ```nginx
    server {
        listen 80;
        server_name zapatillasjyr.com www.zapatillasjyr.com api.zapatillasjyr.com;

        location /api/ {
            proxy_pass http://localhost:80; # Puerto donde escucha el API Gateway de Docker Compose
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            proxy_pass http://localhost:3000; # Puerto donde escucha el Frontend de Docker Compose
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    ```

2.  **Habilitar la Configuración y Reiniciar Nginx:**
    ```bash
    sudo ln -s /etc/nginx/sites-available/zapatillas_jyr /etc/nginx/sites-enabled/
    sudo nginx -t # Prueba la sintaxis de la configuración
    sudo systemctl restart nginx
    ```


## 4. Configuración de Seguridad, SSL y Monitoreo

### 4.1. Configuración SSL con Certbot

Es crucial asegurar todas las comunicaciones con HTTPS. Utilizaremos Certbot para obtener e instalar certificados SSL/TLS gratuitos de Let's Encrypt.

1.  **Instalar Certbot y el plugin de Nginx:**
    ```bash
    sudo apt install certbot python3-certbot-nginx -y
    ```

2.  **Obtener Certificados SSL:**
    Ejecute Certbot para su dominio. Asegúrese de que Nginx esté configurado correctamente y que los registros DNS apunten a su servidor.
    ```bash
    sudo certbot --nginx -d zapatillasjyr.com -d www.zapatillasjyr.com -d api.zapatillasjyr.com
    ```
    Siga las instrucciones en pantalla. Certbot modificará automáticamente la configuración de Nginx para usar HTTPS y configurará la renovación automática de los certificados.

3.  **Verificar Renovación Automática:**
    ```bash
    sudo systemctl status certbot.timer
    sudo certbot renew --dry-run
    ```

### 4.2. Seguridad Adicional

1.  **Actualizaciones Regulares:** Mantenga el sistema operativo, Docker y todas las dependencias actualizadas.
2.  **Contraseñas Fuertes y SSH Keys:** Utilice contraseñas complejas y autenticación basada en claves SSH para el acceso al servidor.
3.  **Restricción de Acceso a la Base de Datos:** Asegúrese de que la base de datos solo sea accesible desde los microservicios y no directamente desde internet.
4.  **Auditoría de Logs:** Revise regularmente los logs del sistema y de la aplicación en busca de actividades sospechosas.
5.  **Copia de Seguridad:** Implemente una estrategia robusta de copias de seguridad para la base de datos y los archivos estáticos (ej. S3).

### 4.3. Monitoreo y Logging

Un sistema de monitoreo es esencial para la salud y el rendimiento de la aplicación en producción.

1.  **Monitoreo de Contenedores Docker:**
    Utilice herramientas como `cAdvisor`, `Prometheus` y `Grafana` para monitorear el uso de recursos (CPU, RAM, red) de los contenedores Docker.

2.  **Monitoreo de Aplicaciones (APM):**
    Integre herramientas de APM (Application Performance Monitoring) como `New Relic`, `Datadog` o `Sentry` en sus microservicios para rastrear el rendimiento de las solicitudes, errores y latencia.

3.  **Gestión Centralizada de Logs:**
    Configure sus microservicios para enviar logs a un sistema centralizado como `ELK Stack` (Elasticsearch, Logstash, Kibana) o `Grafana Loki` para facilitar la búsqueda y el análisis de logs.

4.  **Alertas:**
    Configure alertas para eventos críticos, como caídas de servicios, errores HTTP 5xx, uso elevado de CPU/RAM o fallos en las transacciones de pago. Las alertas pueden enviarse por correo electrónico, SMS o Slack.

## 5. Pruebas Post-Despliegue

Después de un despliegue exitoso, realice una serie de pruebas para asegurar que todo funciona como se espera:

*   **Verificación de Acceso:** Acceda a la aplicación a través de su dominio (`https://www.zapatillasjyr.com`) y verifique que el sitio carga correctamente y que HTTPS está activo.
*   **Pruebas de Funcionalidad:** Realice un flujo completo de usuario: registro, inicio de sesión, navegación por productos, añadir al carrito, checkout y pago (con un entorno de prueba de pasarela de pago).
*   **Pruebas de API:** Utilice herramientas como Postman o cURL para verificar que los endpoints de la API funcionan correctamente.
*   **Monitoreo de Logs:** Revise los logs de Nginx, Docker y de la aplicación para detectar cualquier error o advertencia.
*   **Pruebas de Rendimiento Básicas:** Verifique los tiempos de carga y respuesta bajo una carga ligera.

## 6. Mantenimiento y Actualizaciones

*   **Actualizaciones de Código:** Utilice un pipeline de CI/CD para automatizar el proceso de construcción, prueba y despliegue de nuevas versiones de sus microservicios.
*   **Actualizaciones de Dependencias:** Mantenga las librerías y frameworks actualizados para beneficiarse de mejoras de rendimiento y seguridad.
*   **Respaldo y Recuperación:** Realice copias de seguridad periódicas de la base de datos y pruebe el proceso de recuperación para asegurar la integridad de los datos.

