## ¿Qué es una base de datos?

Imaginá que tenés que organizar la información de un liceo: quién es cada estudiante, en qué grupo está, qué asignaturas cursa y qué nota sacó en cada una. Podrías anotarlo en un cuaderno o armar una planilla de cálculo, y con 30 estudiantes funcionaría bastante bien. Pero ¿qué pasa cuando son 1.000 estudiantes, varios docentes cargando notas al mismo tiempo y alguien pregunta "¿quiénes tienen promedio mayor a 8 en Matemática?". Ahí el cuaderno y la planilla empiezan a quedarse cortos.

Una forma de pensarlo es una biblioteca. Si los libros están tirados en pilas, encontrar uno es una pesadilla; si cada libro tiene su ficha, su estante y alguien que lleva el registro de los préstamos, encontrarlo lleva segundos. Un conjunto de datos guardado y organizado de esa manera se conoce como **base de datos**: datos relacionados entre sí, almacenados de forma que se puedan consultar, modificar y mantener ordenados.

## 📍 Cómo se organizan los datos

Las bases de datos que vamos a estudiar guardan la información en **tablas**. Una tabla se parece a una planilla, pero con reglas más estrictas. Esta es una tabla de estudiantes del liceo:

| id_estudiante | nombre    | apellido  | grupo |
| ------------- | --------- | --------- | ----- |
| 1             | Lucía     | Fernández | 3ºA   |
| 2             | Mateo     | Silva     | 3ºB   |
| 3             | Valentina | Rodríguez | 3ºA   |

Cada parte de la tabla tiene un nombre:

- **Tabla**: el conjunto completo de datos sobre un mismo tipo de cosa (acá, los estudiantes).
- **Columna (o campo)**: una característica que se guarda de cada estudiante (`nombre`, `apellido`, `grupo`...).
- **Fila (o registro)**: un estudiante completo. Por ejemplo, la segunda fila es Mateo Silva, de 3ºB.

Una base de datos del liceo no tendría una sola tabla: tendría también una de docentes, una de asignaturas, una de notas... y todas **relacionadas entre sí**. Cómo se conectan es justamente lo que aprenderás en este módulo.

## 🧩 Quién la administra: el SGBD

Una base de datos no se maneja sola: necesita un programa que haga de "bibliotecario". Ese programa se llama **SGBD** (Sistema Gestor de Bases de Datos). Es quien recibe los pedidos, busca o guarda los datos y devuelve la respuesta. Los pedidos que se le hacen a la base se llaman **consultas**.

```mermaid
flowchart LR
    A["Persona o aplicación"] -->|"consulta"| B["SGBD (por ejemplo MySQL)"]
    B -->|"lee y escribe"| C[("Base de datos")]
    C -->|"datos"| B
    B -->|"respuesta"| A
```

*Diagrama: una persona o una aplicación envía una consulta al SGBD; este lee o escribe en la base de datos y devuelve la respuesta.*

Un SGBD se encarga de:

- Guardar y recuperar datos rápidamente.
- Evitar datos repetidos sin necesidad (**redundancia**).
- Mantener los datos coherentes (**integridad**): por ejemplo, no aceptar una nota para un estudiante que no existe.
- Controlar quién puede ver o modificar cada dato.
- Atender a muchas personas al mismo tiempo.

Algunos SGBD conocidos son MySQL, PostgreSQL, SQLite, Oracle y SQL Server, entre muchos otros.

Para tener una idea de escala: la planilla de tu clase tiene decenas de filas, y cualquier programa de hojas de cálculo la maneja sin problemas. Una red social o un banco manejan millones de registros y miles de personas conectadas a la vez. No es lo mismo ordenar la biblioteca de tu casa que la de una ciudad entera.

## ⚙️ Bases de datos en tu día a día

Cada vez que iniciás sesión, buscás algo o comprás por internet, hay una base de datos trabajando detrás. Algunos ejemplos:

- El sistema del liceo, con listas de estudiantes y calificaciones,
- Tu perfil, mensajes y publicaciones en una red social,
- El progreso y los puntos de un videojuego en línea,
- Los pedidos y pagos de una tienda online,
- Las historias clínicas de un hospital,
- Entre muchos otros.

## ¿Qué es MySQL?

**MySQL** es un SGBD relacional: el que vamos a usar en toda esta wiki. Con él vas a:

- Guardar los datos en tablas, como las que viste arriba. Antes de crearlas, aprenderás a diseñarlas con [Entidad-Relación](Entidad-Relacion) y [Modelo Relacional](Modelo-Relacional).
- Instalarlo en tu computadora junto con una herramienta visual llamada Workbench, en [Instalación de MySQL y Workbench](Instalacion-de-MySQL-y-Workbench).
- Hacerle pedidos con **SQL**, el lenguaje que entienden las bases de datos relacionales, que conocerás en [¿Qué es SQL? El mapa del lenguaje](Que-es-SQL).

---

## 📋 Palabras clave

`base de datos` · `dato` · `tabla` · `fila (registro)` · `columna (campo)` · `SGBD` · `MySQL` · `SQL` · `consulta` · `redundancia` · `integridad` · `relacional`

---

[🏠 Inicio](Home) · [Entidad-Relación →](Entidad-Relacion)

---

###### **Creado por Prof. Andrés del Valle, con Claude y Gemini**
*Derechos de Autor: CC BY-SA*
