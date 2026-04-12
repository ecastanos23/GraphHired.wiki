# ENTREGA 2: ARQUITECTURA DEL SISTEMA - GRAPHHIRED

## SECCIÓN 1: CONO DE LA INCERTIDUMBRE

### 1.1 Template Historias de Usuario
[Información de las historias de usuario]

### 1.2 Cono de la Incertidumbre
[Análisis del cono de incertidumbre]

---

## SECCIÓN 2: ASPECTOS GENERALES DE LA ENTREGA

### 2.1. **Introducción y Propósito**
   El presente contenido define la estructura fundamental de GraphHired, una plataforma avanzada de vinculación laboral basada en Inteligencia Artificial. 

### 2.2. **Marco Metodológico (SCRUM)**
   El desarrollo se rige bajo el framework SCRUM, enfocándose en la entrega iterativa de valor:
   * **Gestión de Backlog:** Priorización de features mediante T-shirt sizing y puntos de historia.
   * **Definition of Done (DoD):** Criterios estrictos que incluyen cobertura de pruebas unitarias, revisión de código por pares y despliegue exitoso en contenedores.
   * **Sprints:** Ciclos de desarrollo centrados en la evolución del MVP (Producto Mínimo Viable), desde la infraestructura básica hasta el motor de búsqueda semántica.

### 2.3. **Vista Lógica (Diseño y Principios)**
   Esta vista describe la organización funcional del sistema, basada en una arquitectura de microservicios desacoplados:
   * **Frontend (Next.js):** Una interfaz reactiva diseñada para la visualización de métricas y gestión de perfiles de candidatos.
   * **Backend (FastAPI):** El núcleo de procesamiento que gestiona la lógica de agentes de IA, utilizando LlamaIndex y la API de Gemini para la generación de embeddings.
   * **Persistencia Semántica:** Uso de PostgreSQL con pgvector para almacenar vectores de 1536 dimensiones, permitiendo una búsqueda de talento basada en conceptos y no solo en palabras clave.
   * **Principios de Diseño:** Se aplican patrones de Repositorio y Servicios para garantizar que la lógica de IA (embeddings) sea independiente de la lógica de persistencia.

### 2.4. **Vista Física (Distribución y Procesamiento)**
   La arquitectura física se basa en una estrategia de Contenerización, garantizando la paridad entre los entornos de desarrollo y producción:
   * **Ecosistema Docker:** Distribución del procesamiento en tres contenedores principales:
     * **graphhired-frontend:** Ejecución del servidor Node.js.
     * **graphhired-backend:** Procesamiento asíncrono de tareas de IA y lógica de API.
     * **graphhired-db:** Servidor de base de datos relacional y vectorial.
   * **Interconectividad:** Redes aisladas de Docker que permiten la comunicación interna entre servicios, exponiendo únicamente los puertos necesarios (3000 para UI y 8000 para API) hacia el host de Windows/Linux.
   * **Optimización de I/O:** Uso de volúmenes aislados y técnicas de polling para mitigar la latencia entre sistemas de archivos cruzados (WSL2/Windows).

### 2.5. **Vista de Casos de Uso**
   El diagrama de casos de uso para GraphHired modela las interacciones principales entre los actores (Candidato, Reclutador, Sistema) y la plataforma.

---

## SECCIÓN 3: EVALUACIÓN SPRINT ANTERIOR

### Evaluación Sprint Anterior (Retrospectiva Sprint 1)

Al finalizar el Sprint 1, el equipo llevó a cabo la ceremonia de retrospectiva para analizar el rendimiento, los bloqueos técnicos y las oportunidades de optimización en el flujo de trabajo. 

**Técnica Utilizada:** Se aplicó la técnica **Start / Stop / Continue (Empezar a, Dejar de, Continuar)**, la cual permite clasificar las acciones de manera pragmática y enfocada en la mejora continua de los procesos de ingeniería.

#### 3.1. Inconvenientes Presentados durante el Sprint 1
Durante la ejecución de este ciclo, el equipo enfrentó tres retos técnicos principales que afectaron la velocidad temporalmente:
* **Sincronización de Volúmenes en Docker (Windows/WSL2):** El servidor de desarrollo de Next.js (Frontend) presentó caídas constantes por problemas de lectura de archivos (*Turbopack polling*) al ejecutarse dentro del contenedor.
* **Incompatibilidad de Drivers de Base de Datos:** Se presentó un error 500 en el Backend debido a que SQLAlchemy estaba recibiendo parámetros de SQLite (`check_same_thread`) en una conexión configurada para PostgreSQL.
* **Limitaciones de Proveedor de IA:** La integración inicial con OpenAI/LlamaIndex generó bloqueos por restricciones de la API Key, obligando a pivotar la arquitectura de embeddings hacia **Gemini** de forma reactiva.

#### 3.2. Listado de Acciones de Mejora (Action Items)

