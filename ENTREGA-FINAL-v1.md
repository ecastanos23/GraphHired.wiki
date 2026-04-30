# ENTREGA FINAL v1 - Diagramas mejorados GraphHired

Esta pagina conserva la entrega final con una version mejorada de los diagramas UML y arquitectonicos pedidos para la sustentacion. La version se basa en la estructura real de la rama [`sprint2`](https://github.com/ecastanos23/GraphHired/tree/sprint2) y evita incluir scraping, OAuth de Google, microservicios, colas, Kubernetes o infraestructura cloud que no existen en el proyecto.

> Version anterior guardada como: [[ENTREGA-FINAL-v0]]  
> Entrega final principal conservada como: [[ENTREGA-FINAL]]

---

## 1. Hallazgos sobre los diagramas actuales

1. El diagrama de clases anterior era util para explicar el dominio, pero mezclaba entidades reales con responsabilidades conceptuales sin marcar claramente cuales existen en el codigo y cuales son abstracciones de analisis.
2. El codigo actual no tiene clases llamadas `AuthService`, `CandidateService`, `ApplicationService`, `AppointmentService` o `CalendarLinkService`. Esas responsabilidades existen, pero estan distribuidas en rutas FastAPI, repositorios, servicios y funciones auxiliares:
   - `backend/app/api/routes/auth.py`
   - `backend/app/api/routes/candidates.py`
   - `backend/app/api/routes/matching.py`
   - `backend/app/api/routes/applications.py`
   - `backend/app/agents/followup_agent.py`
3. `CandidateProfile` no existe como tabla ni clase separada; el perfil del candidato esta materializado en la entidad `Candidate`, el schema `CandidateResponse` y los resultados de `ParsedCVResponse`.
4. `AgentTrace` no existe con ese nombre; la tabla real es `agent_events` y la entidad ORM es `AgentEvent`.
5. `MatchResult` existe como schema Pydantic de respuesta, no como tabla persistida. El match se calcula bajo demanda; la postulacion guarda `match_score`, `evidence` y `next_steps`.
6. Las skills no estan normalizadas en tablas `skills`, `candidate_skills` o `job_skills`; actualmente se guardan como arreglos JSON en `candidates.skills` y `vacancies.required_skills`.
7. La integracion de Google Calendar no usa OAuth; el backend construye un enlace `calendar.google.com/calendar/render?action=TEMPLATE`.
8. El sistema no hace scraping en vivo. Las vacantes se generan y normalizan desde un dataset curado/local por el `Agente de Vacantes`.

---

## 2. Recomendaciones concretas para mejorar los diagramas

1. Separar diagramas de entrega y anexos: usar un diagrama de clases resumido para sustentacion y uno detallado para anexo.
2. Usar nombres reales del codigo: `Candidate`, `Vacancy`, `Application`, `Appointment`, `AgentEvent`, `MatchingService`, `EmbeddingService`, repositorios y agentes.
3. Marcar como "conceptual" o "sugerido" cualquier nombre que no exista en el codigo, por ejemplo `CandidateProfile` o `CalendarLinkService`.
4. En el ERD principal, mostrar el modelo real de base de datos. En un anexo, mostrar una version normalizada sugerida con `skills`, `candidate_skills`, `job_skills` y `match_results`.
5. Mostrar explicitamente que Google Calendar es un enlace externo sin OAuth.
6. Mostrar que Gemini es un servicio externo llamado por el backend, no por el frontend.
7. Mostrar que Docker Compose contiene frontend, backend y base de datos para la demo local.
8. En la secuencia principal, incluir los bloques alternos: PDF invalido, postulacion duplicada y error de cita.

---

## 3. Diagrama de clases de implementacion - version resumida

Este diagrama resume las clases, modulos y responsabilidades centrales que se evidencian en el codigo. Para mantenerlo legible, agrupa las rutas de FastAPI como controladores y muestra los agentes como modulos de negocio. `CandidateProfile` se marca como conceptual porque en el codigo actual vive dentro de `Candidate`, no como tabla independiente.

```mermaid
classDiagram
    direction LR

    class RegisterPage {
        <<Next.js page>>
        handleParsePdf()
        handleRegister()
    }

    class DashboardPage {
        <<Next.js page>>
        fetchMatches()
        handleApply()
        handleSchedule()
    }

    class useApi {
        <<React hook>>
        get(endpoint)
        post(endpoint, data)
        postForm(endpoint, formData)
    }

    class AuthController {
        <<api/routes/auth.py>>
        register()
        login()
        me()
    }

    class CandidateController {
        <<api/routes/candidates.py>>
        parse_cv_pdf_for_registration()
        create_candidate()
        get_candidates()
        update_candidate()
    }

    class MatchingController {
        <<api/routes/matching.py>>
        get_matches_for_candidate()
        apply_to_vacancy()
        get_candidate_applications()
    }

    class AppointmentController {
        <<api/routes/applications.py>>
        create_appointment()
        get_appointments()
    }

    class AgentTraceController {
        <<api/routes/agents.py>>
        get_agent_trace()
        refresh_curated_vacancies()
    }

    class User {
        int id
        str email
        str hashed_password
        int candidate_id
        datetime created_at
    }

    class Candidate {
        int id
        str email
        str full_name
        str phone
        text cv_text
        vector cv_embedding
        decimal expected_salary
        str work_modality
        str location
        json skills
        int experience_years
    }

    class CandidateProfile {
        <<conceptual>>
        list skills
        int experience_years
        str education
        str summary
        list profile_gaps
    }

    class Vacancy {
        int id
        str title
        str company
        text description
        vector description_embedding
        json required_skills
        decimal salary_min
        decimal salary_max
        str work_modality
        str location
        int experience_required
    }

    class MatchResult {
        <<Pydantic schema>>
        int vacancy_id
        float match_score
        list matching_skills
        list missing_skills
        dict score_breakdown
        str match_explanation
    }

    class Application {
        int id
        int candidate_id
        int vacancy_id
        decimal match_score
        str status
        json evidence
        json next_steps
        str agent_reason
    }

    class Appointment {
        int id
        int application_id
        str title
        datetime start_at
        datetime end_at
        text google_calendar_url
    }

    class AgentEvent {
        int id
        int candidate_id
        int application_id
        str agent_name
        str action
        str reason
        text input_summary
        text output_summary
    }

    class CandidateRepository {
        create()
        get_by_id()
        get_by_email()
        update_profile()
        update_cv_embedding()
    }

    class VacancyRepository {
        create()
        get_by_id()
        get_all()
        update_embedding()
    }

    class ApplicationRepository {
        create()
        exists()
        get_by_candidate()
        update_status()
    }

    class AppointmentRepository {
        create()
        get_by_application()
        get_by_id()
    }

    class AgentEventRepository {
        create()
        get_for_candidate()
    }

    class ProfileAgent {
        <<LangGraph>>
        extract_text_node()
        analyze_profile_node()
        analyze_profile()
    }

    class VacancyAgent {
        sync_curated_market_vacancies()
        generate_colombia_job_dataset()
    }

    class MatchingAgent {
        <<LangGraph>>
        calculate_skill_match()
        calculate_experience_match()
        calculate_salary_match()
        calculate_modality_match()
        match_candidate_to_vacancy()
    }

    class ApplicationAgent {
        build_score_breakdown()
        build_match_explanation()
        build_application_evidence()
        build_followup_steps()
    }

    class FollowUpAgent {
        build_google_calendar_url()
        default_appointment_payload()
    }

    class EmbeddingService {
        generate_embedding(text)
    }

    class MatchingService {
        get_best_matches()
        _pgvector_semantic_matching()
        _sqlite_text_matching()
    }

    class GeminiAPI {
        <<external>>
        generateContent()
        embeddings()
    }

    class PostgreSQLPgvector {
        <<database>>
        users
        candidates
        vacancies
        applications
        appointments
        agent_events
    }

    RegisterPage --> useApi
    DashboardPage --> useApi
    useApi --> AuthController
    useApi --> CandidateController
    useApi --> MatchingController
    useApi --> AppointmentController
    useApi --> AgentTraceController

    AuthController --> CandidateRepository
    AuthController --> User
    CandidateController --> ProfileAgent
    CandidateController --> CandidateRepository
    MatchingController --> MatchingAgent
    MatchingController --> ApplicationAgent
    MatchingController --> ApplicationRepository
    AppointmentController --> FollowUpAgent
    AppointmentController --> AppointmentRepository
    AgentTraceController --> AgentEventRepository

    User "1" --> "0..1" Candidate
    Candidate "1" *-- "1" CandidateProfile : embebido en Candidate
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

    ProfileAgent --> GeminiAPI
    ProfileAgent --> CandidateProfile
    VacancyAgent --> VacancyRepository
    MatchingAgent --> MatchResult
    MatchingAgent --> Candidate
    MatchingAgent --> Vacancy
    ApplicationAgent --> Application
    FollowUpAgent --> Appointment
    EmbeddingService --> GeminiAPI
    MatchingService --> PostgreSQLPgvector

    CandidateRepository --> PostgreSQLPgvector
    VacancyRepository --> PostgreSQLPgvector
    ApplicationRepository --> PostgreSQLPgvector
    AppointmentRepository --> PostgreSQLPgvector
    AgentEventRepository --> PostgreSQLPgvector
```

---

## 4. Diagrama de clases de implementacion - version detallada para anexos

Esta version agrega los schemas Pydantic y componentes de frontend mas relevantes. Se recomienda usarla como anexo, porque es mas completa pero tambien mas densa. Los elementos marcados como `conceptual` son nombres academicos utiles para explicar el diseno, aunque no existan como clases independientes.

```mermaid
classDiagram
    direction TB

    namespace Frontend {
        class RootLayout {
            metadata
            nav()
        }
        class RegisterPage {
            pdfFile
            parsed
            formData
            handleParsePdf()
            handleRegister()
        }
        class LoginPage {
            email
            password
            handleLogin()
        }
        class DashboardPage {
            selectedCandidate
            matches
            applications
            trace
            fetchMatches()
            fetchProcess()
            handleApply()
            handleSchedule()
        }
        class MatchCard {
            match
            onApply()
            renderScoreBreakdown()
            renderExplanation()
        }
        class useApi {
            loading
            error
            handleRequest()
            get()
            post()
            postForm()
            put()
            del()
        }
    }

    namespace API {
        class auth_py {
            register()
            login()
            me()
            _build_token_response()
            _generate_and_store_candidate_embedding()
        }
        class candidates_py {
            parse_cv_pdf_for_registration()
            analyze_cv_pdf_with_graph()
            create_candidate()
            upload_cv_with_expectations()
            get_candidates()
            update_candidate()
        }
        class matching_py {
            get_matches_for_candidate()
            apply_to_vacancy()
            get_candidate_applications()
            update_application_status()
        }
        class applications_py {
            create_appointment()
            get_appointments()
        }
        class agents_py {
            get_agent_trace()
            refresh_curated_vacancies()
        }
    }

    namespace DomainModels {
        class User
        class Candidate
        class Vacancy
        class Application
        class Appointment
        class AgentEvent
    }

    namespace Schemas {
        class RegisterRequest
        class TokenResponse
        class ParsedCVResponse
        class CandidateResponse
        class MatchResult
        class MatchingResponse
        class ApplicationResponse
        class AppointmentResponse
        class AgentEventResponse
    }

    namespace Agents {
        class CVProfileGraph {
            CVProfileState
            extract_text_node()
            analyze_profile_node()
            create_cv_profile_graph()
        }
        class ProfileAgent {
            ProfileState
            analyze_profile()
            generate_colombia_job_dataset()
        }
        class VacancyAgent {
            sync_curated_market_vacancies()
            _salary_string_to_decimals()
            _mode_to_db()
        }
        class MatchingAgent {
            MatchState
            calculate_skill_match()
            calculate_total_score()
            match_candidate_to_vacancy()
        }
        class ApplicationAgent {
            build_score_breakdown()
            build_match_explanation()
            build_application_evidence()
            build_followup_steps()
        }
        class FollowUpAgent {
            build_google_calendar_url()
            default_appointment_payload()
        }
    }

    namespace Repositories {
        class UserRepository
        class CandidateRepository
        class VacancyRepository
        class ApplicationRepository
        class AppointmentRepository
        class AgentEventRepository
        class LogRepository
    }

    namespace ServicesInfra {
        class MatchingService
        class EmbeddingService
        class Security {
            sanitize_text()
            hash_password()
            verify_password()
            create_access_token()
            get_current_user()
        }
        class Database {
            get_db()
            init_db()
        }
        class GeminiProvider {
            <<external>>
            ChatGoogleGenerativeAI
            GoogleGenerativeAIEmbeddings
        }
        class PyPDF2Reader {
            <<library>>
            extract_text()
        }
        class GoogleCalendarTemplate {
            <<external link>>
            render?action=TEMPLATE
        }
    }

    RootLayout --> RegisterPage
    RootLayout --> LoginPage
    RootLayout --> DashboardPage
    RegisterPage --> useApi
    LoginPage --> useApi
    DashboardPage --> useApi
    DashboardPage --> MatchCard

    useApi --> auth_py
    useApi --> candidates_py
    useApi --> matching_py
    useApi --> applications_py
    useApi --> agents_py

    auth_py --> RegisterRequest
    auth_py --> TokenResponse
    auth_py --> UserRepository
    auth_py --> CandidateRepository
    auth_py --> Security
    auth_py --> ProfileAgent
    auth_py --> VacancyAgent
    auth_py --> EmbeddingService

    candidates_py --> ParsedCVResponse
    candidates_py --> CVProfileGraph
    candidates_py --> CandidateRepository
    candidates_py --> VacancyRepository
    matching_py --> MatchResult
    matching_py --> MatchingResponse
    matching_py --> MatchingAgent
    matching_py --> ApplicationAgent
    matching_py --> ApplicationRepository
    matching_py --> AgentEventRepository
    applications_py --> FollowUpAgent
    applications_py --> AppointmentRepository
    applications_py --> ApplicationRepository
    agents_py --> AgentEventRepository

    CVProfileGraph --> PyPDF2Reader
    CVProfileGraph --> GeminiProvider
    ProfileAgent --> GeminiProvider
    VacancyAgent --> ProfileAgent
    MatchingAgent --> MatchResult
    FollowUpAgent --> GoogleCalendarTemplate
    EmbeddingService --> GeminiProvider
    MatchingService --> Database

    UserRepository --> User
    CandidateRepository --> Candidate
    VacancyRepository --> Vacancy
    ApplicationRepository --> Application
    AppointmentRepository --> Appointment
    AgentEventRepository --> AgentEvent

    User "1" --> "0..1" Candidate
    Candidate "1" --> "0..*" Application
    Vacancy "1" --> "0..*" Application
    Application "1" --> "0..*" Appointment
    Candidate "1" --> "0..*" AgentEvent
    Application "1" --> "0..*" AgentEvent
```

---

## 5. Diagrama de despliegue

Este diagrama muestra el despliegue real de la demo local. El usuario accede al frontend Next.js en `localhost:3000`; el frontend llama al backend FastAPI en `localhost:8000`; el backend persiste en PostgreSQL con pgvector y llama a Gemini para analisis de CV y embeddings. Google Calendar aparece como destino externo mediante enlace prellenado, no como integracion OAuth.

```mermaid
flowchart LR
    Candidato([Candidato<br/>Navegador web])

    subgraph LocalDemo["Docker Compose - entorno local de demo"]
        Frontend["Frontend container<br/>Next.js + React + TypeScript<br/>Tailwind<br/>localhost:3000"]
        Backend["Backend container<br/>FastAPI + Python<br/>LangGraph/LangChain<br/>localhost:8000"]
        DB[("PostgreSQL 16 + pgvector<br/>db:5432 / localhost:5432<br/>users, candidates, vacancies,<br/>applications, appointments, agent_events")]
        Dataset["Dataset curado/local de vacantes<br/>sin scraping en vivo<br/>vacancy_agent.py"]
    end

    Gemini["Gemini API externa<br/>CV analysis + embeddings"]
    Calendar["Google Calendar externo<br/>render?action=TEMPLATE<br/>sin OAuth"]
    Swagger["Swagger/OpenAPI<br/>http://localhost:8000/docs"]

    Candidato <-->|HTTP UI| Frontend
    Frontend -->|REST JSON<br/>FormData PDF<br/>Authorization Bearer JWT| Backend
    Backend -->|SQLAlchemy<br/>CRUD + vector storage| DB
    Backend -->|Gemini API key desde .env<br/>no expuesta al frontend| Gemini
    Backend -->|genera URL prellenada| Calendar
    Backend -->|lee/genera vacantes| Dataset
    Backend --> Swagger
```

Decisiones de despliegue:

- La app corre localmente para sustentacion con Docker Compose.
- No hay scraping en vivo; el dataset se genera/normaliza en backend.
- Google Calendar no requiere OAuth: el usuario confirma manualmente el evento.
- La API key de Gemini queda en `.env` local y no se versiona.

---

## 6. Modelo de persistencia / ERD real

El siguiente ERD representa el modelo real implementado en `backend/init.sql` y `backend/app/models/entities.py`. Para no inventar tablas, las habilidades se muestran como campos JSON (`skills` y `required_skills`) y el resultado de match se representa como `match_score` y `evidence` en `applications`, no como tabla separada.

```mermaid
erDiagram
    USERS ||--o| CANDIDATES : "candidate_id"
    CANDIDATES ||--o{ APPLICATIONS : "submits"
    VACANCIES ||--o{ APPLICATIONS : "receives"
    APPLICATIONS ||--o{ APPOINTMENTS : "schedules"
    CANDIDATES ||--o{ AGENT_EVENTS : "has trace"
    APPLICATIONS ||--o{ AGENT_EVENTS : "has trace"

    USERS {
        int id PK
        varchar email UK
        varchar hashed_password
        int candidate_id FK
        timestamp created_at
    }

    CANDIDATES {
        int id PK
        varchar email UK
        varchar full_name
        varchar phone
        text cv_text
        vector cv_embedding
        decimal expected_salary
        varchar work_modality
        varchar location
        jsonb skills
        int experience_years
        timestamp created_at
        timestamp updated_at
    }

    VACANCIES {
        int id PK
        varchar title
        varchar company
        text description
        vector description_embedding
        jsonb required_skills
        decimal salary_min
        decimal salary_max
        varchar work_modality
        varchar location
        int experience_required
        boolean is_active
        timestamp created_at
    }

    APPLICATIONS {
        int id PK
        int candidate_id FK
        int vacancy_id FK
        decimal match_score
        varchar status
        jsonb evidence
        jsonb next_steps
        text agent_reason
        timestamp applied_at
    }

    APPOINTMENTS {
        int id PK
        int application_id FK
        varchar title
        text description
        varchar location
        timestamp start_at
        timestamp end_at
        text google_calendar_url
        timestamp created_at
    }

    AGENT_EVENTS {
        int id PK
        int candidate_id FK
        int application_id FK
        varchar agent_name
        varchar action
        text reason
        text input_summary
        text output_summary
        timestamp created_at
    }
```

### ERD normalizado sugerido para evolucion futura

El documento de instrucciones menciona entidades como `candidate_profiles`, `skills`, `candidate_skills`, `job_skills` y `match_results`. Esas tablas no existen hoy. Esta version es una recomendacion para una evolucion futura si el equipo quiere normalizar habilidades y persistir resultados de matching historicos.

```mermaid
erDiagram
    USERS ||--o| CANDIDATES : owns
    CANDIDATES ||--|| CANDIDATE_PROFILES : has
    CANDIDATES ||--o{ CANDIDATE_SKILLS : has
    SKILLS ||--o{ CANDIDATE_SKILLS : belongs
    VACANCIES ||--o{ JOB_SKILLS : requires
    SKILLS ||--o{ JOB_SKILLS : belongs
    CANDIDATES ||--o{ MATCH_RESULTS : receives
    VACANCIES ||--o{ MATCH_RESULTS : ranked
    MATCH_RESULTS ||--o| APPLICATIONS : may_create
    APPLICATIONS ||--o{ APPOINTMENTS : schedules
    CANDIDATES ||--o{ AGENT_TRACES : traces
    APPLICATIONS ||--o{ AGENT_TRACES : traces

    USERS {
        int id PK
        varchar email UK
        varchar hashed_password
        int candidate_id FK
    }
    CANDIDATES {
        int id PK
        varchar email UK
        varchar full_name
        text cv_text
        vector cv_embedding
    }
    CANDIDATE_PROFILES {
        int id PK
        int candidate_id FK
        int experience_years
        decimal expected_salary
        varchar work_modality
        varchar location
        text summary
        jsonb profile_gaps
    }
    SKILLS {
        int id PK
        varchar name UK
        varchar category
    }
    CANDIDATE_SKILLS {
        int candidate_id FK
        int skill_id FK
        varchar source
        decimal confidence
    }
    VACANCIES {
        int id PK
        varchar title
        varchar company
        text description
        vector description_embedding
    }
    JOB_SKILLS {
        int vacancy_id FK
        int skill_id FK
        boolean required
        int weight
    }
    MATCH_RESULTS {
        int id PK
        int candidate_id FK
        int vacancy_id FK
        decimal total_score
        jsonb score_breakdown
        text explanation
        timestamp created_at
    }
    APPLICATIONS {
        int id PK
        int match_result_id FK
        varchar status
        jsonb evidence
        timestamp applied_at
    }
    APPOINTMENTS {
        int id PK
        int application_id FK
        timestamp start_at
        timestamp end_at
        text google_calendar_url
    }
    AGENT_TRACES {
        int id PK
        int candidate_id FK
        int application_id FK
        varchar agent_name
        text reason
        timestamp created_at
    }
```

---

## 7. Diagrama de secuencia del flujo principal

Este diagrama representa el flujo end to end de la demo: registro desde CV PDF, analisis con Gemini, recomendaciones, postulacion, evidencia, seguimiento y cita con Google Calendar. Se incluyen condiciones alternas para PDF invalido, postulacion duplicada y error en datos de cita.

```mermaid
sequenceDiagram
    actor C as Candidato
    participant F as Frontend Next.js
    participant B as Backend API FastAPI
    participant P as ProfileAgent
    participant G as Gemini API
    participant M as MatchingAgent
    participant A as ApplicationAgent
    participant S as FollowUpAgent
    participant DB as PostgreSQL pgvector
    participant GC as Google Calendar Link

    C->>F: Entra a /register
    C->>F: Selecciona CV PDF
    F->>B: POST /api/candidates/parse-cv-pdf (FormData)
    B->>P: extract_text_node(pdf)

    alt CV valido
        P->>G: Solicita analisis estructurado del CV
        alt Gemini responde
            G-->>P: JSON perfil, skills, experiencia, vacios
        else Gemini no disponible o cuota
            P->>P: Fallback local / modelo alternativo
        end
        P-->>B: ParsedCVResponse
        B-->>F: Datos autollenados editables
        F-->>C: Muestra perfil extraido
    else CV invalido o sin texto
        B-->>F: Error de validacion
        F-->>C: Solicita cargar otro PDF
    end

    C->>F: Revisa/corrige datos y crea cuenta
    F->>B: POST /api/auth/register
    B->>DB: INSERT users, candidates
    B->>P: analyze_profile(cv_text)
    P->>G: Analisis perfil / dataset base
    B->>DB: UPDATE candidate skills + embedding
    B->>DB: INSERT vacancies curadas por Agente de Vacantes
    B->>DB: INSERT agent_events Perfil/Vacantes
    B-->>F: Token JWT + candidate_id
    F-->>C: Redirige a /dashboard

    C->>F: Solicita recomendaciones
    F->>B: GET /api/matching/candidate/{candidate_id}
    B->>DB: SELECT candidate + vacancies activas
    loop Por cada vacante candidata
        B->>M: match_candidate_to_vacancy()
        M->>M: skills, experiencia, salario, modalidad
        M-->>B: score + skills coincidentes/faltantes
    end
    B->>A: build_score_breakdown() y build_match_explanation()
    B->>DB: INSERT agent_events Matching
    B-->>F: MatchResult[] con explicacion
    F-->>C: Muestra tarjetas con porcentaje y razon

    C->>F: Click en Postularme
    F->>B: POST /api/matching/apply
    B->>DB: Consulta applications por candidate_id + vacancy_id
    alt Postulacion nueva
        B->>M: Recalcula score de respaldo
        B->>A: build_application_evidence()
        B->>A: build_followup_steps()
        B->>DB: INSERT applications
        B->>DB: INSERT agent_events Postulacion/Seguimiento
        B-->>F: ApplicationResponse con evidencia
        F-->>C: Muestra postulacion y proximos pasos
    else Postulacion duplicada
        B-->>F: 400 Already applied to this vacancy
        F-->>C: Muestra aviso de duplicado
    end

    C->>F: Agenda entrevista
    F->>B: POST /api/applications/{application_id}/appointments
    alt Datos de cita validos
        B->>S: default_appointment_payload()
        B->>S: build_google_calendar_url()
        S-->>B: URL calendar.google.com/render?action=TEMPLATE
        B->>DB: INSERT appointments
        B->>DB: UPDATE application.status = entrevista
        B->>DB: INSERT agent_events Seguimiento
        B-->>F: AppointmentResponse + google_calendar_url
        F->>GC: Abre link prellenado sin OAuth
        GC-->>C: Pantalla de guardar evento
    else Fecha fin menor o datos invalidos
        B-->>F: 400 end_at must be after start_at
        F-->>C: Solicita corregir fecha/hora
    end

    C->>F: Consulta trazabilidad
    F->>B: GET /api/agents/trace?candidate_id=...
    B->>DB: SELECT agent_events
    B-->>F: Timeline de agentes
    F-->>C: Que hizo cada agente y por que
```

---

## 8. Diagrama de actividades del proceso del candidato

El diagrama de actividades resume las decisiones que toma el candidato y las validaciones principales del sistema. Se usa `flowchart` porque es la forma de Mermaid mas compatible con GitHub Wiki para representar actividades y decisiones.

```mermaid
flowchart TD
    Inicio([Inicio]) --> Registro[Entrar a /register]
    Registro --> SubirCV[Subir CV PDF]
    SubirCV --> ValidarPDF{PDF valido y con texto?}

    ValidarPDF -- No --> ErrorPDF[Mostrar error y pedir otro PDF]
    ErrorPDF --> SubirCV

    ValidarPDF -- Si --> AnalizarGemini[Analizar CV con Gemini o fallback]
    AnalizarGemini --> Autollenar[Autollenar perfil]
    Autollenar --> Revisar[Revisar y corregir datos]
    Revisar --> DatosCompletos{Datos del perfil completos?}

    DatosCompletos -- No --> Completar[Completar campos faltantes]
    Completar --> Revisar

    DatosCompletos -- Si --> CrearCuenta[Crear cuenta y candidato]
    CrearCuenta --> Login[Guardar JWT / iniciar sesion]
    Login --> Dashboard[Ver dashboard]
    Dashboard --> Recomendaciones[Consultar recomendaciones]
    Recomendaciones --> HayVacantes{Hay vacantes recomendadas?}

    HayVacantes -- No --> AjustarPerfil[Actualizar perfil o refrescar vacantes]
    AjustarPerfil --> Recomendaciones

    HayVacantes -- Si --> VerMatch[Ver porcentaje, desglose y explicacion]
    VerMatch --> DecideAplicar{Quiere aplicar?}

    DecideAplicar -- No --> Explorar[Explorar otras vacantes]
    Explorar --> VerMatch

    DecideAplicar -- Si --> YaAplico{Ya aplico a esta vacante?}
    YaAplico -- Si --> AvisoDuplicado[Mostrar aviso de postulacion duplicada]
    AvisoDuplicado --> VerMatch

    YaAplico -- No --> SimularPostulacion[Simular postulacion]
    SimularPostulacion --> GuardarEvidencia[Guardar evidencia y estado]
    GuardarEvidencia --> ProximosPasos[Generar proximos pasos]
    ProximosPasos --> Agenda{Quiere agendar cita?}

    Agenda -- No --> Trazabilidad[Ver trazabilidad de agentes]
    Agenda -- Si --> CrearCita[Crear cita con fecha inicio/fin]
    CrearCita --> CitaValida{Datos de cita validos?}

    CitaValida -- No --> CorregirCita[Corregir fecha/hora]
    CorregirCita --> CrearCita

    CitaValida -- Si --> LinkCalendar[Generar link Google Calendar]
    LinkCalendar --> AbrirCalendar[Abrir link prellenado sin OAuth]
    AbrirCalendar --> Trazabilidad
    Trazabilidad --> Fin([Fin])
```

---

## 9. Diagrama de contexto

El diagrama de contexto ubica a GraphHired como sistema central y muestra sus relaciones externas. PostgreSQL aparece dentro del sistema porque en el despliegue de la demo forma parte del entorno Docker Compose; Gemini y Google Calendar si son externos.

```mermaid
flowchart LR
    Candidato([Candidato])
    PO([Product Owner / Jurados])
    Gemini[Gemini API externa]
    Calendar[Google Calendar externo<br/>sin OAuth]
    Dataset[Dataset curado de vacantes<br/>Colombia / local]

    subgraph GH["Sistema GraphHired"]
        UI[Frontend Next.js<br/>Registro, Dashboard, PoC]
        API[Backend FastAPI<br/>Auth, Candidates, Matching,<br/>Applications, Agents]
        Agents[Agentes LangGraph<br/>Perfil, Vacantes, Matching,<br/>Postulacion, Seguimiento]
        DB[(PostgreSQL + pgvector<br/>persistencia interna)]
    end

    Candidato -->|CV PDF + datos de perfil| UI
    UI -->|Recomendaciones, explicaciones,<br/>evidencia y trazabilidad| Candidato
    UI <-->|REST JSON/FormData| API
    API <-->|CRUD + embeddings| DB
    API --> Agents
    Agents -->|Solicitud de analisis IA| Gemini
    Gemini -->|Perfil estructurado / embeddings| Agents
    Dataset -->|Vacantes curadas, sin scraping| Agents
    Agents -->|Vacantes normalizadas| DB
    API -->|Link calendar.google.com/render?action=TEMPLATE| Calendar
    Calendar -->|Evento prellenado para guardar| Candidato
    PO -->|Evalua demo y trazabilidad| UI
    UI -->|Flujo funcional + decisiones de agentes| PO
```

---

## 10. Texto breve para pegar en la wiki por diagrama

### Texto para el diagrama de clases

El diagrama de clases representa la implementacion real de GraphHired en la rama `sprint2`. La capa frontend se comunica con el backend mediante el hook `useApi`; las rutas FastAPI actuan como controladores de casos de uso; los repositorios encapsulan el acceso a datos; y los agentes concentran la logica de IA, matching, postulacion y seguimiento. Las entidades persistentes reales son `User`, `Candidate`, `Vacancy`, `Application`, `Appointment` y `AgentEvent`.

Se diferencia entre elementos reales y elementos conceptuales. Por ejemplo, `CandidateProfile` se muestra como concepto de dominio porque el perfil del candidato existe, pero esta embebido en `Candidate` y en schemas de respuesta; no hay una tabla independiente llamada `candidate_profiles`.

### Texto para el diagrama de despliegue

El diagrama de despliegue muestra la demo local con Docker Compose. El navegador accede al frontend Next.js, el frontend llama al backend FastAPI por HTTP/REST, y el backend persiste datos en PostgreSQL con pgvector. Gemini se consume como API externa desde el backend y Google Calendar se integra mediante enlace prellenado, sin OAuth.

El despliegue evita dependencias de scraping o infraestructura cloud. Las vacantes se generan desde un dataset curado/local y quedan persistidas para poder demostrar recomendaciones, postulaciones, citas y trazabilidad.

### Texto para el ERD

El modelo de persistencia real usa PostgreSQL con pgvector. Los candidatos y vacantes almacenan embeddings vectoriales para soportar busqueda semantica, mientras que las habilidades y evidencias se guardan en campos JSONB para simplificar el MVP. Las postulaciones relacionan candidatos con vacantes y las citas se asocian a una postulacion.

Como mejora futura, se propone normalizar habilidades y resultados de matching en tablas separadas. Esa version permitiria historizar matches y consultar skills con mayor precision, pero no corresponde al esquema actual implementado.

### Texto para el diagrama de secuencia

El diagrama de secuencia muestra el flujo principal de la demo desde la carga del CV hasta la cita de entrevista. El backend coordina agentes especializados: Perfil para analizar el PDF, Matching para calcular la afinidad, Postulacion para guardar evidencia y Seguimiento para generar proximos pasos y enlace de calendario.

Los bloques alternos muestran controles importantes del sistema: rechazo de PDF invalido, fallback cuando Gemini no responde, bloqueo de postulaciones duplicadas y validacion de fechas al crear citas.

### Texto para el diagrama de actividades

El diagrama de actividades describe el recorrido del candidato y las decisiones del proceso. El usuario puede corregir su perfil, explorar recomendaciones, decidir si postularse y decidir si agenda cita. El sistema valida el PDF, los datos requeridos, la existencia de vacantes, duplicados de postulacion y consistencia de fechas.

Este flujo ayuda a demostrar que GraphHired no es solo una pantalla de resultados, sino un proceso completo con persistencia, evidencia, seguimiento y trazabilidad.

### Texto para el diagrama de contexto

El diagrama de contexto ubica a GraphHired como sistema central y muestra sus interacciones externas. El candidato aporta el CV y recibe recomendaciones explicables; Gemini aporta analisis de IA; Google Calendar recibe un enlace prellenado; y el dataset curado alimenta el modulo de vacantes sin scraping en vivo.

Tambien se incluye al Product Owner o jurados como interesados de la demo, quienes pueden revisar el flujo funcional y la trazabilidad de decisiones agenticas.

---

## 11. Advertencias y ajustes sugeridos al codigo

1. `CandidateProfile` es conceptual. Si el equipo quiere un diagrama completamente 1:1 con la base de datos, debe eliminarse o marcarse como embebido en `Candidate`.
2. `AuthService`, `CandidateService`, `ApplicationService` y `AppointmentService` no existen como clases. Para una arquitectura mas limpia se podria extraer logica de rutas a servicios en `backend/app/services`.
3. `CalendarLinkService` no existe como clase; la responsabilidad esta en `build_google_calendar_url()` dentro de `followup_agent.py`.
4. `GeminiClient` no existe como wrapper propio. El codigo usa `ChatGoogleGenerativeAI`, `GoogleGenerativeAIEmbeddings` y una llamada directa con `requests` en `_generate_content_direct`.
5. `PDFParser` no existe como clase propia. El parsing lo hace `PyPDF2.PdfReader` dentro de `cv_profile_graph.py`.
6. `match_results` no existe como tabla. Si se necesita trazabilidad historica de matches, conviene crear una tabla futura con `candidate_id`, `vacancy_id`, `score_breakdown`, `explanation` y `created_at`.
7. Las tablas `skills`, `candidate_skills` y `job_skills` no existen. En el MVP se usan JSONB por simplicidad.
8. La wiki debe evitar decir que hay OAuth o scraping, porque el codigo actual no lo implementa.

---

## 12. Archivos revisados como evidencia

- [`backend/app/models/entities.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/models/entities.py)
- [`backend/app/models/schemas.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/models/schemas.py)
- [`backend/app/api/routes/auth.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/auth.py)
- [`backend/app/api/routes/candidates.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/candidates.py)
- [`backend/app/api/routes/matching.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/matching.py)
- [`backend/app/api/routes/applications.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/applications.py)
- [`backend/app/api/routes/agents.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/api/routes/agents.py)
- [`backend/app/agents/cv_profile_graph.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/cv_profile_graph.py)
- [`backend/app/agents/profile_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/profile_agent.py)
- [`backend/app/agents/vacancy_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/vacancy_agent.py)
- [`backend/app/agents/matching_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/matching_agent.py)
- [`backend/app/agents/application_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/application_agent.py)
- [`backend/app/agents/followup_agent.py`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/app/agents/followup_agent.py)
- [`backend/init.sql`](https://github.com/ecastanos23/GraphHired/blob/sprint2/backend/init.sql)
- [`docker-compose.yml`](https://github.com/ecastanos23/GraphHired/blob/sprint2/docker-compose.yml)
- [`frontend/app/register/page.tsx`](https://github.com/ecastanos23/GraphHired/blob/sprint2/frontend/app/register/page.tsx)
- [`frontend/app/dashboard/page.tsx`](https://github.com/ecastanos23/GraphHired/blob/sprint2/frontend/app/dashboard/page.tsx)
- [`frontend/components/MatchCard.tsx`](https://github.com/ecastanos23/GraphHired/blob/sprint2/frontend/components/MatchCard.tsx)
- [`frontend/hooks/useApi.ts`](https://github.com/ecastanos23/GraphHired/blob/sprint2/frontend/hooks/useApi.ts)
