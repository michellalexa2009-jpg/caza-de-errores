# Notas técnicas: Lúmina Rooftop Bar

## Errores HTML

- `href="#menu"` y `id="menu"` ahora coinciden.
- `href="#reservas"` apunta a la sección correcta.
- La clase del hero quedó unificada como `hero__content`.
- La ruta de la imagen principal apunta a `assets/hero-bar.svg`.
- Los campos del formulario ahora tienen `required`.

## Errores CSS

- El hover del menú usa `var(--gold)`, una variable existente.
- La tarjeta de bebida usa el selector correcto `.drink-card`.
- La imagen de cada tarjeta tiene proporción y recorte consistentes.
- La media query usa `max-width`, por lo que sí activa el diseño móvil.

## Errores JavaScript

- El botón de menú se selecciona con `.menu-toggle`.
- Los chips de filtro usan `.filtro-chip`.
- El formulario se selecciona con `#reserva-form`.
- Hay validación básica antes de mostrar la confirmación.

## Diagnóstico

- La consola ayudó a detectar referencias a `null`.
- El inspector del navegador ayudó a comprobar clases, `id` y atributos `data-*`.
- La revisión de rutas confirmó qué archivos existían realmente en `assets/`.

## Resultado

- La navegación interna funciona.
- Los filtros de carta responden.
- El formulario muestra confirmación.
- La versión móvil se adapta mejor a pantallas pequeñas.

## Buenas prácticas

- Probar después de cada cambio.
- Evitar nombres parecidos o mal escritos.
- Confirmar rutas antes de enlazar recursos.
- Revisar la consola en cada iteración.
