# Documentación por Módulo y Pruebas del Sistema Zapatillas JYR

## 1. Introducción

Este documento detalla la estructura modular del sistema "Zapatillas JYR", especificando las entradas, salidas y componentes de cada módulo. Además, se incluye un registro de las pruebas realizadas para garantizar el correcto funcionamiento de cada componente.

## 2. Documentación por Módulo

El sistema "Zapatillas JYR" se compone de varios módulos interconectados que gestionan diferentes aspectos de la tienda online. A continuación, se describe cada módulo en detalle.

### 2.1. Módulo de Autenticación y Usuarios

Este módulo es responsable de gestionar el acceso al sistema y la información de los perfiles de usuario.

**Componentes:**
*   Controlador de Registro
*   Controlador de Inicio de Sesión
*   Gestor de Perfiles
*   Servicio de Recuperación de Contraseña

| Acción | Entradas | Salidas | Descripción |
| :--- | :--- | :--- | :--- |
| Registro de Usuario | Correo electrónico, Contraseña, Nombre completo | Confirmación de registro, Token de sesión | Crea una nueva cuenta de usuario en el sistema. |
| Inicio de Sesión | Correo electrónico, Contraseña | Token de sesión, Datos básicos del usuario | Autentica al usuario y permite el acceso a funciones protegidas. |
| Actualización de Perfil | Token de sesión, Nuevos datos (dirección, teléfono) | Confirmación de actualización | Modifica la información personal del usuario. |
| Recuperación de Contraseña | Correo electrónico | Enlace de recuperación enviado por email | Permite al usuario restablecer su contraseña olvidada. |

### 2.2. Módulo de Catálogo de Productos

Este módulo gestiona la visualización y administración de los productos disponibles en la tienda.

**Componentes:**
*   Controlador de Búsqueda y Filtrado
*   Visualizador de Detalles de Producto
*   Gestor de Inventario (Administrador)

| Acción | Entradas | Salidas | Descripción |
| :--- | :--- | :--- | :--- |
| Búsqueda de Productos | Término de búsqueda, Filtros (categoría, talla, precio) | Lista de productos coincidentes | Devuelve los productos que cumplen con los criterios especificados. |
| Visualización de Producto | ID del producto | Detalles completos del producto (imágenes, descripción, stock) | Muestra la información detallada de un producto específico. |
| Creación de Producto (Admin) | Token de administrador, Datos del producto (nombre, precio, imágenes) | Confirmación de creación, ID del nuevo producto | Añade un nuevo producto al catálogo. |
| Actualización de Stock (Admin) | Token de administrador, ID del producto, Nueva cantidad | Confirmación de actualización | Modifica la cantidad disponible de un producto. |

### 2.3. Módulo de Carrito de Compras

Este módulo permite a los usuarios seleccionar productos para su posterior compra.

**Componentes:**
*   Gestor de Carrito
*   Calculadora de Totales

| Acción | Entradas | Salidas | Descripción |
| :--- | :--- | :--- | :--- |
| Añadir al Carrito | Token de sesión, ID del producto, Cantidad, Talla | Confirmación de adición, Estado actualizado del carrito | Agrega un producto a la selección del usuario. |
| Eliminar del Carrito | Token de sesión, ID del producto en el carrito | Confirmación de eliminación, Estado actualizado del carrito | Quita un producto previamente seleccionado. |
| Actualizar Cantidad | Token de sesión, ID del producto en el carrito, Nueva cantidad | Confirmación de actualización, Estado actualizado del carrito | Modifica la cantidad de un producto en el carrito. |
| Obtener Totales | Token de sesión | Subtotal, Impuestos, Total a pagar | Calcula el costo total de los productos en el carrito. |

### 2.4. Módulo de Pedidos y Pagos

Este módulo procesa la finalización de la compra y la integración con pasarelas de pago.

**Componentes:**
*   Procesador de Checkout
*   Integrador de Pasarela de Pago
*   Gestor de Estado de Pedidos

| Acción | Entradas | Salidas | Descripción |
| :--- | :--- | :--- | :--- |
| Iniciar Checkout | Token de sesión, Dirección de envío, Método de pago | Resumen del pedido, ID de transacción pendiente | Prepara el pedido para el pago. |
| Procesar Pago | ID de transacción, Datos de pago (tarjeta, etc.) | Confirmación de pago, Recibo electrónico | Envía la información a la pasarela de pago y registra el resultado. |
| Actualizar Estado de Pedido (Admin) | Token de administrador, ID del pedido, Nuevo estado (enviado, entregado) | Confirmación de actualización | Modifica el estado de seguimiento de un pedido. |
| Consultar Historial de Pedidos | Token de sesión | Lista de pedidos anteriores y su estado | Muestra al usuario sus compras pasadas. |

## 3. Registro de Pruebas

Se han realizado pruebas exhaustivas en cada módulo para asegurar su correcto funcionamiento. A continuación, se presenta un resumen de los resultados.

### 3.1. Pruebas del Módulo de Autenticación

| ID de Prueba | Descripción | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| AUTH-01 | Registro con datos válidos | Creación exitosa de cuenta | Cuenta creada correctamente | Exitoso |
| AUTH-02 | Registro con email duplicado | Mensaje de error de email en uso | Error mostrado correctamente | Exitoso |
| AUTH-03 | Inicio de sesión con credenciales correctas | Acceso concedido, token generado | Acceso exitoso | Exitoso |
| AUTH-04 | Inicio de sesión con contraseña incorrecta | Mensaje de error de credenciales inválidas | Error mostrado correctamente | Exitoso |

### 3.2. Pruebas del Módulo de Catálogo

| ID de Prueba | Descripción | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| CAT-01 | Búsqueda por palabra clave existente | Lista de productos relevantes | Productos mostrados correctamente | Exitoso |
| CAT-02 | Filtrado por categoría "Deportivas" | Solo productos de esa categoría | Filtro aplicado correctamente | Exitoso |
| CAT-03 | Visualización de detalles de producto | Toda la información e imágenes cargadas | Detalles mostrados correctamente | Exitoso |
| CAT-04 | Creación de producto sin imagen (Admin) | Mensaje de error de campo requerido | Error mostrado correctamente | Exitoso |

### 3.3. Pruebas del Módulo de Carrito

| ID de Prueba | Descripción | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| CART-01 | Añadir producto con stock disponible | Producto aparece en el carrito | Producto añadido correctamente | Exitoso |
| CART-02 | Añadir producto sin stock | Mensaje de error de stock insuficiente | Error mostrado correctamente | Exitoso |
| CART-03 | Eliminar producto del carrito | Producto desaparece, total se actualiza | Producto eliminado correctamente | Exitoso |
| CART-04 | Actualizar cantidad a un valor mayor al stock | Mensaje de error, cantidad se ajusta al máximo | Comportamiento correcto | Exitoso |

### 3.4. Pruebas del Módulo de Pedidos y Pagos

| ID de Prueba | Descripción | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| PAY-01 | Checkout con datos de envío completos | Redirección a pasarela de pago | Redirección exitosa | Exitoso |
| PAY-02 | Pago exitoso simulado | Pedido creado, estado "Pagado", email enviado | Proceso completado correctamente | Exitoso |
| PAY-03 | Pago rechazado simulado | Mensaje de error, pedido no creado | Error manejado correctamente | Exitoso |
| PAY-04 | Actualización de estado a "Enviado" (Admin) | Estado actualizado, email de notificación enviado | Actualización y notificación exitosas | Exitoso |
