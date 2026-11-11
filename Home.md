# 🗄️ Curso de Base de Datos: de cero a experto

Bienvenido a la wiki de **Base de Datos**. Vamos a recorrer el camino completo: primero **diseñar** una base (qué datos guardar y cómo se relacionan), después **construirla y consultarla** con SQL en MySQL 8, y por último **administrarla** como se hace en un sistema real.

Todos los ejemplos usan un mismo caso: la base de datos de un **liceo** (`estudiante`, `docente`, `asignatura`, `inscripcion`), que crece módulo a módulo.

> 📌 No hace falta saber programar para empezar. Cada módulo cierra con un **Resumen** y una **Autoevaluación**.

---

## PARTE 1 · Diseño de Bases de Datos

**Módulo 1: Introducción a las Bases de Datos**
- [¿Qué es una Base de Datos?](Que-es-una-base-de-datos)
- [Entidad-Relación](Entidad-Relacion)
  - [Ejercicios: Entidad-Relación](Ejercicios-Entidad-Relacion)
  - [Solución: Entidad-Relación](Solucion-Entidad-Relacion)
- [Modelo Relacional](Modelo-Relacional)
  - [Ejercicios: Modelo Relacional](Ejercicios-Modelo-Relacional)
  - [Solución: Modelo Relacional](Solucion-Modelo-Relacional)
- [Tipos de Datos en MySQL](Tipos-de-datos-en-MySQL)
- [Resumen del Módulo 1](Resumen-Modulo1)
- 🧠 [Autoevaluación — Módulo 1](auto-modulo1)

**Módulo 2: Diseño avanzado**
- [Atributos compuestos, multivaluados y derivados](Atributos-compuestos-multivaluados-y-derivados)
- [Entidades débiles](Entidades-debiles)
- [Relaciones reflexivas](Relaciones-reflexivas)
- [Generalización y especialización](Generalizacion-y-especializacion)
- [Pasaje a tablas: casos especiales](Pasaje-a-tablas-casos-especiales)
  - [Ejercicios: Diseño avanzado](Ejercicios-Diseno-avanzado)
  - [Solución: Diseño avanzado](Solucion-Diseno-avanzado)
- [Resumen del Módulo 2](Resumen-Modulo2)
- 🧠 [Autoevaluación — Módulo 2](auto-modulo2)

**Módulo 3: Normalización**
  - 👉 **Script liceo_sin_normalizar** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo3/liceo_sin_normalizar.sql)
- [¿Por qué normalizar? Anomalías y redundancia](Introduccion-Normalizacion)
- [Dependencias funcionales](Dependencias-funcionales)
- [Primera forma normal (1FN)](Primera-forma-normal)
- [Segunda forma normal (2FN)](Segunda-forma-normal)
- [Tercera forma normal (3FN)](Tercera-forma-normal)
- [Forma normal de Boyce-Codd (BCNF)](Forma-normal-de-Boyce-Codd)
  - [Ejercicios: Normalización](Ejercicios-Normalizacion)
  - [Solución: Normalización](Solucion-Normalizacion)
- [Resumen del Módulo 3](Resumen-Modulo3)
- 🧠 [Autoevaluación — Módulo 3](auto-modulo3)

## PARTE 2 · Lenguaje SQL

**Módulo 4: Entorno de Trabajo**
- [Instalación de MySQL y Workbench](Instalacion-de-MySQL-y-Workbench)
- [Conexión al servidor y primeros pasos](Conexion-al-servidor-y-primeros-pasos)
- [¿Qué es SQL? El mapa del lenguaje](Que-es-SQL)
- [Resumen del Módulo 4](Resumen-Modulo4)
- 🧠 [Autoevaluación — Módulo 4](auto-modulo4)

**Módulo 5: Definición de Datos (DDL)**
  - 👉 **Script liceo_ddl** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo5/liceo_ddl.sql)
- [CREATE: Crear Bases de Datos y Tablas](CREATE-bases-de-datos-y-tablas)
- [Claves Primarias (PK) y Foráneas (FK)](Claves-primarias-y-foraneas)
- [Restricciones: NOT NULL, UNIQUE, DEFAULT y CHECK](Restricciones)
- [ALTER, DROP y TRUNCATE](ALTER-DROP-y-TRUNCATE)
- [Resumen del Módulo 5](Resumen-Modulo5)
- 🧠 [Autoevaluación — Módulo 5](auto-modulo5)

**Módulo 6: Manipulación de Datos (DML)**
  - 👉 **Script liceo_dml** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo6/liceo_dml.sql)
