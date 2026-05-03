# Arquitectura y Requerimientos del Sistema Zapatillas JYR

## 1. Introducción

Este documento detalla la arquitectura propuesta y los requerimientos funcionales y no funcionales para el sistema "Zapatillas JYR", una tienda online dedicada a la venta de zapatillas.

## 2. Arquitectura del Sistema

Se propone una arquitectura de microservicios para el sistema "Zapatillas JYR", lo que permitirá una mayor escalabilidad, flexibilidad y facilidad de mantenimiento. La comunicación entre los microservicios se realizará a través de APIs RESTful. El frontend será una aplicación web de una sola página (SPA) que interactuará con los microservicios a través de estas APIs.

### 2.1. Componentes Principales

*   **Frontend (Aplicación Web SPA):** Desarrollado con React, proporcionará la interfaz de usuario para que los clientes naveguen por el catálogo de productos, realicen pedidos y gestionen sus cuentas.
*   **Microservicio de Autenticación y Usuarios:** Gestionará el registro, inicio de sesión, perfiles de usuario y roles (cliente, administrador).
*   **Microservicio de Catálogo de Productos:** Administrará la información de los productos (nombre, descripción, precio, imágenes, tallas, stock, categorías).
*   **Microservicio de Carrito de Compras:** Gestionará la adición, eliminación y actualización de productos en el carrito de compras de los usuarios.
*   **Microservicio de Pedidos:** Procesará la creación, seguimiento y gestión de pedidos.
*   **Microservicio de Pagos:** Integración con pasarelas de pago externas para procesar transacciones de forma segura.
*   **Microservicio de Notificaciones:** Enviará confirmaciones de pedido, actualizaciones de envío y otras comunicaciones a los usuarios (email, SMS).
*   **API Gateway:** Punto de entrada unificado para todas las solicitudes del frontend, enrutando las peticiones a los microservicios correspondientes.
*   **Base de Datos:** Se utilizará una base de datos relacional (PostgreSQL) para almacenar la información persistente de los usuarios, productos, pedidos, etc. Cada microservicio tendrá su propio esquema o base de datos si es necesario.
*   **Servicio de Almacenamiento de Archivos:** Para almacenar imágenes de productos y otros archivos estáticos (por ejemplo, AWS S3 o similar).

### 2.2. Diagrama de Arquitectura (Conceptual)

[El diagrama de arquitectura conceptual se ha omitido en este PDF debido a problemas de renderización. Por favor, consulte el archivo `architecture_diagram.mmd` para la visualización del diagrama.]

## 3. Requerimientos del Sistema

### 3.1. Requerimientos Funcionales

Los requerimientos funcionales describen las funciones que el sistema debe realizar.

#### 3.1.1. Gestión de Usuarios
*   **RF1.1:** El sistema debe permitir a los usuarios registrarse con un correo electrónico y contraseña.
*   **RF1.2:** El sistema debe permitir a los usuarios iniciar y cerrar sesión.
*   **RF1.3:** El sistema debe permitir a los usuarios recuperar su contraseña.
*   **RF1.4:** El sistema debe permitir a los usuarios ver y editar su perfil (nombre, dirección de envío, etc.).
*   **RF1.5:** El sistema debe permitir a los administradores gestionar usuarios (crear, editar, eliminar, asignar roles).

#### 3.1.2. Gestión de Productos
*   **RF2.1:** El sistema debe mostrar un catálogo de productos con imágenes, descripciones, precios y tallas disponibles.
*   **RF2.2:** El sistema debe permitir a los usuarios buscar productos por nombre, categoría, marca o talla.
*   **RF2.3:** El sistema debe permitir a los usuarios filtrar productos por categoría, marca, precio y talla.
*   **RF2.4:** El sistema debe mostrar detalles de cada producto, incluyendo múltiples imágenes, descripción detallada, precio, tallas disponibles y stock.
*   **RF2.5:** El sistema debe permitir a los administradores añadir, editar y eliminar productos del catálogo.
*   **RF2.6:** El sistema debe permitir a los administradores gestionar el stock de productos y tallas.

#### 3.1.3. Carrito de Compras
*   **RF3.1:** El sistema debe permitir a los usuarios añadir productos al carrito de compras.
*   **RF3.2:** El sistema debe permitir a los usuarios eliminar productos del carrito de compras.
*   **RF3.3:** El sistema debe permitir a los usuarios ajustar la cantidad de productos en el carrito.
*   **RF3.4:** El sistema debe mostrar el subtotal y el total del carrito de compras.

