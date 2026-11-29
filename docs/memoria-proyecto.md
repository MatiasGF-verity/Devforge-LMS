## Ficha técnica del proyecto

| Campo | Respuesta |
| :--- | :--- |
| **Nombre y eslogan** | DevForge — «Construye tu futuro programando desde cero con recursos prácticos.» |
| **Descripción en una frase** | DevForge es un centro de recursos educativos en línea que ofrece tutoriales prácticos y guías de lenguajes de programación para estudiantes y desarrolladores principiantes. |
| **Público objetivo** | Estudiantes de ciclos formativos de informática (ASIX/DAM) y principiantes autodidactas de 16 a 35 años que buscan aprender desarrollo web y de software desde cero. |
| **Objetivo principal** | Enseñar los fundamentos de la programación y el desarrollo de software de manera accesible, estructurada y orientada a la práctica. |
| **Menú principal** | Inicio, Catálogo, Tutoriales, Recursos, Comunidad, Contacto. |
| **Las 10 páginas** | `index.html`, `catalogo.html`, `tutoriales.html`, `detalle-python.html`, `detalle-java.html`, `detalle-cpp.html`, `recursos.html`, `comunidad.html`, `contacto.html`, `aviso-legal.html`. |
| **Funcionalidades imprescindibles** | Menú de navegación accesible, tabla de lenguajes con marcado semántico, ficha detallada, formulario de contacto con validación en JavaScript y metadatos completos. |
| **Datos JSON / XML / RSS** | Catálogo de lenguajes y recursos cargados mediante JSON; consultas técnicas estructuradas en XML; canal RSS para la publicación de actualizaciones y novedades. |
| **Paleta y tipografías** | Fondo (`#0f172a`), Texto (`#334155`), Enlace/Acento (`#38bdf8`), Blanco (`#ffffff`). Tipografía principal: *Inter* (sans-serif). |
| **Estructura de carpetas** | `docs/` (memoria y documentación), `src/` (ficheros HTML, CSS, JS, datos JSON/XML e imágenes). |

# Bloque A

### 1. Nombre y eslogan
* **Nombre del sitio:** DevForge
* **Eslogan:** Construye tu futuro programando desde cero con recursos prácticos.

### 2. Descripción general
DevForge es un sitio web educativo enfocado en ofrecer guías, tutoriales y recursos prácticos sobre lenguajes de programación como Python, Java y C++. Está diseñado para estudiantes y desarrolladores principiantes que buscan iniciarse en el desarrollo de software de forma estructurada y guiada. Reúne ejemplos de código, documentación clara y herramientas de consulta rápida para facilitar el aprendizaje técnico paso a paso.

### 3. Problema o necesidad que resuelve
DevForge resuelve la dispersión de información y la falta de recursos en español claros, bien estructurados y directos para quienes se inician en la programación. El sitio merece existir porque centraliza en un único entorno accesible material teórico y práctico especialmente adaptado a perfiles formativos de informática, evitando explicaciones confusas o la presencia de publicidad masiva que dificulte el estudio.

### 4. Objetivos del sitio
* **Objetivo principal:** Enseñar los fundamentos de la programación y el desarrollo de software a principiantes de forma intuitiva y orientada a la práctica.
* **Objetivos secundarios:**
  * Fomentar el uso de buenas prácticas de código desde las primeras etapas de aprendizaje.
  * Servir como un repositorio de consulta rápida de sintaxis y librerías para estudiantes y autodidactas.

### 5. Experiencia del usuario
* **Lo que debe entender en los primeros 30 segundos:** Que se encuentra en una plataforma de aprendizaje de programación donde puede elegir un lenguaje de estudio y acceder directamente a manuales y ejemplos sin rodeos.
* **Acción final esperada:** Que el usuario consulte los manuales de programación, revise los fragmentos de código de ejemplo y utilice el catálogo como herramienta habitual de estudio.

### 6. Diferenciación frente a competidores
* **Sitios web similares existentes:** W3Schools y Tutoriales Programación Ya.
* **Mejoras aportadas por DevForge:** Presenta una interfaz más limpia y directa, adaptada específicamente al itinerario de formación de ciclos informáticos (como ASIX/DAM), libre de distracciones y con un enfoque enfocado totalmente en el uso directo de ejemplos prácticos.

