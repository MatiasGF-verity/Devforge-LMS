# Práctica 4.1: Casos de prueba del formulario

Formulario probado: [`src/formulario.html`](src/formulario.html)

## Matriz requisito → atributo HTML → caso de prueba

| Requisito | Atributo HTML5 | Caso relacionado |
|---|---|---|
| Correo obligatorio y con formato válido | `required type="email"` | CP-01, CP-02 |
| Teléfono español obligatorio | `required type="tel" pattern` | CP-01, CP-03 |
| Fecha de nacimiento no posterior al 22/11/2008 | `required type="date" max="2008-11-22"` | CP-01, CP-04 |
| Contraseña de 8 caracteres como mínimo | `required minlength="8"` | CP-01, CP-05 |
| Información comprensible para tecnologías de asistencia | `label for`, `aria-describedby`, `fieldset`, `legend` | Todos |

## Casos ejecutados

| ID | Datos introducidos | Resultado esperado | Resultado |
|---|---|---|---|
| CP-01 | Todos los campos correctos: `usuario@ejemplo.com`, `+34 666 777 888`, `2000-05-10`, contraseña de 8 caracteres | El navegador permite enviar el formulario | ✅ Pasa |
| CP-02 | Correo vacío | El navegador bloquea el envío por `required` | ✅ Pasa |
| CP-03 | Teléfono `666777888` | El navegador bloquea el envío por `pattern` | ✅ Pasa |
| CP-04 | Fecha `2009-01-01` | El navegador bloquea el envío por superar `max` | ✅ Pasa |
| CP-05 | Contraseña `1234567` | El navegador bloquea el envío por `minlength` | ✅ Pasa |

## Evidencias visuales

- `evidencias/formulario-valido.png`: caso válido con los cinco campos completados.
- `evidencias/formulario-invalido.png`: caso inválido con correo vacío y teléfono incorrecto.
- `evidencias/w3c-formulario.png`: resultado de validación del archivo `src/formulario.html`.

## Procedimiento de ejecución

1. Abrir `src/formulario.html` desde un servidor local.
2. Completar el correo, teléfono, fecha y contraseña según la tabla.
3. Pulsar «Enviar formulario».
4. Registrar si el navegador permite el envío o muestra el mensaje nativo.
5. Para cada campo inválido, comprobar que el estado visual y el mensaje explican el dato esperado.

## Validación cliente y servidor

La validación HTML5 mejora la experiencia de usuario porque informa rápidamente de los datos incorrectos. No sustituye a la validación del servidor: cuando exista un backend, deberá repetir todas las comprobaciones, normalizar los datos y aplicar sus propias reglas de seguridad antes de almacenarlos.
