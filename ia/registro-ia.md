# Registro de Uso de Inteligencia Artificial (IA-1 a IA-10)

**Estudiante:** Matías Girbes Feliu  
**Ciclo:** Grado Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)  
**Módulo:** Lenguajes de Marcas y Sistemas de Gestión de Información  
**Proyecto:** DevForge  

---

## Tabla Resumen de Registros

| Fecha | Herramienta | Prompt (resumen) | Qué aprendí | Cómo lo verifiqué | Qué modifiqué yo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **14/10/2026** | Gemini | Explicación de HTML semántico vs. `<div>` | La diferencia entre estructura semántica y contenedores genéricos para SEO y lectores de pantalla. | Validador del W3C y documentación MDN. | Adapté los elementos del layout de DevForge a `<main>`, `<nav>` y `<footer>`. |
| **15/10/2026** | Gemini | Entrevista de 10 preguntas para detectar ambigüedades | A detallar los casos de uso para perfiles de reorientación profesional y navegación por teclado. | Revisión de las respuestas en los Bloques A y B de la memoria. | Añadí el perfil de Laura (reskilling) y especifiqué el soporte `lang="es"`. |
| **16/10/2026** | Gemini | Evaluación de usabilidad del menú de navegación | Los principios de consistencia y accesibilidad (foco visible y etiquetas `aria-label`). | Prueba manual navegando con la tecla `Tab`. | Reduje los niveles de menú y simplifiqué las etiquetas de enlace. |
| **17/10/2026** | Copilot | Explicación línea a línea del `index.html` | El propósito exacto de los metadatos `viewport` y los atributos de accesibilidad. | Especificación oficial de HTML5 en MDN. | Corregí la jerarquía de los encabezados de `<h1>` a `<h3>`. |
| **18/10/2026** | Copilot | Generación de cabecera accesible con `aria-current` | Cómo utilizar `aria-current="page"` para informar al lector de pantalla de la ruta activa. | Validación HTML W3C. | Agregué manualmente el enlace invisible "Saltar al contenido principal". |
| **19/10/2026** | Copilot | Ejercicio de detección de 5 errores de accesibilidad | Identificación rápida de fallos comunes como imágenes sin `alt` y saltos de `<h1>` a `<h3>`. | Extensión WAVE y Lighthouse. | Reescribí el código corregido aplicando las etiquetas correctas. |
| **20/10/2026** | Gemini | Simulación de lectura con lector de pantalla | El impacto de los atributos `scope="col"` en tablas extensas para la comprensión auditiva. | Simulación con el lector de pantalla VoiceOver. | Estructuré el encabezado de la tabla con `<caption>` y `<thead>`. |
| **21/10/2026** | Gemini | Conceptos explicados para 12 años (JSON, Metadatos, Contraste) | Analogías para entender el intercambio de datos estructurados y métricas WCAG. | Documentación de la W3C WCAG 2.1. | Escribí mis propias explicaciones con ejemplos de código de DevForge. |
| **22/10/2026** | Gemini | Cuestionario de 10 preguntas sobre HTML5 y accesibilidad | Repaso de conceptos de especificidad CSS y orden de tabulación nativo. | Corrección guiada de la IA y consulta de apuntes. | Elaboré un plan de repaso enfocado en etiquetas de formulario accesible. |
| **23/10/2026** | Gemini | Verificación de discrepancias en respuestas de la IA | Que la IA a veces genera atributos obsoletos o atributos `aria` innecesarios. | Comparación directa con la documentación oficial de MDN. | Descarté el uso del atributo `role="navigation"` en la etiqueta nativa `<nav>`. |

---

## Actividades Detalladas

### Actividad IA-1. Configuración y primera conversación (Gemini)
* **Prompt enviado:** *«Actúa como profesor de Lenguajes de Marcas para un estudiante principiante de DAM. Explícame en 10 líneas qué es HTML semántico y por qué es mejor usar `<nav>`, `<main>` y `<footer>` que usar solo `<div>`. Termina con 3 preguntas de comprensión para que yo las responda.»*
* **Preguntas recibidas:**
  1. ¿Qué problema causa a un lector de pantalla un sitio web construido únicamente con etiquetas `<div>`?
  2. ¿Qué ventaja tiene el uso de HTML semántico para el posicionamiento en motores de búsqueda (SEO)?
  3. Si colocas el menú de navegación dentro de una etiqueta `<nav>`, ¿qué información le estás transmitiendo al navegador?
* **Respuestas del estudiante (Matías):**
  1. Que el lector de pantalla no puede distinguir las zonas importantes del documento ni saltar directamente al menú o al contenido principal.
  2. Permite a los buscadores indexar la información según su importancia real.
  3. Le indica explícitamente que esos enlaces forman el bloque principal de navegación del sitio.
* **Reflexión personal:** He aprendido que las etiquetas semánticas aportan significado y estructura lógica al documento, beneficiando tanto a la accesibilidad como al SEO.

---

