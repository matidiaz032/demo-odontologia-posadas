# Demo: sitio web para consultorio odontológico

Demo de una web de una sola página pensada para consultorios odontológicos de Posadas, Misiones. Sirve para mostrarles a los consultorios cómo podría verse y funcionar su sitio.

**Ver la demo:** https://matidiaz032.github.io/demo-odontologia-posadas/

> "Odontología Lapacho", los profesionales y las fotos son ilustrativos. No es un consultorio real.

## Qué hace

- **Pedir turno por WhatsApp:** el paciente elige tratamiento, día y franja horaria, completa su nombre y obra social, y ve una vista previa del mensaje. El botón abre WhatsApp con el mensaje ya escrito.
- **Abierto / cerrado en vivo:** muestra si el consultorio está atendiendo ahora, calculado con la zona horaria de Argentina, y resalta el día actual en la tabla de horarios.
- **Tratamientos en carrusel:** cada tarjeta tiene un botón "Pedir turno para…" que marca ese tratamiento en el formulario y lleva hasta él.
- **Modo claro y oscuro:** respeta la preferencia del sistema y recuerda la elección del usuario.
- **Pensada para el celular:** menú desplegable y botón flotante de WhatsApp que se esconde cuando ya está el formulario a la vista.
- **Equipo, horarios, cómo llegar y preguntas frecuentes.**

## Accesibilidad

Se revisó con criterios WCAG 2.1 AA:

- Contraste de textos de 4.5:1 o más y bordes de controles de 3:1 o más, en ambos modos.
- Enlace para saltar directo al formulario de turnos.
- Botones y opciones de al menos 44 px de alto.
- Navegación con teclado y menú que se cierra con Escape.
- Estado "abierto / cerrado" anunciado a lectores de pantalla solo cuando cambia.
- Respeta "reducir movimiento" del sistema.

## Tecnología

- HTML, CSS y JavaScript sin frameworks ni proceso de build: un solo `index.html` y la carpeta `img/`.
- CSS con variables y `light-dark()` para los dos modos.
- Tipografía Atkinson Hyperlegible Next (Google Fonts).
- Publicada con GitHub Pages.

## Cómo verla en tu compu

Abrí `index.html` en el navegador, o levantá un servidor local:

```bash
python3 -m http.server 8000
```

y entrá a http://localhost:8000

## Créditos

- Diseño y desarrollo: Matías Díaz.
- Fotos: [Unsplash](https://unsplash.com), con su licencia gratuita.
