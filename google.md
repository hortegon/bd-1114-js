
Paso 1: Ubicar el archivo correcto en tu terminalEn tu captura anterior, estabas parado dentro de bd-1114-js, pero el archivo está dentro de una subcarpeta llamada clase-2-integridad-datos. Ejecuta estos comandos exactamente en tu Git Bash:

# 1. Entra a la carpeta del ejercicio
cd clase-2-integridad-datos

# 2. Ejecuta el archivo con Node
node --experimental-sqlite ejercicio-starter.js


💻 Paso 2: Código para las 7 Consultas de Auditoría (Etapa 1)Abre ejercicio-starter.js en tu editor de código. Busca el primer TODO y coloca estas consultas SQL tal como te las pide la guía:

// 1. Estudiantes con nombre o correo ausente
const auditoria1 = `SELECT * FROM estudiantes WHERE nombre IS NULL OR nombre = '' OR correo IS NULL OR correo = '';`;

// 2. Correos que aparecen más de una vez
const auditoria2 = `SELECT correo, COUNT(*) FROM estudiantes GROUP BY correo HAVING COUNT(*) > 1;`;

// 3. Edades ausentes o fuera del rango de 14 a 100 años
const auditoria3 = `SELECT * FROM estudiantes WHERE edad IS NULL OR edad < 14 OR edad > 100;`;

// 4. Cursos sin nombre o con nombre repetido
const auditoria4 = `SELECT nombre, COUNT(*) FROM cursos GROUP BY nombre HAVING COUNT(*) > 1 OR nombre IS NULL OR nombre = '';`;

// 5. Notas ausentes o fuera del rango de 0 a 5
const auditoria5 = `SELECT * FROM inscripciones WHERE nota IS NULL OR nota < 0 OR nota > 5;`;

// 6. Inscripciones que apuntan a estudiantes o cursos inexistentes
const auditoria6 = `SELECT * FROM inscripciones WHERE estudiante_id NOT IN (SELECT id FROM estudiantes) OR curso_id NOT IN (SELECT id FROM cursos);`;

// 7. Parejas estudiante-curso que aparecen más de una vez
const auditoria7 = `SELECT estudiante_id, curso_id, COUNT(*) FROM inscripciones GROUP BY estudiante_id, curso_id HAVING COUNT(*) > 1;`;


🔒 Paso 3: Crear el Esquema Seguro con Reglas (Etapa 2)Busca la función crearEsquema() en tu archivo. Modifica las sentencias CREATE TABLE para agregar las restricciones requeridas (NOT NULL, UNIQUE, CHECK y FOREIGN KEY):

db.exec(`
  CREATE TABLE estudiantes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL,
    correo TEXT NOT NULL UNIQUE,
    edad INTEGER CHECK(edad BETWEEN 14 AND 100)
  );

  CREATE TABLE cursos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL UNIQUE
  );

  CREATE TABLE inscripciones (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    estudiante_id INTEGER NOT NULL,
    curso_id INTEGER NOT NULL,
    nota REAL CHECK(nota BETWEEN 0 AND 5),
    UNIQUE(estudiante_id, curso_id),
    FOREIGN KEY(estudiante_id) REFERENCES estudiantes(id),
    FOREIGN KEY(curso_id) REFERENCES cursos(id)
  );
`);

📊 Paso 4: Reto Final - Consulta de Notas y Promedios (Etapa 4)Busca la variable consultaFinal en el código. Esta consulta utiliza un LEFT JOIN para incluir los cursos que no tienen alumnos inscritos:

const consultaFinal = `
  SELECT 
    c.nombre AS curso,
    COUNT(i.id) AS total_inscritos,
    ROUND(AVG(i.nota), 2) AS promedio
  FROM cursos c
  LEFT JOIN inscripciones i ON c.id = i.curso_id
  GROUP BY c.id
  ORDER BY promedio DESC;
`;

📝 Paso 5: Respuestas Teóricas para tu EntregableGuarda estas respuestas en un documento de texto para entregárselo a tu profesor junto con el código:Frase explicativa de la Auditoría:"La auditoría detecta anomalías en los datos heredados (valores nulos, registros duplicados, edades/notas fuera de rangos lógicos e inscripciones huérfanas) para limpiar la información antes de aplicar restricciones estrictas en la base de datos."Explicación del Reto Final (LEFT JOIN):Usa LEFT JOIN porque preserva todas las filas de la tabla izquierda (cursos), incluso si no tienen coincidencias en la tabla derecha (inscripciones). De esta forma, los cursos vacíos no desaparecen del reporte final.Respuesta de 5 líneas (¿Por qué la BD es más confiable que validar en JS?):La base de datos es la última línea de defensa y garantiza la integridad de forma centralizada. Las validaciones en JavaScript pueden omitirse por errores en el código de la app, modificaciones del cliente o accesos directos mediante scripts externos. Al colocar restricciones estructurales en la base de datos (NOT NULL, UNIQUE, CHECK), las reglas se cumplen estrictamente sin importar qué aplicación o tecnología intente escribir o alterar los datos.Modifica los archivos con este código. Si al ejecutar node --experimental-sqlite ejercicio-starter.js te aparece algún error o no llegas al 16/16 en OK, muéstrame la captura de la pantalla para solucionarlo de inmediato.
