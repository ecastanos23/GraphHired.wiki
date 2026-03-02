### 1.1 Descripción del problema y su solución (software)

El problema principal radica en que, al momento de completar los formularios para las vacantes, los usuarios omiten información crítica. Esto genera perfiles incompletos y falta de datos para recomendaciones precisas, lo que deriva en un "matching" ineficiente y procesos de selección lentos y repetitivos.

Para resolver esto, GraphHired implementará un sistema de agentes inteligentes que permite una división correcta de responsabilidades. Al automatizar procesos clave, estos agentes logran que los aspirantes proporcionen mejor su información, haciendo que el filtrado y el resto del flujo de postulación sean mucho más eficientes.

Para llevar esto a cabo, el equipo ha definido el siguiente stack tecnológico:

* **Lógica y Orquestación:** El núcleo del sistema se desarrollará en Python, utilizando LangGraph para la gestión del flujo de los agentes y FastAPI para la creación de una API robusta y veloz.
* **Inteligencia Artificial:** Se emplearán modelos de lenguaje de última generación como OpenAI (GPT-4o) o Gemini, encargados de procesar el lenguaje natural y asistir al usuario en el completado de su perfil.
* **Interfaz de Usuario:** Para una experiencia fluida y moderna, se utilizará React bajo el framework Next.js, estilizado con Tailwind CSS.
* **Gestión de Datos:** La persistencia de la información se manejará en PostgreSQL, incorporando la extensión pgvector para realizar búsquedas semánticas eficientes entre candidatos y vacantes.
* **Infraestructura:** Todo el entorno será desplegado mediante Docker, garantizando la consistencia y escalabilidad del sistema de agentes en cualquier servidor.

---

### 1.2 Personas y roles del proyecto

| Persona | Nombre | Descripción del Rol |
| :--- | :--- | :--- |
| Scrum Master | Elizabeth Suescún | Se encarga de dirigir y de asegurarse del correcto trabajo en equipo, también se encarga de medir las metas. |
| Product Owner | Magneto | Se encarga de darle el valor al producto (el "por qué") y representa la visión del cliente. |
| Líder Técnico | Santiago Manco y Santiago Sabogal | Se encarga de la calidad del producto, el validar el correcto uso de las tecnologías. |
| Integrante 1 equipo | Julián Jiménez | Se encarga del desarrollo del programa, diseño de interacción y story mapping. |
| Integrante 2 equipo | Miguel Marín | Se encarga del desarrollo del programa, estabilización del ambiente e investigación de antecedentes. |
| Integrante 3 equipo | Emmanuel Castaño | Se encarga del desarrollo y la lógica del programa, también se encarga de realizar el backlog. |
| Integrante 4 equipo | Jerónimo Contreras | Se encarga del desarrollo del programa, la documentación y el apoyo en cada área requerida. |

### 1.3 Público objetivo y contexto
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/170efd74-7fcd-4e20-b670-188b6849de2c" />

### 1.4 Descripción del proceso de interacción
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/0148a622-914a-4b6b-b1f1-8dfdf6b27051" />
* **Escenarios De uso **
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/7e4ed490-59cd-4b7b-8b80-643b2aca9e23" />
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/1a4aab6d-a72c-4f93-80de-4e2971bc3783" />
<img width="1322"  alt="image" src="https://github.com/user-attachments/assets/57c7b149-e62e-49ab-bad4-96319ff907db" />
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/1023d90c-5598-4e2c-9f8c-c70023e1deb0" />
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/f12d8329-ae28-4356-8456-2ee004ec0711" />
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/ded3e715-802d-455e-af38-06e3bb773f21" />
<img width="1322"  alt="image" src="https://github.com/user-attachments/assets/97796a23-878c-4079-908f-fadf2d81cac0" />