Con base en la técnica *Start/Stop/Continue*, se definieron las siguientes acciones para aplicar a partir del Sprint 2:

**Start (Empezar a hacer - Nuevas prácticas para mitigar riesgos):**
1. **Validación Estricta de Entorno:** Implementar validadores (ej. Pydantic Settings) que verifiquen la coherencia de las variables de entorno (`.env`) antes de levantar el contenedor, previniendo errores de conexión a la base de datos desde la fase de inicialización.
2. **Technical Spikes previos a integraciones:** Asignar una tarea de investigación corta (*Spike*) para probar las APIs de terceros (límites, endpoints y llaves) mediante scripts aislados antes de integrarlas a la arquitectura limpia de FastAPI.

**Stop (Dejar de hacer - Prácticas que generaron bloqueos):**
3. **Dejar de mezclar dependencias en el entorno virtual local:** Evitar la instalación de paquetes experimentales (como se hizo con `llama-index-core`) directamente en el host. Toda prueba de nuevas librerías debe hacerse actualizando el `requirements.txt` y reconstruyendo la imagen de Docker para mantener el entorno inmaculado.

**Continue (Continuar haciendo - Prácticas exitosas):**
4. **Depuración Cruzada en Dailies:** Mantener el enfoque de las reuniones diarias en la resolución de bloqueos de infraestructura (ej. redes entre contenedores), lo cual fue clave para resolver el error de comunicación entre los puertos 3000 y 8000.
5. **Ajustes de Infraestructura (Polling):** Continuar forzando la variable `WATCHPACK_POLLING=true` en el contenedor de Frontend para garantizar la estabilidad del *hot-reload* en las máquinas de desarrollo.

---

## SECCIÓN 4: PLANIFICACIÓN SPRINT ACTUAL
### 4.1. Historias de Usuario Seleccionadas

Para este Sprint, el objetivo principal es la validación técnica de la arquitectura (MVP Base), la habilitación de la persistencia semántica y el establecimiento de estándares de calidad. Las siguientes Historias de Usuario (HU) y Requisitos No Funcionales (HU NF) han sido extraídas directamente del backlog oficial y sincronizadas con los Issues cerrados en el repositorio de GitHub.

| ID (Issue) | ID (HU) | Historia de Usuario | Story Points | Impacto Arquitectónico |
| :--- | :--- | :--- | :--- | :--- |
| **#2** | **HU 01** | **Captura de Expectativas Laborales:** Como candidato, quiero registrar mis expectativas laborales para configurar mi perfil en el onboarding. | 5 | Define el modelo de datos inicial (Esquema PostgreSQL). |
| **#5** | **HU NF 01** | **Arquitectura Limpia y Capas:** Como desarrollador, quiero aplicar principios de arquitectura limpia para separar la lógica de negocio de la infraestructura. | 5 | Estructuración del backend en FastAPI (Patrón Repositorio y Servicios). |
| **#7** | **HU 05** | **Scoring Semántico de Match:** Como reclutador, quiero un sistema que calcule el match semántico entre vacantes y perfiles usando IA. | 8 | Vista Lógica (Integración de Agentes, LangGraph y pgvector). |
| **#9** | **HU NF 02** | **Gestión Segura de Secretos:** Como DevOps, quiero gestionar las variables de entorno de forma segura para proteger credenciales y APIs. | 3 | Atributo de Calidad: Seguridad (Configuración aislada de contenedores). |
| **#21** | **HU NF 05** | **Sanitización de Entradas (Seguridad):** Como desarrollador, quiero sanitizar los datos de entrada para evitar vulnerabilidades. | 5 | Atributo de Calidad: Seguridad (Validación estricta en FastAPI/Pydantic). |
| **#22** | **HU NF 06** | **Documentación API:** Como integrador, quiero tener la documentación de los endpoints accesible y estandarizada. | 3 | Atributo de Calidad: Mantenibilidad (Implementación de Swagger/OpenAPI). |
| **#23** | **HU 16** | **Interfaz Responsiva (Mobile First):** Como usuario, quiero acceder a la plataforma desde cualquier dispositivo móvil con una experiencia fluida. | 5 | Capa de Presentación (Frontend Next.js y TailwindCSS). |

---

### 4.2. Evidencias de Ceremonias y Alineación

El equipo ha mantenido una comunicación constante para mitigar riesgos técnicos y alinear el progreso con las expectativas del negocio.

**A. Sprint Planning y Estimación (Planning Poker)**
Durante la planificación del Sprint 1, se discutió la complejidad técnica de la arquitectura limpia y la implementación de IA (Scoring Semántico). Se utilizó la técnica de Planning Poker para estimar en Story Points.
* **[INSERTE AQUÍ: Captura de pantalla de la herramienta de Planning Poker mostrando estimaciones de estos issues]**

