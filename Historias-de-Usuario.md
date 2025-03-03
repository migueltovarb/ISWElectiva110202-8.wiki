### HISTORIAS DE USUARIO 

| ID | Nombre |
|----|--------|
| [H001](https://github.com/migueltovarb/ISWElectiva110202-8/issues/1)  | Creación de cuentas para el restaurante |
| [H002](https://github.com/migueltovarb/ISWElectiva110202-8/issues/2)  | Inicio de sesión del personal del restaurante |
| [H003](https://github.com/migueltovarb/ISWElectiva110202-8/issues/3)  | Cierre de sesión para el personal del restaurante |
| [H004](https://github.com/migueltovarb/ISWElectiva110202-8/issues/4)  | Registro de clientes |
| [H005](https://github.com/migueltovarb/ISWElectiva110202-8/issues/5)  | Recuperación de la contraseña cliente |
| [H006](https://github.com/migueltovarb/ISWElectiva110202-8/issues/6)  | Inicio de sesión de clientes |
| [H007](https://github.com/migueltovarb/ISWElectiva110202-8/issues/7)  | Cierre de sesión clientes |
| [H008](https://github.com/migueltovarb/ISWElectiva110202-8/issues/8)  | Bloqueo de cuenta por intentos fallidos |
| [H009](https://github.com/migueltovarb/ISWElectiva110202-8/issues/9)  | Visualización del menú |
| [H010](https://github.com/migueltovarb/ISWElectiva110202-8/issues/10) | Clasificación del menú |
| [H011](https://github.com/migueltovarb/ISWElectiva110202-8/issues/11) | Selección tamaño y cocción |
| [H012](https://github.com/migueltovarb/ISWElectiva110202-8/issues/12) | Adición y eliminación de ingredientes |
| [H013](https://github.com/migueltovarb/ISWElectiva110202-8/issues/13) | Modificación del carrito de compras |
| [H014](https://github.com/migueltovarb/ISWElectiva110202-8/issues/14) | Agregar un producto y hacer un pedido |
| [H015](https://github.com/migueltovarb/ISWElectiva110202-8/issues/15) | Resumen del pedido |
| [H016](https://github.com/migueltovarb/ISWElectiva110202-8/issues/16) | Métodos de pago |
| [H017](https://github.com/migueltovarb/ISWElectiva110202-8/issues/17) | Confirmación del pedido |
| [H018](https://github.com/migueltovarb/ISWElectiva110202-8/issues/18) | Notificación de pedido listo para recoger o enviar |
| [H019](https://github.com/migueltovarb/ISWElectiva110202-8/issues/19) | Notificación de cambios en el estado del pedido |
| [H020](https://github.com/migueltovarb/ISWElectiva110202-8/issues/20) | Historial de pedidos |
| [H021](https://github.com/migueltovarb/ISWElectiva110202-8/issues/21) | Seguimiento del estado del pedido |
| [H022](https://github.com/migueltovarb/ISWElectiva110202-8/issues/22) | Detalles del pedido |
| [H023](https://github.com/migueltovarb/ISWElectiva110202-8/issues/23) | Calificación y comentarios de los platos |
| [H024](https://github.com/migueltovarb/ISWElectiva110202-8/issues/24) | Calificación y comentarios del repartidor |
| [H025](https://github.com/migueltovarb/ISWElectiva110202-8/issues/25) | Lista de productos |
| [H026](https://github.com/migueltovarb/ISWElectiva110202-8/issues/26) | Actualización de Producto |
| [H027](https://github.com/migueltovarb/ISWElectiva110202-8/issues/27) | Añadir Producto |
| [H028](https://github.com/migueltovarb/ISWElectiva110202-8/issues/28) | Actualización de inventario |
| [H029](https://github.com/migueltovarb/ISWElectiva110202-8/issues/29) | Visualización de pedidos en tiempo real |
| [H030](https://github.com/migueltovarb/ISWElectiva110202-8/issues/30) | Filtrado de pedidos por estado |
| [H031](https://github.com/migueltovarb/ISWElectiva110202-8/issues/31) | Cambio de estado de pedidos |
| [H032](https://github.com/migueltovarb/ISWElectiva110202-8/issues/32) | Notificación de actualizaciones a clientes |
| [H033](https://github.com/migueltovarb/ISWElectiva110202-8/issues/33) | Crear promociones |
| [H034](https://github.com/migueltovarb/ISWElectiva110202-8/issues/34) | Acceso a la gestión de promociones |
| [H035](https://github.com/migueltovarb/ISWElectiva110202-8/issues/35) | Activación de promociones |
| [H036](https://github.com/migueltovarb/ISWElectiva110202-8/issues/36) | Modificación de promociones |
| [H037](https://github.com/migueltovarb/ISWElectiva110202-8/issues/37) | Desactivación de promociones |
| [H038](https://github.com/migueltovarb/ISWElectiva110202-8/issues/38) | Eliminación de promociones |
| [H039](https://github.com/migueltovarb/ISWElectiva110202-8/issues/39) | Notificaciones de nuevos pedidos |

## REQUISITOS FUNCIONALES

### 1. Registro e inicio de sesión de clientes y personal
- El sistema debe permitir crear e iniciar sesión al personal del restaurante (administrador, meseros, cocina) con un usuario y una contraseña asignada por el restaurante.
- El sistema debe permitir a los clientes crear una cuenta de usuario con un correo electrónico y contraseña para realizar los pedidos en línea.
- Los clientes deben poder iniciar sesión y cerrar sesión.
- El sistema debe permitir la recuperación de contraseñas en caso de olvido.

### 2. Visualización del menú
- El cliente debe poder ver el menú completo del restaurante, con descripciones, precios e imágenes de los platos.
- Los platos deben poder clasificarse en categorías (entradas, platos principales, postres, bebidas, etc.).

### 3. Personalización de pedidos
- El cliente debe poder personalizar su pedido, eligiendo opciones como el tamaño de porción, las preferencias de cocción para platillos seleccionados, y la posibilidad de agregar o eliminar ingredientes y aderezos.
- El sistema debe permitir agregar o quitar productos del carrito de compras antes de realizar el pedido.

### 4. Proceso de pedido
- El cliente debe poder agregar productos al carrito y realizar un pedido seleccionando la opción de recogida o entrega.
- El sistema debe mostrar un resumen de los productos en el carrito, incluyendo los precios y los impuestos.
- El cliente debe poder elegir el método de pago (tarjeta de crédito/débito, PayPal, efectivo a la entrega, etc.).

### 5. Notificaciones
El sistema debe enviar notificaciones al cliente en diferentes etapas del proceso de pedido:
- Confirmación del pedido.
- Notificación cuando el pedido esté listo para recoger o enviar.
- Notificación en caso de cambios en el estado del pedido (por ejemplo, si hay retrasos).

### 6. Seguimiento en tiempo real
- El cliente debe poder seguir el estado de su pedido en tiempo real (por ejemplo, "En preparación", "Listo para recoger", "En camino", etc.).

### 7. Historial de pedidos
- El cliente debe poder consultar su historial de pedidos anteriores, incluyendo detalles de los productos y el estado de los pedidos.

### 8. Sistema de calificaciones y comentarios
- Los clientes deben poder calificar y dejar comentarios sobre los platos y la experiencia general.
- Los clientes deben poder calificar y dejar comentarios sobre el repartidor y la experiencia en el tiempo de entrega.

### 9. Gestión de inventarios
- El sistema debe permitir al restaurante actualizar el inventario de productos, indicando si un artículo está fuera de stock.

### 10. Panel de administración del restaurante
- El administrador del restaurante debe poder ver y gestionar los pedidos en curso.
- El administrador debe poder actualizar el menú, los precios y las promociones.
- El administrador debe recibir notificaciones sobre nuevos pedidos y cambios en el estado de los pedidos.

## REQUISITOS NO FUNCIONALES

### 1. Seguridad
- Cifrado de contraseñas y datos personales.
- Protección contra fraudes y pagos no autorizados.
- Protección de los datos personales de las tarjetas en los pagos en línea.

### 2. Escalabilidad
- El sistema debe soportar un gran número de usuarios y pedidos simultáneos sin afectar el rendimiento.

### 3. Disponibilidad
- El servicio debe estar disponible 24/7 con tiempos de respuesta rápidos.

### 4. Usabilidad
- La interfaz debe ser intuitiva y fácil de usar tanto en móviles como en computadoras, o en cualquier dispositivo.
- Diseño accesible para personas con discapacidad visual.

### 5. Integraciones
- Integración con servicios de pago (Nequi) y sistemas de entrega (Domiciliario, Rappi, etc.).

### 6. Mantenimiento y soporte
- Actualizaciones frecuentes para corregir errores y mejorar la seguridad.
- Soporte técnico para clientes y administradores.



