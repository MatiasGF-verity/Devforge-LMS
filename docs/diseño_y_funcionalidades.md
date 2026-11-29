# Documentación de Diseño, Arquitectura y Funcionalidades — DevForge

**Proyecto:** DevForge — Portal de Aprendizaje de Programación  
**Asignatura:** Lenguajes de Marcas y Sistemas de Gestión de Información (LMSGI)  
**Estudiante:** Matías Girbes Feliu (1.º Grado Superior DAM)  
**Fecha:** 24/10/2026  

---

## 1. Mapa del Sitio (Site Map)

El sitio web está estructurado con una arquitectura de información clara de nivel 2 para garantizar que cualquier contenido sea accesible en un máximo de 2 clics:

```text
DevForge (Raíz / index.html)
 ├── 1. Catálogo General (src/catalogo.html)
 ├── 2. Tutoriales y Guías (src/tutoriales.html)
 ├── 3. Ficha Técnica Python (src/detalle-python.html)
 └── 4. Sobre el Proyecto / Contacto (src/sobre-mi.html)
```

---

## 2. Boceto del Menú de Navegación

### Menú Principal (Global Navigation Bar)
El menú está dispuesto en la cabecera del sitio (`<header>`) y se repite de forma consistente en la parte superior de todas las páginas:

* **Marca / Logo:** `DevForge` (Enlace de retorno a `index.html`).
* **Enlaces de navegación:**
  1. **Inicio:** `index.html`
  2. **Catálogo:** `catalogo.html`
  3. **Tutoriales:** `tutoriales.html`
  4. **Curso Python:** `detalle-python.html`
  5. **Sobre el Proyecto:** `sobre-mi.html`

**Accesibilidad del Menú:**
* Implementado con `<nav aria-label="Navegación principal">`.
* Elemento activo marcado mediante el atributo `aria-current="page"`.
* Enlace invisible inicial `<a class="skip-link" href="#main-content">` para saltar directamente al contenido principal con el teclado.

---

## 3. Wireframes

### 3.1. Wireframe — Vista de Escritorio (Desktop Layout: >= 768px)

```text
+-------------------------------------------------------------------------+
| [DevForge]           [Inicio] [Catálogo] [Tutoriales] [Python] [Sobre]  |  <- Header / Nav
+-------------------------------------------------------------------------+
|                                                                         |
|  HERO BANNER:                                                           |
|  # Construye tu futuro programando desde cero                           |
|  Guías didácticas y código accesible para estudiantes de DAM.           |
|                                                                         |
+-------------------------------------------------------------------------+
|                                                                         |
|  SECCIÓN PRINCIPAL: Catálogo Comparativo                                 |
|  +-------------------------------------------------------------------+  |
|  | Tabla Accesible: Lenguaje | Paradigma | Tipado | Ficha Técnica   |  |
|  +-------------------------------------------------------------------+  |
|                                                                         |
+-------------------------------------------------------------------------+
|                                                                         |
|  FICHA DE ENTIDAD PRINCIPAL (Grid 2 Columnas):                          |
|  +---------------------------+ +-------------------------------------+  |
|  | FIGURE: Imagen / Captura  | | DETALLES:                           |  |
|  | [ Muestra de código ]     | | - Descripción del lenguaje          |  |
|  | Figcaption: Entorno IDE   | | - Lista de contenidos clave         |  |
|  |                           | | - Snippet de código con <pre><code> |  |
|  +---------------------------+ +-------------------------------------+  |
|                                                                         |
+-------------------------------------------------------------------------+
| (c) 2026 DevForge — Desarrollado por Matías Girbes Feliu (DAM)           |  <- Footer
+-------------------------------------------------------------------------+
```

### 3.2. Wireframe — Vista Móvil (Mobile Layout: < 768px)

