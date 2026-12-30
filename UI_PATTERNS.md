# Patrones de UI reutilizables

## Movimiento reducido y foco visible

- Mantener las transiciones y animaciones existentes para quienes no han pedido reducir movimiento.
- Bajo prefers-reduced-motion: reduce, mostrar de inmediato contenido que depende de una clase de reveal y apagar animaciones decorativas e interpolaciones.
- Desactivar el desplazamiento suave cuando se reduce el movimiento.
- Dar a enlaces y controles un estado focus-visible de alto contraste con separación del borde. No quitar el indicador de teclado.
- Al añadir una regla de movimiento, revisar tanto la entrada de elementos como animaciones infinitas y estados hover.

Este patrón está aplicado en styles.css y se debe conservar en futuras mejoras del sitio MysAuth.com.

## Acciones de tarjeta con destino claro

- Cuando toda una tarjeta es un enlace, deja una acción breve y visible dentro de la tarjeta para explicar el destino.
- Usa un verbo concreto que coincida con el enlace existente; evita completar el espacio con afirmaciones de producto que no estén verificadas.
- Mantén la flecha decorativa fuera del nombre accesible y conserva un foco visible en el enlace completo.
- En hover y foco, cambia el contraste de la acción con un movimiento corto; bajo movimiento reducido, elimina esa transición.

Este patrón se aplica a las tarjetas de marca de `index.html` y sus estilos están en `styles.css`.

## Jerarquía semántica de encabezados

- El contenido visible de la página debe proporcionar su H1; no dependas de una sección oculta para nombrar la portada.
- Usa H2 para secciones principales y el nivel siguiente para títulos dentro de cada sección.
- Mantén el estilo con clases de presentación, sin cambiar el nivel semántico para conseguir un tamaño visual.
- Verifica el árbol de accesibilidad después de mover encabezados entre elementos ocultos y visibles.
- Si un enlace que envuelve una tarjeta aplana el encabezado, usa un contenedor semántico y un enlace superpuesto para conservar el área de clic; comprueba el foco visible y el árbol accesible.

Este patrón organiza la portada de `index.html` sin alterar el diseño de marcas o productos.


## Enlace superpuesto para una tarjeta de producto

- Si la tarjeta completa es una acción, conserva el artículo y coloca un enlace con nombre accesible como elemento hermano del título.
- Añade una acción visible y específica para que la zona clicable se entienda sin depender del hover.
- El enlace superpuesto cubre el área de la tarjeta y mantiene un foco visible dentro del borde.
- Comprueba que el título siga apareciendo como encabezado y que el destino del enlace no cambie.

Este patrón mantiene `PENT4 Daw` como H3 y hace clicable su tarjeta completa sin que el enlace absorba el encabezado.


## Títulos de sección

- Reserva `eyebrow` para etiquetas y metadatos breves.
- Da a los H1 y H2 principales una escala tipográfica visible acorde con su jerarquía, usando las fuentes y colores ya presentes en la interfaz.
- Comprueba la línea completa en móvil para evitar que un título se parta de forma involuntaria.

Este patrón mantiene la jerarquía visual alineada con los encabezados semánticos de portada.


## Respuesta al presionar

- Da a botones y tarjetas enlazadas una señal visual breve al iniciar la pulsación, para que la interfaz responda antes de soltar.
- Mantén la escala pequeña y la transición corta para que el contenido siga legible y la acción no parezca un cambio de estado permanente.
- Bajo `prefers-reduced-motion: reduce`, conserva la señal de estado sin interpolación.

Este patrón se aplica a `.button`, `.brand-card` y `.product-card` en `styles.css`.

## Movimiento ambiental bajo interacción

- Mantén las texturas ornamentales estáticas mientras la persona solo lee o desplaza la página.
- Activa su movimiento al pasar el puntero o llevar el foco a la tarjeta, donde la animación responde a una acción concreta.
- Detén el movimiento si la pestaña queda oculta y conserva el comportamiento de `prefers-reduced-motion`.
- Revisa que el contraste del texto siga siendo suficiente durante el estado activo.

Este patrón limita las animaciones ambientales de las tarjetas en `styles.css` sin cambiar su contenido ni destino.

## Posicionamiento visible

- Coloca junto al H1 principal una frase de contexto que ya exista en el contenido editorial del sitio.
- Mantén el texto secundario más estrecho y con más interlineado que el título para que se lea como apoyo.
- En móvil, limita el ancho por caracteres y comprueba que la frase fluya en líneas naturales.

Este patrón hace visible el posicionamiento de MysAuth sin reactivar secciones ocultas ni añadir afirmaciones nuevas.
