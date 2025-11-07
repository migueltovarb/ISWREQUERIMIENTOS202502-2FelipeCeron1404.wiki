# 04 - Características del Sistema (Requisitos Funcionales)

## 4.1 Gestión de Proyectos

| Código | Historia de Usuario | Resultado Esperado |
|--------|---------------------|-------------------|
| [HU_001](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/1 )| Como **líder de proyecto**, quiero **crear un nuevo proyecto**, para **iniciar la planificación del trabajo**. | El sistema permite registrar proyectos nuevos con nombre y descripción. |
| [HU_002](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/2) | Como **líder de proyecto**, quiero **editar la información de un proyecto**, para **mantener los datos actualizados**. | Se puede modificar nombre, descripción y atributos del proyecto. |
| [HU_003](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/3) | Como **administrador**, quiero **cerrar o archivar un proyecto**, para **mantener organizada la plataforma**. | Los proyectos finalizados pueden marcarse como archivados. |


## 4.2 Gestión de Tareas

| Código | Historia de Usuario | Resultado Esperado |
|--------|---------------------|-------------------|
| [HU_004](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/4) | Como **usuario**, quiero **crear tareas dentro de un proyecto**, para **organizar actividades**. | Se registra una tarea con título y descripción. |
| [HU_005](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/5) | Como **líder de proyecto**, quiero **asignar responsables a tareas**, para **definir quién las realiza**. | El sistema permite seleccionar un usuario asignado. |
| [HU_006](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/6) | Como **usuario**, quiero **definir fechas de inicio y entrega**, para **controlar tiempos**. | Las tareas muestran fechas y se incluyen en calendario. |
| [HU_007](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/7) | Como **usuario**, quiero **actualizar el estado de una tarea**, para **mostrar el avance**. | Los estados cambian entre Pendiente / En progreso / Finalizada. |


## 4.3 Colaboración y Comunicación

| Código | Historia de Usuario | Resultado Esperado |
|--------|---------------------|-------------------|
| [HU_008](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/8) | Como **usuario**, quiero **comentar dentro de una tarea**, para **comunicar avances**. | Las tareas permiten hilo de comentarios. |
| [HU_009](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/9) | Como **usuario**, quiero **adjuntar archivos**, para **compartir información relevante**. | Se permite subir imágenes, documentos o capturas. |
| [HU_010](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/10) | Como **usuario**, quiero **recibir notificaciones**, para **estar informado de cambios**. | Se envían alertas cuando una tarea asignada cambia de estado. |


## 4.4 Visualización y Seguimiento

| Código | Historia de Usuario | Resultado Esperado |
|--------|---------------------|-------------------|
| [HU_011](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/11) | Como **usuario**, quiero **visualizar tareas en tablero Kanban**, para **organizar el flujo de trabajo**. | Las tareas se muestran por columnas según estado. |
| [HU_012](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/12) | Como **usuario**, quiero **visualizar tareas en calendario**, para **planificar entregas**. | El sistema muestra calendario mensual/semanal. |
| [HU_013](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2FelipeCeron1404/issues/13) | Como **gerente**, quiero **generar reportes de progreso**, para **evaluar desempeño**. | Se generan reportes descargables por proyecto. |


## 4.5 Mapa de Trazabilidad HU ↔ RF

| Código HU | Requisito Funcional (RF) Asociado | Descripción del Requisito |
|----------|-----------------------------------|---------------------------|
| HU_001 | RF_001 | El sistema permitirá crear proyectos nuevos. |
| HU_002 | RF_002 | El sistema permitirá editar la información de un proyecto. |
| HU_003 | RF_003 | El sistema permitirá archivar o cerrar proyectos. |
| HU_004 | RF_004 | El sistema permitirá crear tareas dentro de un proyecto. |
| HU_005 | RF_005 | El sistema permitirá asignar responsables a tareas. |
| HU_006 | RF_006 | El sistema permitirá definir fechas de inicio y entrega. |
| HU_007 | RF_007 | El sistema permitirá cambiar el estado de una tarea. |
| HU_008 | RF_008 | El sistema permitirá agregar comentarios a una tarea. |
| HU_009 | RF_009 | El sistema permitirá adjuntar archivos en una tarea. |
| HU_010 | RF_010 | El sistema enviará notificaciones por cambios en tareas. |
| HU_011 | RF_011 | El sistema mostrará las tareas en vista tablero Kanban. |
| HU_012 | RF_012 | El sistema mostrará las tareas en vista calendario. |
| HU_013 | RF_013 | El sistema generará reportes de progreso por proyecto. |
