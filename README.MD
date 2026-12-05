# Biblioteca API

## Descripción del proyecto

Biblioteca API es un backend desarrollado con Node.js, Express y SQLite que permite administrar libros y préstamos mediante una API REST.

El sistema permite registrar, consultar, actualizar y eliminar libros, así como registrar préstamos y devoluciones.

## Tecnologías utilizadas

- Node.js
- Express
- SQLite (better-sqlite3)
- dotenv
- Nodemon
- JavaScript

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone URL_DEL_REPOSITORIO
   ```

2. Entrar a la carpeta:

   ```bash
   cd biblioteca-api
   ```

3. Instalar dependencias:

   ```bash
   npm install
   ```

4. Crear el archivo `.env` con la siguiente configuración:

   ```env
   PORT=3000
   DB_FILE=biblioteca.db
   ```

5. Iniciar el servidor:

   ```bash
   npm run dev
   ```

El servidor estará disponible en:

`http://localhost:3000`

## Endpoints de libros

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/libros | Listar libros |
| GET | /api/libros/:id | Consultar un libro |
| POST | /api/libros | Registrar un libro |
| PUT | /api/libros/:id | Actualizar un libro |
| DELETE | /api/libros/:id | Eliminar un libro |

## Endpoints de préstamos

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/prestamos | Listar préstamos |
| POST | /api/prestamos | Registrar un préstamo |
| PUT | /api/prestamos/:id/devolver | Registrar una devolución |

## Validaciones

- El título y el autor son obligatorios.
- No se permiten ISBN duplicados.
- No se pueden prestar libros que no estén disponibles.
- No se pueden devolver préstamos inexistentes o ya devueltos.
- Se utilizan códigos HTTP para informar errores.

## Autor

Nombre: ESCRIBE TU NOMBRE

Fecha: ESCRIBE LA FECHA DE ENTREGA