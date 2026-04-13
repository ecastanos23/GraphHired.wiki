# ENTREGA 2: ARQUITECTURA DEL SISTEMA - GRAPHHIRED

## SECCIÓN 1: CONO DE LA INCERTIDUMBRE

### 1.1 Template Historias de Usuario


#### **Features**

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f45eb00-563e-43be-aa79-40c72af957b9" alt="image" width="900">
</p>

#### **Features Analysis**

<p align="center">
  <img src="https://github.com/user-attachments/assets/a0d04d3a-c091-4089-a23d-c018f5bc5732" alt="image" width="950">
</p>


### 1.2 Cono de la Incertidumbre

<p align="center">
  <img src="https://github.com/user-attachments/assets/28371793-c2cf-4bda-b2d0-41ce17d4fd34" alt="image" width="900">
</p>

#### **Análisis del Cono de Incertidumbre**

El presente gráfico representa la variabilidad del esfuerzo necesario para completar los **34 Story Points (SP)** definidos en el backlog, considerando una velocidad de **5 SP/Sprint** y los riesgos técnicos inherentes al stack tecnológico (FastAPI, LangGraph y pgvector).

**1. Proyección de Escenarios (Sprints)**
El modelo matemático proyecta tres posibles fechas de finalización:
* **Escenario Optimista (10 Sprints):** Finalización temprana si la integración de la IA no presenta bloqueos técnicos mayores.
* **Escenario Probable (11 Sprints):** Fecha objetivo realista basada en el ritmo de desarrollo estimado del equipo.
* **Escenario Pesimista (12 Sprints):** Margen de maniobra ante la complejidad técnica de la **HU 05 (Scoring Semántico)**.

**2. Puntos Clave del Análisis**
* **Inversión en Arquitectura:** Los primeros **2 Sprints (Technical Items)** muestran un avance plano en la entrega de puntos. Esto refleja el tiempo dedicado a la configuración sólida de infraestructura, lo cual mitiga el riesgo de deuda técnica y errores estructurales en etapas avanzadas.
* **Gestión de la Incertidumbre:** Existe una varianza de **2 Sprints (aprox. 18%)** entre el mejor y el peor caso. Esta brecha está concentrada en el motor de match semántico, identificado como el componente de mayor incertidumbre del MVP.
* **Convergencia:** Se proyecta que, una vez superada la fase de integración de los agentes de IA, las líneas del cono converjan hacia el escenario probable, eliminando la desviación actual.

**3. Conclusión de Viabilidad**
El proyecto es **viable** dentro de los plazos establecidos. La visibilidad de estos tres escenarios permite gestionar las expectativas de los *stakeholders* y asegura que el equipo cuenta con un margen de riesgo controlado para las funcionalidades más complejas de la arquitectura.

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

### **3.1. Inconvenientes Presentados durante el Sprint 1**
Durante la ejecución de este ciclo, el equipo enfrentó tres retos técnicos principales que afectaron la velocidad temporalmente:
* **Sincronización de Volúmenes en Docker (Windows/WSL2):** El servidor de desarrollo de Next.js (Frontend) presentó caídas constantes por problemas de lectura de archivos (*Turbopack polling*) al ejecutarse dentro del contenedor.
* **Incompatibilidad de Drivers de Base de Datos:** Se presentó un error 500 en el Backend debido a que SQLAlchemy estaba recibiendo parámetros de SQLite (`check_same_thread`) en una conexión configurada para PostgreSQL.
* **Limitaciones de Proveedor de IA:** La integración inicial con OpenAI/LlamaIndex generó bloqueos por restricciones de la API Key, obligando a pivotar la arquitectura de embeddings hacia **Gemini** de forma reactiva.

### **3.2. Listado de Acciones de Mejora (Action Items)**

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
* **[Captura de pantalla de la herramienta de Planning Poker mostrando estimaciones de estos issues]**

**B. Dailies / Weeklies del Equipo**
Sincronizaciones periódicas para revisar el cumplimiento del Definition of Done (DoD), con un enfoque fuerte en los requisitos no funcionales (seguridad y arquitectura).
* **[Captura de pantalla de la reunión del equipo o hilo de chat resolviendo tareas técnicas]**

