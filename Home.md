Welcome to the Min-project wiki!

-Este são escripts PL/SQL Maiamona

--EXEMPLOS DE UNION ALL

SELECT * FROM HR.EMPLOYEES;

--COM "DISTINCT"
SELECT DISTINCT JOB_ID FROM HR.EMPLOYEES;

--SEM "DISTINCT"
SELECT JOB_ID FROM HR.EMPLOYEES;

--A seguinte instru��o SQL lista o n�mero de JOB_ID diferentes (distintos):
SELECT COUNT(JOB_ID) FROM HR.EMPLOYEES;

SELECT COUNT(DISTINCT JOB_ID) FROM HR.EMPLOYEES;

--WHERE
SELECT * FROM HR.EMPLOYEES
WHERE first_name ='Steven';

SELECT * FROM HR.EMPLOYEES
WHERE salary = 2200;

--Sintaxe AND
SELECT first_name, last_name, salary  FROM HR.EMPLOYEES
WHERE salary = 17000 AND last_name = 'De Haan';

SELECT first_name, last_name, salary  FROM HR.EMPLOYEES
WHERE salary = 17000;

--OR Sintaxe
SELECT first_name, last_name, salary  FROM HR.EMPLOYEES
WHERE salary = 17000 OR salary = 24000 OR salary = 9000;

--NOT
SELECT first_name, last_name, salary  FROM HR.EMPLOYEES
WHERE NOT salary = 9000;

SELECT * FROM HR.EMPLOYEES
WHERE job_id = 'IT_PROG' AND (first_name = 'Alexander' OR first_name = 'Diana');

SELECT * FROM HR.EMPLOYEES
WHERE job_id = 'IT_PROG' AND NOT (first_name = 'Alexander' OR first_name = 'Diana');

SELECT * FROM HR.EMPLOYEES
WHERE NOT job_id = 'IT_PROG' AND NOT (first_name = 'Alexander' OR first_name = 'Diana');

--Sintaxe ORDER BY
SELECT * FROM HR.EMPLOYEES
ORDER BY first_name ASC;

-- ordena por last_name ou por job_id, sem ASC | DESC
SELECT last_name, first_name, job_id FROM HR.EMPLOYEES
ORDER BY last_name, job_id;

SELECT * FROM HR.EMPLOYEES
ORDER BY first_name ASC, last_name DESC;


--tabela ALUNOS
SELECT * FROM ALUNOS;

INSERT INTO alunos (ID_ALUNO, NOME)
VALUES (6, 'Maiamona');

--Sintaxe IS NULL
SELECT * FROM HR.EMPLOYEES
WHERE commission_pct IS NULL;

SELECT * FROM HR.EMPLOYEES
WHERE commission_pct IS NOT NULL;

--UPDATE

UPDATE ALUNOS
SET nome = 'Menito'
WHERE id_aluno = 6;

SELECT * FROM ALUNOS;

--Sintaxe DELETE
DELETE FROM ALUNOS
WHERE id_aluno = 6;

--"SELECT TOP", For ORACLE USE "FETCH FIRST n ROWS ONLYROWNUM" 
SELECT * FROM HR.EMPLOYEES
WHERE  rownum <= 5;

--MIN MAX
SELECT MIN (salary) AS Salario_min
FROM HR.EMPLOYEES;

SELECT MAX (salary) AS Salario_max
FROM HR.EMPLOYEES;

--AVG
SELECT AVG (salary) AS media_de_salario
FROM HR.EMPLOYEES;

SELECT SUM (salary) AS soma_do_salario
FROM HR.EMPLOYEES;

--LIKE
SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE 'E%';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE '%n';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE '%ex%';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE '_a%';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE 'A_%';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE 'A%r';

SELECT * FROM HR.EMPLOYEES
WHERE first_name LIKE 'S[a-z]%';



