### Actividad IA-2. Entrevistador de proyecto (Gemini)
* **Prompt enviado:** *«Eres un consultor web que entrevista a un cliente. Este es mi proyecto: [Bloques A y B de DevForge]. Hazme UNA pregunta cada vez para detectar lo que falta o es ambiguo. Después de 10 preguntas, resume qué información falta para describir bien mi web. No me des soluciones, solo preguntas.»*
* **3 Mejoras realizadas tras el ejercicio:**
  1. Definición explícita del idioma nativo del sitio (`lang="es"`).
  2. Aclaración del soporte para dispositivos móviles en pantallas de baja resolución.
  3. Inclusión de un segundo arquetipo de usuario enfocado en reciclaje profesional (*reskilling*).

---

### Actividad IA-3. Crítica del menú de navegación (Gemini)
* **Prompt enviado:** *«Evalúa este menú de navegación desde la usabilidad y la accesibilidad: [Menú del Bloque C]. Para cada elemento dime si la etiqueta es clara, si el orden es lógico y qué problema podría tener un usuario novato o con lector de pantalla. Propón máximo 3 mejoras.»*

#### Tabla de decisiones sobre sugerencias

| Sugerencia de la IA | Aceptada / Rechazada | Motivo |
| :--- | :--- | :--- |
| Cambiar el texto del enlace «Recursos» a «Recursos y Herramientas». | **Aceptada** | Aporta mayor claridad sobre el contenido real de la sección. |
| Añadir un desplegable multinivel para los lenguajes en el menú principal. | **Rechazada** | Complica la navegación por teclado para usuarios novatos; es mejor usar una página intermedia de catálogo. |
| Incluir una llamada a la acción explícita para la sección "Sobre el proyecto". | **Aceptada** | Mejora la tasa de interacción para conocer la autoría del sitio. |

* **Menú Final:** `Inicio` | `Lenguajes` | `Recursos y Herramientas` | `Sobre el proyecto`

---

### Actividad IA-4. Instalar y conocer GitHub Copilot en VS Code
* **Prompt enviado:** *«Soy principiante de DAM. Explícame línea a línea este código HTML y dime qué hace cada etiqueta: [index.html]. Señala si hay algo que no siga buenas prácticas.»*
* **Mini glosario de 5 términos aprendidos:**
  1. **`viewport`:** Metaetiqueta que ajusta el área visible de la página al ancho de pantalla del dispositivo.
  2. **`lang="es"`:** Atributo que declara el idioma principal del documento para los sintetizadores de voz.
  3. **`alt`:** Descripción alternativa textual para imágenes cuando no se cargan o para lectores de pantalla.
  4. **`charset="UTF-8"`:** Codificación de caracteres que permite mostrar tildes y caracteres especiales.
  5. **`aria-label`:** Atributo que proporciona una etiqueta accesible a elementos que carecen de texto visible.

---

### Actividad IA-5. Generar y comprender el menú (Copilot)
* **Prompt enviado:** *«Genera el HTML semántico de una cabecera con menú de navegación accesible (aria-label en nav, aria-current en la página activa, enlace 'Saltar al contenido'). Añade comentarios explicativos.»*
* **Informe del Validador W3C:** Documento validado sin errores tras ajustar la propiedad `aria-current` únicamente en el enlace activo correspondiente.

---

### Actividad IA-6. «Encuentra el error» (Copilot)
* **Errores identificados (Puntuación: 5/5):**
  1. Falta del atributo `alt` en la imagen del encabezado.
  2. Salto incorrecto en la jerarquía de títulos de `<h1>` directamente a `<h3>`.
  3. Tabla con datos sin elementos `<th>` en la fila superior.
  4. Uso de un elemento `<div>` con evento `onclick` en lugar de un botón `<button>` nativo.
  5. Enlace con el texto genérico «haz clic aquí» sin contexto accesible.

---

### Actividad IA-7. Tabla accesible y ficha detallada
* **Simulación del Lector de Pantalla (Gemini):** *«Al encontrar la etiqueta `<caption>`, el lector anuncia inmediatamente el propósito de la tabla. Los atributos `scope="col"` permiten que al navegar por las celdas de datos, el sintetizador lea primero el nombre de la columna, haciendo la información comprensible sin apoyo visual.»*

---

### Actividad IA-8. Explícame como si tuviera 12 años
1. **JSON:** Es como una lista de la compra organizada en etiquetas ordenadas por parejas clave-valor. *Ejemplo en DevForge:* Almacenamiento de las fichas de los cursos de Python y Java.
2. **Diseño Responsive:** Es como el agua que cambia de forma según el recipiente donde la viertas. *Ejemplo en DevForge:* El menú se transforma de barra horizontal a menú hamburguesa en móviles.
3. **Metadatos Open Graph:** Son como la portada de un libro que se muestra cuando compartes un enlace en redes sociales. *Ejemplo en DevForge:* Etiquetas `<meta property="og:title">` para previsualizar el sitio al compartirlo.