### 7. Responsable del sitio
El sitio está desarrollado y mantenido por **Matías Girbes Feliu**, quien se presenta ante el visitante como estudiante y desarrollador del proyecto, aportando transparencia respecto a la autoría y gestión de los contenidos.

### 8. Tono de comunicación
El tono es **cercano pero técnico**. Esta elección se debe a que el público objetivo son estudiantes y principiantes que necesitan rigurosidad en la definición de conceptos informáticos, pero explicados con una redacción clara y directa que no resulte densa ni excesivamente formal.

# Bloque B

### 1. Usuario tipo principal (Persona ficticia)

* **Nombre:** Álex Martínez
* **Edad:** 19 años
* **Profesión / Estado:** Estudiante de primer año de un Ciclo Formativo de Grado Superior de Informática (DAM/ASIX).
* **Conocimientos previos:** Conocimientos informáticos básicos a nivel de usuario, pero principiante en programación. Conoce conceptos muy generales pero se atasca frecuentemente con la sintaxis y la lógica.
* **Dispositivo habitual:** Laptop/Ordenador de sobremesa principalmente mientras estudia, aunque también consulta la web desde el móvil en el transporte público.
* **Motivo de visita:** Buscar explicaciones sencillas y ejemplos prácticos para entender los conceptos de clase y resolver dudas en la entrega de sus prácticas académicas.

### 2. Segundo perfil de usuario

* **Nombre:** Laura Gómez
* **Edad:** 34 años
* **Profesión / Estado:** Diseñadora gráfica interesada en hacer un reskilling hacia la maquetación y el desarrollo web.
* **Conocimientos previos:** Experiencia amplia en herramientas de diseño y nociones muy básicas de HTML, pero nula experiencia con lógica de programación orientada a objetos o scripts estructurados.
* **Dispositivo habitual:** Ordenador de sobremesa con pantalla de alta resolución y tablet.
* **Motivo de visita:** Buscar una guía didáctica sin tecnicismos innecesarios para aprender bases de código por su cuenta de forma estructurada a su propio ritmo.

### 3. Preguntas o dudas del usuario al llegar

1. ¿Por qué lenguaje de programación debería empezar si soy principiante?
2. ¿Los ejemplos de código que hay aquí funcionan directamente o necesito instalar librerías complejas?
3. ¿Cómo está organizada la información dentro del sitio para encontrar un tema específico rápido?
4. ¿Esta web ofrece contenido actualizado y adaptado a lo que piden en el ámbito académico o profesional?
5. ¿Es necesario registrarse o pagar alguna suscripción para ver los tutoriales completos?

### 4. Necesidades de accesibilidad consideradas

* **Baja visión / Daltonismo:** Selección de un contraste elevado entre texto y fondo (cumpliendo estándares WCAG AAA), junto con un esquema de colores para el código que no dependa únicamente del color para transmitir significado sintáctico.
* **Navegación con teclado:** Indicadores de foco (`outline`) claramente visibles en enlaces, botones y menús para usuarios que naveguen sin ratón usando la tecla `Tab`.
* **Lectores de pantalla:** Empleo estricto de HTML semántico (`<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`) y atributos `aria-label` en elementos interactivos o iconos.
* **Conexiones lentas:** Optimización de activos web (imágenes ligeras en formatos WebP/SVG, código CSS/JS limpio y ligero) para garantizar una carga veloz incluso con redes móviles reducidas.

### 5. Idioma de la web e implicaciones

La web estará redactada íntegramente en **español**. 

* **Atributo `lang`:** El elemento raíz del documento configurará explícitamente `<html lang="es">`.
* **Implicaciones:** Garantiza que los lectores de pantalla sinteticen la voz con la pronunciación y entonación correctas en español, y facilita que los motores de búsqueda clasifiquen e indexen correctamente el sitio para usuarios hispanohablantes.

### 6. Dispositivo principal y decisiones de diseño

Aunque el sitio es totalmente responsivo, se prevé un uso **predominante desde ordenador de sobremesa y portátil**, ya que los usuarios suelen consultar la documentación mientras escriben código en sus entornos de desarrollo (IDE).

* **Impacto en el diseño:**
  * **En escritorio:** Se aprovecha el ancho de pantalla para mostrar bloques de código legibles, menús laterales navegables y estructuras multinivel.
  * **En móvil:** Se simplifica la navegación mediante un menú desplegable (hamburguesa) y se habilitan desbordamientos horizontales con desplazamiento en los bloques de código para evitar que rompan la maquetación.

