### Documentación Oficial
* **FastAPI Framework:** Documentación sobre rutas asíncronas y validación de datos.
* **LangGraph & LangChain:** Guías de orquestación de agentes y persistencia de estados.
* **Docker Docs:** Mejores prácticas para la contenedorización de aplicaciones multi-servicio.
* **Next.js & Tailwind CSS:** Estándares de renderizado en el lado del servidor y diseño responsivo.

### Seguridad y Estándares
* **OWASP Top 10:** Guías para la sanitización de entradas y prevención de inyecciones en APIs.

---

## Declaración de Uso de IA Generativa

En cumplimiento con las políticas del curso, se declara el uso de herramientas de Inteligencia Artificial como asistentes de soporte técnico, diseño y documentación.

### A. Casos de Uso y Aplicación

La Inteligencia Artificial se aplicó en el proyecto GraphHired para resolver cuellos de botella específicos en el procesamiento de datos y la toma de decisiones. Los casos de uso principales son:

1. **Extracción Semántica de Perfiles (NLP):** Procesamiento de hojas de vida no estructuradas para identificar y normalizar entidades clave (habilidades, años de experiencia, roles). Esto elimina la necesidad de formularios extensos.
2. **Orquestación de Flujos (LangGraph):** Diseño de un grafo de estado donde los agentes evalúan autónomamente si un perfil está completo, decidiendo si aprueban el perfil o si necesitan inferir datos faltantes (ej. asignar el tag `Developer` si detectan "Python").
3. **Búsqueda y Matching Vectorial (pgvector):** Generación de *embeddings* a partir de los perfiles y requisitos de las vacantes para calcular la similitud matemática (distancia semántica) entre ellos, superando la búsqueda tradicional por palabras clave.
4. **Explicabilidad (Generación de Texto):** Creación de justificaciones en lenguaje natural que le explican al candidato exactamente por qué tiene un porcentaje de *match* alto o bajo con una vacante, garantizando transparencia.

### B. Prompts Ejemplificados (Muestra de interacción)
Para el desarrollo del proyecto se utilizaron prompts estructurados, tales como:

> "Actúa como un Arquitecto de Software y genera un archivo `docker-compose` para un proyecto con FastAPI y PostgreSQL que incluya la extensión pgvector."

> "Explícame la diferencia entre 3 plataformas de empleo actuales que usen IA para matching y por qué GraphHired sería una propuesta innovadora frente a ellas."

> "Optimiza este prompt de sistema para que el Agente de Perfil consuma menos tokens sin perder precisión en la extracción de habilidades."

### C. Criterios de Ingeniería y Sostenibilidad Apoyados por IA
La IA ayudó a identificar decisiones técnicas clave para la sostenibilidad:

* **Eficiencia Energética:** Optimización de prompts para reducir el procesamiento en los servidores de LLM.
* **Mantenibilidad:** Implementación de Clean Architecture sugerida para separar la lógica de agentes de la interfaz de usuario.