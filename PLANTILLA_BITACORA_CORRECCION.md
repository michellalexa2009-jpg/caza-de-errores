# Plantilla de bitácora de corrección

Nombre del estudiante:  
Fecha: 2026-05-12  
Grupo:  
Proyecto: Lúmina Rooftop Bar  

| N.º | Archivo | Error encontrado | Diagnóstico o causa probable | Corrección aplicada | Prueba realizada | Resultado |
|---:|---|---|---|---|---|---|
| 1 | `index.html` | El enlace del menú “Carta” no llevaba a la sección correcta. | El `href="#menu"` no coincidía con el `id` real de la sección, que estaba escrito distinto. | Unifiqué el identificador de la sección como `id="menu"`. | Hice clic en “Carta” y verifiqué el desplazamiento a la sección correcta. | Navegación interna funcionando. |
| 2 | `index.html` | El enlace “Reservas” no saltaba a la sección del formulario. | El `href` apuntaba a `#reservass`, un valor inexistente. | Cambié el enlace a `href="#reservas"`. | Probé el botón “Reservar mesa” y el enlace del menú. | El salto a reservas quedó correcto. |
| 3 | `index.html` | La imagen principal no cargaba. | La ruta apuntaba a `assets/hero-rooftop.svg`, pero ese archivo no existía. | Reemplacé la ruta por `assets/hero-bar.svg`. | Abrí el sitio y validé que el hero mostrara la ilustración. | Imagen principal visible. |
| 4 | `index.html` | El bloque del hero no tomaba el estilo esperado. | La clase estaba mal escrita como `hero__contnet`. | Corregí la clase a `hero__content`. | Revisé el diseño del hero en navegador. | El layout del hero se aplicó correctamente. |
| 5 | `css/styles.css` | El hover del menú no mostraba el color esperado. | Se usó una variable CSS inexistente: `--accent-gold`. | Cambié el selector a `color: var(--gold)`. | Pasé el mouse por la navegación y comprobé el color. | Hover visual consistente. |
| 6 | `css/styles.css` | Las tarjetas de la carta no tenían el estilo profesional esperado. | El selector estaba mal escrito como `.drink-cardd`. | Corregí el selector a `.drink-card` y agregué estilos de imagen. | Revisé la carta en escritorio y móvil. | Tarjetas visualmente ordenadas y consistentes. |
| 7 | `css/styles.css` | La versión responsive no se activaba en pantallas pequeñas. | La media query tenía un typo: `max-widh`. | Cambié la media query a `@media (max-width: 820px)`. | Reduje el ancho de la ventana y verifiqué el layout móvil. | Responsive funcionando. |
| 8 | `js/app.js` | La consola mostraba errores y no funcionaban menú, filtros ni formulario. | Los selectores no coincidían con el HTML: `.nav-toggle`, `.filter-chip` y `#reservaForm`. | Corregí los selectores a `.menu-toggle`, `.filtro-chip` y `#reserva-form`; además agregué validación de existencia. | Probé menú móvil, filtros de carta y envío del formulario. | Interacciones funcionales sin errores críticos. |

## Reflexión final

1. ¿Qué error fue más difícil de corregir?
   El más difícil fue el de JavaScript, porque un selector incorrecto generaba error en cadena y bloqueaba varias funciones.

2. ¿Qué aprendiste al revisar la consola del navegador?
   Aprendí que la consola permite ubicar rápidamente el archivo y la línea aproximada del fallo, sobre todo cuando hay elementos `null`.

3. ¿Qué harías diferente en un próximo proyecto?
   Validaría nombres de clases, `id` y rutas desde el inicio, y probaría cada sección apenas la escriba para detectar errores antes.