# Bloque C

### 1. Árbol de navegación (Mapa del sitio)

El sitio web está estructurado de manera jerárquica y clara para facilitar la navegación rápida a cualquier apartado técnico:

* **Inicio (`index.html`)**
  * Presentación general y buscador/acceso rápido.
  * Destacados de lenguajes principales.
* **Lenguajes (`pages/lenguajes.html`)**
  * **Python (`pages/python.html`)**
    * Introducción y Sintaxis básica.
    * Estructuras de control y Funciones.
    * Proyectos prácticos.
  * **Java (`pages/java.html`)**
    * Fundamentos y Programación Orientada a Objetos.
    * Colecciones y Manejo de excepciones.
  * **C++ (`pages/cpp.html`)**
    * Punteros, Memoria y Estructuras de datos.
* **Recursos y Herramientas (`pages/recursos.html`)**
  * Cheatsheets (hojas de atajos de sintaxis).
  * Entornos de desarrollo recomendados (IDEs).
* **Sobre el proyecto (`pages/sobre-mi.html`)**
  * Información del desarrollador.
  * Formulario de contacto y sugerencias.

### 2. Contenido de cada sección

* **Inicio:** Mensaje de bienvenida, breve explicación del valor de la plataforma, accesos directos a los 3 lenguajes principales y un bloque con las últimas novedades o tutoriales añadidos.
* **Lenguajes:** Índice general con fichas resumen de cada lenguaje (nivel de dificultad, casos de uso principales, requisitos).
* **Páginas temáticas de Lenguajes (Python, Java, C++):** Manuales divididos por bloques teóricos con fragmentos de código interactivos/copiables y explicaciones línea por línea.
* **Recursos y Herramientas:** Selección de enlaces a documentación oficial, descargas de software esencial y tablas comparativas de herramientas.
* **Sobre el proyecto:** Reseña personal de Matías Girbes Feliu, visión del proyecto y canal de contacto para aportaciones o dudas de la comunidad.

### 3. Wireframes / Bocetos de diseño

Para la concepción visual de las páginas principales se han planteado esquemas limpios alineados con un diseño responsivo:

* **Página de Inicio (`index.html`):**
  * *Header:* Logotipo a la izquierda, menú de navegación principal a la derecha.
  * *Hero section:* Título impactante, eslogan y botón de llamada a la acción (*"Comienza a aprender"*).
  * *Grid de contenidos:* 3 tarjetas destacadas (Python, Java, C++) con iconos y breves descripciones.
  * *Footer:* Enlaces secundarios, avisos de accesibilidad y créditos.

* **Página de Contenido Técnico (Ej. `python.html`):**
  * *Estructura a dos columnas en escritorio:*
    * Menú lateral (*Sidebar*) fijo a la izquierda con el índice de contenidos de la lección.
    * Área principal de contenido a la derecha con títulos semánticos, párrafos explicativos y bloques de código con resaltado sintáctico.
  * *En dispositivos móviles:* El menú lateral se repliega en la parte superior como índice desplegable para optimizar la lectura vertical.

### 4. Fuentes de información y derechos de autor

* **Contenido textual:** Redacción propia basada en la experiencia académica y documentación pública oficial de Python (*python.org*), Java (*docs.oracle.com*) y C++ (*cppreference.com*).
* **Ejemplos de código:** Elaboración propia y libre de derechos para uso educativo bajo licencia MIT.
* **Recursos gráficos e iconos:** Iconos en formato SVG vectorial procedentes de repositorios de código abierto (*Lucide Icons* / *FontAwesome*) y tipografías gratuitas de *Google Fonts* (Inter para cuerpo de texto y Fira Code para bloques de código).

### 5. Frecuencia de actualización

El contenido del sitio web se actualizará con una frecuencia **quincenal / mensual**, añadiendo nuevos ejercicios resueltos, corrigiendo posibles erratas reportadas por los usuarios y ampliando las guías de sintaxis a medida que avancen los bloques del curso.

# Bloque D

### 1. Paleta de colores

La selección cromática de DevForge está pensada para ofrecer una estética moderna, centrada en el desarrollo de software y orientada a reducir la fatiga visual durante sesiones prolongadas de lectura de código.

