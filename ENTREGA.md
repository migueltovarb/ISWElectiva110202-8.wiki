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


### LINK MIRO USERSTORY MAPPING
https://miro.com/app/board/uXjVIaNe180=/?share_link_id=220942110975

### ARQUITECTURA 
********************************************************************************************************************************************************
**OBJETIVOS DEL NEGOCIO**<br> 
***********************************************************************************************************************************************************

**DESCRIPCION**: Optimizar la gestión de pedidos del restaurante mediante una plataforma digital que permita a los clientes realizar órdenes en línea, personalizarlas y recibir notificaciones en tiempo real, mejorando la eficiencia operativa y la satisfacción del cliente.<br>

**TIEMPO DE CUMPLIMIENTO**: se desarrollara en 4 meses<br>

**MEJORA ESPERADA DEL NEGOCIO**:<br> **Mayor eficiencia operativa:**<br> reduciendo tiempos de espera y minimizando errores en la toma de pedidos.
<br>**Aumento en las ventas:**<br> gracias a la facilidad de pedidos en línea y la optimización del proceso.
Mejor experiencia del cliente, proporcionando un sistema intuitivo, rápido y con seguimiento en tiempo real.<br>


********************************************************************************************************************************************************
**RESTRICCIONES DE NEGOCIO**<br>
*********************************************************************************************************************************************************
**DESCRIPCION DE LA RESTRICCION** : Aunque la plataforma está disponible 24/7 para realizar pedidos, los tiempos de entrega pueden verse afectados en horarios de alta demanda o por la disponibilidad de repartidores, especialmente en horas nocturnas<br>

**USUARIOS QUE EXPRESAN LA RESTRICCION**: Clientes que realizan pedidos en horarios de alta demanda o madrugada.
Administradores del restaurante que gestionan la logística de entrega.
Repartidores que deben cumplir con los tiempos establecidos.<br>

**JUSTIFICACION PARA RESTRICCION**: Gestión eficiente de entregas: Evita promesas de tiempos de entrega inalcanzables y mantiene expectativas realistas.
Satisfacción del cliente: Informa a los clientes sobre posibles demoras para reducir frustraciones.
Optimización operativa: Permite ajustar los tiempos de entrega según la capacidad del restaurante y la disponibilidad del personal.
*********************************************************************************************************************************************************
**RESTRICCIONES TECNOLOGICAS**<br>
*********************************************************************************************************************************************************
**DESCRIPCION DE LA RESTRICCION**: solo se usara para la creación de la aplicación , Django , React, y para la base de datos usaremos postgre<br>

**USUARIOS QUE EXPRESAN ESTA RESTRICCION**: Equipo de desarrollo: Define las tecnologías a utilizar para garantizar compatibilidad y mantenimiento.
Administradores del sistema: Aseguran que la infraestructura sea adecuada para soportar la aplicación.
Gerentes del proyecto: Buscan estandarizar el desarrollo y facilitar la integración con otros sistemas. <br>

**JUSTIFICACION PARA ESTA RESTRICCION**:Garantiza un desarrollo estandarizado, escalable y seguro. Django, React y PostgreSQL ofrecen alto rendimiento, facilidad de mantenimiento y disponibilidad de talento para soporte futuro
*********************************************************************************************************************************************************
### ESCENARIOS DE CALIDAD <br>
SEGURIDAD
| Id : EC001 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Solicitud de protección de contraseñas y datos personales | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Se utiliza cifrado avanzado (por ejemplo, AES-256) para proteger contraseñas y datos personales, garantizando su seguridad durante la transmisión y el almacenamiento. | alta |


| Id: EC002 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de prevención de fraudes | Detección de transacciones sospechosas | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de un sistema de monitoreo en tiempo real que detecta y previene transacciones sospechosas, bloqueando pagos no autorizados de inmediato | se bloqueara de inmediato|

| Id: EC003  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Estándares de la industria (PCI-DSS)| Requerimiento de protección de datos de tarjetas en pagos en línea | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|  Cumplimiento estricto de los estándares PCI-DSS, asegurando que los datos de las tarjetas sean encriptados y tokenizados para evitar accesos no autorizados. | alta |

ESCALABILIDAD
| Id : EC004 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Aumento en la demanda de usuarios  | Necesidad de soportar un gran número de usuarios y pedidos simultáneos | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|Arquitectura escalable con balanceo de carga y servidores distribuidos para mantener el rendimiento sin degradaciones, incluso bajo alta demanda | menos de 2 segundos |

DISPONIBILIDAD

| Id EC005 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Requerimientos del negocio | Necesidad de disponibilidad 24/7 con tiempos de respuesta rápidos | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Infraestructura redundante con monitoreo en tiempo real y backups automáticos para garantizar una disponibilidad del 99.9%. | 99% |

USABILIDAD 

| Id : EC006 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Necesidad de una interfaz intuitiva y fácil de usar en móviles y computadoras| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Diseño responsivo con navegación clara y tiempos de carga rápidos en todos los dispositivos. | menos de 2 segundos  |


| Id : EC007 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuarios con discapacidad visual | Requerimiento de accesibilidad en la interfaz | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de alto contraste, textos legibles y compatibilidad con lectores de pantalla para garantizar accesibilidad. | menos de 2 segundos|

| Id: EC008 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedor de servicios de pago (Nequi)  | Necesidad de integración con plataformas de pago | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de API segura para conexión en tiempo real con plataformas de pago, asegurando transacciones fluidas y seguras| menos de 2 segundos  |

| Id : EC009 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedores de servicios de entrega (Domiciliario, Rappi, etc. | Necesidad de integración con sistemas de entrega | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Sincronización con APIs de entrega para actualizaciones en tiempo real sobre el estado de los pedidos y tiempos estimados de entrega. | menos de 2 segundos  |

MANTENIMIENTO Y SOPORTE 

| Id : EC010  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo  |Necesidad de actualizaciones frecuentes para corrección de errores y mejoras en seguridad| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|Ciclos de actualización programados con implementación segura de parches y mejoras en segundo plano, sin afectar la disponibilidad del sistema. | menos de 2  segundos|

| Id : EC011  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Clientes y administradores  | Solicitud de soporte técnico| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Atención a consultas y problemas mediante chat en vivo, correo electrónico y asistencia telefónica, con resolución rápida de incidencias. | menos de dos segundos  |

### LINK ÁRBOL DE UTILIDAD
https://miro.com/app/board/uXjVIaSSaz8=/?share_link_id=826671024581


