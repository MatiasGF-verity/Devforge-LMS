# Informe de Auditoría y Correcciones de Accesibilidad (Quincena 3)

**Proyecto:** DevForge  
**Asignatura:** Lenguajes de Marcas (LMSGI) — 1.ª Evaluación  
**Estudiante:** Matías Girbes Feliu (Grado Superior DAM)  
**Fecha:** 24/10/2026  

---

## 1. Resumen de la Auditoría (Actividad C5)
Se ha llevado a cabo una revisión integral de accesibilidad web sobre las páginas creadas (`index.html`, `catalogo.html`, `tutoriales.html` y `detalle-python.html`), evaluando el cumplimiento de las pautas **WCAG 2.1 Nivel AA**.

### Puntos comprobados:
* **Estructura semántica:** Uso adecuado de `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<figure>` y `<footer>`.
* **Navegación por teclado:** Presencia de enlace de salto rápido (`.skip-link`) y visualización clara del foco en enlaces y botones.
* **Tablas de datos:** Verificación de `<caption>`, `<thead>`, `<tbody>` y atributos `scope="col"` / `scope="row"` en la tabla del catálogo.
* **Imágenes y multimedia:** Comprobación del atributo `alt` descriptivo en imágenes y marcado `<figcaption>` en bloques `<figure>`.
* **Metadatos y contraste:** Verificación del atributo `lang="es"`, metadatos `<meta name="viewport">` y contraste de texto superior a 4.5:1.
* **Formulario:** Comprobación de etiquetas asociadas, agrupación con `<fieldset>`/`<legend>`, mensajes mediante `aria-describedby` y foco visible en los controles.

---

## 2. Registro de Errores Detectados y Corregidos (Actividad C6)

| ID | Página | Error Detectado | Pauta WCAG Afectada | Corrección Aplicada |
|---|---|---|---|---|
| ERR-01 | Global | Falta de mecanismo para saltar bloques de navegación en teclado. | 2.4.1 Evitar bloques (A) | Se añadió `<a class="skip-link" href="#main-content">` al inicio de cada documento. |
| ERR-02 | `catalogo.html` | Celdas de cabecera de la tabla sin asociación explícita de fila/columna. | 1.3.1 Info y relaciones (A) | Se incluyeron los atributos `scope="col"` en `<th>` de cabecera y `scope="row"` en celdas identificadoras de fila. |
| ERR-03 | Global | El menú de navegación no indicaba la página activa para lectores de pantalla. | 4.1.2 Nombre, función, valor (A) | Se implementó el atributo `aria-current="page"` en el enlace correspondiente a la página actual. |
| ERR-04 | `index.html` | Imagen descriptiva con atributo `alt` vago ("imagen de codigo"). | 1.1.1 Contenido no textual (A) | Se cambió a un texto descriptivo y contextualizado ("Demostración de sintaxis limpia de Python en un editor de código"). |
| ERR-05 | Global | Ausencia del elemento `<main>` explícito con identificador para anclaje. | 1.3.1 Info y relaciones (A) | Se envolvió todo el contenido principal dentro de `<main id="main-content">`. |
| ERR-06 | `formulario.html` | Formulario sin reglas nativas ni relación explícita entre campos y ayudas. | 1.3.1 Info y relaciones (A), 3.3.1 Identificación de errores (A) | Se añadieron `label for`, `required`, `pattern`, `max`, `minlength` y `aria-describedby`. |

---

## 3. Conclusión de Accesibilidad
El sitio **DevForge** cumple con las especificaciones del estándar HTML5 y las directrices WCAG 2.1 AA exigidas en la Quincena 3, garantizando que tanto usuarios con tecnología de asistencia (lectores de pantalla) como usuarios de navegación por teclado puedan acceder de forma clara a los contenidos.