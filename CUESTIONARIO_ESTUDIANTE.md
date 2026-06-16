# Cuestionario de la actividad

Responde con tus propias palabras. Puedes apoyarte en el proyecto, la consola del navegador y tu bitácora de corrección.

## Parte 1: Reconocimiento de errores

1. ¿Qué errores visuales identificaste al abrir por primera vez el sitio web?
   Vi que la imagen principal no cargaba, la carta se veía desordenada y la versión móvil no respondía bien. También había enlaces internos que no llevaban a la sección correcta.

2. ¿Qué errores aparecieron en la consola del navegador?
   Aparecieron errores de JavaScript por intentar usar `addEventListener` sobre elementos `null`, causados por selectores que no coincidían con el HTML.

3. ¿Qué diferencia hay entre un error de HTML, un error de CSS y un error de JavaScript?
   El HTML define la estructura y sus errores rompen relaciones como rutas, `id` o enlaces. El CSS afecta la presentación visual y sus errores se ven en estilos que no se aplican. JavaScript controla la interacción y sus errores afectan eventos, validaciones y cambios dinámicos.

4. ¿Por qué una imagen puede no cargar aunque el archivo exista dentro del proyecto?
   Porque la ruta escrita en el HTML puede estar mal, el nombre puede no coincidir exactamente o puede haber una carpeta diferente a la esperada.

5. ¿Qué puede pasar si el nombre de una clase en HTML no coincide con el selector escrito en CSS?
   El estilo no se aplica y el elemento se ve sin el diseño esperado, aunque el código parezca correcto.

## Parte 2: Diagnóstico técnico

6. ¿Qué herramienta del navegador usaste para revisar los errores?
   Usé la pestaña Console de las herramientas de desarrollador, abierta con F12 o clic derecho > Inspeccionar.

7. ¿Cómo verificaste si una ruta de imagen, CSS o JavaScript estaba bien escrita?
   Revisé la carpeta del proyecto, comparé el nombre real del archivo con la ruta escrita en el código y confirmé que coincidieran exactamente.

8. ¿Cómo comprobaste si los estilos CSS se estaban aplicando correctamente?
   Inspeccioné los elementos en el navegador y verifiqué si los selectores coincidían con las clases e identificadores del HTML.

9. ¿Qué significa que JavaScript devuelva un error relacionado con `null`?
   Significa que el script intentó usar un elemento que no existe en el DOM o que el selector no encontró coincidencia.

10. ¿Por qué es importante revisar los identificadores `id`, las clases y los atributos `data-*`?
    Porque JavaScript y CSS dependen de esos nombres para encontrar elementos, aplicar estilos y ejecutar interacciones como filtros o navegación.

## Parte 3: Corrección y pruebas

11. Describe tres errores que corregiste y explica cómo los solucionaste.
    Corregí el enlace de reservas que tenía un `href` incorrecto, la imagen principal que apuntaba a una ruta inexistente y los selectores de JavaScript que no coincidían con el HTML.

12. ¿Qué pruebas realizaste después de corregir el código?
    Probé la navegación interna, el menú responsive, los filtros de la carta, el envío del formulario y la visualización general en escritorio y móvil.

13. ¿Cómo verificaste que el formulario de reservas funcionaba correctamente?
    Llené los campos con datos válidos y revisé que apareciera el mensaje de confirmación, además de confirmar que el formulario se limpiara después del envío.

14. ¿Qué comprobaste en la versión responsive o en pantalla pequeña?
    Verifiqué que el menú se pudiera abrir con el botón, que las tarjetas se apilaran en una sola columna y que el formulario se adaptara al ancho reducido.

15. ¿Qué evidencia demuestra que el sitio quedó funcionando mejor que al inicio?
    La evidencia más clara es que la consola ya no muestra errores críticos y que las secciones, filtros y el formulario sí responden como se espera.

## Parte 4: Reflexión

16. ¿Cuál fue el error más difícil de encontrar? ¿Por qué?
    El más difícil fue el de JavaScript, porque un selector mal escrito generaba fallos de ejecución y afectaba varias funciones al mismo tiempo.

17. ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript?
    Aprendí que HTML, CSS y JavaScript dependen entre sí: si cambia un nombre en el HTML, también deben actualizarse los selectores en CSS y JS.

18. ¿Por qué es importante documentar los errores y soluciones?
    Porque permite recordar qué pasó, cómo se resolvió y evita repetir el mismo problema en proyectos futuros.

19. ¿Qué buenas prácticas aplicarías en tu próximo proyecto web?
    Revisar nombres con cuidado, probar cada sección por separado, usar rutas consistentes, validar formularios y revisar la consola con frecuencia.

20. ¿Cómo puede ayudarte esta actividad cuando desarrolles un proyecto real?
    Me ayuda a detectar errores más rápido, a organizar mejor la estructura del proyecto y a trabajar con una metodología de prueba y corrección continua.
