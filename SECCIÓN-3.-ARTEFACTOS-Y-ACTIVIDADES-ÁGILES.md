### 3.1 Ceremonias Ágiles

1. **Sprint Planning (Planeación del Sprint):**
   * **Qué hacen:** Al inicio de cada ciclo (por ejemplo, cada semana), el equipo se reúne para decidir qué "agente" o qué parte de la interfaz van a construir.

2. **Weekly Stand-up (Reunión Diaria):**
   * **Qué hacen:** Una reunión de aproximadamente 15 minutos (puede ser por WhatsApp o Discord) para mantener la correcta comunicación entre los integrantes y ver si alguno necesita apoyo en su área.

3. **Sprint Review (Demostración):**
   * **Qué hacen:** Al final del sprint, se presenta lo que se construye.

4. **Sprint Retrospective (Retrospectiva):**
   * **Qué hacen:** Una charla honesta sobre cómo trabajó el equipo.

---
### 3.2 Visioning: GraphHired

## Vision

### ¿Cuál es la motivación para crear el producto?
La motivación principal nace de la frustración sistémica en el mercado laboral actual: el candidato es un sujeto pasivo que debe invertir horas en tareas repetitivas (llenar formularios, buscar vacantes y redactar cartas). Queremos invertir esa carga mediante GraphHired, convirtiendo al sistema en un representante proactivo que trabaje 24/7 para el usuario. El objetivo es que la tecnología (IA agéntica) elimine la "fricción operativa" y permita que el talento se encuentre con la oportunidad de forma orgánica.

### ¿Qué cambio positivo traería el producto?
GraphHired busca humanizar la búsqueda de empleo a través de la automatización. El cambio positivo es doble:
* **Para el candidato:** Reducción del agotamiento mental (*job-search burnout*) y aumento de la confianza mediante una "explicabilidad" real del match.
* **Para el mercado:** Una base de datos de perfiles siempre estructurada y actualizada semánticamente, lo que eleva la calidad de las contrataciones y reduce los tiempos de vacancia.

---

## Target Group

### ¿Quiénes son los usuarios objetivo?
* **Usuarios finales:** Candidatos (especialmente perfiles técnicos y estudiantes de EAFIT) que buscan eficiencia y proactividad en su carrera profesional. Son usuarios que valoran su tiempo y prefieren delegar la gestión operativa en un asistente inteligente.
* **Clientes (Stakeholders):** Magneto 365, como plataforma que busca optimizar su tasa de aplicaciones exitosas, y empresas reclutadoras que requieren candidatos cuyo perfil y expectativas hayan sido validados y refinados por agentes antes de la primera entrevista.

---

## Needs

### ¿Qué problema resuelve el producto?
Resuelve el problema del "Perfil Fantasma" (perfiles incompletos o desactualizados) y la "Ceguera de Aplicación". Actualmente, muchos candidatos aplican a vacantes donde no tienen oportunidad de éxito o ignoran vacantes ideales por falta de tiempo para leer descripciones. GraphHired soluciona la desconexión semántica entre lo que un candidato sabe hacer y lo que una empresa realmente necesita.

### ¿Qué beneficios trae?
* **Automatización inteligente:** El Agente de Perfil estructura los datos del CV sin intervención manual.
* **Matching defendible:** El usuario recibe un porcentaje de coincidencia con una justificación clara basada en su realidad técnica y salarial.
* **Postulación proactiva:** El sistema no solo recomienda, sino que puede ejecutar la acción de postular, asegurando que el candidato nunca pierda una oportunidad por falta de tiempo.
* **Trazabilidad:** Un tablero de control (Kanban) que centraliza el estado de todas las aplicaciones de forma visual y organizada.

---

## Product

### ¿Qué es GraphHired?
GraphHired es un Manager de Perfil Agéntico diseñado para la plataforma Magneto 365. Su objetivo es transformar el modelo tradicional de búsqueda de empleo —donde el candidato es un sujeto pasivo que debe buscar, filtrar y aplicar manualmente— en un modelo proactivo. 

El sistema funciona como un "Representante de Talento" digital. El usuario solo entrega su hoja de vida y sus expectativas; a partir de ahí, una red de agentes inteligentes se encarga de estructurar su perfil, encontrar las vacantes con mayor probabilidad de éxito y gestionar el proceso de postulación y seguimiento de forma autónoma.

### ¿Qué lo hace destacar? (Propuesta de Valor)
Lo que separa a GraphHired de un portal de empleo convencional son tres pilares disruptivos:
1. **Arquitectura Agéntica (LangGraph):** A diferencia de los algoritmos lineales, GraphHired utiliza grafos de estado. Esto significa que el sistema puede "razonar", volver atrás si falta información y coordinar diferentes agentes (Perfil, Vacantes, Postulación) que colaboran entre sí.
2. **Eliminación de la Fricción (Zero-Entry):** Gracias al procesamiento de lenguaje natural (NLP), el candidato no tiene que llenar formularios de 50 campos. El Agente de Perfil extrae la semántica del CV y la normaliza automáticamente.
3. **Recomendación Defendible:** No es una "caja negra". El sistema destaca porque explica al candidato por qué una vacante es ideal para él (ej. *"Tienes el 90% de match porque tu experiencia en Python compensa la falta de certificación en AWS"*), generando confianza y transparencia.

