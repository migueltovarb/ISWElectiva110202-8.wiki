SEGURIDAD
| Id : EC001 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Solicitud de protección de contraseñas y datos personales | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Se utiliza cifrado avanzado (por ejemplo, AES-256) para proteger contraseñas y datos personales, garantizando su seguridad durante la transmisión y el almacenamiento. | Menos de 50 ms en autenticación y recuperación de datos.|


| Id: EC002 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de prevención de fraudes | Detección de transacciones sospechosas | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de un sistema de monitoreo en tiempo real que detecta y previene transacciones sospechosas, bloqueando pagos no autorizados de inmediato | Menos de 100 ms para bloqueo de transacción sospechosa.|

| Id: EC003  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Estándares de la industria (PCI-DSS)| Requerimiento de protección de datos de tarjetas en pagos en línea | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|  Cumplimiento estricto de los estándares PCI-DSS, asegurando que los datos de las tarjetas sean encriptados y tokenizados para evitar accesos no autorizados. | Menos de 200 ms en procesamiento seguro de pagos.|

ESCALABILIDAD
| Id : EC004 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Aumento en la demanda de usuarios  | Necesidad de soportar un gran número de usuarios y pedidos simultáneos | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|Arquitectura escalable con balanceo de carga y servidores distribuidos para mantener el rendimiento sin degradaciones, incluso bajo alta demanda |Menos de 500 ms en picos de alta demanda.|

DISPONIBILIDAD

| Id EC005 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Requerimientos del negocio | Necesidad de disponibilidad 24/7 con tiempos de respuesta rápidos | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Infraestructura redundante con monitoreo en tiempo real y backups automáticos para garantizar una disponibilidad del 99.9%. | Disponibilidad del 99.99% con recuperación en menos de 5 segundos tras fallas menores. |

USABILIDAD 

| Id : EC006 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Necesidad de una interfaz intuitiva y fácil de usar en móviles y computadoras| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Diseño responsivo con navegación clara y tiempos de carga rápidos en todos los dispositivos. |Menos de 1 segundo en carga inicial de la interfaz. |


| Id : EC007 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuarios con discapacidad visual | Requerimiento de accesibilidad en la interfaz | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de alto contraste, textos legibles y compatibilidad con lectores de pantalla para garantizar accesibilidad. |Menos de 1 segundo en carga de interfaz accesible.|

| Id: EC008 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedor de servicios de pago (Nequi)  | Necesidad de integración con plataformas de pago | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de API segura para conexión en tiempo real con plataformas de pago, asegurando transacciones fluidas y seguras| Menos de 300 ms en procesamiento de pago.|

| Id : EC009 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedores de servicios de entrega (Domiciliario, Rappi, etc. | Necesidad de integración con sistemas de entrega | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Sincronización con APIs de entrega para actualizaciones en tiempo real sobre el estado de los pedidos y tiempos estimados de entrega. | Menos de 500 ms en actualización de estado de pedidos. |

MANTENIMIENTO Y SOPORTE 

| Id : EC010  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo  |Necesidad de actualizaciones frecuentes para corrección de errores y mejoras en seguridad| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|Ciclos de actualización programados con implementación segura de parches y mejoras en segundo plano, sin afectar la disponibilidad del sistema. |Menos de 2 segundos en actualización sin interrupción.|

| Id : EC011  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Clientes y administradores  | Solicitud de soporte técnico| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Atención a consultas y problemas mediante chat en vivo, correo electrónico y asistencia telefónica, con resolución rápida de incidencias. | Menos de 30 segundos en respuesta inicial a consultas.  |