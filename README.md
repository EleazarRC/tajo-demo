# Tajo · propuesta de diseño 1.0.1

Propuesta de diseño navegable de una app para llevar **coches, kilómetros y horas por obra** en una empresa de obras e instalaciones. Funciona en el móvil (empleados y encargados) y en la tablet (oficina).

**Todos los datos son inventados:** las personas, los coches, las matrículas y las obras. Las matrículas llevan vocales a propósito, porque las españolas actuales no las usan, así que no pueden coincidir con un coche de verdad. Nada sale del navegador y la cámara está simulada.

## Cómo se usa

- **En el ordenador:** un móvil o una tablet dibujados y, al lado, «Toca lo que quieras», con la lista de funciones y su «Ver ›».
- **En el móvil o la tablet:** a pantalla completa, con el botón «Explorar» arriba.
- **Preguntas:** en el panel hay preguntas para la empresa. Las respuestas se guardan en el navegador y se pueden copiar o descargar.

## Enlaces directos

- `?ver=3` abre la función 3 de la lista.
- `?como=oficina` o `?como=encargado` entran con ese papel.
- `?en=tablet` o `?en=movil` eligen el aparato en el ordenador.

## Técnica

Un solo archivo, `index.html`, sin librerías ni conexión a internet. Se publica tal cual con GitHub Pages.
