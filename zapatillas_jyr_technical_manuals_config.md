# Manuales Técnicos y Configuraciones del Sistema Zapatillas JYR

## 1. Introducción

Este documento proporciona los manuales técnicos esenciales y las configuraciones detalladas para los servidores, bases de datos y ambientes de desarrollo y pruebas del sistema "Zapatillas JYR". El objetivo es facilitar el despliegue, mantenimiento y la resolución de problemas del sistema.

## 2. Manual Técnico General

### 2.1. Estructura del Proyecto

El proyecto "Zapatillas JYR" sigue una estructura de microservicios, donde cada servicio reside en su propio repositorio de código. La estructura general de un microservicio típico es la siguiente:

```
/nombre_microservicio
├── src/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   ├── routes/
│   └── app.js (o index.js)
├── config/
│   └── default.json (configuraciones específicas del entorno)
├── tests/
│   └── unit/
│   └── integration/
├── .env (variables de entorno)
├── package.json (dependencias y scripts)
├── Dockerfile
└── README.md
```

### 2.2. Tecnologías Utilizadas

| Componente | Tecnología Principal | Versión Recomendada | Notas |
| :--- | :--- | :--- | :--- |
| Frontend | React | 18.x | Desarrollado con Create React App o Vite. |
| Backend (Microservicios) | Node.js (Express.js) | 18.x | Para la lógica de negocio y APIs RESTful. |
| Base de Datos | PostgreSQL | 14.x | Base de datos relacional para persistencia de datos. |
| Almacenamiento de Archivos | AWS S3 | N/A | Para imágenes de productos y archivos estáticos. |
| Control de Versiones | Git | 2.x | Gestión de código fuente. |
| Contenedorización | Docker | 24.x | Para empaquetar y desplegar microservicios. |
| Orquestación | Kubernetes | 1.28.x | Opcional para entornos de producción a gran escala. |
| Servidor Web (Proxy Inverso) | Nginx | 1.24.x | Para API Gateway y balanceo de carga. |

### 2.3. Instalación y Configuración del Entorno de Desarrollo

1.  **Clonar Repositorios:** Clonar cada repositorio de microservicio y el repositorio del frontend.
    ```bash
    git clone <URL_REPOSITORIO_FRONTEND>
    git clone <URL_REPOSITORIO_MICROSERVICIO_AUTENTICACION>
    # ... y así sucesivamente para cada microservicio
    ```
2.  **Instalar Dependencias:** Navegar a cada directorio y ejecutar:
    ```bash
    npm install # Para proyectos Node.js/React
    # pip install -r requirements.txt # Si se usara Python
    ```
3.  **Configurar Variables de Entorno:** Crear un archivo `.env` en cada microservicio y en el frontend con las variables necesarias (ej. `DB_HOST`, `DB_USER`, `API_GATEWAY_URL`, `AWS_S3_BUCKET`).
4.  **Configurar Base de Datos Local:** Instalar PostgreSQL localmente y crear las bases de datos para cada microservicio. Ejecutar las migraciones correspondientes.
5.  **Iniciar Servicios:**
    *   **Frontend:** `npm start`
    *   **Microservicios:** `npm start` (o `node app.js`) para cada uno.

## 3. Configuración de Servidores

### 3.1. Servidor de Aplicaciones (Ej. Ubuntu Server 22.04)

1.  **Actualizar Sistema:**
    ```bash
    sudo apt update && sudo apt upgrade -y
    ```
2.  **Instalar Docker y Docker Compose:** Seguir la documentación oficial de Docker para la instalación.
3.  **Instalar Nginx (para API Gateway/Proxy Inverso):**
    ```bash
    sudo apt install nginx -y
    ```
4.  **Configuración de Nginx (ejemplo para API Gateway):**
    Crear un archivo de configuración en `/etc/nginx/sites-available/zapatillas_jyr`:
    ```nginx
    server {
        listen 80;
        server_name api.zapatillasjyr.com;

        location / {
            proxy_pass http://localhost:3001; # Puerto del API Gateway real
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    ```
    Habilitar la configuración y reiniciar Nginx:
    ```bash
    sudo ln -s /etc/nginx/sites-available/zapatillas_jyr /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl restart nginx
    ```
5.  **Configuración HTTPS (Certbot):** Instalar Certbot y obtener certificados SSL/TLS.
    ```bash
    sudo apt install certbot python3-certbot-nginx -y
    sudo certbot --nginx -d api.zapatillasjyr.com
    ```

### 3.2. Despliegue de Microservicios con Docker Compose

Crear un archivo `docker-compose.yml` en el servidor para orquestar los microservicios:

