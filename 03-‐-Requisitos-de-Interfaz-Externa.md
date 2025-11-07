3.1 Interfaces de usuario
------------------------------
3.2 Interfaces de hardware
| Dispositivo | Uso en el Sistema | Observaciones |
|------------|------------------|---------------|
| Computadores / Laptops | Uso principal en entornos laborales | Recomendado para administración y reportes |
| Smartphones | Consulta y actualización de tareas en movilidad | Interfaz adaptada (diseño responsivo) |
| Servidor (Cloud o local) | Hospedaje de la plataforma y base de datos | Requiere conectividad permanente a Internet |

3.3 Interfaces de software
| Software / Servicio | Descripción | Interacción |
|---------------------|-------------|-------------|
| Navegadores web (Chrome, Firefox, Edge) | Punto de acceso del usuario | Renderizan la interfaz del sistema |
| Sistema de Base de Datos (PostgreSQL / MySQL) | Almacena proyectos, tareas y usuarios | Conexión mediante ORM Django |
| Framework Backend (Django) | Controla lógica de negocio y seguridad | Maneja API interna |
| Servicios de Reportes (Módulo interno) | Genera informes y métricas | Recibe datos desde el núcleo de la plataforma |

3.4 Interfaces de comunicación
- El sistema utilizará **HTTPS** para todas las comunicaciones externas.
- La autenticación se realizará mediante **tokens o sesiones seguras**.
- Se utilizará **API REST** para el intercambio de datos entre módulos internos y posibles aplicaciones móviles.

