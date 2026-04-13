# Sección 6. Demo de interacción con la solución

Esta sección muestra, paso a paso, cómo un usuario interactúa con **GraphHired**, desde el ingreso a la plataforma hasta la consulta de vacantes y la simulación de postulación.

## 6.1. Ingreso a la solución

El usuario inicia en la pantalla principal de GraphHired, donde identifica la propuesta de valor del sistema y las opciones principales para comenzar el flujo de uso.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d34f64f2-09d6-4be9-8d0c-6a3609466b86" alt="image" width="900">
</p>
<img width="1341" height="734" alt="image" src="https://github.com/user-attachments/assets/2ed5b7ec-af08-4f70-876e-bb3b44523f66" />

## 6.2. Registro del perfil y carga de hoja de vida

Luego, el usuario accede al formulario de registro, donde diligencia la información básica del perfil, como nombre, correo, contenido del CV, ubicación, modalidad y aspiración salarial.

<img width="1600" height="755" alt="image" src="https://github.com/user-attachments/assets/98cd97cd-fb72-4b5e-a97c-25350ed71d6c" />

Este paso permite al sistema recopilar la información necesaria para construir el perfil del candidato y usarla en el proceso de recomendación.

## 6.3. Validación de campos

Si el usuario intenta enviar el formulario sin completar los campos requeridos, la interfaz muestra mensajes de validación indicando qué información debe corregirse o completarse.

<img width="522" height="645" alt="image" src="https://github.com/user-attachments/assets/a7f59c27-2185-4ba5-bbcf-dd171c5c7a47" />

Esto asegura que el sistema reciba información mínima y consistente antes de continuar.

## 6.4. Confirmación del registro

Cuando el formulario se envía correctamente, el sistema confirma que el perfil fue registrado de forma exitosa.

<img width="582" height="806" alt="image" src="https://github.com/user-attachments/assets/162b5b98-991d-4032-b05c-b48b58065210" />

## 6.5. Acceso al dashboard

Después del registro, el usuario accede al dashboard, donde puede consultar la información del candidato y los resultados generados por el sistema.

<img width="1919" height="909" alt="image" src="https://github.com/user-attachments/assets/688e0c5d-d6ff-4689-8f9a-26f9143ee773" />

En esta vista se centraliza la interacción con las vacantes recomendadas y las acciones disponibles.

## 6.6. Visualización de vacantes recomendadas

Una vez seleccionado el perfil, el sistema muestra una lista de vacantes recomendadas. Cada vacante se presenta en una tarjeta con información relevante como cargo, empresa, modalidad, salario y porcentaje de coincidencia.

<img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/2b7c0ea1-669a-41ca-967a-d6aa8bf22b00" />

Este componente permite al usuario comparar oportunidades y priorizar las que mejor se ajustan a su perfil.

## 6.7. Visualización del porcentaje de coincidencia

Cada vacante incluye un porcentaje de *match*, el cual indica el nivel de compatibilidad entre el perfil del candidato y los requisitos del cargo.

<img width="432" height="399" alt="image" src="https://github.com/user-attachments/assets/b11de57d-42ad-4c26-841d-537deb3d7dd3" />

Este valor ayuda al usuario a interpretar mejor las recomendaciones entregadas por el sistema.

## 6.8. Simulación de postulación

Cuando el usuario identifica una vacante de interés, puede realizar la acción de postularse mediante el botón correspondiente. El sistema registra la operación y muestra una confirmación visual.

<img width="1919" height="909" alt="image" src="https://github.com/user-attachments/assets/c46b0c5c-5491-4068-abdf-69447df99c61" />

Con este paso se evidencia que la solución no solo recomienda vacantes, sino que también permite ejecutar una acción concreta dentro del flujo del MVP.

## 6.9. Prueba de concepto técnica

Adicionalmente, la solución incluye una prueba de concepto técnica que permite evidenciar la integración entre frontend, backend y persistencia de datos.

<img width="1600" height="751" alt="image" src="https://github.com/user-attachments/assets/4d3fbbfd-f140-4fef-a8c9-38cf91f54f3f" />
<img width="594" height="600" alt="image" src="https://github.com/user-attachments/assets/ce0d36aa-ad46-4041-84dc-0d30fe1820ba" />

Esta funcionalidad sirve como soporte adicional para demostrar el funcionamiento integral de la arquitectura implementada.

## 6.10. Resumen del flujo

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