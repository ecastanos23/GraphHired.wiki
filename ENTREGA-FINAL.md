# ENTREGA 3: PRODUCTO FUNCIONAL - GRAPHHIRED

## Portada

**Proyecto:** GraphHired - Profile Manager Agentico para busqueda laboral explicable  
**Entrega:** Entrega 3 - Producto funcional  
**Equipo:** GraphHired  
**Repositorio:** https://github.com/ecastanos23/GraphHired  
**Rama funcional:** https://github.com/ecastanos23/GraphHired/tree/sprint2  
**Wiki base de la entrega anterior:** https://github.com/ecastanos23/GraphHired/wiki/ARQUITECTURA-DEL-SISTEMA  
**Fecha:** Abril de 2026

---

## Tabla de contenido

1. [Aspectos generales de la entrega](#seccion-1-aspectos-generales-de-la-entrega)
2. [Evaluacion Sprint anterior](#seccion-2-evaluacion-sprint-anterior)
3. [Planificacion Sprint actual](#seccion-3-planificacion-sprint-actual)
4. [Aspectos estructurales y arquitectonicos](#seccion-4-aspectos-estructurales-y-arquitectonicos-de-la-solucion)
5. [Principios de diseno](#seccion-5-principios-de-diseno)
6. [Patrones de diseno](#seccion-6-patrones-de-diseno)
7. [Funcionalidad y demostracion](#seccion-7-funcionalidad-y-demostracion)
8. [Conclusiones y lecciones aprendidas](#conclusiones-y-lecciones-aprendidas)
9. [Referencias](#referencias)

---

## SECCIÓN 1: ASPECTOS GENERALES DE LA ENTREGA

### Introduccion

GraphHired responde al reto de mejorar el proceso de busqueda de empleo para candidatos que necesitan entender no solo que vacantes existen, sino por que una oportunidad encaja con su perfil. En portales tradicionales, el candidato suele recibir listados extensos y poco explicables; el sistema no siempre muestra que habilidades coinciden, que vacios debe cerrar, si el salario se alinea con sus expectativas o si la modalidad y ubicacion hacen viable la postulacion.

Para esta entrega final, el proyecto evoluciono de una prueba de concepto de arquitectura y matching hacia un MVP funcional de **Profile Manager agentico**. La solución implementa un flujo completo con registro, login, carga de CV en PDF, extracción de datos con OpenAI, generación de vacantes curadas, recomendaciones con porcentaje y explicacion del match, postulacion simulada con evidencia, seguimiento, citas y trazabilidad por agentes. La interfaz fue construida con Next.js, el backend con FastAPI, la orquestacion de agentes con LangGraph, y la persistencia con PostgreSQL y pgvector.

La idea de solución implementada se basa en una arquitectura agentica con agentes especializados:

| Agente | Responsabilidad en el MVP final | Evidencia en codigo |
|---|---|---|
| Agente de Perfil | Extrae texto del CV PDF, estructura datos, detecta vacios y prepara el perfil del candidato. | [`cv_profile_graph.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/cv_profile_graph.py), [`profile_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/profile_agent.py) |
| Agente de Vacantes | Genera y normaliza un dataset curado de vacantes en Colombia segun perfil y ubicacion. | [`vacancy_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/vacancy_agent.py) |
| Agente de Matching | Calcula score por habilidades, experiencia, salario y modalidad; produce desglose explicable. | [`matching_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/matching_agent.py), [`application_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/application_agent.py) |
| Agente de Postulación | Simula la postulacion, bloquea duplicados, guarda evidencia y estado. | [`matching.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/matching.py), [`application_repository.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/repositories/application_repository.py) |
| Agente de Seguimiento | Genera proximos pasos, agenda citas y construye enlaces prellenados de Google Calendar sin OAuth. | [`followup_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/followup_agent.py), [`applications.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/applications.py) |

El contenido de esta entrega documenta la evolucion del Sprint 2, los cambios frente al Sprint 1, la arquitectura final, los principios y patrones aplicados, las funcionalidades demostrables, las evidencias de acceso a datos y las lecciones aprendidas.

---

## SECCIÓN 2: EVALUACIÓN SPRINT ANTERIOR

### Retrospectiva del Sprint 1

En la entrega anterior se documentó la arquitectura base y una prueba inicial del flujo GraphHired. La retrospectiva del Sprint 1 usó la técnica **Start / Stop / Continue**, enfocada en resolver bloqueos tecnicos y preparar el MVP final.

| Hallazgo Sprint 1 | Impacto | Accion aplicada en Sprint 2 |
|---|---|---|
| Inestabilidad de Docker y comunicacion entre frontend, backend y base de datos. | El registro y consumo de API podian fallar por errores de red o por orden de arranque. | Se ajusto `docker-compose.yml` con red `graphhired`, healthcheck de PostgreSQL y dependencia del backend sobre la base de datos saludable. |
| Configuracion de base de datos mezclada entre SQLite y PostgreSQL. | El backend podia inicializar parametros incorrectos segun el motor activo. | Se centralizo la configuracion en [`config.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/core/config.py) y [`database.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/core/database.py). |
| Riesgo de exponer secretos y llaves de proveedores. | La API key de IA no debe subirse a GitHub. | Se agrego `.env.example`, se mantiene `.env` fuera de versionamiento y `/health/ai` solo indica si la llave existe sin revelarla. |
| Dependencia fragil del proveedor de IA. | OpenaAI puede fallar por cuota o disponibilidad. | El Agente de Perfil incorpora fallback local y fallback con modelo alternativo para que la demo continue aun si el proveedor no responde. |
| Matching inicial poco explicable. | El usuario ve un porcentaje, pero no entiende la razon de la recomendacion. | Se implementaron `score_breakdown` y `match_explanation` por vacante, visibles en el dashboard. |
| Falta de trazabilidad del flujo agentico. | Era dificil justificar que hizo cada agente y por que. | Se agrego la tabla `agent_events` y el endpoint `/api/agents/trace`. |

### Evidencias de reuniones y alineacion

La alineación del Sprint 2 se realizó con base en los hallazgos ya consignados en la wiki de arquitectura de la entrega anterior. El foco del equipo paso de validar infraestructura a completar el flujo de usuario final. La evidencia principal de avance queda reflejada en:

- Wiki de Sprint anterior: https://github.com/ecastanos23/GraphHired/wiki/ARQUITECTURA-DEL-SISTEMA
- Rama final del sprint: https://github.com/ecastanos23/GraphHired/tree/sprint2
- Commit de entrega funcional: [`e4f15b1`](https://github.com/ecastanos23/GraphHired/commit/e4f15b1)
- Backlog / Issues del repositorio: https://github.com/ecastanos23/GraphHired/issues
- Reunión:
<img width="1600"  alt="image" src="https://github.com/user-attachments/assets/952b7a41-3f47-4ade-a8be-645245bfaadb" />


### Acciones de mejora cerradas

1. Separar responsabilidades entre rutas, agentes, repositorios y modelos.
2. Agregar endpoints de salud para API, base de datos e IA.
3. No subir secretos al repositorio.
4. Hacer la recomendacion explicable para el candidato.
5. Registrar decisiones de agentes para soportar auditoria y demostracion.
6. Convertir la postulacion en una accion persistida, no solo visual.
7. Incorporar citas y Google Calendar con enlace prellenado, sin OAuth.

---

## SECCIÓN 3: PLANIFICACIÓN SPRINT ACTUAL

### Objetivo del Sprint 2

Completar la demo final de GraphHired con un flujo funcional end to end: autenticación, carga de CV PDF, extracción por IA, perfil editable, recomendaciones explicables, postulación simulada, seguimiento, agendamiento de citas, enlace a Google Calendar y trazabilidad por agentes.

### Historias de usuario priorizadas

| ID | Historia de usuario | Prioridad | Estimacion | Resultado Sprint 2 |
|---|---|---:|---:|---|
| HU-S2-01 | Como candidato quiero registrarme e iniciar sesion para acceder a mi perfil laboral. | Alta | 5 SP | Implementado con JWT en `/api/auth/register`, `/api/auth/login`, `/api/auth/me`. |
| HU-S2-02 | Como candidato quiero subir mi CV PDF para que la IA extraiga mis datos y pueda corregirlos. | Alta | 8 SP | Implementado en `/api/candidates/parse-cv-pdf` y UI `/register`. |
| HU-S2-03 | Como sistema quiero normalizar vacantes curadas para tener datos reproducibles sin scraping en vivo. | Alta | 5 SP | Implementado con `sync_curated_market_vacancies`. |
| HU-S2-04 | Como candidato quiero ver el porcentaje de match y la razon de cada recomendacion. | Alta | 8 SP | Implementado con `score_breakdown` y `match_explanation`. |
| HU-S2-05 | Como candidato quiero postularme a una vacante y ver evidencia del proceso. | Alta | 5 SP | Implementado con `/api/matching/apply`, evidencia JSON y bloqueo de duplicados. |
| HU-S2-06 | Como candidato quiero agendar una entrevista y agregarla a Google Calendar. | Media | 5 SP | Implementado con `/api/applications/{id}/appointments` y `google_calendar_url`. |
| HU-S2-07 | Como evaluador quiero ver que hizo cada agente y por que. | Alta | 5 SP | Implementado con `agent_events` y timeline en dashboard. |
| HU-NF-01 | Como equipo quiero documentacion API y entorno reproducible para la demo. | Alta | 3 SP | Implementado con Swagger `/docs`, Docker Compose, `.env.example`, `/health` y `/health/ai`. |

### Cambios en backlog y alcance

El alcance final se ajusto de forma conservadora: no se implemento scraping en vivo ni OAuth de Google. En su lugar, se uso un dataset curado reproducible y enlaces de Google Calendar prellenados. Esto reduce riesgo tecnico, protege la privacidad del usuario y permite demostrar el flujo completo dentro del tiempo del Sprint.

### Sprint backlog

- Rama del sprint: https://github.com/ecastanos23/GraphHired/tree/sprint2
- Issues del repositorio: https://github.com/ecastanos23/GraphHired/issues
- Pull requests: https://github.com/ecastanos23/GraphHired/pulls
- API Docs local al ejecutar el proyecto: http://localhost:8000/docs

---

## SECCIÓN 4: ASPECTOS ESTRUCTURALES Y ARQUITECTONICOS DE LA SOLUCION

### Arquitectura propuesta

GraphHired implementa una aplicacion web de arquitectura **Client/Server**, **Layered / Clean Architecture** y **Component-Based UI**. El cliente esta construido con Next.js y React, y funciona como capa de presentacion: captura el CV, muestra recomendaciones, permite postularse, agenda citas y despliega la trazabilidad. El servidor esta construido con FastAPI y concentra la logica de negocio, la orquestacion de agentes y la persistencia. La base de datos es PostgreSQL con pgvector, lo que permite persistir datos relacionales y embeddings vectoriales.

FastAPI soporta esta arquitectura mediante `APIRouter`, dependencias inyectadas con `Depends`, modelos Pydantic para contratos de entrada/salida y separación por modulos. En GraphHired, las rutas HTTP viven en `backend/app/api/routes`, la logica agentica vive en `backend/app/agents`, la persistencia se encapsula en `backend/app/repositories`, los modelos ORM estan en `backend/app/models/entities.py` y los esquemas de API en `backend/app/models/schemas.py`.

LangGraph se usa como motor de orquestación para flujos deterministas y agenticos. En lugar de tener una funcion monolitica, el matching se modela como nodos encadenados: habilidades, experiencia, salario, modalidad y score total. La extraccion de CV tambien usa un grafo con nodos de extraccion de texto y analisis estructurado.

### Resumen de la arquitectura

| Característica | Definición y justificación en GraphHired |
|---|---|
| Tipo de aplicación | Web responsive. La UI corre en Next.js en `localhost:3000` y consume una API REST en FastAPI. |
| Estilo arquitectonico | Client/Server para separar UI y procesamiento; Layered/Clean Architecture para aislar rutas, agentes, repositorios y modelos; Component-Based en frontend; orientacion a agentes para el flujo de IA. |
| Lenguajes | Python para backend y agentes; TypeScript/React para frontend; SQL para persistencia y migraciones iniciales. |
| Aspectos técnicos | Docker Compose, PostgreSQL, pgvector, SQLAlchemy, Pydantic, JWT, OpenAI API, LangGraph, Google Calendar template links. |
| Frameworks | FastAPI, Next.js, React, TailwindCSS, LangGraph, SQLAlchemy, PyPDF2, Pydantic. |
| Seguridad | Variables de entorno, `.env.example` sin secretos, hashing de passwords, JWT Bearer, sanitizacion de texto, validacion Pydantic y CORS limitado a `localhost:3000`. |

### Vista logica - Diagrama de clases de implementacion

```mermaid
classDiagram
    class User {
        int id
        str email
        str hashed_password
        int candidate_id
    }
    class Candidate {
        int id
        str email
        str full_name
        str cv_text
        vector cv_embedding
        json skills
        int experience_years
    }
    class Vacancy {
        int id
        str title
        str company
        json required_skills
        vector description_embedding
        bool is_active
    }
    class Application {
        int id
        int candidate_id
        int vacancy_id
        decimal match_score
        str status
        json evidence
        json next_steps
    }
    class Appointment {
        int id
        int application_id
        datetime start_at
        datetime end_at
        str google_calendar_url
    }
    class AgentEvent {
        int id
        int candidate_id
        int application_id
        str agent_name
        str action
        str reason
    }
    class CandidateRepository
    class VacancyRepository
    class ApplicationRepository
    class AppointmentRepository
    class AgentEventRepository
    class ProfileAgent
    class VacancyAgent
    class MatchingAgent
    class ApplicationAgent
    class FollowupAgent

    User "1" --> "0..1" Candidate
    Candidate "1" --> "0..*" Application
    Vacancy "1" --> "0..*" Application
    Application "1" --> "0..*" Appointment
    Candidate "1" --> "0..*" AgentEvent
    Application "1" --> "0..*" AgentEvent
    CandidateRepository --> Candidate
    VacancyRepository --> Vacancy
    ApplicationRepository --> Application
    AppointmentRepository --> Appointment
    AgentEventRepository --> AgentEvent
    ProfileAgent --> Candidate
    VacancyAgent --> Vacancy
    MatchingAgent --> Candidate
    MatchingAgent --> Vacancy
    ApplicationAgent --> Application
    FollowupAgent --> Appointment
```

### Vista fisica - Diagrama de despliegue

```mermaid
flowchart LR
    U[Usuario / Navegador] --> F[Frontend Next.js<br/>localhost:3000]
    F -->|REST JSON / FormData| B[Backend FastAPI<br/>localhost:8000]
    B -->|SQLAlchemy| DB[(PostgreSQL + pgvector<br/>localhost:5432)]
    B -->|CV / embeddings / texto| G[OpenAI API]
    B -->|Template URL sin OAuth| C[Google Calendar]
    B --> S[Swagger / OpenAPI<br/>/docs]

    subgraph Docker Compose
        F
        B
        DB
    end
```

### Persistencia

El motor de persistencia es **PostgreSQL con pgvector**. PostgreSQL permite manejar relaciones transaccionales entre candidatos, usuarios, vacantes, postulaciones y citas. pgvector permite almacenar embeddings de 1536 dimensiones para busqueda semantica. Adicionalmente, se usan campos `JSONB` para almacenar habilidades, evidencia de postulacion, proximos pasos y eventos de agentes.

```mermaid
erDiagram
    USERS ||--o| CANDIDATES : owns
    CANDIDATES ||--o{ APPLICATIONS : submits
    VACANCIES ||--o{ APPLICATIONS : receives
    APPLICATIONS ||--o{ APPOINTMENTS : schedules
    CANDIDATES ||--o{ AGENT_EVENTS : traces
    APPLICATIONS ||--o{ AGENT_EVENTS : traces

    USERS {
        int id PK
        string email
        string hashed_password
        int candidate_id FK
    }
    CANDIDATES {
        int id PK
        string email
        string full_name
        text cv_text
        vector cv_embedding
        jsonb skills
        int experience_years
    }
    VACANCIES {
        int id PK
        string title
        string company
        text description
        vector description_embedding
        jsonb required_skills
    }
    APPLICATIONS {
        int id PK
        int candidate_id FK
        int vacancy_id FK
        decimal match_score
        string status
        jsonb evidence
        jsonb next_steps
    }
    APPOINTMENTS {
        int id PK
        int application_id FK
        datetime start_at
        datetime end_at
        text google_calendar_url
    }
    AGENT_EVENTS {
        int id PK
        int candidate_id FK
        int application_id FK
        string agent_name
        string action
        text reason
    }
```

La definición inicial de tablas esta en [`backend/init.sql`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/init.sql). Los modelos ORM están en [`entities.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/models/entities.py).

### Árbol de directorios orientado a arquitectura

```text
GraphHired/
├── docker-compose.yml
├── backend/
│   ├── app/
│   │   ├── api/routes/          # Controladores HTTP de FastAPI
│   │   ├── agents/              # Agentes LangGraph y agentes auxiliares
│   │   ├── core/                # Configuracion, seguridad y conexion DB
│   │   ├── models/              # Entidades SQLAlchemy y contratos Pydantic
│   │   ├── repositories/        # Capa de acceso a datos
│   │   └── services/            # Servicios de embeddings y matching semantico
│   ├── Dockerfile
│   └── init.sql
└── frontend/
    ├── app/                     # Rutas Next.js: home, register, login, dashboard, poc
    ├── components/              # Componentes reutilizables de UI
    ├── hooks/                   # Cliente API y manejo de token
    └── Dockerfile
```

---

## SECCIÓN 5: PRINCIPIOS DE DISEÑO

### 5.1 Principios SOLID

| Principio | Aplicacion concreta en GraphHired |
|---|---|
| Single Responsibility | Cada modulo tiene una razon de cambio principal: `auth.py` maneja autenticacion, `matching.py` recomendaciones y postulaciones, `applications.py` citas, `followup_agent.py` Google Calendar, y los repositorios solo acceso a datos. |
| Open/Closed | El matching permite ampliar criterios agregando nodos al grafo de LangGraph sin reescribir todo el endpoint. Por ejemplo, hoy existen nodos para skills, experiencia, salario y modalidad; podria agregarse un nodo de idioma o seniority. |
| Liskov Substitution | Los endpoints dependen de contratos Pydantic y repositorios con metodos claros. Una implementacion futura de repositorio asincrono podria reemplazar a la actual si mantiene los metodos esperados. |
| Interface Segregation | No existe una clase gigante de servicios. Hay repositorios especificos para candidatos, usuarios, aplicaciones, citas y eventos. El frontend tambien consume funciones separadas `get`, `post`, `postForm`, `put` y `del`. |
| Dependency Inversion | Las rutas reciben la sesion de base de datos mediante `Depends(get_db)`, no crean conexiones manuales en cada funcion. La configuracion se inyecta desde `settings`, evitando valores quemados. |

### 5.2 Patrones GRASP

| Patron GRASP | Aplicacion concreta en GraphHired |
|---|---|
| Bajo acoplamiento | Los endpoints no escriben SQL directo para cada operacion; delegan en repositorios. La UI no conoce SQL ni agentes internos, solo contratos HTTP. |
| Alta cohesion | Los agentes estan agrupados por responsabilidad: perfil, vacantes, matching, postulacion y seguimiento. |
| Experto | `ApplicationRepository` es experto en postulaciones; `AppointmentRepository` en citas; `AgentEventRepository` en trazabilidad. |
| Creador | Los repositorios crean entidades que administran: `UserRepository.create`, `ApplicationRepository.create`, `AppointmentRepository.create`. |
| Controlador | Los archivos en `api/routes` actuan como controladores de casos de uso, reciben peticiones, validan precondiciones y coordinan repositorios/agentes. |
| Polimorfismo | Los schemas Pydantic permiten diferentes respuestas estructuradas y validables para login, matching, citas y trazabilidad. El flujo de matching puede retornar respuestas semanticas o explicables segun endpoint. |
| Fabricacion pura | Los agentes auxiliares como `application_agent.py` y `followup_agent.py` encapsulan logica que no pertenece naturalmente a una entidad ORM. |
| Indireccion | La UI se comunica con `useApi`, no con `fetch` disperso en todos los componentes. El backend se comunica con Google Calendar mediante un constructor de URL, no con OAuth directo. |
| Variaciones protegidas | La configuracion de OpenaAI, DB y modelos esta centralizada. Si cambia el proveedor de IA o el motor de base de datos, el impacto queda localizado. |

### 5.3 Clean Code

- Nombres orientados al dominio: `build_match_explanation`, `build_google_calendar_url`, `sync_curated_market_vacancies`, `AgentEventRepository`.
- Funciones pequenas para decisiones puntuales: normalizacion de modalidad, conversion de fechas Calendar, desglose de score y deteccion de duplicados.
- Validacion temprana de errores: candidatos inexistentes, vacantes inactivas, postulaciones duplicadas, citas con fecha fin anterior al inicio.
- Contratos claros con Pydantic: `RegisterRequest`, `MatchResult`, `ApplicationResponse`, `AppointmentCreate`, `AgentEventResponse`.
- Separacion entre datos y presentacion: el backend entrega `score_breakdown`, `match_explanation`, `evidence` y `next_steps`; la UI decide como mostrarlos.
- Manejo de secretos: `.env` local no se sube; `.env.example` documenta variables sin valores sensibles.

---

## SECCIÓN 6: PATRONES DE DISEÑO

### Patron 1: Repository

| Campo | Aplicacion en el proyecto |
|---|---|
| Nombre del patron | Repository |
| Clasificacion | Estructural / Arquitectonico |
| Intencion | Aislar la logica de acceso a datos para que las rutas y agentes no dependan de consultas SQL repetidas. |
| Aplicabilidad | Se aplica cuando varias operaciones necesitan crear, buscar, actualizar o eliminar entidades persistentes. |
| Estructura | Ruta FastAPI -> Repositorio -> Entidad SQLAlchemy -> PostgreSQL. |
| Participantes | `CandidateRepository`, `VacancyRepository`, `ApplicationRepository`, `AppointmentRepository`, `AgentEventRepository`. |
| Colaboraciones | Los endpoints llaman metodos como `get_by_id`, `create`, `exists` y `get_for_candidate`; los repositorios gestionan la sesion SQLAlchemy. |
| Consecuencias | Positivas: menor duplicacion y mayor mantenibilidad. Negativas: agrega una capa adicional que debe mantenerse sincronizada con el modelo. |
| Implementacion | Repositorios ubicados en `backend/app/repositories`. |
| Codigo de ejemplo | [`application_repository.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/repositories/application_repository.py), [`agent_event_repository.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/repositories/agent_event_repository.py). |
| Usos conocidos | Aplicaciones empresariales con ORM, Clean Architecture, DDD. |
| Patrones relacionados | Unit of Work, Data Mapper, DAO. |

### Patron 2: DTO / Schema

| Campo | Aplicacion en el proyecto |
|---|---|
| Nombre del patron | Data Transfer Object con Pydantic Schemas |
| Clasificacion | Estructural |
| Intencion | Definir contratos claros entre frontend y backend para evitar estructuras ambiguas. |
| Aplicabilidad | Peticiones y respuestas REST: registro, login, matches, postulaciones, citas y eventos de agentes. |
| Estructura | Modelo Pydantic -> Validacion -> Endpoint -> Entidad / Respuesta serializada. |
| Participantes | `RegisterRequest`, `TokenResponse`, `MatchResult`, `ApplicationResponse`, `AppointmentResponse`, `AgentEventResponse`. |
| Colaboraciones | FastAPI usa los schemas para validar entrada y documentar Swagger automaticamente. |
| Consecuencias | Positivas: validacion consistente y documentacion API. Negativas: cambios de campos requieren actualizar backend y frontend. |
| Implementacion | Archivo central de schemas Pydantic. |
| Codigo de ejemplo | [`schemas.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/models/schemas.py). |
| Usos conocidos | APIs REST, microservicios, integraciones frontend-backend. |
| Patrones relacionados | Adapter, Facade, Boundary Object. |

### Patron 3: Chain of Responsibility / Pipeline Agentico

| Campo | Aplicacion en el proyecto |
|---|---|
| Nombre del patron | Chain of Responsibility aplicado con LangGraph |
| Clasificacion | Comportamiento |
| Intencion | Dividir un proceso de IA en pasos secuenciales trazables, donde cada nodo aporta parte del resultado. |
| Aplicabilidad | Matching de candidato contra vacante y parsing de CV. |
| Estructura | Estado inicial -> nodo skills -> nodo experiencia -> nodo salario -> nodo modalidad -> nodo score total -> respuesta. |
| Participantes | `MatchState`, `calculate_skill_match`, `calculate_experience_match`, `calculate_salary_match`, `calculate_modality_match`, `calculate_total_score`. |
| Colaboraciones | Cada nodo recibe el estado, agrega informacion y lo entrega al siguiente nodo del grafo. |
| Consecuencias | Positivas: explicabilidad por desglose de score. Negativas: si se agregan muchos nodos, se debe cuidar la complejidad del grafo. |
| Implementacion | LangGraph `StateGraph` en el agente de matching. |
| Codigo de ejemplo | [`matching_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/matching_agent.py). |
| Usos conocidos | Pipelines ETL, flujos de aprobacion, orquestacion de agentes. |
| Patrones relacionados | Pipeline, Strategy, Template Method. |

### Patron 4: Strategy

| Campo | Aplicacion en el proyecto |
|---|---|
| Nombre del patron | Strategy para scoring y extraccion con fallback |
| Clasificacion | Comportamiento |
| Intencion | Permitir diferentes estrategias para obtener un resultado: IA principal, modelo alternativo o fallback local. |
| Aplicabilidad | Extraccion de CV y matching cuando el proveedor externo puede fallar o no estar configurado. |
| Estructura | Intento OpenAI-> intento modelo alternativo -> extraccion local de respaldo. |
| Participantes | `analyze_profile_node`, `_generate_content_direct`, `_fallback_structured_profile`, `match_candidate_to_vacancy`. |
| Colaboraciones | El nodo de analisis selecciona la estrategia disponible y siempre intenta devolver datos estructurados. |
| Consecuencias | Positivas: demo mas resiliente. Negativas: el fallback local es menos preciso que el modelo generativo. |
| Implementacion | Manejo de `OPENAI_API_KEY`, lista de modelos candidatos y fallback deterministico. |
| Codigo de ejemplo | [`cv_profile_graph.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/cv_profile_graph.py). |
| Usos conocidos | Seleccion de proveedores, motores de pago, algoritmos de ranking. |
| Patrones relacionados | Adapter, Chain of Responsibility. |

### Patron 5: Adapter

| Campo | Aplicacion en el proyecto |
|---|---|
| Nombre del patron | Adapter para Google Calendar |
| Clasificacion | Estructural |
| Intencion | Adaptar los datos internos de una cita al formato esperado por Google Calendar sin integrar OAuth. |
| Aplicabilidad | Cuando una postulacion avanza a entrevista y el usuario necesita guardar el evento en su calendario. |
| Estructura | `AppointmentCreate` -> `build_google_calendar_url` -> URL `calendar.google.com/calendar/render?action=TEMPLATE...`. |
| Participantes | `AppointmentCreate`, `AppointmentRepository`, `build_google_calendar_url`, Dashboard. |
| Colaboraciones | El backend construye el enlace; la UI lo abre o lo muestra como boton "Agregar a Google Calendar". |
| Consecuencias | Positivas: simple, seguro y sin permisos de cuenta Google. Negativas: el usuario debe confirmar manualmente el evento. |
| Implementacion | Codificacion de titulo, fechas UTC, descripcion y ubicacion con `urlencode`. |
| Codigo de ejemplo | [`followup_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/followup_agent.py), [`applications.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/applications.py). |
| Usos conocidos | Integracion con servicios externos mediante URL templates, webhooks o SDK wrappers. |
| Patrones relacionados | Facade, DTO. |

---

## SECCIÓN 7: FUNCIONALIDAD Y DEMOSTRACIÓN

### Repositorio y ejecucion

Repositorio: https://github.com/ecastanos23/GraphHired  
Rama final: https://github.com/ecastanos23/GraphHired/tree/sprint2  
Commit funcional: https://github.com/ecastanos23/GraphHired/commit/e4f15b1

Ejecucion local:

```bash
docker compose up --build
```

Servicios esperados:

| Servicio | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8000 |
| Swagger / OpenAPI | http://localhost:8000/docs |
| Health API | http://localhost:8000/health |
| Health IA | http://localhost:8000/health/ai |

### Endpoints publicos principales

| Endpoint | Proposito |
|---|---|
| `POST /api/auth/register` | Crea usuario, candidato asociado, perfil y token JWT. |
| `POST /api/auth/login` | Autentica usuario y devuelve token. |
| `GET /api/auth/me` | Devuelve usuario autenticado y candidato asociado. |
| `POST /api/candidates/parse-cv-pdf` | Recibe PDF, extrae texto y autollena datos del CV. |
| `GET /api/matching/candidate/{candidate_id}` | Devuelve recomendaciones con porcentaje, desglose y explicacion. |
| `POST /api/matching/apply` | Simula postulacion, guarda evidencia y bloquea duplicados. |
| `POST /api/applications/{application_id}/appointments` | Agenda cita y genera enlace de Google Calendar. |
| `GET /api/applications/{application_id}/appointments` | Lista citas asociadas a la postulacion. |
| `GET /api/agents/trace?candidate_id=...` | Devuelve timeline de agentes y decisiones. |

### Flujo de usuario implementado

1. El candidato entra a la app y selecciona registro.
2. Sube su CV en PDF.
3. El Agente de Perfil extrae texto, estructura datos, detecta vacios y autollena la UI.
4. El usuario corrige campos y crea su cuenta.
5. El sistema crea usuario, candidato, token JWT y perfil asociado.
6. El Agente de Vacantes genera un dataset curado de vacantes alineadas con el perfil.
7. El Dashboard consulta recomendaciones.
8. Cada tarjeta muestra porcentaje de match, habilidades coincidentes, habilidades faltantes, salario, modalidad, ubicacion y explicacion de por que esa empresa encaja.
9. El usuario simula una postulacion.
10. El sistema guarda evidencia, estado y proximos pasos.
11. El usuario agenda una cita.
12. El sistema guarda la cita y genera un enlace de Google Calendar prellenado.
13. El dashboard muestra la trazabilidad: que agente actuo, por que, entrada resumida, salida resumida y fecha.

### Historias de usuario demostrables

| Historia | Evidencia funcional | Acceso a datos |
|---|---|---|
| Registro con CV PDF | UI `/register`, endpoint `/api/candidates/parse-cv-pdf`, autollenado editable. | Inserta `users`, `candidates`, skills y experiencia. |
| Recomendaciones explicables | Dashboard muestra tarjetas con porcentaje, breakdown y explicacion. | Lee `candidates` y `vacancies`; crea eventos en `agent_events`. |
| Postulacion simulada | Boton de postulacion crea estado `postulado`, evidencia y proximos pasos. | Inserta en `applications`; valida duplicados por candidato/vacante. |
| Seguimiento y citas | Formulario de fecha/hora crea entrevista y boton de Google Calendar. | Inserta en `appointments` y actualiza estado a `entrevista`. |
| Trazabilidad agentica | Timeline del dashboard muestra decisiones de agentes. | Lee `agent_events` filtrados por candidato. |

### Demostración de acceso a datos

- **Lista proveniente de base de datos:** el dashboard lista candidatos, vacantes recomendadas, postulaciones, citas y eventos de agentes.
- **Formulario que inserta datos:** registro de usuario/candidato desde `/register`.
- **Formulario que manipula datos:** agendamiento de cita desde el dashboard.
- **Accion por cada registro:** cada tarjeta de vacante permite postularse; cada postulacion permite agendar cita y abrir Google Calendar.
- **Control de duplicados:** `/api/matching/apply` retorna error si el candidato ya se postulo a la misma vacante.

### Google Calendar sin OAuth

La integracion con Google Calendar se implementa como enlace prellenado:

```text
https://calendar.google.com/calendar/render?action=TEMPLATE
&text=Entrevista con {company}
&dates={startUtc}/{endUtc}
&details={details}
&location={location}
```

El usuario no conecta su cuenta ni concede permisos. Solo abre el enlace, revisa el evento y presiona guardar en Google Calendar. Esto reduce complejidad, evita OAuth en esta fase y mantiene la demo alineada con privacidad y seguridad.

### Verificación realizada

| Verificación | Resultado |
|---|---|
| `docker compose up --build` | Servicios frontend, backend y DB ejecutan en Docker. |
| `GET /health` | Valida estado de API y conexion DB. |
| `GET /health/ai` | Confirma si `OPENAI_API_KEY` esta configurada sin exponerla. |
| `docker compose exec -T frontend npm run build` | Build frontend exitoso. |
| `docker compose exec -T backend python -m compileall app` | Compilacion backend exitosa. |
| Busqueda de secretos antes de push | No se encontraron llaves reales en archivos versionados. |
| Push a rama `sprint2` | Realizado en GitHub. |

---

## Conclusiones y lecciones aprendidas

La entrega final convierte GraphHired en un MVP funcional y demostrable. El mayor avance frente al Sprint 1 es que el sistema ya no solo registra perfiles y muestra vacantes: ahora explica las recomendaciones, ejecuta una accion de postulacion, guarda evidencia, permite seguimiento y deja una traza auditada de decisiones de agentes.

La arquitectura por capas ayudo a mantener el crecimiento controlado. Las rutas HTTP quedaron separadas de la logica agentica, los repositorios concentraron la persistencia y los modelos Pydantic estabilizaron los contratos entre frontend y backend. LangGraph aporto una forma clara de modelar procesos por nodos, especialmente en el matching explicable.

Tambien se aprendio que una demo con IA debe tener resiliencia. Por eso se agregaron validaciones de entorno, health checks, fallback para parsing de CV y dataset curado en lugar de scraping en vivo. Estas decisiones reducen el riesgo durante la sustentacion y hacen que el producto sea mas confiable.

Como trabajo futuro quedan: incorporar OAuth opcional para sincronizacion automatica con calendarios, agregar pruebas automatizadas de endpoints criticos, mejorar el modelo de embeddings en produccion, incluir analitica de postulaciones y ampliar el panel de trazabilidad con filtros por agente y por fecha.

---

## Declaracion de uso de IA generativa

Durante el desarrollo y la documentacion se usaron herramientas de IA generativa como apoyo para estructurar ideas, depurar errores, proponer prompts, explicar decisiones arquitectonicas y acelerar la redaccion tecnica. Las decisiones finales de implementacion se validaron contra el codigo real del repositorio y contra el flujo funcional ejecutado localmente.

Casos de uso de IA en el producto:

1. Extraccion de datos de CV y deteccion de vacios.
2. Generacion de vacantes curadas alineadas con el perfil.
3. Construccion de explicaciones de match entendibles para el candidato.
4. Soporte a trazabilidad de agentes y resumen de decisiones.

---

## Referencias

- GraphHired, Wiki de arquitectura de la entrega anterior: https://github.com/ecastanos23/GraphHired/wiki/ARQUITECTURA-DEL-SISTEMA
- GraphHired, rama Sprint 2: https://github.com/ecastanos23/GraphHired/tree/sprint2
- FastAPI Documentation: https://fastapi.tiangolo.com/
- Next.js Documentation: https://nextjs.org/docs
- Docker Compose Documentation: https://docs.docker.com/compose/
- LangGraph Documentation: https://docs.langchain.com/oss/python/langgraph/overview
- OpenaAI API Documentation: https://developers.openai.com/api/docs
- pgvector Project: https://github.com/pgvector/pgvector
- OWASP Top Ten Web Application Security Risks: https://owasp.org/www-project-top-ten/
