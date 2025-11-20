# 5. Requerimientos No Funcionales

---

## 5.1 Requerimientos No Funcionales (RNF)

---

### 5.1.1 Seguridad

**RNF_001 – Seguridad:**  
El sistema debe requerir autenticación segura de usuarios mediante credenciales cifradas para acceder a las funcionalidades internas de la plataforma.

| Identificación | Categoría | Versión |
|---------------|-----------|---------|
| EC001         | Seguridad | 1.0     |

| Fuente                     | Estímulo                                      | Artefacto                    | Ambiente          |
|---------------------------|------------------------------------------------|------------------------------|-------------------|
| Administrador del sistema | Solicitud de acceso seguro y protección de datos | Plataforma de autenticación | Operación normal  |

---

### 5.1.2 Usabilidad

**RNF_002 – Usabilidad:**  
La plataforma debe ser intuitiva, clara y fácil de usar sin capacitación técnica previa.

| Identificación | Categoría               | Versión |
|---------------|---------------------------|---------|
| EC002         | Usabilidad del sistema    | 1.0     |

| Fuente        | Estímulo                              | Artefacto           | Ambiente         |
|---------------|-----------------------------------------|---------------------|------------------|
| Usuario final | Necesidad de uso eficiente y sin errores | Interfaz del sistema | Operación normal |

---

### 5.1.3 Disponibilidad

**RNF_003 – Disponibilidad:**  
El sistema debe garantizar una disponibilidad mínima del **99%** durante los días hábiles.

| Identificación | Categoría                | Versión |
|---------------|---------------------------|---------|
| EC003         | Disponibilidad del sistema | 1.0     |

| Fuente                     | Estímulo                               | Artefacto             | Ambiente          |
|---------------------------|------------------------------------------|------------------------|-------------------|
| Administrador del sistema | Necesidad de acceso constante de usuarios | Plataforma del sistema | Operación normal  |

---

### 5.1.4 Compatibilidad

**RNF_004 – Compatibilidad:**  
El sistema debe funcionar correctamente en navegadores modernos (Chrome, Firefox, Edge, Safari).

| Identificación | Categoría                  | Versión |
|---------------|-----------------------------|---------|
| EC004         | Compatibilidad del sistema  | 1.0     |

| Fuente                     | Estímulo                   | Artefacto         | Ambiente         |
|---------------------------|-----------------------------|-------------------|------------------|
| Administrador del sistema | Garantizar acceso continuo | Sistema principal | Operación normal |

---

### 5.1.5 Rendimiento

**RNF_005 – Rendimiento:**  
El sistema debe responder a las acciones del usuario en un máximo de **2 segundos**.

| Identificación | Categoría                | Versión |
|---------------|---------------------------|---------|
| EC005         | Rendimiento del sistema   | 1.0     |

| Fuente        | Estímulo                           | Artefacto             | Ambiente         |
|---------------|-------------------------------------|------------------------|------------------|
| Usuario final | Necesidad de interacción fluida     | Plataforma del sistema | Operación normal |

---

### 5.1.6 Rendimiento (Interacción ágil)

**RNF_006 – Interacción ágil:**  
El sistema debe permitir una navegación fluida sin retrasos perceptibles.

| Identificación | Categoría                | Versión |
|---------------|---------------------------|---------|
| EC006         | Rendimiento del sistema   | 1.0     |

| Fuente        | Estímulo                      | Artefacto           | Ambiente         |
|---------------|-------------------------------|----------------------|------------------|
| Usuario final | Interacción ágil y sin demora | Interfaz del sistema | Operación normal |

---

### 5.1.7 Escalabilidad

**RNF_007 – Escalabilidad:**  
El sistema debe permitir aumentar la cantidad de proyectos, tareas y usuarios sin afectar el rendimiento.

| Identificación | Categoría                  | Versión |
|---------------|-----------------------------|---------|
| EC007         | Escalabilidad del sistema   | 1.0     |

| Fuente                     | Estímulo                                       | Artefacto             | Ambiente          |
|---------------------------|--------------------------------------------------|------------------------|-------------------|
| Administrador del sistema | Incremento de usuarios y operaciones del sistema | Plataforma del sistema | Operación normal  |

---

### 5.1.8 Portabilidad

**RNF_008 – Portabilidad:**  
El sistema debe ser accesible desde dispositivos móviles, tablets y computadores.

| Identificación | Categoría                | Versión |
|---------------|---------------------------|---------|
| EC008         | Portabilidad del sistema  | 1.0     |

| Fuente        | Estímulo                                         | Artefacto           | Ambiente           |
|---------------|---------------------------------------------------|----------------------|--------------------|
| Usuario final | Necesidad de acceder desde distintos dispositivos | Interfaz del sistema | Navegadores y móvil |

---

## 5.2 Objetivos de Negocio

Los objetivos de negocio definen los beneficios esperados con la implementación del sistema de Gestión de Proyectos y Tareas.

