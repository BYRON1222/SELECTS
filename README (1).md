# Consultas SQL - Chinook Database

Este documento contiene ejemplos de consultas realizadas sobre la base de datos **Chinook** utilizando **DataGrip** conectado a un contenedor **Docker**.

---

## 1. Seleccionar todas las columnas de la tabla `customer`
```sql
SELECT * FROM customer;
```

📖 **Explicación:**  
Devuelve todas las columnas y filas de la tabla `customer`.

📊 **Resultado (ejemplo):**
```
CustomerId | FirstName | LastName  | Email
-----------|-----------|-----------|-------------------------
1          | Luís      | Gonçalves | luisg@embraer.com.br
2          | Leonie    | Köhler    | leonekohler@surfeu.de
3          | François  | Tremblay  | ftremblay@gmail.com
```

---

## 2. Seleccionar solo algunas columnas de la tabla `album`
```sql
SELECT album_id, title FROM album;
```

📖 **Explicación:**  
Muestra únicamente las columnas `album_id` y `title` de la tabla `album`.

📊 **Resultado (ejemplo):**
```
AlbumId | Title
--------|--------------------------------------
1       | For Those About To Rock We Salute You
2       | Balls to the Wall
3       | Restless and Wild
```

---

## 3. Seleccionar registros de diferentes tablas sin filtros
```sql
SELECT * FROM album, artist;
```

📖 **Explicación:**  
Devuelve el producto cartesiano entre `album` y `artist`.  
No es una buena práctica porque combina todas las filas de ambas tablas sin relación.

📊 **Resultado (ejemplo):**
```
AlbumId | Title                     | ArtistId | ArtistId | Name
--------|---------------------------|----------|----------|------------------
1       | For Those About...        | 1        | 1        | AC/DC
1       | For Those About...        | 1        | 2        | Accept
2       | Balls to the Wall         | 2        | 1        | AC/DC
```

---

## 4. Usar LIMIT para mostrar solo algunos resultados
```sql
SELECT * FROM customer LIMIT 5;
```

📖 **Explicación:**  
Muestra únicamente las primeras 5 filas de la tabla `customer`.

📊 **Resultado (ejemplo):**
```
CustomerId | FirstName | LastName | Email
-----------|-----------|----------|------------------------
1          | Luís      | Gonçalves| luisg@embraer.com.br
2          | Leonie    | Köhler   | leonekohler@surfeu.de
3          | François  | Tremblay | ftremblay@gmail.com
4          | Helena    | Holý     | hholy@yahoo.com
5          | Astrid    | Gruber   | astrid@apple.at
```

---

## 5. Seleccionar todas las filas de la tabla `employee`
```sql
SELECT * FROM employee;
```

📖 **Explicación:**  
Devuelve todos los empleados de la base de datos (id, nombre, título, email, etc.).

📊 **Resultado (ejemplo):**
```
EmployeeId | LastName | FirstName | Title              | Email
-----------|----------|-----------|--------------------|---------------------
1          | Adams    | Andrew    | General Manager    | andrew@chinook.com
2          | Edwards  | Nancy     | Sales Manager      | nancy@chinook.com
3          | Peacock  | Jane      | Sales Support Agent| jane@chinook.com
```
