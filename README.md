# Demo: sitio web para consultorio odontológico

Demo de una web de una sola página pensada para consultorios odontológicos de Posadas, Misiones. Sirve para mostrarles a los consultorios cómo podría verse y funcionar su sitio.

**Ver la demo:** https://matidiaz032.github.io/demo-odontologia-posadas/

> "Odontología Lapacho", los profesionales, las reseñas y las fotos son ilustrativos. No es un consultorio real.

## Qué hace

- **Pedir turno marcando la pieza:** el paciente toca en el odontograma la pieza que le molesta, elige qué necesita, el día y la franja horaria, y completa su nombre y obra social. El botón abre WhatsApp con el mensaje ya armado, por ejemplo "muela de abajo a la izquierda (pieza 36)".
- **Abierto / cerrado en vivo:** muestra si el consultorio está atendiendo ahora, calculado con la zona horaria de Argentina.
- **Así funciona:** cuatro pasos numerados sobre un arco que gira con flechas o con el teclado.
- **Tratamientos:** tarjetas con foto que muestran la descripción al pasar el mouse. Al tocar una, se marca ese tratamiento en el formulario y la página lleva hasta él.
- **¿Atienden mi obra social?:** al escribir la obra social, la página sugiere nombres y responde en el momento si el consultorio la atiende (lista de ejemplo).
- **Tengo dolor ahora:** un botón que abre WhatsApp con un pedido de turno de urgencia ya armado.
- **Panel del consultorio de ejemplo:** `panel.html` muestra cómo vería el consultorio los turnos del día y el recordatorio que le llega al paciente el día anterior. Es una vista estática, sin backend.
- **Pensada para el celular:** botón flotante de WhatsApp que se esconde cuando el formulario ya está a la vista, y pasos que se pasan deslizando con el dedo.
- **Equipo, reseñas de ejemplo, horarios y preguntas frecuentes.**

## Accesibilidad

- Enlace para saltar directo al formulario de turnos.
- Pasos navegables con las flechas del teclado y anunciados a lectores de pantalla.
- Respeta "reducir movimiento" del sistema: saca los desplazamientos y deja solo fundidos.

## SEO local

- Datos estructurados de schema.org (`Dentist`) con dirección, teléfono y horarios, para que Google pueda mostrar el consultorio en búsquedas y en Maps.
- Etiquetas Open Graph para que el link se vea con foto, título y descripción al compartirlo por WhatsApp.
- Como es una demo con un consultorio ficticio, lleva `noindex` para que no aparezca en Google. En un sitio real se saca.

## Tecnología

- HTML, CSS y JavaScript sin frameworks ni proceso de build: `index.html`, `panel.html` y las carpetas `img/` y `fonts/`.
- Tipografías Big Shoulders Display y Figtree, servidas desde el propio sitio (licencia OFL en `fonts/`).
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
