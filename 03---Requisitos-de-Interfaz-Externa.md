## 3. Requisitos de interfaces externas

---

## 3.1 Interfaces de Usuario

La plataforma contará con una interfaz web moderna, responsiva y fácil de usar, orientada a la gestión clara de proyectos y tareas.  
El diseño está enfocado en la simplicidad, organización y acceso rápido a las funciones principales.

Las principales vistas incluyen:

- **Panel principal (Dashboard):** muestra el estado general del proyecto, tareas próximas, progreso y accesos rápidos.  
- **Gestión de proyectos:** permite crear, editar, eliminar y visualizar proyectos.  
- **Gestión de tareas:** formulario para crear tareas, actualizar responsable, prioridad y estado.  
- **Tablero Kanban:** visualización de tareas organizadas por estado mediante arrastrar y soltar.  
- **Reportes:** métricas y reportes descargables.  
- **Gestión de usuarios:** administración de cuentas, roles y permisos.  

### *Diagrama de interfaz del usuario*

```mermaid
flowchart LR
    U[Usuario General] --> I[Interfaz Web<br>Responsiva]

    I --> P[Gestión de Proyectos]
    I --> T[Crear / Editar / Eliminar Tareas]
    I --> K[Tablero Kanban]
    I --> R[Reportes y Métricas]
    I --> G[Gestión de Usuarios]
```
 
<img width="1699" height="1026" alt="Captura de pantalla 2025-11-06 235545" src="https://github.com/user-attachments/assets/9d5c7a36-2120-4830-b6f9-0d832eed79e7" />

---

## 3.2 Interfaz de Hardware

El sistema funcionará en cualquier dispositivo con acceso a Internet y un navegador moderno.

Los dispositivos compatibles incluyen:

- **Computadores de escritorio y portátiles:** Windows, Linux, MacOS.  
- **Tabletas y dispositivos móviles:** Android, iOS.  
- **Dispositivos con cámara:** para funciones opcionales como carga de imágenes o videollamadas internas.  

Se requiere acceso a Internet y soporte para resoluciones variables.

---

## 3.3 Interfaz de Software

El sistema interactuará con distintos componentes para garantizar estabilidad y rendimiento:

- **Navegadores compatibles:** Chrome, Edge, Firefox, Safari.  
- **Base de datos SQL:** almacenamiento de proyectos, tareas, usuarios, roles y auditoría.  
- **Backend del sistema:** desarrollado usando *Python + Django*, manejando autenticación, lógica del negocio y APIs internas.  
- **APIs REST internas:**  
  - `/api/proyectos` (GET, POST, PUT, DELETE)  
  - `/api/tareas` (GET, POST, PUT, DELETE)  
  - `/api/usuarios`  
  - Formato de intercambio: **JSON**  
- **Servicios internos de autenticación:** manejo de sesiones, tokens y permisos.  
- **Servicios de notificaciones:** recordatorios, avisos y alertas internas.  
- **Exportación:** CSV / PDF para reportes.  

---

## 3.4 Interfaz de Comunicación

La plataforma utilizará protocolos modernos para asegurar una comunicación estable con los usuarios:

- **HTTPS:** para encriptar la comunicación entre cliente y servidor.  
- **HTTP/REST:** para operaciones CRUD entre frontend y backend.  
- **WebSockets:** para actualizaciones en tiempo real (notificaciones, cambios en Kanban).  
- **Correo electrónico:** envío de confirmaciones, alertas o mensajes automatizados.  

Estos canales aseguran que los usuarios reciban información precisa y oportuna.

---

## 3.5 Style Tile (Estilo visual de la plataforma)

### **Paleta de colores:**
- **Primario:** #2563EB (Azul funcional)  
- **Secundario:** #1E293B (Gris oscuro profesional)  
- **Acento:** #22C55E (Verde de acción / confirmación)  
- **Fondo claro:** #F8FAFC  
- **Texto principal:** #0F172A  

### **Tipografías:**
- **Titulares:** *Poppins Bold*  
- **Texto general:** *Inter Regular*

### **Botones:**
- Botón principal: verde (#22C55E), bordes redondeados.  
- Botón secundario: gris (#CBD5E1).  

### **Componentes UI:**
- Tarjetas con esquinas redondeadas y sombra suave.  
- Layout en columnas limpias estilo Trello / Asana.  
- Iconografía simple estilo HeroIcons o Material Icons.

### **Estilo general:**
- Minimalista, claro, enfocado en productividad.  
- Enfatiza estados de tareas mediante color.  
- Interacciones suaves (hover, focus) para mejorar usabilidad.