---

### Actividad IA-9. Mini test generado por la IA
* **Resultado obtenido:** 9 / 10 (90%).
* **Fallo cometido:** Confusión puntual sobre si la etiqueta `<section>` requiere obligatoriamente un encabezado `<h2>-<h6>`.
* **Plan de repaso:** Revisar la especificación del W3C sobre la estructuración semántica de secciones y artículos en HTML5.

---

### Actividad IA-10. Revisión crítica: ¿la IA se equivocó?
* **Prompt con trampa:** *«¿Es necesario añadir `role="navigation"` a la etiqueta `<nav>` para asegurar la accesibilidad?»*
* **Respuesta de la IA:** Afirmó que sí era recomendable añadir `role="navigation"` en todos los casos.
* **Fuente contrastada (MDN Web Docs):** La documentación oficial establece que la etiqueta `<nav>` ya tiene asignado por defecto el rol implícito `navigation`. Añadirlo manualmente es redundante según los principios de la W3C.
* **Conclusión:** La IA tiende a incluir atributos ARIA redundantes que no son necesarios en el código HTML5 moderno.

# Registro de uso de IA

## 1. Conceptos de sincronización verificados
* **Directorio de trabajo (local):** carpeta en el equipo donde edito los archivos del proyecto.
* **Área de preparación (*staging*):** zona donde selecciono los cambios con `git add` antes de confirmarlos.
* **Repositorio local (`.git`):** historial de versiones guardado en mi equipo mediante `git commit`.
* **Repositorio remoto (`origin` en GitHub):** copia en la nube sincronizada con `git push` y `git pull`.

## 2. Registro de interacciones y comprobaciones

### Interacción 1: Revisión previa y preparación para GitHub Pages
* **Prompt / consulta:** [Escribe aquí lo que pediste sobre rutas, `index.html` o formulario]
* **Propuesta / comando sugerido:** [Pega aquí el comando o sugerencia recibida]
* **Comprobación y decisión propia:** Revisé manualmente que existiera `index.html` en la raíz, que las rutas fueran relativas y que el formulario usara `method="get"` para evitar el error 405 en alojamiento estático.

### Interacción 2: Inicialización, commit y subida a `main`
* **Prompt / consulta:** [Escribe aquí tu consulta sobre Git o subida al repositorio]
* **Propuesta / comando sugerido:** `git init`, `git branch -M main`, `git add .`, `git commit -m "..."`, `git remote add origin ...`, `git push -u origin main`
* **Comprobación y decisión propia:** Comprobé la ruta de trabajo en PowerShell, configuré `user.name` y `user.email`, verifiqué el estado con `git status` antes de confirmar y revisé en GitHub que los archivos subieran a `main`.

### Interacción 3: Actualización y despliegue en GitHub Pages
* **Prompt / consulta:** [Escribe aquí tu consulta sobre cambios posteriores o guion/pruebas]
* **Propuesta / comando sugerido:** [Pega aquí el comando o sugerencia recibida]
* **Comprobación y decisión propia:** [Anota qué probaste en el navegador, qué corregiste o qué descartaste por no encajar con tu proyecto]

## Registro de apoyo para las prácticas 5.1 y 5.2

* **Fecha:** 10/12/2026.
* **Herramienta:** GitHub Copilot en VS Code.
* **Consulta:** Implementar tokens reutilizables en el CSS global y una demostración de botones, tarjetas e insignias con estados visuales accesibles siguiendo el guion de las prácticas 5.1 y 5.2.
* **Aportación de la IA:** Propuso categorías de tokens, estilos de estados con `data-state` y una página de demostración.
* **Comprobación:** Se revisaron las referencias a variables CSS, las asociaciones entre estados HTML/CSS, la navegación por teclado y la validación del HTML.
* **Decisiones finales:** Se conservaron los colores y estilo existentes de DevForge; se utilizó el atributo nativo `disabled` en vez de simular la desactivación solo con CSS; se respetó `prefers-reduced-motion`.

### Actualización de identidad visual

* **Fecha:** 10/12/2026.
* **Consulta:** Cambiar el sitio a una paleta de verde oscuro y usar Luckiest Guy como fuente principal.
* **Cambios aplicados:** Se actualizaron los tokens globales, superficies de tablas y formularios, el tema de muestra y la memoria del proyecto.
* **Comprobación:** Se comprobó la carga de Antic Didone, la lectura en la página, el foco por teclado y el contraste de textos, botones y etiquetas.

### Cambio de tipografía principal

* **Fecha:** 11/12/2026.
* **Solicitud:** Sustituir Luckiest Guy por Antic Didone.
* **Cambios aplicados:** Se reemplazó la importación de Google Fonts y el token `--font-main`; se actualizaron README, memoria y documentación de las prácticas 5.
* **Comprobación:** En navegador, `document.fonts.check('16px "Antic Didone"')` devolvió `true`; se guardó una captura del tema actualizado.