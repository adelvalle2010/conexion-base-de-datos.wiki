# Historia de las RDB (Relational Data Bases)

Las bases de datos surgen de la necesidad de conservar la información más allá de lo que existe en la memoria RAM.

Las bases de datos basadas en archivos eran datos guardados en texto plano, fáciles de guardar pero muy difíciles de consultar, y por la necesidad de mejorar esto nacen las **bases de datos relacionales**. Su inventor, **Edgar Codd**, dejó ciertas reglas para asegurarse de que toda la filosofía de las bases de datos no se perdiera, estandarizando el proceso. Codd inventó el **álgebra relacional**.

## Contenido adicional: Bases de datos relacionales (RDB)

Es importante que la información sea fácil de guardar y extraer. Anteriormente se usaban bases de datos basadas en archivos, que eran texto plano fácil de guardar pero difícil de extraer; por esto se inventaron las bases de datos relacionales.

En 1990 Codd se preocupó porque los sistemas de gestión de bases de datos (**SGBD**) que decían ser relacionales no lo eran. En la práctica es difícil cumplir las 12 reglas, pero un SGBD es más relacional cuantas más reglas cumpla.

## Las reglas y mandamientos de Edgar Frank "Ted" Codd

### Regla 0: Regla de fundación

- Cualquier sistema que se proclame como relacional debe ser capaz de gestionar sus bases de datos enteramente mediante sus capacidades relacionales.

### Regla 1: Regla de la información

- Todos los datos deben estar almacenados en las tablas.
- Esas tablas deben cumplir las premisas del modelo relacional.
- No puede haber información a la que accedemos por otra vía.

### Regla 2: Regla del acceso garantizado

- Cualquier dato es accesible sabiendo la clave de su fila y el nombre de su columna o atributo.
- Si a un dato no podemos acceder de esta forma, no estamos usando un modelo relacional.

### Regla 3: Regla del tratamiento sistemático de valores nulos

- Esos valores pueden dar significado a la columna que los contiene.
- El SGBD debe tener la capacidad de manejar valores nulos.
- El SGBD reconocerá este valor diferenciándolo de cualquier otro.
- El SGBD deberá aplicársele la lógica apropiada.
- Es un valor independiente del tipo de datos de la columna.

### Regla 4: Catálogo dinámico en línea basado en el modelo relacional

- El catálogo en línea es el diccionario de datos.
- El diccionario de datos se debe poder consultar usando las mismas técnicas que para los datos.
- Los metadatos, por tanto, se organizan también en tablas relacionales.
- Si `SELECT` es una instrucción que consulta datos, también será la que consulta los metadatos.

### Regla 5: Regla comprensiva del sublenguaje de los datos completo

- Al menos tiene que existir un lenguaje capaz de hacer todas las funciones del SGBD.
- No puede haber funciones fuera de ese lenguaje.
- Puede haber otros lenguajes en el SGBD para hacer ciertas tareas.
- Pero esas tareas también se deben poder hacer con el "lenguaje completo".

### Regla 6: Regla de actualización de vistas

- Las vistas tienen que mostrar información actualizada.
- No puede haber diferencias entre los datos de las vistas y los datos de las tablas base.

### Regla 7: Alto nivel de inserción, actualización y cancelación

- La idea es que el lenguaje que maneja la base de datos sea muy humano.
- Eso implica que las operaciones del lenguaje de manipulación de los datos (**DML**) trabajen con conjuntos de filas a la vez.
- Para modificar, eliminar o añadir datos no hará falta programar de la forma en la que lo hacen los lenguajes de tercera generación como C o Java.

### Regla 8: Independencia física de los datos

- Cambios en la física de la BD no afectan a las aplicaciones ni a los esquemas lógicos.
- El acceso a las tablas (elemento lógico) no cambia porque la física de la base de datos cambie.

### Regla 9: Independencia lógica de los datos

- Cambios en el esquema lógico (tablas) de la BD no afectan al resto de esquemas.
- Si cambiamos nombres de tabla o de columna, o modificamos información de las filas, las aplicaciones (esquema externo) no se ven afectadas.
- Es más difícil de conseguir.

### Regla 10: Independencia de la integridad

- Las reglas de integridad (restricciones) deben ser gestionadas y almacenadas por el SGBD.

### Regla 11: Independencia de la distribución

- Que la base de datos se almacene o gestione de forma distribuida en varios servidores no afecta al uso de esta ni a la programación de las aplicaciones de usuario.
- El esquema lógico es el mismo independientemente de si la BD es distribuida o no.

### Regla 12: Regla de la no subversión

- La base de datos no permitirá que exista un lenguaje o forma de acceso que permita saltarse las reglas anteriores.

![Fotos](https://user-images.githubusercontent.com/114417877/196577914-49c6a91d-2f7f-4d34-8aca-15ce078e458f.png)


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
