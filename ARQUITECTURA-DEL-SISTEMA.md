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

### 3.1 Métricas
- Velocidad del equipo
- Completitud de objetivos

### 3.2 Impedimentos identificados
[Detalles]

---

## SECCIÓN 4: PLANIFICACIÓN SPRINT ACTUAL

### 4.1 Objetivos del sprint
- [Objetivo 1]
- [Objetivo 2]
- [Objetivo 3]

### 4.2 Backlog estimado
[User stories con puntos]

---

## SECCIÓN 5: ASPECTOS ESTRUCTURALES Y ARQUITECTÓNICOS

### 5.1 Diagrama de arquitectura
<img width="2068" height="1045" alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/ee1b27ef-cddf-4b30-b16c-b634ce331374" />


### 5.2 Componentes principales
- Backend: [Detalles]
- Frontend: [Detalles]
- Base de datos: [Detalles]

### 5.3 Decisiones arquitectónicas
[Justificaciones técnicas]

---

## SECCIÓN 6: AVANCES EN FUNCIONALIDAD Y DEMOSTRACIÓN

### 6.1 Features completadas
- [Feature 1] ✅
- [Feature 2] ✅

### 6.2 Demostración
[Video o GIF de funcionamiento]

### 6.3 Estado del producto
[Funcionalidades actuales y próximos pasos]