* **Color primario (Azul marca / Técnico):** `#2563EB` (Royal Blue)
  * *Uso:* Botones principales, enlaces activos, elementos destacados de la interfaz y logotipos.

* **Color secundario (Acento / Código):** `#06B6D4` (Cyan)
  * *Uso:* Subrayados de énfasis, detalles de sintaxis, bordes interactivos y llamadas a la acción secundarias.

* **Fondos:**
  * *Modo Claro (Principal):* `#F8FAFC` (Blanco / Gris neutro frío para evitar deslumbramientos).
  * *Modo Oscuro / Bloques de código:* `#0F172A` (Azul oscuro profundo para el visor de sintaxis).

* **Texto y neutros:**
  * *Texto principal:* `#0F172A` (Gris oscuro casi negro para garantizar el máximo contraste).
  * *Texto secundario:* `#475569` (Gris medio para subtítulos o fechas).
  * *Fondo de tarjetas:* `#FFFFFF` (Blanco puro sobre fondo gris neutro).

* **Garantía de accesibilidad y contraste:**
  * Todas las combinaciones de texto sobre fondo cumplen con la relación de contraste mínima de 4.5:1 exigida por el estándar **WCAG 2.1 AA** (alcanzando 7:1 / **AAA** en la combinación de texto principal e hipervínculos).

### 2. Tipografía

Se han seleccionado dos familias tipográficas de uso libre a través de *Google Fonts*, diferenciando con claridad el texto de lectura del código fuente:

* **Tipografía principal (Cuerpo de texto y títulos):** `Inter`, sans-serif.
  * *Justificación:* Diseñada específicamente para pantallas de alta densidad. Presenta una excelente legibilidad a tamaños pequeños y una estructura geométrica clara en títulos.
  * *Jerarquía de tamaños y pesos:*
    * `h1`: 2.25rem (36px), Bold (700)
    * `h2`: 1.75rem (28px), SemiBold (600)
    * `h3`: 1.25rem (20px), SemiBold (600)
    * `body`: 1rem (16px), Regular (400), con un `line-height` de 1.6 para facilitar la lectura.

* **Tipografía secundaria (Bloques de código y sintaxis):** `Fira Code`, monospace.
  * *Justificación:* Es una fuente monoespaciada de alta claridad visual que soporta ligaduras de programación (como `!=`, `==`, `=>`), facilitando la lectura de fragmentos de código sin confusiones entre caracteres similares (como la `l` minúscula, el `1` o la `I` mayúscula).

### 3. Iconografía y elementos visuales

* **Estilo de iconos:** Iconografía vectorial en formato SVG (usando bibliotecas de estilo limpio como *Lucide Icons*). Se emplearán iconos de trazo sencillo (*outline*) con un grosor de línea uniforme de 2px.
* **Propósito:** Acompañar a las secciones principales (un icono representativo para Python, Java, C++, herramientas de búsqueda, enlaces externos), mejorando la escaneabilidad visual sin recargar la interfaz.
* **Consistencia visual:** Redondeo uniforme de bordes (`border-radius: 8px`) en tarjetas, botones y contenedores para mantener un aspecto moderno, profesional y cohesionado.

# Bloque E

### 1. Pautas de accesibilidad aplicadas (WCAG 2.1)

El desarrollo de DevForge sigue los principios fundamentales del estándar **WCAG 2.1 nivel AA** para asegurar que el contenido sea accesible para cualquier usuario, independientemente de sus capacidades físicas o técnicas:

