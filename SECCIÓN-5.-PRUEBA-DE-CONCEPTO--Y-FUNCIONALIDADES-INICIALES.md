[Prueba de concepto.mp4](https://eafit-my.sharepoint.com/:v:/g/personal/ecastanos_eafit_edu_co/IQAcKJ4w2vV2SLYEIfqR5JD3AfAZDUaqLRgDhVTM38Dk2qw?e=HELKt0)
### 5.1 Entradas (datos ingresados por el usuario o recibidos desde una fuente externa)

* **Acción:** En el Frontend (`localhost:3000`), crea un formulario simple con un `textarea` para el CV y campos para "Salario Esperado" y "Modalidad".
* **Validación Técnica:** Si el usuario deja el salario vacío, el botón de "Enviar" debe disparar la alerta y resaltar el campo en rojo.

---

### 5.2 Proceso (lógica, validaciones, reglas de negocio, consumo de API, almacenamiento, etc.)

En el Backend (`localhost:8001`), el endpoint `POST /candidates/upload_cv` debe orquestar lo siguiente:

* **Sanitización:** Limpiar el texto recibido para evitar inyecciones.
* **Agente de Perfil (LangGraph):** El primer nodo del grafo debe recibir el texto y simular la extracción.
* **Lógica:** Si el texto contiene la palabra "Python", el agente asigna automáticamente el tag `Developer`.
* **Persistencia:** Guardar el resultado en la tabla que creaste en `init.sql` usando SQLAlchemy o una consulta SQL directa.

---

### 5.3 Salida (resultado visible: pantalla, reporte, notificación, confirmación, respuesta del sistema)

> **Nota para la entrega:** Realice un video de aproximadamente 5 minutos donde explique el problema, la propuesta de solución y demuestre esta prueba de concepto.

* **Confirmación:** El Backend retorna un JSON con el `id` del registro creado.
* **Interfaz:** El Frontend recibe el éxito y muestra una notificación (Toast) indicando: *"Perfil procesado exitosamente por el Agente de Grafo"*.