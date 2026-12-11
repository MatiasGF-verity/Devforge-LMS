# DevForge: Plataforma Web de Apoyo a Programadores Novatos

## Descripción del Proyecto
Plataforma educativa web hecha para guiar a los usuarios principiantes en el aprendizaje de los conceptos básicos de la programación (Python, Java, C++, etc.). Combina explicaciones teóricas con soporte de audio, una terminal de ejecución integrada, retos prácticos editables y un asistente de orientación basado en IA con restricciones.

## Características Principales
- **Selección de Lenguajes:** Panel interactivo para elegir el lenguaje de estudio.
- **Teoría Accesible:** Explicaciones textuales con opción de reproducción de voz.
- **Terminal Integrada:** Consola web para practicar y probar código al instante.
- **Retos:** Ejercicios prácticos configurados por niveles.
- **Mentoría por IA:** Sistema de apoyo y consejos sin resolución directa de código.

## Estructura de Directorios
- `docs/`: Documentación técnica y especificaciones del diseño.
- `data/`: Archivos en formato JSON y CSV con la información de lecciones y retos.
- `src/`: Código fuente de la interfaz web y la terminal.
- `evidencias/`: Capturas de pantalla, pruebas de validación y registros de trabajo.

## Ver la página

[Abrir la página principal de DevForge](https://matiasgf-verity.github.io/Devforge-LMS/src/index.html)

## Historial de Entregas y Actualizaciones

**Entrega 02 (Quincena 2): Mini-sitio HTML navegable**
En esta actualización se ha construido la primera versión navegable del proyecto utilizando HTML semántico:
- Creación de la estructura base de carpetas.
- Páginas desarrolladas y guardadas en la carpeta `src/`:
  - `index.html`: Página de inicio con la presentación de la plataforma.
  - `catalogo.html`: Página de listado/catálogo para seleccionar el lenguaje.
  - `detalle-python.html`: Página de detalle de una lección (entidad principal) integrando la teoría, terminal y chat de IA.
- Se ha implementado la navegación mediante enlaces entre todas las páginas.
- Se han incorporado imágenes (logos y banners) asegurando el uso del atributo `alt` para el texto alternativo.
- Se han guardado las capturas de pantalla de la página funcionando en la carpeta `evidencias/`.

**Entrega 03 (Quincena 3): Maquetación CSS, Accesibilidad y Documentación Técnica**
En esta actualización se ha completado el diseño visual, la accesibilidad WCAG y la documentación del proyecto:
- Implementación de la hoja de estilos global unificada `src/css/styles.css`.
- Auditoría e informe de accesibilidad WCAG 2.1 AA (`docs/informe-accesibilidad.md`) con enlaces de salto (`skip-link`), ratios de contraste adecuados e indicadores de foco visibles.
- Documentación de arquitectura, mapa del sitio, wireframes y criterios de aceptación (`docs/diseno-y-funcionalidades.md`).
- Memoria del proyecto con respuestas a los bloques A–H (`docs/memoria-proyecto.md`).
- Registro completo de uso de Inteligencia Artificial (fichas IA-1 a IA-10 en `evidencias/ia/registro-ia.md`).
- Video con explicación: https://youtu.be/coCCw4iHVaU

## PRÁCTICA 3.1: Tabla de Datos Complejos (Catálogo de Lenguajes)

**Entregables completados**
- Archivo solicitado: [`src/tabla.html`](src/tabla.html)
- Borrador: [`src/tabla_v1.html`](src/tabla_v1.html)
- Documento independiente de decisiones: [`tabla_decisiones.md`](tabla_decisiones.md)
- Evidencias y procedimiento: [`docs/evidencias-practicas-3.md`](docs/evidencias-practicas-3.md)

### 1. Decisiones Semánticas y Estructura
Para la representación del catálogo comparativo de lenguajes de programación en `catalogo.html`, se ha diseñado una estructura HTML5 semántica que vincula bidireccionalmente los datos con sus encabezados:
* **`<caption>`:** Identifica formalmente la tabla como *"Tabla 1.1: Comparativa de características técnicas de lenguajes de programación"*.
* **`<th scope="col">`:** Define las cabeceras de columna (Lenguaje, Paradigma Principal, Tipado, Dificultad, Uso Principal, Ficha Técnica).
* **`<th scope="row">`:** Aplicado **únicamente** en la primera celda de cada fila (Python, Java, C++) para actuar como identificador único de la fila. Las celdas con valores o descripciones utilizan la etiqueta `<td>`.

> **Justificación de decisión técnica:** Se rechazó el uso de atributos explícitos `id` y `headers` por celda, ya que la combinación de `scope="col"` y `scope="row"` resulta suficiente para la especificación WCAG 2.1 AA en tablas de una sola dimensión de cabecera, reduciendo la verbosidad sin perder accesibilidad.

### 2. Matriz de Casos de Prueba (Navegación por Teclado y Semántica)

| ID | Caso de Prueba | Acción / Procedimiento | Resultado Esperado | Resultado Real | Estado |
|---|---|---|---|---|---|
| CP-T01 | Navegación por teclado | Recorrer la tabla utilizando únicamente la tecla `Tab`. | El indicador visual de foco (`:focus-visible`) debe iluminar las celdas navegables y enlaces. | Foco visible azul en todos los enlaces de ficha técnica. | ✅ Pasa |
| CP-T02 | Lectura asistida | Inspección con lector de pantalla en celda *"Dinámico / Fuerte"*. | Debe anunciar primero el encabezado de fila (*Python*) y de columna (*Tipado*). | Enunciado correcto de fila, columna y contenido. | ✅ Pasa |
| CP-T03 | Validación W3C | Carga de `catalogo.html` en el validador oficial W3C. | 0 Errores, 0 Avisos de sintaxis HTML. | Validación limpia sin discrepancias. | ✅ Pasa |

---

## PRÁCTICA 3.2: Galería, Multimedia y Metadatos

**Entregables completados**
- [`src/galeria.html`](src/galeria.html)
- Imágenes locales de 480, 768 y 1920 px en [`src/assets/images/`](src/assets/images/)
- [`docs/ficha-procedencia-y-licencias.md`](docs/ficha-procedencia-y-licencias.md)
- Evidencias visuales y pruebas documentadas en [`docs/evidencias-practicas-3.md`](docs/evidencias-practicas-3.md)

### 1. Estrategia Multimedia Adaptable (`<picture>`)
En la vista `detalle-python.html` se ha implementado un recurso gráfico adaptativo con soporte para múltiples resoluciones mediante el elemento `<picture>`:
```html
<picture>
    <source media="(min-width: 1200px)" srcset="assets/images/python-hero-1920w.jpg">
    <source media="(min-width: 768px)" srcset="assets/images/python-hero-768w.jpg">
    <img src="assets/images/python-hero-480w.jpg" 
         alt="Código fuente de Python mostrado en un monitor con fondo oscuro y resaltado de sintaxis." 
         loading="lazy">
</picture>
```

### Vídeo

[Vídeo explicativo de la práctica 3.2](https://www.youtube.com/watch?v=7PHG0S6hUUs)

## PRÁCTICA 4.1: Formulario y validación HTML5

**Entregables completados**

- [`src/formulario.html`](src/formulario.html): formulario semántico con `<fieldset>`, `<legend>`, etiquetas asociadas y mensajes de ayuda.
- [`src/formulario_v1.html`](src/formulario_v1.html): borrador previo del formulario.
- [`docs/decisiones-formulario.md`](docs/decisiones-formulario.md): decisiones técnicas justificadas.
- [`casos_de_prueba.md`](casos_de_prueba.md): casos de prueba y matriz requisito → atributo HTML5 → caso.
- `src/css/styles.css`: estilos de campos, botones y foco visible.

### Reglas implementadas

| Requisito | Implementación |
|---|---|
| Email obligatorio y válido | `type="email"` y `required` |
| Teléfono español | `type="tel"` y patrón `+34 666 777 888` |
| Mayoría de edad | `type="date"` y `max="2008-11-22"` |
| Contraseña segura | `minlength="8"` y `required` |
| Accesibilidad | `label for`, `aria-describedby`, `fieldset` y `legend` |

La validación de cliente mejora la experiencia de uso, pero el futuro servidor deberá repetir todas las comprobaciones por motivos de seguridad.

### Vídeo

[Vídeo explicativo de la práctica 4.1](https://youtu.be/oABQOsdCOnI)

## PRÁCTICA 4.2

**Entregables completados**

- Cambios realizados para preparar la publicación del proyecto en GitHub Pages.
- [Registro de uso de IA](ia/registro-ia.md).

### Sitio publicado

[Abrir DevForge en GitHub Pages](https://matiasgf-verity.github.io/Devforge-LMS/)

## PRÁCTICA 5.1: Tokens de diseño y CSS externo

**Entregables completados**

- Hoja de estilos con tokens en `:root`: [`src/css/styles.css`](src/css/styles.css).
- Borrador de tokens: [`src/css/styles_v1.css`](src/css/styles_v1.css).
- Identidad visual: tema bosque verde oscuro y fuente principal Antic Didone (Google Fonts), con fuentes serif alternativas.

## PRÁCTICA 5.2: Componentes y estados visuales

**Entregables completados**

- Demostración navegable de componentes y estados: [`src/sistema-visual.html`](src/sistema-visual.html), enlazada también desde Inicio.
- Matriz de componentes, casos de prueba y evidencias: [`docs/practicas-5.md`](docs/practicas-5.md).
- Uso de IA documentado en [`ia/registro-ia.md`](ia/registro-ia.md).

## Autor
Matías Girbés Feliu