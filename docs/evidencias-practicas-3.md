# Evidencias de las prácticas 3.1 y 3.2

## Práctica 3.1

### Entregables

- Versión final: [`src/tabla.html`](../src/tabla.html).
- Borrador: [`src/tabla_v1.html`](../src/tabla_v1.html).
- Decisiones: [`tabla_decisiones.md`](../tabla_decisiones.md).
- La copia del catálogo también incluye `<tfoot>` en [`src/catalogo.html`](../src/catalogo.html).

### Prueba de teclado

1. Abrir `src/tabla.html` en un navegador.
2. Pulsar varias veces `Tab`.
3. Comprobar que el enlace «Saltar al contenido principal» aparece al recibir el foco.
4. Continuar con `Tab` hasta los enlaces «Ver ficha» y comprobar el contorno azul.
5. Guardar una captura denominada `evidencias/teclado-foco-tabla.png`.
6. Pulsar `Enter` en el enlace de Python y comprobar que abre `detalle-python.html`.

### Evidencia W3C

1. Abrir `https://validator.w3.org/nu/#file`.
2. Seleccionar `src/tabla.html`.
3. Validar y guardar la página con el mensaje «Document checking completed. No errors found.» como `evidencias/w3c-tabla.png`.

## Práctica 3.2

### Archivos adaptativos

- [`src/galeria.html`](../src/galeria.html).
- [`src/detalle-python.html`](../src/detalle-python.html).
- [`python-entorno-480w.jpg`](../src/assets/images/python-entorno-480w.jpg).
- [`python-entorno-768w.jpg`](../src/assets/images/python-entorno-768w.jpg).
- [`python-entorno-1920w.jpg`](../src/assets/images/python-entorno-1920w.jpg).
- [`Ficha de procedencia y licencias`](ficha-procedencia-y-licencias.md).

### Prueba de resolución de imágenes

1. Abrir DevTools y activar el panel de red.
2. Abrir `galeria.html` con un ancho menor de 768 px.
3. Recargar y anotar la solicitud de `python-entorno-480w.jpg`.
4. Cambiar a 768 px o más y recargar.
5. Anotar `python-entorno-768w.jpg`.
6. Cambiar a 1920 px o más y recargar.
7. Anotar `python-entorno-1920w.jpg`.
8. Guardar las capturas con nombres `evidencias/devtools-480.png`, `evidencias/devtools-768.png` y `evidencias/devtools-1920.png`.

### Navegación con imágenes desactivadas

1. Abrir DevTools.
2. Abrir `src/detalle-python.html`.
3. Activar `Disable images` o bloquear las solicitudes de imágenes.
4. Recargar.
5. Comprobar que permanecen el título, la descripción, los datos de Python y el texto alternativo disponible como sustituto cuando corresponde.
6. Guardar `evidencias/sin-imagenes-python.png`.

### Validación JSON-LD

1. Abrir `https://validator.schema.org/`.
2. Introducir la URL local publicada o pegar el código JSON-LD de `detalle-python.html`.
3. Confirmar que se reconoce el tipo `Course`.
4. Guardar la pantalla como `evidencias/schema-course.png`.

### Cambio de tipo de datos explicado

Se cambió el marcado estructurado de `TechArticle` a `Course`, que representa mejor la entidad principal: el módulo es un curso con nivel educativo y modalidad. También se reemplazó `proficiencyLevel` por `educationalLevel` y se añadió `courseMode`.

### Diferencia entre `alt` y metadatos estructurados

- `alt` describe visualmente una imagen concreta para usuarios de lectores de pantalla y cuando la imagen no puede cargarse.
- JSON-LD describe entidades y relaciones del documento para buscadores y aplicaciones: nombre del curso, modalidad, nivel educativo y autoría.
- No son intercambiables: `alt` mejora la percepción; JSON-LD mejora el procesamiento semántico de los datos.
