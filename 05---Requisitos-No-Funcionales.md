# 5. Requerimientos No Funcionales

Los requerimientos no funcionales establecen condiciones técnicas y operativas necesarias para garantizar la calidad, estabilidad y correcto funcionamiento de la plataforma de gestión de proyectos y tareas.

---

## 5.1 Requerimientos No Funcionales (RNF)

---

### 5.1.1 Seguridad

**RNF_001 – Seguridad del acceso:**  
El sistema debe proteger la información mediante autenticación obligatoria, manejo cifrado de credenciales y control de sesiones activas.

| Identificación | Categoría | Versión |
|---------------|-----------|---------|
| EC001         | Seguridad | 1.0     |

| Fuente                     | Estímulo                                   | Artefacto                  | Ambiente          |
|---------------------------|----------------------------------------------|-----------------------------|-------------------|
| Administrador del sistema | Solicitud de protección de datos y acceso seguro | Módulo de autenticación     | Operación normal  |

---

### 5.1.2 Usabilidad

**RNF_002 – Usabilidad:**  
La interfaz debe ser intuitiva, consistente, con elementos claros y diseño responsivo, permitiendo que cualquier usuario interactúe sin entrenamiento previo.

| Identificación | Categoría     | Versión |
|---------------|----------------|---------|
| EC002         | Usabilidad     | 1.0     |

| Fuente        | Estímulo                          | Artefacto              | Ambiente         |
|---------------|-----------------------------------|------------------------|------------------|
| Usuario final | Uso eficiente y sin errores       | Interfaz web responsiva | Operación normal |

---

### 5.1.3 Disponibilidad

**RNF_003 – Disponibilidad:**  
El sistema debe mantenerse disponible al menos el **99 % del tiempo** durante la jornada de uso estándar, asegurando acceso continuo a usuarios y equipos de trabajo.

| Identificación | Categoría       | Versión |
|---------------|------------------|---------|
| EC003         | Disponibilidad   | 1.0     |

| Fuente        | Estímulo               | Artefacto             | Ambiente          |
|---------------|-------------------------|------------------------|-------------------|
| Administrador | Necesidad de continuidad operativa | Plataforma del sistema | Operación normal  |

---

### 5.1.4 Compatibilidad

**RNF_004 – Compatibilidad:**  
La plataforma debe ser compatible con navegadores modernos (Chrome, Firefox, Edge, Safari) y adaptarse a diferentes resoluciones de pantalla.

| Identificación | Categoría       | Versión |
|---------------|------------------|---------|
| EC004         | Compatibilidad   | 1.0     |

| Fuente        | Estímulo                  | Artefacto       | Ambiente         |
|---------------|----------------------------|------------------|------------------|
| Administrador | Acceso desde diversos equipos | Interfaz web    | Operación normal |

---

### 5.1.5 Rendimiento

**RNF_005 – Tiempo de respuesta:**  
Las operaciones críticas (crear tarea, actualizar estado, asignar usuario) deben ejecutarse en un máximo de **2 segundos**, garantizando fluidez durante el trabajo en equipo.

| Identificación | Categoría     | Versión |
|---------------|----------------|---------|
| EC005         | Rendimiento    | 1.0     |

| Fuente        | Estímulo                    | Artefacto             | Ambiente         |
|---------------|------------------------------|------------------------|------------------|
| Usuario final | Necesidad de interacción rápida | Sistema principal      | Operación normal |

---

### 5.1.6 Interacción Ágil

**RNF_006 – Navegación fluida:**  
La navegación entre módulos debe mantenerse ágil, minimizando tiempos de carga y evitando bloqueos perceptibles por parte del usuario.

| Identificación | Categoría     | Versión |
|---------------|----------------|---------|
| EC006         | Rendimiento    | 1.0     |

| Fuente        | Estímulo                | Artefacto           | Ambiente         |
|---------------|--------------------------|----------------------|------------------|
| Usuario final | Interacción continua     | Interfaz del sistema | Operación normal |

---

### 5.1.7 Escalabilidad

**RNF_007 – Escalabilidad:**  
La plataforma debe soportar el crecimiento progresivo de usuarios, proyectos y tareas, manteniendo estabilidad sin degradación del rendimiento.

| Identificación | Categoría      | Versión |
|---------------|-----------------|---------|
| EC007         | Escalabilidad   | 1.0     |

| Fuente        | Estímulo                              | Artefacto             | Ambiente         |
|---------------|---------------------------------------|------------------------|------------------|
| Administrador | Incremento de volumen de información  | Plataforma del sistema | Operación normal |

---

### 5.1.8 Portabilidad