- [INSERT: Insertar registros](INSERT-insertar-registros)
- [UPDATE: Actualizar datos](UPDATE-actualizar-datos)
- [DELETE: Eliminar registros](DELETE-eliminar-registros)
- [Resumen del Módulo 6](Resumen-Modulo6)
- 🧠 [Autoevaluación — Módulo 6](auto-modulo6)

**Módulo 7: Consultas Básicas (DQL)**
  - 👉 **Script liceo** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo7/liceo.sql)
- [SELECT: Sintaxis básica](SELECT-sintaxis-basica)
- [WHERE: Filtrado de datos](WHERE-filtrado-de-datos)
- [Operadores Lógicos (AND, OR, NOT)](Operadores-logicos)
- [LIKE, IN, BETWEEN e IS NULL](LIKE-IN-BETWEEN-e-IS-NULL)
- [ORDER BY y LIMIT](ORDER-BY-y-LIMIT)
- [Resumen del Módulo 7](Resumen-Modulo7)
- 🧠 [Autoevaluación — Módulo 7](auto-modulo7)

**Módulo 8: Consultas Avanzadas**
  - 👉 **Script liceo** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo8/liceo.sql)
- [Funciones de Agrupación (SUM, COUNT, AVG)](Funciones-de-agrupacion)
- [GROUP BY y HAVING](GROUP-BY-y-HAVING)
- [INNER JOIN: Uniendo tablas](INNER-JOIN)
- [LEFT JOIN y RIGHT JOIN](LEFT-JOIN-y-RIGHT-JOIN)
- [Subconsultas](Subconsultas)
- [UNION: Combinar resultados](UNION)
- [Vistas](Vistas)
- [Resumen del Módulo 8](Resumen-Modulo8)
- 🧠 [Autoevaluación — Módulo 8](auto-modulo8)

## PARTE 3 · SQL Avanzado y Administración

**Módulo 9: Rendimiento y Transacciones**
  - 👉 **Script liceo_grande** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo9/liceo_grande.sql)
- [Índices](Indices)
- [EXPLAIN: cómo resuelve MySQL una consulta](EXPLAIN)
- [Transacciones y propiedades ACID](Transacciones)
- [Concurrencia, bloqueos y niveles de aislamiento](Concurrencia-y-bloqueos)
- [Resumen del Módulo 9](Resumen-Modulo9)
- 🧠 [Autoevaluación — Módulo 9](auto-modulo9)

**Módulo 10: Programación en el Servidor**
  - 👉 **Script liceo_programado** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo10/liceo_programado.sql)
- [Procedimientos almacenados](Procedimientos-almacenados)
- [Funciones almacenadas](Funciones-almacenadas)
- [Triggers](Triggers)
- [Resumen del Módulo 10](Resumen-Modulo10)
- 🧠 [Autoevaluación — Módulo 10](auto-modulo10)

**Módulo 11: Administración**
  - 👉 **Script liceo** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo11/liceo.sql)
- [Usuarios y permisos](Usuarios-y-permisos)
- [Respaldo y restauración](Respaldo-y-restauracion)
- [Resumen del Módulo 11](Resumen-Modulo11)
- 🧠 [Autoevaluación — Módulo 11](auto-modulo11)

**Módulo 12: Proyecto Integrador**
  - 👉 **Script proyecto_integrador** [**Descargar:AQUÍ📦**](https://github.com/adelvalle2010/conexion-base-de-datos/blob/main/scripts-sql/modulo12/proyecto_integrador.sql)
- [Introducción al Proyecto Integrador](Introduccion-Proyecto-Integrador)
- [Fase 1: Del enunciado al diseño](Proyecto-Fase-1-Diseno)
- [Fase 2: Crear y poblar la base](Proyecto-Fase-2-Implementacion)
- [Fase 3: Consultas, vistas y automatización](Proyecto-Fase-3-Consultas)
- [Resumen final del curso](Resumen-Modulo12)
- 🧠 [Autoevaluación — Módulo 12](auto-modulo12)

## Anexos

- [Anexo: Chuleta de SQL](Anexo-Chuleta-SQL) (**NUEVO**)
- [Anexo: Funciones de texto, número y fecha](Anexo-Funciones-de-MySQL) (**NUEVO**)
- [Anexo: Errores frecuentes de MySQL](Anexo-Errores-frecuentes-de-MySQL) (**NUEVO**)
- [Anexo: Notaciones de diagramas (Chen y pata de gallo)](Anexo-Notaciones-de-diagramas) (**NUEVO**)
- [Anexo: Buenas prácticas de nombres y estilo](Anexo-Buenas-practicas) (**NUEVO**)
- [Anexo: Glosario](Anexo-Glosario) (**NUEVO**)