* **Perceptible:**
  * **Alternativas textuales (`alt`):** Todas las imágenes del sitio cuentan con descripciones explícitas en el atributo `alt`. Las imágenes puramente decorativas se marcan con `alt=""` o se implementan vía CSS.
  * **Contraste de color:** Se garantiza una relación de contraste mínima de 4.5:1 para el texto normal y de 3:1 para elementos de la interfaz interactivos respecto a su fondo.
  * **Adaptabilidad:** La estructura HTML permite reorganizar el contenido sin perder información ni significado mediante etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`).

* **Operable:**
  * **Accesibilidad por teclado:** Toda la funcionalidad del sitio es navegable utilizando la tecla `Tab`, `Shift + Tab` y `Enter/Espacio`.
  * **Foco visible (`:focus-visible`):** Se ha diseñado un indicador de foco con alto contraste (anillo de color azul/cian) para evitar que el usuario pierda la referencia visual de dónde se encuentra.
  * **Evitar trampas de foco:** No existen modales ni componentes que bloqueen la navegación libre por la página mediante teclado.

* **Comprensible:**
  * **Idioma de la página (`lang="es"`):** Indicado adecuadamente en la etiqueta `<html>` para que los lectores de pantalla utilicen la sintaxis y voz correctas.
  * **Consistencia:** Las barras de navegación y los componentes visuales mantienen la misma ubicación y comportamiento en todas las páginas del sitio.

* **Robusto:**
  * **Compatibilidad:** El código HTML5 y CSS3 está validado según los estándares del W3C, lo que garantiza una interpretación uniforme entre distintos navegadores (Chrome, Firefox, Safari, Edge) y tecnologías de asistencia.

### 2. Estructura de encabezados (Jerarquía H1-H6)

Para facilitar la navegación con lectores de pantalla y estructurar correctamente la información, se aplica una estricta jerarquía lógica sin saltar niveles:

* **`<h1>` (Título principal):** Único por página (`<header>` o inicio del `<main>`). Define el tema central de la página (ej. *"DevForge: Aprende Python desde cero"*).
* **`<h2>` (Secciones principales):** Subdividen los bloques principales del contenido (ej. *"Sintaxis básica"*, *"Ejemplos prácticos"*).
* **`<h3>` (Subsecciones):** Agrupan conceptos dentro de un `<h2>` (ej. *"Declaración de variables"*, *"Tipos de datos"*).
* **`<h4>` a `<h6>`:** Reservados exclusivamente para desgloses técnicos profundos o componentes específicos dentro de widgets complejos.

### 3. Usabilidad y experiencia de usuario (UX)

* **Legibilidad:** Distancia entre líneas (`line-height: 1.6`), ancho máximo de contenedor para bloques de texto (`max-width: 75ch`) para evitar líneas excesivamente largas que dificulten la lectura.
* **Respuesta visual:** Todos los elementos interactivos (botones, enlaces, tarjetas) incluyen estados visuales claros (`:hover`, `:active`, `:focus`) con transiciones suaves.
* **Diseño responsivo:** Adaptación completa a pantallas móviles, tablets y ordenadores mediante consultas de medios (`media queries`) adaptables y un enfoque *Mobile-First*.

### 4. Pruebas y verificación de accesibilidad

La calidad y accesibilidad de la web se verificarán mediante las siguientes herramientas y pruebas manuales:

1. **WAVE Web Accessibility Evaluation Tool:** Evaluación de la estructura de etiquetas, contraste y ausencia de atributos `alt` faltantes.
2. **Lighthouse (Google Chrome DevTools):** Auditoría automatizada buscando alcanzar una puntuación mínima de **95+ en Accesibilidad y Buenas Prácticas**.
3. **Navegación manual solo con teclado:** Comprobación directa navegando la web sin utilizar el ratón para asegurar que todos los enlaces y controles son alcanzables y activables.
4. **Lectores de pantalla:** Pruebas puntuales utilizando herramientas integradas como *VoiceOver* (macOS/iOS) o *NVDA* (Windows).

# Bloque F

### 1. Tecnologías empleadas

DevForge se ha desarrollado utilizando un conjunto de tecnologías web estándares y ligeras, enfocadas en garantizar la compatibilidad universal, una alta velocidad de carga y un mantenimiento sencillo:

* **HTML5:** Marcado semántico y estructurado según los estándares del W3C, garantizando la accesibilidad nativa y el correcto procesamiento SEO.

* **CSS3:** Estilizado mediante CSS moderno utilizando variables CSS (*Custom Properties*), diseño responsivo con *CSS Grid* y *Flexbox*, sin dependencia de *frameworks* pesados para mantener el código al mínimo.

* **JavaScript (Vanilla JS):** Código JavaScript puro (sin librerías externas) para gestionar la interactividad ligera, como el menú responsivo móvil, la copia rápida de fragmentos de código al portapapeles y los filtros de búsqueda.

### 2. Estrategia de optimización del rendimiento (Performance)

Para asegurar una experiencia de usuario rápida e instantánea, se han aplicado diversas técnicas de optimización en los recursos web:

* **Optimización de imágenes:**

  * Uso de formatos de última generación como **WebP** y gráficos vectoriales **SVG** para iconos e ilustraciones.

  * Implementación del atributo `loading="lazy"` en imágenes secundarias para diferir su carga hasta que el usuario se desplace hacia ellas.

  * Definición explícita de los atributos `width` y `height` en las imágenes para evitar saltos de maquetación (*Cumulative Layout Shift - CLS*).

* **Optimización de código y recursos:**

  * Minificación de archivos CSS y JavaScript para la versión de producción.

  * Carga asíncrona de tipografías desde Google Fonts utilizando `rel="preconnect"` y la propiedad `font-display: swap` para prevenir el bloqueo del renderizado.

  * Ausencia de librerías de terceros pesadas (como jQuery o Bootstrap), reduciendo el peso total de la página por debajo de 500 KB.

### 3. Métricas clave de rendimiento (Core Web Vitals)

Se establecen como objetivo los siguientes umbrales de rendimiento, auditados a través de **Google Lighthouse**:

* **Performance:** > 90/100

* **Accessibility:** > 95/100

* **Best Practices:** > 95/100

* **SEO:** > 90/100

* **LCP (Largest Contentful Paint):** < 2.5 segundos.

* **FID / INP (Interaction to Next Paint):** < 200 ms.

* **CLS (Cumulative Layout Shift):** < 0.1.

### 4. Estructura de carpetas y archivos del proyecto

El proyecto mantiene una organización limpia y modular en el repositorio:

```text
devforge/
├── index.html
├── README.md
├── css/
│   ├── styles.css
│   └── components/
├── js/
│   └── main.js
├── assets/
│   ├── images/
│   └── icons/
├── pages/
│   ├── lenguajes.html
│   ├── python.html
│   ├── java.html
│   ├── cpp.html
│   ├── recursos.html
│   └── sobre-mi.html
└── docs/
    └── memoria-proyecto.md
