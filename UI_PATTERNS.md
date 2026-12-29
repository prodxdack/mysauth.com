# Patrones de UI reutilizables

## Movimiento reducido y foco visible

- Mantener las transiciones y animaciones existentes para quienes no han pedido reducir movimiento.
- Bajo prefers-reduced-motion: reduce, mostrar de inmediato contenido que depende de una clase de reveal y apagar animaciones decorativas e interpolaciones.
- Desactivar el desplazamiento suave cuando se reduce el movimiento.
- Dar a enlaces y controles un estado focus-visible de alto contraste con separación del borde. No quitar el indicador de teclado.
- Al añadir una regla de movimiento, revisar tanto la entrada de elementos como animaciones infinitas y estados hover.

Este patrón está aplicado en styles.css y se debe conservar en futuras mejoras del sitio MysAuth.com.

