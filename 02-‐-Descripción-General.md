# 02 - Descripción General

## 2.1 Perspectiva del Producto
La **Plataforma de Gestión de Proyectos y Tareas** es una aplicación web diseñada para facilitar la planificación, organización y seguimiento de actividades en equipos de trabajo. El sistema permitirá centralizar la administración de proyectos y distribuir responsabilidades entre los miembros del equipo, ofreciendo herramientas visuales y colaborativas para su ejecución.

### Diagrama 2.1 – Perspectiva del Producto
<img width="1024" height="768" alt="diagrama" src="https://github.com/user-attachments/assets/f0737ea0-a725-4987-93f9-b2e94447142f" />


## 2.2 Funciones del Producto
Entre las principales funciones que ofrece el sistema se encuentran:
- Crear, editar y eliminar proyectos.
- Registrar tareas asociadas a proyectos.
- Asignar responsables a cada tarea.
- Establecer fechas de inicio y vencimiento.
- Gestionar estados de avance de las tareas.
- Visualizar tareas en tablero Kanban.
- Consultar tareas en vista calendario.
- Realizar comentarios y adjuntar archivos.
- Recibir notificaciones relacionadas con cambios en tareas o proyectos.

## 2.3 Clases y Características de Usuarios
| Tipo de Usuario     | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| Administrador       | Gestiona usuarios, permisos y configuración general de la plataforma.        |
| Jefe de Proyecto    | Planifica, organiza y supervisa proyectos y tareas del equipo.              |
| Colaborador         | Gestiona y actualiza sus tareas asignadas, registra avances y comenta.      |

## 2.4 Entorno Operativo

El sistema será ejecutado en entornos web y dispositivos móviles, por lo tanto, requiere compatibilidad con navegadores comunes y sistemas operativos actuales.

| Componente / Entorno | Detalles | Observaciones |
|----------------------|---------|---------------|
| **Sistema Operativo (Servidor)** | Linux (Ubuntu Server 20.04 o superior) | Recomendado por estabilidad y soporte para despliegues web. |
| **Sistema Operativo (Cliente / Usuarios)** | Windows 10/11, macOS, Android, iOS | Acceso mediante navegador web, no requiere instalación local. |
| **Navegadores Compatibles** | Google Chrome, Mozilla Firefox, Microsoft Edge, Safari | Se garantiza funcionamiento óptimo en versiones actualizadas. |
| **Base de Datos** | PostgreSQL o MySQL | Permite manejo eficiente de múltiples proyectos y tareas. |
| **Lenguajes y Frameworks** | Python + Django (Backend), HTML/CSS/JavaScript (Frontend) | Arquitectura web MVC modular y escalable. |
| **Conectividad** | Requiere conexión a Internet | Para sincronización de datos en tiempo real entre usuarios. |
| **Dispositivos Soportados** | Computadores de escritorio, portátiles y dispositivos móviles | Interfaz adaptable (diseño responsivo). |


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