#### 3.1.4. Proceso de Pedido y Pago
*   **RF4.1:** El sistema debe permitir a los usuarios proceder al checkout desde el carrito de compras.
*   **RF4.2:** El sistema debe solicitar la dirección de envío y facturación al usuario.
*   **RF4.3:** El sistema debe permitir seleccionar diferentes métodos de pago (tarjeta de crédito/débito, PayPal, etc.).
*   **RF4.4:** El sistema debe integrar una pasarela de pago segura para procesar las transacciones.
*   **RF4.5:** El sistema debe generar un número de pedido único para cada compra.
*   **RF4.6:** El sistema debe enviar una confirmación de pedido al usuario por correo electrónico.
*   **RF4.7:** El sistema debe permitir a los usuarios ver el historial de sus pedidos y su estado.
*   **RF4.8:** El sistema debe permitir a los administradores gestionar el estado de los pedidos (pendiente, procesando, enviado, entregado, cancelado).

#### 3.1.5. Administración
*   **RF5.1:** El sistema debe proporcionar un panel de administración para gestionar usuarios, productos, pedidos y categorías.
*   **RF5.2:** El sistema debe permitir a los administradores generar informes de ventas.

### 3.2. Requerimientos No Funcionales

Los requerimientos no funcionales describen cómo debe funcionar el sistema.

#### 3.2.1. Rendimiento
*   **RNF1.1:** El tiempo de carga de las páginas principales (inicio, catálogo, detalles de producto) no debe exceder los 3 segundos con una conexión de banda ancha estándar.
*   **RNF1.2:** El sistema debe soportar al menos 100 usuarios concurrentes sin degradación significativa del rendimiento.

#### 3.2.2. Seguridad
*   **RNF2.1:** Todas las comunicaciones entre el cliente y el servidor deben estar cifradas (HTTPS).
*   **RNF2.2:** Las contraseñas de los usuarios deben almacenarse de forma segura (hashing y salting).
*   **RNF2.3:** El sistema debe protegerse contra ataques comunes como inyección SQL, XSS y CSRF.
*   **RNF2.4:** La información sensible de pago no debe almacenarse directamente en el sistema, sino gestionarse a través de la pasarela de pago.

#### 3.2.3. Usabilidad
*   **RNF3.1:** La interfaz de usuario debe ser intuitiva y fácil de usar para los clientes.
*   **RNF3.2:** El diseño del sitio web debe ser responsivo, adaptándose a diferentes dispositivos (escritorio, tabletas, móviles).
*   **RNF3.3:** Los mensajes de error y confirmación deben ser claros y útiles para el usuario.

#### 3.2.4. Escalabilidad
*   **RNF4.1:** El sistema debe ser capaz de escalar horizontalmente para manejar un aumento en el número de usuarios y productos.
*   **RNF4.2:** La arquitectura de microservicios debe facilitar la adición de nuevas funcionalidades sin afectar las existentes.

#### 3.2.5. Fiabilidad
*   **RNF5.1:** El sistema debe tener una disponibilidad del 99.9%.
*   **RNF5.2:** El sistema debe implementar mecanismos de respaldo y recuperación de datos para prevenir la pérdida de información.

#### 3.2.6. Mantenibilidad
*   **RNF6.1:** El código fuente debe estar bien documentado y seguir estándares de codificación.
*   **RNF6.2:** La arquitectura de microservicios debe permitir el despliegue y actualización independiente de cada servicio.

## 4. Tecnologías Propuestas

*   **Frontend:** React, HTML5, CSS3, JavaScript
*   **Backend:** Node.js (Express.js) o Python (Django/Flask) para los microservicios
*   **Base de Datos:** PostgreSQL
*   **Almacenamiento de Archivos:** AWS S3 o Google Cloud Storage
*   **Contenedores:** Docker, Kubernetes (para orquestación en producción)
*   **Control de Versiones:** Git
*   **Despliegue:** CI/CD (GitHub Actions, GitLab CI, Jenkins)

## 5. Glosario

*   **API:** Interfaz de Programación de Aplicaciones.
*   **SPA:** Single Page Application (Aplicación de una Sola Página).
*   **Microservicio:** Un enfoque arquitectónico que estructura una aplicación como una colección de servicios pequeños, autónomos y débilmente acoplados.
*   **RESTful:** Un estilo arquitectónico para sistemas distribuidos que utiliza HTTP para la comunicación.
*   **HTTPS:** Hypertext Transfer Protocol Secure.
*   **XSS:** Cross-Site Scripting.
*   **CSRF:** Cross-Site Request Forgery.
*   **CI/CD:** Integración Continua/Entrega Continua.