| Descripción del Objetivo | Tiempo de Cumplimiento | Mejora Esperada al Negocio |
|--------------------------|-------------------------|-----------------------------|
| Optimizar la planificación y organización de proyectos. | 2 meses | Aumento de productividad y mejor control operativo. |
| Centralizar tareas, responsables y estados en un solo sistema. | 1 mes | Información ordenada y accesible para decisiones. |
| Facilitar el seguimiento del progreso mediante tableros Kanban. | 1.5 meses | Mayor visibilidad del estado real de los proyectos. |
| Disminuir uso de herramientas manuales como Excel o WhatsApp. | 1 mes | Reducción de errores y pérdida de información. |
| Implementar seguimiento de fechas de entrega y recordatorios. | 2 meses | Cumplimiento oportuno de plazos. |
| Mejorar comunicación mediante comentarios en tareas. | 1.5 meses | Mayor coordinación en el equipo. |
| Generar reportes de avance automáticos. | 2 meses | Mejor análisis y control gerencial. |
| Mejorar la experiencia del usuario con una interfaz clara. | Continuo | Mayor satisfacción del equipo. |

---

## 5.3 Restricciones de Negocio

### Restricción 1
| Descripción | Usuario que la expresa | Justificación |
|-------------|------------------------|---------------|
| El sistema debe estar operativo en menos de 3 meses. | Cliente | Se debe cumplir con el cronograma de entregas. |

### Restricción 2
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| El sistema solo podrá actualizarse en horarios diurnos. | Administrador | Evitar interrupciones durante el trabajo del equipo. |

### Restricción 3
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| No se permitirá más de 200 tareas por proyecto. | Cliente | Mantener estabilidad del sistema. |

### Restricción 4
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Ningún proyecto puede superar 2 años de duración. | Cliente | Ajustarse a tiempos institucionales. |

### Restricción 5
| Descripción | Usuario | Justificación |
|-------------|---------|---------------|
| Solo usuarios autenticados pueden asignar tareas. | Administración | Seguridad y control interno. |

---

## 5.4 Modelo de Datos del Sistema

### Entidades principales y sus atributos

### 1. Proyecto
- id_proyecto  
- nombre  
- descripcion  
- fecha_creacion  
- fecha_entrega  
- estado  
- lider_id  

### 2. Tarea
- id_tarea  
- id_proyecto  
- titulo  
- descripcion  
- fecha_inicio  
- fecha_fin  
- responsable_id  
- estado  

### 3. Usuario
- id_usuario  
- nombre  
- correo  
- rol (administrador, líder, colaborador)  
- estado  

### 4. Comentario
- id_comentario  
- id_tarea  
- usuario_id  
- mensaje  
- fecha  

### 5. Reporte
- id_reporte  
- id_proyecto  
- tipo  
- fecha_generacion  

---

## 5.5 Escenarios de Calidad

### Escenario de Seguridad (RNF_001)
**Estímulo:** Un usuario intenta iniciar sesión.  
**Fuente:** Usuario registrado.  
**Ambiente:** Operación normal.  
**Respuesta del Sistema:**  
- Validar credenciales con cifrado seguro.  
- Bloquear intentos repetidos.  
- Permitir acceso solo si la autenticación es válida.  

**Medición:**  
- Validación en máximo 2 segundos.  
- Bloqueo tras 5 intentos fallidos.

---

### Escenario de Usabilidad (RNF_002)
**Estímulo:** El usuario navega en la plataforma para crear un proyecto.  
**Fuente:** Usuario final.  
**Ambiente:** Operación normal.  
**Respuesta:**  
- Formularios claros y organizados.  
- Retroalimentación inmediata si algo falta.  
- No requerir capacitación previa.  

**Medición:**  
- Completar creación del proyecto en menos de 2 minutos.

---

### Escenario de Disponibilidad (RNF_003)
**Estímulo:** Muchos usuarios acceden simultáneamente.  
**Ambiente:** Alta demanda.  
**Respuesta del Sistema:**  
- Mantener servicio sin caídas.  
- Evitar errores en carga de datos.  

**Medición:**  
- Disponibilidad ≥ 99%.

---

### Escenario de Compatibilidad (RNF_004)
**Estímulo:** El usuario accede desde diferentes dispositivos.  
**Respuesta:**  
- Adaptar interfaz a varias resoluciones.  
- Mantener todas las funciones disponibles.  

**Medición:**  
- Renderizar correctamente en al menos 3 resoluciones.

---

### Escenario de Rendimiento (RNF_005 / RNF_006)
**Estímulo:** El usuario crea una tarea o cambia un estado.  
**Respuesta:**  
- Procesar sin retrasos visibles.  
- Garantizar navegación fluida.  

**Medición:**  
- Tiempo de respuesta ≤ 2 segundos.

---

### Escenario de Escalabilidad (RNF_007)
**Estímulo:** Aumentan los proyectos y usuarios.  
**Respuesta:**  
- Mantener rendimiento estable.  
- Adaptarse sin afectar experiencia del usuario.  

**Medición:**  
- Soportar el doble de usuarios sin disminuir la velocidad.

---

### Escenario de Portabilidad (RNF_008)
**Estímulo:** Acceso mediante navegador móvil.  
**Respuesta:**  
- Compatibilidad total.  
- No requerir app nativa.  

**Medición:**  
- Carga completa en menos de 3 segundos en 4G.
