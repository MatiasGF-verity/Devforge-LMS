# Propuesta del proyecto: Página web para ayudar a novatos a programar

## 1. Tema elegido y por qué lo hago
Voy a hacer una página web pensada para la gente que quiere empezar a aprender a programar desde cero en distintos lenguajes (como Python, Java, C++, etc.). 

Lo he elegido porque me gusta la programación y creo que vendría bien para quien quiera aprender lo básico. La idea es tener un panel donde eliges el lenguaje, lees la explicación del concepto (o usas la opción de modo lectura para escuchar la voz) y, en cuanto terminas de leer o escuchar, lo puedes probar y programar directamente en una terminal integrada en la propia página. También quiero meter un apartado de ayuda con IA para resolver dudas (pero que solo te aconseje y te dé pistas, sin darte la solución hecha) y una sección de retos donde editar el código de los ejercicios.

---

## 2. Mapa de información de la web
La información de mi web se va a repartir en estas partes:

- **Sección de lenguajes:** Lista de los lenguajes disponibles con su nivel de dificultad y una pequeña descripción.
- **Lecciones y teoría:** El texto donde se explican los conceptos básicos de cada tema, con ejemplos de código y la opción para la lectura por voz.
- **Terminal interactiva:** La consola integrada para ir escribiendo y probando el código de la lección.
- **Retos:** Los enunciados de los ejercicios, qué tiene que dar de salida el código y las pistas.
- **Asistente de IA:** El chat de ayuda con las reglas para que solo dé consejos y el historial de dudas.

---

## 3. Formatos que voy a usar
Estos son los tipos de archivos que van a intervenir en mi proyecto:

- **Markdown (`.md`):** Para la documentación (el `README.md`, la propuesta, el glosario) y para redactar los textos teóricos de las lecciones.
- **JSON (`.json`):** Para guardar y organizar de forma limpia los datos de los lenguajes, los retos, los casos de prueba y las configuraciones.
- **HTML / CSS / JavaScript:** Para hacer la página web, el diseño de la interfaz, la terminal interactiva y el lector de voz.
- **CSV (`.csv`):** Para llevar un registro sencillo de los datos o el progreso en las actividades.
- **Texto plano (`.txt`):** Para guardar plantillas de código básico que el usuario pueda editar en los retos.