**RNF_008 – Portabilidad:**  
El sistema debe ser accesible desde navegadores de dispositivos móviles y tablets sin requerir instalación adicional.

| Identificación | Categoría      | Versión |
|---------------|-----------------|---------|
| EC008         | Portabilidad    | 1.0     |

| Fuente        | Estímulo                                     | Artefacto           | Ambiente           |
|---------------|------------------------------------------------|----------------------|--------------------|
| Usuario final | Acceso desde dispositivos móviles             | Interfaz web        | Navegadores móviles |

---

## 5.2 Objetivos de Negocio

Los objetivos de negocio representan los beneficios esperados tras implementar un sistema centralizado de gestión de proyectos y tareas.

| Objetivo | Tiempo estimado | Beneficio esperado |
|----------|------------------|--------------------|
| Mejorar la organización de proyectos y tareas | 1 mes | Flujo de trabajo más ordenado |
| Centralizar información operativa en un solo sistema | 1 mes | Menor dispersión de datos y errores |
| Optimizar la comunicación entre miembros del equipo | 1.5 meses | Coordinación más efectiva |
| Facilitar el seguimiento del avance de proyectos | 2 meses | Mayor control y visibilidad del progreso |
| Reducir tiempos en asignación y actualización de tareas | Continuo | Incremento de productividad interna |

---

## 5.3 Restricciones de Negocio

### Restricción 1
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| El sistema debe estar implementado en un máximo de 2 meses. | Cliente | Cumplimiento del cronograma del proyecto. |

### Restricción 2
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Las actualizaciones deben realizarse fuera del horario laboral. | Administrador | Garantizar continuidad operativa. |

### Restricción 3
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Cada proyecto podrá manejar hasta 150 tareas simultáneas. | Cliente | Evitar sobrecarga en fases iniciales. |

### Restricción 4
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Ningún usuario podrá gestionar tareas si no pertenece al proyecto. | Cliente | Seguridad en el acceso a la información. |

### Restricción 5
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Solo usuarios autenticados pueden comentar o adjuntar archivos. | Administración | Control de identidad y trazabilidad. |

---

## 5.4 Modelo de Datos del Sistema

Entidades principales requeridas por la plataforma:

### **Proyecto**
- id_proyecto  
- nombre  
- descripcion  
- fecha_inicio  
- fecha_fin  
- estado  
- lider_id  

### **Tarea**
- id_tarea  
- proyecto_id  
- titulo  
- descripcion  
- fecha_inicio  
- fecha_fin  
- responsable_id  
- estado  

### **Usuario**
- id_usuario  
- nombre  
- correo  
- rol  
- estado  

### **Comentario**
- id_comentario  
- tarea_id  
- usuario_id  
- contenido  
- fecha  

### **Notificación**
- id_notificacion  
- usuario_id  
- mensaje  
- fecha  
- estado  

---

## 5.5 Escenarios de Calidad

### **Escenario de Seguridad (RNF_001)**
**Estímulo:** Solicitud de autenticación.  
**Respuesta del sistema:** Validación segura de credenciales y bloqueo tras múltiples intentos fallidos.  
**Medición:** Tiempo de validación ≤ 2 segundos.

---

### **Escenario de Usabilidad (RNF_002)**
**Estímulo:** Usuario intenta crear una tarea por primera vez.  
**Respuesta:** Formularios claros, mensajes de guía y retroalimentación inmediata.  
**Medición:** Creación de tarea ≤ 45 segundos sin errores.

---

### **Escenario de Disponibilidad (RNF_003)**
**Estímulo:** Acceso simultáneo de múltiples usuarios.  
**Respuesta:** Mantener la operación sin interrupciones.  
**Medición:** Disponibilidad ≥ 99 % durante jornada laboral.

---

### **Escenario de Rendimiento (RNF_005 / RNF_006)**
**Estímulo:** Actualizar estado de una tarea o mover tarjeta en Kanban.  
**Respuesta:** Cambios reflejados en tiempo real.  
**Medición:** Tiempo de respuesta < 2 segundos.

---

### **Escenario de Escalabilidad (RNF_007)**
**Estímulo:** Incremento de proyectos y carga de usuarios.  
**Respuesta:** Mantener rendimiento estable sin reconfiguración mayor.  
**Medición:** Capacidad de duplicar carga sin degradación perceptible.

---

### **Escenario de Portabilidad (RNF_008)**
**Estímulo:** Acceso desde un dispositivo móvil.  
**Respuesta:** Interfaz adaptada y funcional.  
**Medición:** Carga completa en móvil ≤ 3 segundos.
