# Consultas de auditoría

Abre `clase-2-integridad-datos/ejercicio-starter.js`, busca el `TODO` de auditoría dentro de `mostrarAuditoriaInicial()` y pega los siguientes bloques inmediatamente debajo del `TODO` y antes del `db.exec` que elimina las tablas `legado_*`.

Puedes copiar estas consultas. Debes ejecutar el ejercicio y explicar con tus palabras qué problema detecta cada una.

## 1. Estudiantes con datos obligatorios ausentes

Detecta estudiantes cuyo nombre o correo es `NULL` o texto vacío.

```javascript
const estudiantesConDatosAusentes = db.prepare(`
  SELECT id, nombre, correo, edad
  FROM legado_estudiantes
  WHERE nombre IS NULL OR TRIM(nombre) = ''
     OR correo IS NULL OR TRIM(correo) = ''
`).all();
console.table(estudiantesConDatosAusentes);
```

## 2. Correos repetidos

Agrupa los correos usados por más de un estudiante y muestra cuántas veces aparece cada uno.

```javascript
const correosRepetidos = db.prepare(`
  SELECT correo, COUNT(*) AS cantidad
  FROM legado_estudiantes
  WHERE correo IS NOT NULL AND TRIM(correo) <> ''
  GROUP BY correo
  HAVING COUNT(*) > 1
`).all();
console.table(correosRepetidos);
```

## 3. Edades ausentes o fuera de rango

Detecta edades `NULL`, menores que 14 o mayores que 100.

```javascript
const edadesInvalidas = db.prepare(`
  SELECT id, nombre, edad
  FROM legado_estudiantes
  WHERE edad IS NULL OR edad < 14 OR edad > 100
`).all();
console.table(edadesInvalidas);
```

## 4. Cursos sin nombre o con nombre repetido

Muestra los cursos sin nombre y todas las filas que comparten un nombre duplicado.

```javascript
const cursosConProblemas = db.prepare(`
  SELECT id, nombre
  FROM legado_cursos
  WHERE nombre IS NULL OR TRIM(nombre) = ''
     OR nombre IN (
       SELECT nombre
       FROM legado_cursos
       WHERE nombre IS NOT NULL AND TRIM(nombre) <> ''
       GROUP BY nombre
       HAVING COUNT(*) > 1
     )
`).all();
console.table(cursosConProblemas);
```

## 5. Notas ausentes o fuera de rango

Detecta inscripciones con nota `NULL`, menor que 0 o mayor que 5.

```javascript
const notasInvalidas = db.prepare(`
  SELECT id, estudiante_id, curso_id, nota
  FROM legado_inscripciones
  WHERE nota IS NULL OR nota < 0 OR nota > 5
`).all();
console.table(notasInvalidas);
```

## 6. Inscripciones con relaciones rotas

Detecta inscripciones cuyo estudiante o curso no existe; los valores `NULL` en las columnas relacionadas revelan cuál referencia está rota.

```javascript
const relacionesRotas = db.prepare(`
  SELECT i.id, i.estudiante_id, e.nombre AS estudiante,
         i.curso_id, c.nombre AS curso, i.nota
  FROM legado_inscripciones AS i
  LEFT JOIN legado_estudiantes AS e ON e.id = i.estudiante_id
  LEFT JOIN legado_cursos AS c ON c.id = i.curso_id
  WHERE e.id IS NULL OR c.id IS NULL
`).all();
console.table(relacionesRotas);
```

## 7. Parejas estudiante-curso repetidas

Muestra todas las inscripciones que repiten una misma pareja de estudiante y curso.

```javascript
const inscripcionesRepetidas = db.prepare(`
  SELECT i.id, i.estudiante_id, i.curso_id, i.nota
  FROM legado_inscripciones AS i
  INNER JOIN (
    SELECT estudiante_id, curso_id
    FROM legado_inscripciones
    GROUP BY estudiante_id, curso_id
    HAVING COUNT(*) > 1
  ) AS repetidas
    ON repetidas.estudiante_id = i.estudiante_id
   AND repetidas.curso_id = i.curso_id
  ORDER BY i.estudiante_id, i.curso_id, i.id
`).all();
console.table(inscripcionesRepetidas);
```

## Ejecuta y revisa

Desde la raíz del repositorio, ejecuta:

```bash
node --experimental-sqlite clase-2-integridad-datos/ejercicio-starter.js
```

En las siete tablas impresas, revisa estas filas o grupos:

1. Marta Gil no tiene correo y el estudiante `4` no tiene nombre.
2. `ana@colegio.edu.co` aparece dos veces.
3. El estudiante `4` tiene edad `-4`.
4. El curso `4` no tiene nombre y los cursos `3` y `5` se llaman `Redes`.
5. La inscripción `6` tiene nota `6` y la inscripción `7` no tiene nota.
6. La inscripción `4` apunta al estudiante `999` y la `5` al curso `999`.
7. Las inscripciones `1` y `6` repiten la pareja estudiante `1`, curso `1`.

Después de comprobar esos resultados, continúa con las restricciones del esquema. Estas consultas no resuelven los `TODO` de integridad ni el reto final con `JOIN` y `GROUP BY`.