**B. Dailies / Weeklies del Equipo**
Sincronizaciones periódicas para revisar el cumplimiento del Definition of Done (DoD), con un enfoque fuerte en los requisitos no funcionales (seguridad y arquitectura).
* **[INSERTE AQUÍ: Captura de pantalla de la reunión del equipo o hilo de chat resolviendo tareas técnicas]**

**C. Sincronización con PO y Líder Técnico (Monitor Asignado)**
Validaciones sobre el modelo de agentes y las decisiones de Clean Architecture para asegurar que cumplen con las expectativas técnicas de la entrega.
* **[INSERTE AQUÍ: Captura de pantalla del feedback recibido por el Monitor o Líder Técnico]**

---

### 4.3. Trazabilidad en GitHub Projects

El progreso del Sprint se gestiona íntegramente en GitHub. El estado actual refleja la finalización exitosa de las historias clave del Sprint 1, cerrando los Issues correspondientes a los módulos de Perfil, Matching y Experiencia.

* **Enlace al Backlog de Issues Cerrados:** [https://github.com/ecastanos23/GraphHired/issues?q=is%3Aissue+state%3Aclosed](https://github.com/ecastanos23/GraphHired/issues?q=is%3Aissue+state%3Aclosed)

**Estado del Tablero de Proyecto (Sprint 1 Completado):**
<img width="2542" alt="image" src="https://github.com/user-attachments/assets/218d477d-d3f4-4404-bbfe-151bda912d35" />

---

## SECCIÓN 5: ASPECTOS ESTRUCTURALES Y ARQUITECTÓNICOS

### 5.1 Diagrama de Arquitectura
<img width="2068"  alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/ee1b27ef-cddf-4b30-b16c-b634ce331374" />


### 5.2 Componentes Principales

**Backend**

El backend está desarrollado con FastAPI, proporcionando una API REST para la interacción con el sistema.

Se estructura en los siguientes módulos:

* _agents/_
> Contiene los agentes inteligentes encargados de procesar la lógica del sistema:
> ProfileAgent: analiza CVs y extrae habilidades
> VacancyAgent: normaliza vacantes y genera embeddings
> ApplicationAgent: ejecuta postulaciones y calcula compatibilidad
> TrackingAgent: gestiona seguimiento y notificaciones
* _api/_
> Define los endpoints REST para:
> Gestión de candidatos
> Gestión de vacantes
> Aplicaciones
> Matching
* _orchestrator/_
> Implementa el flujo de ejecución mediante LangGraph, coordinando los agentes a través de un grafo de estados.
* _db/_
> Contiene los modelos de datos y scripts SQL para la base de datos.

**Frontend**

El frontend está desarrollado con Next.js y TailwindCSS.

Funciones principales:

Interfaz para registro de candidatos
Visualización de vacantes
Consulta de resultados de matching
Interacción con la API mediante HTTP
Base de Datos

Se utiliza PostgreSQL con la extensión pgvector.

Características principales:

Almacenamiento estructurado de:
candidatos
CVs
vacantes
aplicaciones
logs de agentes
Uso de embeddings vectoriales:
cv_embedding
vacancy.embedding
Soporte para búsqueda semántica mediante:
operador <=> (distancia coseno)
índice ivfflat para optimización


### 5.3 Decisiones Arquitectónicas
**Uso de FastAPI**

Se selecciona FastAPI por su alto rendimiento, soporte nativo para asincronía y generación automática de documentación (Swagger), lo que facilita pruebas y desarrollo rápido de APIs.

**Arquitectura basada en agentes**

El sistema se diseña como un conjunto de agentes especializados para desacoplar responsabilidades:

Permite escalabilidad funcional
Facilita mantenimiento
Mejora la extensibilidad del sistema
**Uso de LangGraph**

Se utiliza LangGraph para modelar el flujo del sistema como un grafo de estados:

Permite orquestar múltiples agentes
Facilita el control del flujo de ejecución
Mejora la trazabilidad del procesamiento
**PostgreSQL + pgvector**

Se elige PostgreSQL por su robustez y soporte para datos estructurados, complementado con pgvector para capacidades de búsqueda semántica:

Permite comparar candidatos y vacantes mediante embeddings
Mejora la precisión del matching
Integra datos relacionales y vectoriales en un solo sistema
**Separación por capas**

La arquitectura se divide en capas:

API (interfaz externa)
Lógica (agentes y servicios)
Persistencia (base de datos)

Esto permite:

Escalabilidad
Modularidad
Facilidad de pruebas
**Uso de Docker**

Se emplea Docker para:

Estandarizar el entorno
Facilitar despliegue
Integrar servicios (backend + base de datos)

---

## SECCIÓN 6: AVANCES EN FUNCIONALIDAD Y DEMOSTRACIÓN

### 6.1 Features completadas
- [Feature 1] ✅
- [Feature 2] ✅

### 6.2 Demostración
[Video o GIF de funcionamiento]

### 6.3 Estado del producto
[Funcionalidades actuales y próximos pasos]