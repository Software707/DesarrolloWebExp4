Proyecto: API REST con Node.js y PostgreSQL
Requisitos previos

Node.js (v14+)
PostgreSQL (v12+)
Postman (para pruebas)

Instalación

Clona o crea el proyecto.
En terminal: npm init -y
Instala dependencias: npm install express cors pg
Crea BD: En psql/pgAdmin, ejecuta:sqlCREATE DATABASE usuarios_db;
\c usuarios_db;
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(50),
  correo VARCHAR(100),
  contraseña VARCHAR(100)
);
Edita db.js: Configura credenciales (user, password).

Ejecución

node server.js
Servidor en http://localhost:3000
Pruebas:
GET http://localhost:3000/usuarios (lista usuarios)
POST http://localhost:3000/usuarios (body JSON: {"nombre":"Ejemplo","correo":"ej@ej.com","contraseña":"123"})
DELETE http://localhost:3000/usuarios/1 (por ID)


Estructura

server.js: Servidor Express y endpoints.
db.js: Conexión PostgreSQL.