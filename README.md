# FARO — Trabajo Final de Grado (UOC)

Prototipo PWA de acompañamiento digital adaptativo. Ignacio Mata Porta, Grado en Interacción Digital y Multimedia.

## Acceso para la evaluación

- Demostración preparada: https://imatap.github.io/faro-tfg/?demo=1
- PIN del Área familiar en la demo: **1234** (se muestra y se propone en la ventana de acceso).
- Versión de uso normal: https://imatap.github.io/faro-tfg/
- Wireframes interactivos de Figma Make: https://www.figma.com/make/Ho2Z5ZLF0or5WAWEiBnvob/FARO-%E2%80%94-Wireframes-interactivos-PEC3?fullscreen=1&t=4xNayk8KO3FxG9au-1&code-node-id=0-9

La demo tiene datos ficticios y usa almacenamiento de sesión independiente. No requiere configurar FARO antes de explorar los perfiles y el Área familiar. El PIN de demostración no es el PIN del uso normal. El PIN local es una barrera frente a accesos accidentales, no un sistema de autenticación de producción.

## Ejecución local

1. Descomprimir el ZIP conservando la estructura de carpetas.
2. Abrir una terminal en la carpeta `faro-tfg-main` y ejecutar `python -m http.server 8000` (Python 3 instalado).
3. Abrir `http://localhost:8000/?demo=1` en un navegador moderno. El modo normal está en `http://localhost:8000/`.

La aplicación usa HTML, CSS y JavaScript, con almacenamiento local y service worker. Se puede explorar desde el navegador sin instalar dependencias. Las funciones de seguimiento y localización son simulaciones: no se trata de un dispositivo médico ni de un servicio de teleasistencia.
