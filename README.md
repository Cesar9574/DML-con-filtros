# Consultas SQL en la Base de Datos Chinook

Este documento contiene 10 consultas SQL aplicadas sobre la base de datos **Chinook** en PostgreSQL.  
Cada consulta resuelve una pregunta específica utilizando **DML (Data Manipulation Language)** con filtros, funciones escalares, operadores, ordenamientos y cálculos.

---

## 1. Clientes de Brasil
```sql
SELECT first_name, last_name, email
FROM customer
WHERE country = 'Brazil'
ORDER BY last_name ASC;
```
**Explicación:** Lista los nombres, apellidos y correos de los clientes cuyo país sea Brasil, ordenados alfabéticamente por apellido.

---

## 2. Álbumes de un artista específico (AC/DC)
```sql
SELECT title
FROM album
WHERE artist_id = (
    SELECT artist_id
    FROM artist
    WHERE name = 'AC/DC'
);
```
**Explicación:** Obtiene todos los títulos de álbumes del artista **AC/DC**.

---

## 3. Canciones que contengan "love"
```sql
SELECT track_id, name, album_id
FROM track
WHERE name ILIKE '%love%';
```
**Explicación:** Muestra canciones que en su nombre contienen la palabra "love" sin importar mayúsculas/minúsculas.

---

## 4. Facturas mayores a 10 dólares
```sql
SELECT invoice_id, invoice_date, billing_country, total
FROM invoice
WHERE total > 10.00
ORDER BY total DESC;
```
**Explicación:** Lista las facturas cuyo total supera los 10 dólares, ordenadas de mayor a menor.

---

## 5. Los 5 clientes más recientes
```sql
SELECT customer_id, first_name, last_name, country
FROM customer
ORDER BY customer_id DESC
LIMIT 5;
```
**Explicación:** Devuelve los 5 últimos clientes registrados en la base de datos según su ID.

---

## 6. Canciones de más de 5 minutos
```sql
SELECT track_id, name, (milliseconds / 60000.0) AS duration_minutes
FROM track
WHERE milliseconds > 300000;
```
**Explicación:** Lista canciones cuya duración es mayor a 5 minutos, mostrando el tiempo en minutos.

---

## 7. Cantidad de clientes por país
```sql
SELECT country, COUNT(*) AS total_clientes
FROM customer
GROUP BY country
ORDER BY total_clientes DESC;
```
**Explicación:** Muestra la cantidad de clientes agrupados por país, ordenados de mayor a menor cantidad.

---

## 8. Empleados con título específico
```sql
SELECT employee_id, first_name, last_name, title, hire_date
FROM employee
WHERE title = 'Sales Support Agent';
```
**Explicación:** Devuelve los empleados cuyo título de trabajo es **Sales Support Agent**.

---

## 9. Top 10 canciones más largas
```sql
SELECT track_id, name, (milliseconds / 60000.0) AS duration_minutes
FROM track
ORDER BY milliseconds DESC
LIMIT 10;
```
**Explicación:** Lista las 10 canciones con mayor duración, mostrando la duración en minutos.

---

## 10. Clientes cuyo apellido empiece con “S”
```sql
SELECT customer_id, first_name, last_name, country
FROM customer
WHERE last_name ILIKE 'S%';
```
**Explicación:** Obtiene clientes cuyo apellido comienza con la letra **S**.

---

✅ Con estas consultas se practicó:  
- Filtros con **WHERE**
- Búsquedas con **ILIKE**
- Ordenamientos con **ORDER BY**
- Límites de resultados con **LIMIT**
- Funciones escalares (cálculos con `milliseconds/60000`)
- Agrupaciones con **GROUP BY** y **COUNT**