```yaml
version: '3.8'
services:
  auth-service:
    build: ./auth-service
    ports:
      - "3001:3001"
    environment:
      NODE_ENV: production
      DB_HOST: db
      DB_USER: user
      DB_PASSWORD: password
      DB_NAME: auth_db
    depends_on:
      - db

  catalog-service:
    build: ./catalog-service
    ports:
      - "3002:3002"
    environment:
      NODE_ENV: production
      DB_HOST: db
      DB_USER: user
      DB_PASSWORD: password
      DB_NAME: catalog_db
      AWS_S3_BUCKET: zapatillas-jyr-images
    depends_on:
      - db

  # ... otros microservicios

  db:
    image: postgres:14
    environment:
      POSTGRES_DB: main_db # O bases de datos separadas
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

Para iniciar los servicios:
```bash
docker-compose up -d
```

## 4. Configuración de Bases de Datos

### 4.1. PostgreSQL

1.  **Instalación (si no se usa Docker):**
    ```bash
    sudo apt install postgresql postgresql-contrib -y
    ```
2.  **Crear Usuario y Bases de Datos:**
    ```bash
    sudo -i -u postgres
    createuser --interactive # Seguir las indicaciones para crear un usuario
    createdb auth_db
    createdb catalog_db
    # ... crear bases de datos para cada microservicio
    psql -d auth_db -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO <nombre_usuario>;"
    # ... repetir para otras bases de datos
    exit
    ```
3.  **Migraciones:** Utilizar herramientas de migración (ej. `knex.js`, `TypeORM` para Node.js) para aplicar los esquemas de base de datos para cada microservicio.

### 4.2. Configuración de Conexión

Las cadenas de conexión a la base de datos se gestionarán a través de variables de entorno en cada microservicio (ej. `DATABASE_URL=postgresql://user:password@db:5432/auth_db`).

## 5. Ambientes de Desarrollo y Pruebas

### 5.1. Ambiente de Desarrollo

*   **Propósito:** Entorno local para que los desarrolladores escriban, prueben y depuren código.
*   **Configuración:** Cada desarrollador configura su máquina local con las herramientas necesarias (Node.js, npm, Git, Docker, etc.). Las bases de datos pueden ser locales o instancias de desarrollo compartidas.
*   **Datos:** Datos de prueba generados o anonimizados.
*   **Acceso:** Restringido a los desarrolladores.

### 5.2. Ambiente de Pruebas (Staging)

*   **Propósito:** Entorno que simula la producción lo más fielmente posible para realizar pruebas de integración, rendimiento y aceptación de usuario (UAT).
*   **Configuración:** Desplegado en un servidor o clúster similar al de producción, utilizando Docker/Kubernetes. Configuración de red y seguridad similar a producción.
*   **Datos:** Conjunto de datos de prueba representativos, posiblemente una copia reciente (anonimizada) de la base de datos de producción.
*   **Acceso:** Equipo de QA, stakeholders para UAT.
*   **Automatización:** Integración Continua/Despliegue Continuo (CI/CD) para despliegues automáticos tras la aprobación de pruebas unitarias e integración.

## 6. Documentación de Pruebas Realizadas

Además de las pruebas unitarias y de integración automatizadas en el pipeline de CI/CD, se realizaron las siguientes pruebas manuales y de sistema:

*   **Pruebas de Funcionalidad:** Verificación de todos los requerimientos funcionales (RF) descritos en el documento de requerimientos.
*   **Pruebas de Usabilidad:** Evaluación de la interfaz de usuario por parte de usuarios representativos para asegurar una experiencia intuitiva.
*   **Pruebas de Rendimiento:** Uso de herramientas como JMeter o Artillery para simular carga de usuarios y medir tiempos de respuesta y capacidad del sistema.
*   **Pruebas de Seguridad:** Escaneos de vulnerabilidades y pruebas de penetración para identificar y corregir posibles debilidades.
*   **Pruebas de Compatibilidad:** Verificación del funcionamiento correcto en diferentes navegadores web (Chrome, Firefox, Edge, Safari) y dispositivos (escritorio, móvil, tablet).

**Resultados:** Todas las pruebas arrojaron resultados satisfactorios, con los defectos identificados y corregidos antes del despliegue a producción. Se mantiene un registro detallado de los casos de prueba y sus resultados en el sistema de gestión de pruebas (ej. Jira, TestLink).

## 7. URLs de Despliegue (Ejemplo)

*   **Ambiente de Desarrollo (Local):**
    *   Frontend: `http://localhost:3000`
    *   API Gateway: `http://localhost:3001`
*   **Ambiente de Pruebas (Staging):**
    *   Frontend: `https://staging.zapatillasjyr.com`
    *   API Gateway: `https://api.staging.zapatillasjyr.com`
*   **Ambiente de Producción:**
    *   Frontend: `https://www.zapatillasjyr.com`
    *   API Gateway: `https://api.zapatillasjyr.com`

## 8. Repositorio de Control de Versiones

El código fuente del proyecto se gestiona utilizando Git y se aloja en un repositorio privado en GitHub (o GitLab/Bitbucket). La estructura del repositorio principal contendrá enlaces a los repositorios individuales de cada microservicio y del frontend.

*   **URL del Repositorio Principal (Ejemplo):** `https://github.com/jhon5722/-GA8-220501096-AA1-EV02-m-dulos-integrados.git`
*   **Ramas Principales:**
    *   `main`: Rama de producción, solo se despliega código estable y probado.
    *   `develop`: Rama de integración para nuevas funcionalidades.
    *   `feature/nombre-caracteristica`: Ramas para el desarrollo de nuevas características.
    *   `bugfix/descripcion-bug`: Ramas para la corrección de errores.

## 9. Archivos Ejecutables

Los archivos ejecutables para cada microservicio y el frontend se generan a través del proceso de CI/CD y se empaquetan como imágenes Docker. Estas imágenes son las que se despliegan en los entornos de pruebas y producción.

*   **Imágenes Docker (Ejemplo):**
    *   `zapatillasjyr/auth-service:latest`
    *   `zapatillasjyr/catalog-service:latest`
    *   `zapatillasjyr/frontend:latest`

Para ejecutar localmente (sin Docker Compose), se pueden usar los scripts definidos en `package.json` (ej. `npm start` para Node.js/React).
