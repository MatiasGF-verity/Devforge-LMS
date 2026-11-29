# Decisiones semánticas de la tabla

## Versión y estructura

- Se creó primero `src/tabla_v1.html` como borrador simplificado.
- Se añadió la versión final como `src/tabla.html` y se replicaron sus mejoras en `src/catalogo.html`.
- `caption` identifica el contenido y su numeración.
- `thead` contiene las cabeceras de las columnas.
- `tbody` contiene los datos de los tres lenguajes.
- `tfoot` resume el carácter orientativo de la comparación.

## Asociaciones accesibles

- Cada cabecera de columna usa `scope="col"`.
- Los nombres de lenguaje usan `scope="row"`.
- Esta combinación permite que tecnologías de asistencia relacionen cada valor con su lenguaje y su propiedad sin añadir `id` y `headers` a cada celda.
- Los enlaces de Java y C++ llevan a fichas locales existentes.

## Decisión sobre `id` y `headers`

Se decidió no usar atributos `id` y `headers` porque la tabla tiene una única cabecera por fila y otra por columna. `scope` expresa esas relaciones de forma semántica y mantenible. Se reservarían `id`/`headers` para una tabla con encabezados compuestos o relaciones no representables mediante `scope`.
