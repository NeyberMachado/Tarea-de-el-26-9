# Tarea-de-el-26-9
CREATE TABLE students (
    students_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    lats_name VARCHAR(50),
    fav_color VARCHAR(50)
);

-- ALTER TABLE students
-- MODIFY COLUMN fav_color INT

ALTER TABLE students
DROP COLUMN lats_name;

ALTER TABLE students
INSERT INTO students (students_id, first_name, fav_color, age)
VALUES
(298766819, 'kevin', 'eduth', 'negro', 24, 04246562532),
(322780012, 'josue', 'david', 'azul', 18, 04246848519),
(323088019, 'daniela', 'bravo', 'blanco', 17, 041296544145),
(326873322, 'osvaldo', 'tovar', 24, 04266239927),
(334355889, 'ana', 'rubio', 'azul', 19, 04126134263),
(335272644, 'luis', 'aguilar', 'rojo', 17, 04146034406),
(33706787, 'jose', 'carlos', 'marron', 17, 04247017288);