### Validación de Factibilidad Técnica
Es totalmente posible desarrollar GraphHired con el stack que hemos estabilizado. Aquí la justificación técnica dividida por capas:

* **A. Procesamiento Semántico (IA y Agentes):** * *Factibilidad:* El uso de LangGraph permite manejar la complejidad de los agentes sin que el código se vuelva inmanejable. La tecnología de modelos de lenguaje actuales (como GPT-4o o Claude) es lo suficientemente madura para extraer entidades de un PDF y realizar razonamientos lógicos sobre requisitos de vacantes.
* **B. Matching de Alta Precisión (Búsqueda Vectorial):** * *Factibilidad:* Al integrar pgvector en PostgreSQL, resolvemos el problema del "matching" de forma matemática y eficiente. No comparamos palabras clave (que es limitado), sino "conceptos" mediante vectores. Esto es técnicamente viable y altamente performante para un MVP de 20+ vacantes.
* **C. Infraestructura y Escalabilidad:** * *Factibilidad:* FastAPI (Backend) gestiona peticiones asíncronas, lo cual es vital para no bloquear la aplicación mientras los agentes de IA procesan información pesada. Next.js (Frontend) permite una interfaz reactiva que responde en tiempo real a los cambios de estado del grafo.
  * *Aislamiento:* El uso de Docker garantiza que la base de datos, el backend y el frontend se comuniquen perfectamente en cualquier entorno, eliminando riesgos de compatibilidad.

---

## Business Goals

### ¿Cómo va a beneficiar el producto a los usuarios?
GraphHired transforma la experiencia de búsqueda de empleo al convertir al candidato en un "director de orquesta" en lugar de un operario manual. Los beneficios principales son:
* **Autonomía y Ahorro de Tiempo:** El sistema automatiza el 90% de las tareas repetitivas como el llenado de formularios y la redacción de cartas de presentación.
* **Reducción de la Fatiga de Decisión:** Mediante el Scoring Semántico, el usuario solo se enfoca en las vacantes donde realmente tiene una alta probabilidad de éxito.
* **Empoderamiento Informativo:** El beneficio de la Explicabilidad permite al usuario entender sus brechas técnicas y cómo cerrarlas para mejorar su perfil.
* **Trazabilidad Profesional:** Centraliza todo el proceso en un tablero Kanban, eliminando la incertidumbre sobre el estado de las aplicaciones.

### Goal Definition (SMART)

| Categoría | Pregunta Guía |
| :--- | :--- |
| **Específico (Specific)** | **¿Qué se quiere lograr?**<br><br>Desarrollar un MVP funcional de una arquitectura agéntica que automatice el perfilamiento y matching de candidatos para Magneto 365. |
| **Medible (Measurable)** | **¿Cómo se sabrá cuándo se haya alcanzado el objetivo?**<br><br>El sistema debe procesar exitosamente un CV, extraer 5+ habilidades clave y realizar un match semántico contra un dataset de 20 vacantes reales. |
| **Alcanzable (Attainable)** | **¿Cómo se puede alcanzar el objetivo?**<br><br>Utilizando un stack de **FastAPI** para el backend, **LangGraph** para la lógica agéntica y **PostgreSQL** con **pgvector** para la persistencia y búsqueda vectorial. |
| **Relevante (Relevant)** | **¿El objetivo satisfará las necesidades a corto y largo plazo?**<br><br>Sí, resuelve la fricción de registro en Magneto (corto plazo) y crea una infraestructura de IA escalable para futuros agentes de entrevista (largo plazo). |
| **Temporal (Timely)** | **¿Cuándo se alcanzará el objetivo?**<br><br>La estabilización del ambiente y la **Prueba de Concepto (PoC)** deben estar finalizadas al cierre del **Sprint 1**. |

---

## User Story Mapping:

| NIVEL / FLUJO | REGISTRO | INICIO DE SESIÓN | DASHBOARD | GESTIÓN DE SOLICITUDES | CONFIRMACIÓN |
|---------------|----------|-----------------|------------|------------------------|--------------|
| **User Activity** | Crear cuenta | Autenticarse | Navegar sistema | Crear / Registrar información | Ver resultado |
| **User Tasks** | - Ingresar datos<br>- Validar información<br>- Crear contraseña | - Ingresar correo<br>- Ingresar contraseña<br>- Validar credenciales | - Visualizar menú<br>- Seleccionar opción | - Completar formulario<br>- Guardar datos<br>- Enviar solicitud | - Mostrar mensaje éxito<br>- Redirigir al dashboard |
| **Release 1 (MVP)** | Registro básico | Login básico | Dashboard simple | Crear solicitud básica | Confirmación simple |
| **Release 2** | Validación avanzada | Recuperar contraseña | Filtros y búsqueda | Editar solicitudes | Historial de operaciones |
| **Release 3** | Verificación por correo | Autenticación 2FA | Panel personalizado | Adjuntar archivos | Notificaciones automáticas |


---
### 3.3 Backlog
> *(Revisar Backlog en el repositorio)*
---

### 3.4 Sprint Backlog
> *(Revisar Issues en el repositorio)*

