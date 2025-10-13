
4. Definición y Priorización de ASR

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
