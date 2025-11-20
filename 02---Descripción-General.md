# 02 - Descripción General

## 2.1 Perspectiva del Producto
La **Plataforma de Gestión de Proyectos y Tareas** es una aplicación web diseñada para facilitar la planificación, organización y seguimiento de actividades en equipos de trabajo. El sistema permitirá centralizar la administración de proyectos y distribuir responsabilidades entre los miembros del equipo, ofreciendo herramientas visuales y colaborativas para su ejecución.

### Diagrama 2.1
```mermaid
flowchart LR
    A[Administrador] <-- Gestiona usuarios<br>Configura roles --> S((Plataforma de Gestión<br>de Proyectos y Tareas))
    B[Usuario] <-- Consulta tareas<br>Actualiza estado<br>Comenta --> S
    S <-- Notificaciones<br>Asignaciones --> B
    C[Sistema de Autenticación] <-- Valida credenciales<br>Tokens --> S
    D[Base de Datos] <-- Guarda proyectos<br>Tareas<br>Usuarios --> S

    S --> C
    S --> D
```





## 2.2 Funciones del Producto
El sistema ofrece las siguientes funciones principales, orientadas a gestionar proyectos y tareas de manera eficiente:

---

### **Gestión de proyectos:**  
Crear, editar, visualizar y eliminar proyectos, incluyendo información como título, descripción, fecha de creación, responsables y estado general del proyecto. Permite supervisar el avance global y coordinar las actividades principales.

### **Gestión de tareas:**  
Administración completa de las tareas asociadas a cada proyecto: creación, edición, eliminación, asignación de responsables, definición de prioridades, establecimiento de fechas límite, cambio de estados y registro de comentarios internos. Facilita el seguimiento detallado de cada actividad.

### **Panel de visualización (Tablero Kanban):**  
Ofrece una vista organizada de las tareas distribuidas por estados (pendiente, en progreso, completada). Los usuarios pueden actualizar visualmente el progreso mediante acciones de arrastrar y soltar.

### **Gestión de usuarios y roles:**  
Administración de perfiles del sistema, permitiendo la creación de usuarios, configuración de roles y asignación de permisos específicos. Controla el acceso a funcionalidades clave del sistema.

### **Comunicación y notificaciones:**  
Envía recordatorios, alertas de vencimiento, avisos de asignación de tareas y notificaciones por cambios importantes. Mantiene coordinados a los integrantes del proyecto.

### **Reportes y analítica:**  
Generación de reportes sobre el estado del proyecto, tareas por prioridad, carga de trabajo por usuario, porcentaje de avance y cambios recientes. Permite evaluar el desempeño y tomar decisiones informadas.

### **Auditoría básica:**  
Registro de las acciones relevantes del sistema, como creación, modificación o eliminación de tareas y proyectos, así como cambios en usuarios o roles. Aporta trazabilidad y seguridad.

---

```mermaid
flowchart TB
    S[Plataforma de Gestión<br>de Proyectos y Tareas]

    %% Categorías principales
    S --> P[Gestión de Proyectos]
    S --> T[Gestión de Tareas]
    S --> U[Gestión de Usuarios y Roles]
    S --> K[Tablero Kanban]
    S --> N[Notificaciones]
    S --> R[Reportes y Analítica]
    S --> A[Auditoría]

    %% Subfunciones - Gestión de Proyectos
    P --> P1[Crear proyecto]
    P --> P2[Editar proyecto]
    P --> P3[Eliminar proyecto]
    P --> P4[Visualizar progreso]

    %% Subfunciones - Gestión de Tareas
    T --> T1[Crear tarea]
    T --> T2[Editar tarea]
    T --> T3[Eliminar tarea]
    T --> T4[Asignar responsable]
    T --> T5[Definir prioridad]
    T --> T6[Cambiar estado]
    T --> T7[Agregar comentarios]

    %% Subfunciones - Gestión de Usuarios
    U --> U1[Crear usuarios]
    U --> U2[Configurar roles]
    U --> U3[Administrar permisos]

    %% Subfunciones - Tablero Kanban
    K --> K1[Ver tareas por estado]
    K --> K2[Arrastrar y soltar tareas]
    K --> K3[Actualizar visualmente el progreso]

    %% Subfunciones - Notificaciones
    N --> N1[Recordatorios]
    N --> N2[Alertas de vencimiento]
    N --> N3[Notificaciones de asignación]
    N --> N4[Notificaciones por comentarios]

    %% Subfunciones - Reportes
    R --> R1[Reporte de tareas]
    R --> R2[Reporte por responsable]
    R --> R3[Progreso del proyecto]
    R --> R4[Historial de cambios]

    %% Subfunciones - Auditoría
    A --> A1[Registro de creación]
    A --> A2[Registro de cambios]
    A --> A3[Registro de eliminaciones]
```


## 2.3 Clases y Características de Usuarios
| Tipo de Usuario     | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| Administrador       | Gestiona usuarios, permisos y configuración general de la plataforma.        |
| Jefe de Proyecto    | Planifica, organiza y supervisa proyectos y tareas del equipo.              |
| Colaborador         | Gestiona y actualiza sus tareas asignadas, registra avances y comenta.      |

## 2.4 Entorno Operativo

## 2.4 Entorno operativo

El sistema funciona como una aplicación web diseñada para ofrecer acceso multiplataforma y compatibilidad con diferentes dispositivos. Para su correcto funcionamiento se requiere lo siguiente:

- **Navegadores modernos:** Chrome, Edge, Firefox u otros compatibles con los estándares web actuales.
- **Dispositivos compatibles:** computadores de escritorio, laptops, tablets y teléfonos móviles.
- **Sistemas operativos:** Windows, Linux, macOS, Android y iOS.
- **Conexión a internet estable:** necesaria para sincronizar tareas, actualizar proyectos y recibir notificaciones.
- **Soporte para interacción dinámica:** el navegador debe permitir ejecución de JavaScript, renderizado de interfaces interactivas y actualización en tiempo real del tablero Kanban.
- **Servidor backend:** ambiente capaz de procesar autenticación, manejo de sesiones y operaciones CRUD de proyectos, tareas y usuarios.
- **Base de datos:** motor compatible para almacenamiento de proyectos, tareas, usuarios, roles y registros de auditoría.

Este entorno operativo permite que la plataforma funcione de manera óptima, garantizando accesibilidad, rendimiento y estabilidad para los usuarios.



## 2.5 Restricciones de Diseño
- El acceso al sistema requiere autenticación de usuario.
- El sistema debe cumplir con políticas de seguridad internas.
- La interfaz debe ser clara y fácil de usar, adaptada a distintos dispositivos.

## 2.6 Documentación para el Usuario
- Manual básico de uso.
- Guías rápidas y tutoriales.
- Sección de ayuda integrada dentro del sistema.

## 2.7 Supuestos y Dependencias
- El usuario cuenta con conexión estable a Internet.
- Existe un servidor de correo para envío de notificaciones.
- El sistema depende de una base de datos para almacenamiento de información.