**C. Sincronización con PO y Líder Técnico (Monitor Asignado)**
Validaciones sobre el modelo de agentes y las decisiones de Clean Architecture para asegurar que cumplen con las expectativas técnicas de la entrega.
* **[Captura de pantalla del feedback recibido por el Monitor o Líder Técnico]**

---

### 4.3. Trazabilidad en GitHub Projects

El progreso del Sprint se gestiona íntegramente en GitHub. El estado actual refleja la finalización exitosa de las historias clave del Sprint 1, cerrando los Issues correspondientes a los módulos de Perfil, Matching y Experiencia.

* **Enlace al Backlog de Issues Cerrados:** [https://github.com/ecastanos23/GraphHired/issues?q=is%3Aissue+state%3Aclosed](https://github.com/ecastanos23/GraphHired/issues?q=is%3Aissue+state%3Aclosed)

**Estado del Tablero de Proyecto (Sprint 1 Completado):**
<img width="2542" alt="image" src="https://github.com/user-attachments/assets/218d477d-d3f4-4404-bbfe-151bda912d35" />

---

## SECCIÓN 5: ASPECTOS ESTRUCTURALES Y ARQUITECTÓNICOS

### 5.1 Diagrama de Clases de Diseño

<img width="1037" alt="image" src="https://github.com/user-attachments/assets/997b9c74-936e-44c1-b8d6-84424f4e81c7" />

### 5.2 Diagrama de Entidad - Relación

<img width="908" alt="image" src="https://github.com/user-attachments/assets/fb92ef6e-c735-4828-b43e-8bc7b53beac3" />

### 5.3 Diagrama de Componentes y Diagrama Despligue
<img width="698" alt="image" src="https://github.com/user-attachments/assets/2df03ad2-7299-4364-b824-e1c0cd847554" />
<img width="428" alt="image" src="https://github.com/user-attachments/assets/1fad8b62-7112-4de7-9333-283a8acf5472" />

### 5.4 Estilos Arquitectónicos Usados 

| Característica | Definición y Justificación Técnica |
| :--- | :--- |
| **Tipo Aplicación** | **Web (Responsive / Mobile First)** |
| **Estilo Arquitectónico** | **1. Client/Server (Implementación):**<br>• *Justificación:* Separa físicamente la capa de presentación (UI) de la lógica de procesamiento intensivo (generación de embeddings y matching).<br>• *Implicaciones:* Permite escalar el servidor backend de manera independiente si el procesamiento de IA requiere más recursos, manteniendo el cliente ligero.<br><br>**2. Layered - Arquitectura Limpia (Estructura):**<br>• *Justificación:* El backend aísla las responsabilidades en capas distintas: Rutas (API), Servicios (Lógica de negocio/IA) y Repositorios (Persistencia).<br>• *Implicaciones:* Alta mantenibilidad. Permite reemplazar componentes externos (como se evidenció al cambiar el proveedor de embeddings a Gemini) sin alterar el resto del sistema. |
| **Lenguaje programación** | • **Python:** Para el backend, manejo de lógica asíncrona y procesamiento de IA.<br>• **TypeScript / JavaScript:** Para la reactividad y construcción de interfaces en el frontend.<br>• **SQL:** Para la gestión de datos relacionales y consultas de similitud (vectores). |
| **Aspectos técnicos** | • **Base de Datos Relacional y Vectorial:** Uso de PostgreSQL con la extensión `pgvector` para persistir datos tradicionales y arreglos matemáticos de 1536 dimensiones.<br>• **Contenerización y Redes:** Orquestación con Docker Compose, aislando servicios en redes privadas y exponiendo solo los puertos estrictamente necesarios (3000 y 8000).<br>• **Procesamiento Asíncrono:** Delegación de la comunicación con APIs de terceros (Gemini) a tareas en segundo plano para evitar el bloqueo del *Event Loop* del servidor. |
| **Frameworks** | • **FastAPI:** Framework principal para la construcción robusta y asíncrona de la API REST.<br>• **Next.js y React:** Frameworks para el renderizado del lado del servidor (SSR) y la creación de la interfaz de usuario.<br>• **SQLAlchemy:** ORM (Object-Relational Mapping) para la interacción segura con la base de datos.<br>• **TailwindCSS:** Para la estilización ágil y responsiva del frontend. |

---

## SECCIÓN 6: AVANCES EN FUNCIONALIDAD Y DEMOSTRACIÓN

### 6.1. Repositorio de Código y Evidencias de Funcionalidad

El desarrollo actual representa aproximadamente el 50% del producto final (MVP Core), habiendo consolidado la infraestructura, la base de datos vectorial y las operaciones base de gestión de perfiles e inteligencia artificial.

* **Repositorio de Código (GitHub):** [https://github.com/ecastanos23/GraphHired/tree/sprint1](https://github.com/ecastanos23/GraphHired/tree/sprint1) *(Rama del Sprint con el código funcional).*

**Capturas de Pantalla (Evidencias):**
El usuario inicia en la pantalla principal de GraphHired, donde identifica la propuesta de valor del sistema y las opciones principales para comenzar el flujo de uso.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d34f64f2-09d6-4be9-8d0c-6a3609466b86" alt="image" width="900">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2ed5b7ec-af08-4f70-876e-bb3b44523f66" alt="image" width="900">
</p>

## Registro del perfil y carga de hoja de vida

Luego, el usuario accede al formulario de registro, donde diligencia la información básica del perfil, como nombre, correo, contenido del CV, ubicación, modalidad y aspiración salarial.

<p align="center">
  <img src="https://github.com/user-attachments/assets/98cd97cd-fb72-4b5e-a97c-25350ed71d6c" alt="image" width="900">
</p>

Este paso permite al sistema recopilar la información necesaria para construir el perfil del candidato y usarla en el proceso de recomendación.

## Validación de campos

Si el usuario intenta enviar el formulario sin completar los campos requeridos, la interfaz muestra mensajes de validación indicando qué información debe corregirse o completarse.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a7f59c27-2185-4ba5-bbcf-dd171c5c7a47" alt="image" width="420">
</p>

Esto asegura que el sistema reciba información mínima y consistente antes de continuar.

## Confirmación del registro

Cuando el formulario se envía correctamente, el sistema confirma que el perfil fue registrado de forma exitosa.

<p align="center">
  <img src="https://github.com/user-attachments/assets/162b5b98-991d-4032-b05c-b48b58065210" alt="image" width="460">
</p>

## Acceso al dashboard

Después del registro, el usuario accede al dashboard, donde puede consultar la información del candidato y los resultados generados por el sistema.

<p align="center">
  <img src="https://github.com/user-attachments/assets/688e0c5d-d6ff-4689-8f9a-26f9143ee773" alt="image" width="1000">
</p>

En esta vista se centraliza la interacción con las vacantes recomendadas y las acciones disponibles.

## Visualización de vacantes recomendadas

Una vez seleccionado el perfil, el sistema muestra una lista de vacantes recomendadas. Cada vacante se presenta en una tarjeta con información relevante como cargo, empresa, modalidad, salario y porcentaje de coincidencia.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2b7c0ea1-669a-41ca-967a-d6aa8bf22b00" alt="image" width="1000">
</p>

Este componente permite al usuario comparar oportunidades y priorizar las que mejor se ajustan a su perfil.

## Visualización del porcentaje de coincidencia

Cada vacante incluye un porcentaje de *match*, el cual indica el nivel de compatibilidad entre el perfil del candidato y los requisitos del cargo.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b11de57d-42ad-4c26-841d-537deb3d7dd3" alt="image" width="380">
</p>

Este valor ayuda al usuario a interpretar mejor las recomendaciones entregadas por el sistema.

## Simulación de postulación

Cuando el usuario identifica una vacante de interés, puede realizar la acción de postularse mediante el botón correspondiente. El sistema registra la operación y muestra una confirmación visual.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c46b0c5c-5491-4068-abdf-69447df99c61" alt="image" width="1000">
</p>

Con este paso se evidencia que la solución no solo recomienda vacantes, sino que también permite ejecutar una acción concreta dentro del flujo del MVP.

## Prueba de concepto técnica

Adicionalmente, la solución incluye una prueba de concepto técnica que permite evidenciar la integración entre frontend, backend y persistencia de datos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4d3fbbfd-f140-4fef-a8c9-38cf91f54f3f" alt="image" width="950">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ce0d36aa-ad46-4041-84dc-0d30fe1820ba" alt="image" width="500">
</p>

Esta funcionalidad sirve como soporte adicional para demostrar el funcionamiento integral de la arquitectura implementada.

## Resumen del flujo

En términos generales, el usuario sigue este recorrido:

1. Ingresa a la plataforma.
2. Registra su perfil y carga su información.
3. Corrige posibles errores de validación.
4. Confirma el registro exitoso.
5. Accede al dashboard.
6. Consulta vacantes recomendadas.
7. Revisa el porcentaje de coincidencia.
8. Simula una postulación.

Este flujo demuestra que GraphHired cuenta con formularios, validaciones, listas de resultados y acciones funcionales alineadas con el objetivo del proyecto.

---

### 6.2. Justificación de la Implementación de la Arquitectura

La arquitectura propuesta (**Client/Server** y **Clean Architecture / Layered**) se materializó aislando las responsabilidades a nivel físico y lógico:

1.  **Aislamiento Físico (Client/Server):** Se implementó mediante Docker Compose. El **Frontend** (Next.js) corre en su propio contenedor exponiendo el puerto 3000, actuando exclusivamente como capa de presentación. El **Backend** (FastAPI) corre en el puerto 8000, manejando el procesamiento intensivo y la comunicación con la API de Gemini para la generación de vectores, garantizando que una alta carga en la IA no degrade la experiencia de usuario.
2.  **Arquitectura Limpia (Layered - Backend):** Dentro del backend, el código no está acoplado. La capa de `api/routes` solo recibe peticiones HTTP; la capa `services/` maneja la lógica de negocio (ej. `embedding_service.py` se comunica con Google Gemini); y la capa `models` y `core` se encarga exclusivamente de la persistencia en PostgreSQL con la extensión `pgvector`. Esto nos permitió pivotar de OpenAI a Gemini sin tener que reescribir los endpoints ni las consultas a base de datos.

---

### 6.3. Árbol de Directorios del Proyecto

La estructura de carpetas refleja directamente el estilo arquitectónico de microservicios y separación de capas:

```text
GraphHired/
├── docker-compose.yml           # Orquestación de infraestructura (Vista Física)
├── frontend/                    # Capa de Presentación (Client)
│   ├── src/
│   │   ├── app/                 # Rutas de Next.js (Dashboard, Formularios)
│   │   ├── components/          # Componentes de UI reutilizables (TailwindCSS)
│   │   └── lib/                 # Clientes HTTP para consumir la API
│   ├── package.json
│   └── Dockerfile
└── backend/                     # Capa de Lógica y Datos (Server)
    ├── app/
    │   ├── api/                 # Capa de Presentación del API
    │   │   └── routes/          # Endpoints (ej. candidates.py)
    │   ├── core/                # Configuración global y conexión a DB (database.py)
    │   ├── models/              # Modelos de SQLAlchemy (entities.py)
    │   └── services/            # Lógica de negocio e IA (embedding_service.py)
    ├── requirements.txt
    ├── main.py                  # Punto de entrada de FastAPI
    └── Dockerfile
```

---

### 8.0 Conclusión

En esta segunda entrega se logró consolidar una propuesta funcional y técnicamente coherente para **GraphHired**, integrando avances tanto en la definición arquitectónica como en la implementación inicial del sistema. A lo largo del desarrollo se aterrizó la idea del proyecto en una solución más concreta, evidenciando la relación entre la estructura técnica elegida, los componentes desarrollados y la experiencia de usuario planteada en la demo.

Asimismo, la entrega permitió validar que la solución no se limita a una propuesta conceptual, sino que ya cuenta con una base implementada capaz de soportar flujos reales de interacción, como el registro del perfil, la captura de información del candidato, la visualización de vacantes recomendadas y la simulación de postulación. Esto demuestra que el proyecto avanza de manera alineada con los objetivos del reto, combinando criterios de arquitectura, organización del código, interfaz y trazabilidad funcional.

Finalmente, esta entrega también deja una base sólida para las siguientes iteraciones, ya que permitió identificar mejoras, ajustar la documentación a lo realmente implementado y fortalecer la coherencia entre diseño, desarrollo y evidencia visual del sistema. En conjunto, los resultados obtenidos reflejan un progreso significativo del equipo y una evolución clara hacia un MVP más robusto, entendible y demostrable.

---

### 8.0 REFERENCIAS Y FUENTES

### Documentación Oficial
* **FastAPI Framework:** Referencias oficiales sobre manejo de rutas asíncronas y validación de información.
* **LangGraph & LangChain:** Documentación orientada a la orquestación de agentes y al manejo de estados persistentes.
* **Docker Docs:** Guías y recomendaciones para la contenedorización de aplicaciones compuestas por varios servicios.
* **Next.js & Tailwind CSS:** Documentación sobre renderizado del lado del servidor y construcción de interfaces responsivas.

### Seguridad y Estándares
* **OWASP Top 10:** Referente utilizado para la sanitización de entradas y la mitigación de riesgos de inyección en APIs.

---

## Declaración de Uso de IA Generativa

En concordancia con las políticas del curso, se declara que se utilizaron herramientas de Inteligencia Artificial como apoyo en tareas de soporte técnico, diseño y documentación.

### A. Casos de Uso y Aplicación

La Inteligencia Artificial fue empleada en GraphHired para apoyar la solución de cuellos de botella concretos relacionados con el procesamiento de información y la toma de decisiones. Los principales casos de uso fueron los siguientes:

1. **Extracción semántica de perfiles (NLP):** Procesamiento de hojas de vida no estructuradas para detectar y normalizar entidades relevantes, como habilidades, años de experiencia y roles. Esto reduce la dependencia de formularios extensos.
2. **Orquestación de flujos (LangGraph):** Definición de un grafo de estados en el cual los agentes determinan de manera autónoma si un perfil está completo, decidiendo si puede aprobarse o si es necesario inferir información faltante (por ejemplo, asignar la etiqueta `Developer` al detectar “Python”).
3. **Búsqueda y matching vectorial (pgvector):** Generación de *embeddings* a partir de perfiles y requisitos de vacantes para medir la similitud semántica entre ambos, superando la búsqueda basada únicamente en palabras clave.
4. **Explicabilidad (generación de texto):** Producción de justificaciones en lenguaje natural que permiten explicarle al candidato por qué su porcentaje de *match* con una vacante es alto o bajo, aportando transparencia al proceso.

### B. Prompts ejemplificados (muestra de interacción)

Durante el desarrollo del proyecto se utilizaron prompts estructurados como los siguientes:

> "Actúa como un Arquitecto de Software y genera un archivo `docker-compose` para un proyecto con FastAPI y PostgreSQL que incluya la extensión pgvector."

> "Explícame la diferencia entre 3 plataformas de empleo actuales que usen IA para matching y por qué GraphHired sería una propuesta innovadora frente a ellas."

> "Optimiza este prompt de sistema para que el Agente de Perfil consuma menos tokens sin perder precisión en la extracción de habilidades."

### C. Criterios de ingeniería y sostenibilidad apoyados por IA

La IA también sirvió de apoyo para identificar decisiones técnicas relevantes en términos de sostenibilidad:

* **Eficiencia energética:** Ajuste y optimización de prompts para disminuir el procesamiento requerido en servidores de modelos de lenguaje.
* **Mantenibilidad:** Sugerencia de una aproximación basada en Clean Architecture para separar la lógica de los agentes de la interfaz de usuario.