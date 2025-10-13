Primera entrega del proyecto


1. Requerimientos Funcionales

1.1. Gestión de clientes
* RF01. El sistema debe permitir registrar, editar y eliminar información de clientes, incluyendo datos de contacto, historial de compras y estado de cuenta.
* RF02. El sistema debe generar un perfil consolidado de cada cliente con sus compras históricas, facturas emitidas y comportamiento de compra.

1.2. Gestión de productos e inventario
* RF03. El sistema debe permitir registrar productos con información detallada (nombre, descripción, precio, stock, proveedor).
* RF04. El sistema debe actualizar automáticamente las existencias en inventario después de cada venta o devolución.
* RF05. El sistema debe permitir consultar la disponibilidad de productos en tiempo real.
* RF06. El sistema debe emitir alertas cuando un producto alcance un nivel mínimo de existencias.

1.3. Proceso de ventas
* RF07. El sistema debe permitir registrar nuevas ventas asociadas a un cliente y a los productos vendidos.
* RF08. El sistema debe calcular automáticamente los totales de cada transacción, incluyendo impuestos y descuentos aplicables.
* RF09. El sistema debe generar facturas electrónicas o comprobantes de venta en formato PDF.
* RF10. El sistema debe permitir consultar el historial completo de ventas realizadas.

1.4. Control de facturación
* RF11. El sistema debe permitir registrar los pagos realizados por los clientes.
* RF12. El sistema debe vincular cada factura con su respectiva transacción de venta y cliente asociado.

1.5. Reportes y análisis
* RF13. El sistema debe generar reportes consolidados de ventas totales por periodo, producto y cliente.
* RF14. El sistema debe permitir la exportación de reportes en formatos PDF.

1.6. Administración del sistema
* RF15. El sistema debe contar con gestión de usuarios y roles con distintos niveles de acceso (administrador, vendedor, supervisor).

2. Requerimientos No Funcionales
2.1. Rendimiento
* RNF01. El sistema debe responder a cualquier solicitud del usuario en un tiempo menor a 3 segundos bajo carga normal.
* RNF02. El sistema debe soportar al menos 20 usuarios concurrentes sin degradar su desempeño.

2.2. Seguridad
* RNF03. El acceso al sistema debe requerir autenticación con credenciales válidas.

2.3. Usabilidad
* RNF04. La interfaz debe ser intuitiva.
* RNF05. El sistema debe ofrecer mensajes de error claros y orientativos.
* RNF06. El diseño visual debe ser compatible con distintos navegadores y tamaños de pantalla.

2.4. Mantenibilidad y escalabilidad
* RNF07. La base de datos debe estar normalizada al menos hasta la tercera forma normal.

2.5. Portabilidad
* RNF08. El sistema debe poder ejecutarse en entornos web ligeros (Node.js, etc.).
* RNF09. La instalación debe requerir una configuración mínima para su despliegue en equipos locales o servidores de bajo costo.


3. Historias de Usuario
1. Como vendedor quiero registrar y actualizar información de clientes para mantener datos actualizados y mejorar el servicio
Criterios de aceptación:
* Campos obligatorios: nombre, teléfono, email
* Validación de formato de email
* Búsqueda por nombre o documento
* Prevenir duplicados


2. Como administrador de inventario quiero ver niveles de stock en tiempo real para evitar faltantes y excesos de inventario
Criterios de aceptación:
* Mostrar stock actual por producto
* Alertas de stock mínimo
* Histórico de movimientos
* Filtros por categoría y estado

3. Como cajero quiero registrar ventas rápidamente para agilizar el proceso de checkout y facturación
Criterios de aceptación:
* Búsqueda rápida de productos
* Cálculo automático de totales
* Generación automática de factura
* Actualización instantánea de inventario

4. Como gerente comercial quiero ver reportes consolidados de ventas para tomar decisiones basadas en datos
Criterios de aceptación:
* Filtros por fecha, vendedor, producto
* Gráficos de tendencias
* Exportación a Excel/PDF
* Indicadores de performance

5. Como ejecutivo de ventas quiero ver historial de compras por cliente para ofrecer productos relacionados y fidelizar
Criterios de aceptación:
* Historial completo de transacciones
* Preferencias de compra
* Valor lifetime del cliente
* Alertas de clientes inactivos


4. Definición y Priorización de ASR (Architecturally Significant Requirements)
4.1. Identificación de atributos de calidad
<img width="691" height="523" alt="image" src="https://github.com/user-attachments/assets/54a49eba-07be-4c2e-ae65-fd4a54017762" />

4.2. Escenarios de calidad
<img width="694" height="393" alt="image" src="https://github.com/user-attachments/assets/32c59e7d-58fe-4bd1-a135-037b550627f8" />

	

4.3. Árbol de priorización de atributos de calidad
ATRIBUTOS CRÍTICOS (Nivel 1)
├── Confiabilidad de Datos
│   ├── Integridad transaccional
│   ├── Consistencia de inventario
│   └── Backup y recuperación
├── Rendimiento en Operaciones Críticas
│   ├── Tiempo de respuesta ventas < 3s
│   ├── Actualización en tiempo real inventario
│   └── Cálculo inmediato de totales
└── Disponibilidad
    ├── 99% uptime horario comercial
    └── Tolerancia a fallos de red

ATRIBUTOS IMPORTANTES (Nivel 2)
├── Escalabilidad
│   ├── Arquitectura modular
│   ├── Base de datos escalable
│   └── Separación frontend/backend
├── Mantenibilidad
│   ├── Código bien documentado
│   ├── Configuraciones externalizadas
│   └── Logs detallados
└── Portabilidad
    ├── Multiplataforma
    ├── Dependencias mínimas
    └── Instalación sencilla

ATRIBUTOS DESEABLES (Nivel 3)
├── Seguridad Avanzada
│   ├── Roles y permisos
│   └── Auditoría completa
└── Interoperabilidad
    ├── APIs para integración futura
    └── Formatos estándar de exportación

<img width="189" height="646" alt="image" src="https://github.com/user-attachments/assets/5f1e8b77-b3ed-4082-b29f-23ebebc7da19" />