```text
+-----------------------------------+
| [DevForge]                        |
| [≡ Menú de Navegación / Apilado]  |
|  - Inicio                         |
|  - Catálogo                       |
|  - Tutoriales                     |
|  - Curso Python                   |
+-----------------------------------+
|                                   |
| HERO BANNER:                      |
| # Construye tu futuro programando |
|                                   |
+-----------------------------------+
|                                   |
| TABLA ACCESIBLE                   |
| (Desplazamiento horizontal        |
|  mediante scroll en contenedor)   |
|                                   |
+-----------------------------------+
|                                   |
| FICHA DE ENTIDAD (Apilado Vertical)|
| +-------------------------------+ |
| | FIGURE: Imagen / Captura      | |
| +-------------------------------+ |
| | DETALLES DE LA ENTIDAD        | |
| | - Descripción                 | |
| | - Contenidos clave            | |
| | - Bloque <pre><code>          | |
| +-------------------------------+ |
|                                   |
+-----------------------------------+
| (c) 2026 DevForge                 |
+-----------------------------------+
```

---

## 4. Tabla de Funcionalidades con Criterios de Aceptación

| ID | Funcionalidad | Descripción | Criterios de Aceptación | Estado |
|---|---|---|---|---|
| **FUN-01** | Navegación Global Accesible | Menú presente en la cabecera de todas las páginas del sitio. | 1. Estructurado con `<nav>` y `<ul>`.<br>2. Incluye `aria-current="page"` en la página activa.<br>3. Incluye `.skip-link` al inicio. | ✅ Implementado |
| **FUN-02** | Catálogo de Lenguajes | Tabla comparativa de lenguajes (Python, Java, C++). | 1. Implementado con marcado semántico `<caption>`, `<thead>`, `<tbody>`.<br>2. Uso de `scope="col"` y `scope="row"` para accesibilidad.<br>3. Responsive con scroll horizontal en móviles. | ✅ Implementado |
| **FUN-03** | Ficha de Entidad Principal | Vista detallada del módulo de Python 3. | 1. Encabezado con versión y datos del lenguaje.<br>2. Inclusión de bloque de código con `<figure>`, `<pre>` y `<code>`.<br>3. Enlaces a la documentación oficial con `rel="noopener"`. | ✅ Implementado |
| **FUN-04** | Metadatos y SEO Básico | Configuración de cabeceras en todos los archivos HTML. | 1. Atributo `lang="es"` en `<html>`.<br>2. Etiquetas `<meta charset="UTF-8">` y `<meta name="viewport">`.<br>3. Etiquetas Open Graph (`og:title`, `og:description`, `og:image`). | ✅ Implementado |
| **FUN-05** | Recurso Multimedia | Integración de elementos gráficos adaptados. | 1. Uso de elemento semántico `<figure>` y `<figcaption>`.<br>2. Atributo `alt` descriptivo (no vacío y contextual). | ✅ Implementado |
| **FUN-06** | Cumplimiento WCAG 2.1 AA | Garantía de accesibilidad auditada. | 1. Indicador de foco visible en enlaces/botones (`:focus-visible`).<br>2. Ratio de contraste de texto superior a 4.5:1.<br>3. Registro de errores corregidos en `informe-accesibilidad.md`. | ✅ Implementado |
| **FUN-07** | Formulario accesible | Recogida de datos de contacto con validación HTML5. | 1. Campos asociados a sus etiquetas mediante `for`/`id`.<br>2. Ayudas vinculadas con `aria-describedby`.<br>3. Reglas `required`, `pattern`, `max` y `minlength`.<br>4. Casos documentados en `casos_de_prueba.md`. | ✅ Implementado |

---

## 5. Ubicación en la Estructura del Proyecto

Este documento debe guardarse en la carpeta `docs/` dentro del repositorio del proyecto:

```text
DevForge/
├── docs/
│   ├── memoria-proyecto.md
│   ├── informe-accesibilidad.md
│   └── diseno-y-funcionalidades.md   <-- [Guardar aquí este archivo]
├── evidencias/
│   └── ia/
│       └── registro-ia.md
└── src/
    ├── index.html
    ├── catalogo.html
    ├── tutoriales.html
    ├── detalle-python.html
    └── formulario.html
```