# Prácticas 5.1 y 5.2: sistema visual DevForge

## 5.1 — Tokens de diseño y CSS externo

### Entregables

- Hoja global externa: [`src/css/styles.css`](../src/css/styles.css).
- Borrador inicial: [`src/css/styles_v1.css`](../src/css/styles_v1.css).
- Página de demostración: [`src/sistema-visual.html`](../src/sistema-visual.html).

Los tokens se definen en `:root` y se reutilizan en la página, la navegación, tablas, formularios, tarjetas y componentes.

| Categoría | Tokens de ejemplo | Usos |
|---|---|---|
| Color | `--primary`, `--primary-hover`, `--bg-card`, `--text-dark`, `--border` | Enlaces, navegación, botones, fondos, bordes y texto |
| Espaciado | `--space-xs`, `--space-sm`, `--space-md`, `--space-lg`, `--space-xl` | Cabecera, contenido, secciones, tablas, formularios y controles |
| Tipografía | `--font-main`, `--font-code`, `--font-size-sm`, `--font-size-base`, `--font-size-lg`, `--font-size-xl` | Cuerpo, código, etiquetas, títulos y logotipo |
| Forma y profundidad | `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-card`, `--shadow-header` | Campos, botones, tarjetas y cabecera |

El reset global incluye `box-sizing: border-box` para `*`, `*::before` y `*::after`.

### Caso de prueba de tokens

1. Abrir la página de demostración y DevTools.
2. Seleccionar `:root` y cambiar temporalmente `--primary`, por ejemplo a `#7c3aed`.
3. Confirmar que cambian al menos tres elementos: el título principal, un botón y la muestra de color.
4. Cambiar `--space-md` para observar el cambio de espaciado en controles y componentes.
5. Recargar para restaurar los valores originales.

## 5.2 — Componentes y estados visuales

Los estados de ejemplo se expresan con atributos `data-state`; la interacción real usa además los pseudoestados nativos `:hover`, `:active`, `:focus-visible` y `:disabled`.

| Componente | Estado | Atributo / interacción | Estilo |
|---|---|---|---|
| Botón | Normal | `data-state="default"` | Fondo primario, texto blanco |
| Botón | Puntero | `data-state="hover"` + `:hover` | Fondo azul más oscuro |
| Botón | Activo | `data-state="active"` / `:active` | Sombra interior y desplazamiento mínimo |
| Botón | Deshabilitado | `data-state="disabled"` + atributo nativo `disabled` | Fondo gris, cursor de no permitido, sin transparencia |
| Botón/enlace | Foco | `:focus-visible` | Anillo azul con contraste y separación |
| Tarjeta | Puntero | `data-state="hover"` + `:hover` | Borde y sombra destacados, elevación ligera |
| Insignia | Disponible | `data-state="success"` | Fondo verde claro y texto verde oscuro |
| Insignia | Recurso | `data-state="info"` | Fondo azul claro y texto azul oscuro |

### Pruebas y demostración

1. En `sistema-visual.html`, recorrer los enlaces y botones con `Tab` y verificar el anillo de foco.
2. Pasar el puntero sobre los botones y tarjetas para observar `hover`.
3. Mantener pulsado el botón de estado activo para observar `:active`.
4. Intentar llegar al botón deshabilitado y activarlo: no debe recibir foco ni responder.
5. En DevTools, cambiar un botón de `data-state="default"` a `"active"` y observar el estado activo; devolver el valor al terminar.
6. Revisar contraste en los estados habilitados con un comprobador WCAG. El azul primario sobre blanco y el texto blanco sobre el fondo deshabilitado se mantienen por encima de 4.5:1.
7. Emular `prefers-reduced-motion: reduce`: las transiciones deben desaparecer.

Se prefiere `data-state` para declarar el estado semántico del componente y poder inspeccionarlo desde HTML/DevTools. Los pseudoestados CSS siguen siendo necesarios para reflejar eventos reales del puntero, la activación y el teclado. No se asigna `aria-disabled` al botón deshabilitado porque el atributo HTML nativo `disabled` ya comunica ese estado.

### Resultados y evidencias verificadas

- W3C Nu Html Checker: `sistema-visual.html` validado sin errores ni avisos. Captura: [`evidencias/practica-5-w3c.png`](../evidencias/practica-5-w3c.png).
- Cambio dinámico de `--primary`: se reflejó a la vez en el título, el botón y la muestra de color. Captura: [`evidencias/practica-5-token-change.png`](../evidencias/practica-5-token-change.png).
- Estados: `hover` produjo fondo `rgb(29, 78, 216)`; el botón deshabilitado mantiene su estilo gris y su atributo nativo `disabled`. Captura: [`evidencias/practica-5-estados.png`](../evidencias/practica-5-estados.png).
- Teclado: `Tab` llega a los botones habilitados y omite el deshabilitado; el botón enfocado muestra un contorno sólido de 3 px. Captura: [`evidencias/practica-5-foco.png`](../evidencias/practica-5-foco.png).
- Movimiento reducido: al emular la preferencia del sistema, la duración de transición de botones pasa a `0s`.
- Vista móvil: a 390 px de ancho el documento no presenta desbordamiento horizontal.
- Contraste medido: texto blanco sobre botón primario `5.17:1`; sobre botón hover `6.70:1`; sobre botón deshabilitado `7.58:1`; insignias success e info `6.49:1` y `6.59:1`, respectivamente.
