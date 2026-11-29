# Decisiones del formulario

## Email

- Requisito: dato obligatorio y con formato válido.
- Decisión: `type="email"` junto con `required`.
- Justificación: usa la validación nativa del navegador, mejora el teclado móvil y evita sustituir el tipo semántico por una expresión propia.

## Teléfono

- Requisitos: dato obligatorio y formato español `+34 666 777 888`.
- Decisión: `type="tel"` y `pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$"`.
- Justificación: `tel` aporta significado semántico y el patrón exige el prefijo, tres bloques y espacios exactos.
- Validación posterior: el backend deberá normalizar y repetir el patrón porque las reglas del cliente no son una medida de seguridad.

## Fecha de nacimiento

- Requisitos: dato obligatorio, no futura y con mayoría de edad.
- Decisión: `type="date"` y `max="2008-11-22"`.
- Justificación: el navegador muestra un selector adecuado y impide fechas posteriores al límite calculado para cumplir 18 años el 22/11/2026.
- Limitación: una fecha fija debe actualizarse con el tiempo. Para producción se debería calcular el máximo con JavaScript o aplicar la misma regla en el servidor.

## Contraseña

- Requisito: mínimo ocho caracteres.
- Decisión: `type="password"`, `required` y `minlength="8"`.
- Justificación: el navegador impide enviar menos de ocho caracteres y oculta la entrada.
- Validación posterior: la contraseña no debe almacenarse en texto plano y el servidor debe aplicar sus propias reglas y hashing seguro.

## Accesibilidad

- Se utiliza `label for` asociado al `id` de cada control.
- `aria-describedby` enlaza las ayudas visibles.
- `fieldset` y `legend` agrupan los datos personales.
- `:focus` proporciona un indicador visible.
- `:user-invalid` y `:user-valid` hacen visual el estado nativo de validación.