```
# Bloque G

### 1. Plataforma de alojamiento (Hosting) y despliegue

El sitio web DevForge se despliega y aloja de forma gratuita y continua utilizando **GitHub Pages**, integrado directamente con el repositorio del proyecto:

* **Plataforma:** GitHub Pages.

* **Ventajas:** Integración nativa con control de versiones Git, tiempos de respuesta rápidos mediante red CDN global, certificado SSL gratuito (HTTPS automático) y despliegue automatizado en cada actualización de la rama principal.

* **Flujo de trabajo de despliegue:**

  1. Desarrollo y pruebas locales en entornos de trabajo aislados.

  2. Subida de cambios verificados a la rama `main` del repositorio de GitHub.

  3. Despliegue automático (*CI/CD*) a través de GitHub Actions hacia el servidor de producción.

### 2. Gestión de dominio y seguridad

* **Dominio:** En la fase inicial se utiliza la subdominación gratuita proporcionada por GitHub (`https://matias-girbes.github.io/devforge/`). Se plantea la compra de un dominio personalizado en una fase posterior (ej. `devforge.dev` o `devforge.es`).

* **Seguridad (HTTPS):** Certificado TLS/SSL activo por defecto para garantizar comunicaciones cifradas y la integridad del tráfico de los visitantes.

### 3. Control de versiones y flujo de trabajo (Git)

* **Sistema de control de versiones:** Git hosted en **GitHub**.

* **Estrategia de ramas:**

  * `main`: Rama de producción estable. Únicamente contiene código probado y listo para el público.

  * `feature/*` o `dev`: Ramas de trabajo secundarias para el desarrollo de nuevas secciones, corrección de errores o pruebas de estilo antes de integrarse mediante *Pull Requests*.

* **Historial de commits:** Mensajes de commit claros, descriptivos y en español utilizando convenciones (ej. `feat: añade sección de C++`, `fix: corrige error de contraste en pie de página`).

### 4. Plan de mantenimiento y actualizaciones

Para asegurar la vigencia y estabilidad del sitio a largo plazo, se establece la siguiente rutina de mantenimiento:

* **Mantenimiento preventivo (Mensual):**

  * Auditorías periódicas con *Lighthouse* para detectar regresiones de rendimiento o accesibilidad.

  * Comprobación automática de enlaces rotos (*broken links*) tanto internos como externos.

* **Mantenimiento correctivo:**

  * Solución inmediata de posibles erratas en ejemplos de código o fallos de maquetación reportados a través del formulario de contacto.

* **Mantenimiento evolutivo (Trimestral):**

  * Incorporación de nuevos ejemplos de código y actualización de sintaxis según evolucionen las versiones de Python, Java y C++.

# Bloque H

### 1. Conclusión general y valoración personal

El desarrollo de DevForge ha representado un reto formativo completo que me ha permitido consolidar mis conocimientos técnicos en maquetación semántica, accesibilidad web y optimización de rendimiento. A lo largo del proyecto, he logrado transformar la idea inicial de crear un espacio educativo en un sitio web funcional, accesible y visualmente limpio.

La principal lección aprendida ha sido comprobar la importancia del diseño semántico y modular desde la fase inicial. Diseñar respetando los estándares de accesibilidad (WCAG 2.1 AA) y cuidando la jerarquía de contenidos no solo facilita la vida a usuarios con tecnologías de asistencia, sino que también mejora sustancialmente la experiencia general de navegación y el posicionamiento SEO.

Como punto a destacar, la integración fluida de fragmentos de código sin comprometer la velocidad de carga ni el contraste visual ha sido un gran logro técnico, sentando una base sólida para continuar ampliando la plataforma en el futuro.

---

### 2. Líneas futuras de desarrollo

Para evolucionar DevForge más allá de esta entrega inicial, tengo planificadas las siguientes mejoras y nuevas funcionalidades:

* **Filtro interactivo de ejercicios:** Implementar un buscador por etiquetas (ej. `#bucles`, `#listas`, `#POO`) mediante JavaScript para que el usuario pueda localizar ejemplos concretos rápidamente.

* **Compilador / Ejecutor de código en el navegador:** Integrar un editor de código interactivo (*web sandbox*) para que los estudiantes puedan probar y modificar los fragmentos de Python o Java en tiempo real sin salir de la web.

* **Sección de test y autoevaluación:** Diseñar cuestionarios breves tipo test al final de cada lección para que los usuarios puedan comprobar su nivel de comprensión de la materia.

* **Modo Oscuro / Claro interactivo:** Añadir un conmutador manual en el menú superior para que los usuarios elijan el esquema de color que prefieran según la iluminación de su entorno.

---

### 3. Ficha Técnica del Proyecto

A continuación se resume la ficha técnica oficial del proyecto DevForge:

| Campo | Detalle / Valor |
| :--- | :--- |
| **Nombre del proyecto** | DevForge |
| **Eslogan** | Construye tu futuro programando desde cero con recursos prácticos. |
| **Autor / Desarrollador** | Matías Girbes Feliu |
| **Módulo profesional** | Lenguajes de Marcas y Sistemas de Gestión de Información (LMSGI 0373) |
| **Tecnologías utilizadas** | HTML5, CSS3, JavaScript (Vanilla), Git, GitHub Pages |
| **Estándar de Accesibilidad** | WCAG 2.1 Nivel AA |
| **Rendimiento objetivo** | Google Lighthouse 95+ (Performance, Accessibility, SEO) |
| **Licencia de contenidos** | MIT / Uso educativo libre |
| **URL del repositorio** | `https://github.com/matias-girbes/devforge` |
| **URL de publicación** | `https://matias-girbes.github.io/devforge/` |

---

### 4. Preguntas iniciales para la tutoría con el profesorado

De cara a la revisión del proyecto en tutoría, me gustaría consultar los siguientes aspectos puntuales para afinar la entrega:

1. **Estructura de archivos:** ¿Es preferible mantener las páginas de lenguajes (`python.html`, `java.html`) dentro de una subcarpeta `pages/` o conviene dejarlas en la raíz del proyecto para simplificar las rutas en GitHub Pages?

2. **Acceso a hojas de estilo en fragmentos de código:** Para el resaltado sintáctico de los ejemplos de código, ¿es recomendable seguir utilizando CSS propio minimalista o se valora positivamente la inclusión de una librería ligera como *Prism.js* vía CDN?

3. **Criterios de validación del W3C:** ¿Se requiere adjuntar captura de pantalla de la validación sin errores del W3C en la carpeta `evidencias/` o basta con incluir la justificación en la memoria?
