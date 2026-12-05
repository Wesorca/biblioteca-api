# Preguntas de aprendizaje

**1. ¿Qué es una API REST y qué diferencia hay entre los métodos GET, POST, PUT y DELETE?**

Una API REST permite que diferentes aplicaciones se comuniquen mediante peticiones HTTP. GET sirve para consultar información, POST para crear, PUT para actualizar y DELETE para eliminar.

**2. ¿Qué es un middleware en Express? Da un ejemplo de uno que hayas usado en la práctica.**

Es una función que se ejecuta durante una petición al servidor. En esta práctica utilizamos el middleware logger para registrar el método y la ruta de cada petición.

**3. ¿Por qué usamos .env y por qué no debe subirse a GitHub?**

Se utiliza para guardar configuraciones del proyecto, como el puerto y la ubicación de la base de datos. No debe subirse a GitHub porque puede contener información privada.

**4. ¿Qué diferencia hay entre los códigos 400, 404 y 409? ¿En qué caso de tu API usaste cada uno?**

El 400 indica que los datos enviados son incorrectos o están incompletos. El 404 significa que no se encontró el recurso solicitado. El 409 indica un conflicto, como intentar registrar un ISBN que ya existe o prestar un libro que no está disponible.

**5. ¿Qué es una llave foránea y qué problema resuelve en la relación libros-préstamos?**

Es un campo que relaciona una tabla con otra. En nuestro proyecto permite relacionar cada préstamo con el libro correspondiente y evita registrar préstamos de libros inexistentes.

**6. ¿Qué ventajas tiene separar el código en rutas, controladores y modelos?**

Permite organizar mejor el proyecto, facilitar su mantenimiento y encontrar errores con mayor facilidad. Cada archivo tiene una responsabilidad específica.

**7. ¿Qué es una inyección SQL y cómo la evitaste?**

Es un ataque en el que se introducen instrucciones SQL maliciosas mediante los datos enviados. La evitamos utilizando consultas parametrizadas con better-sqlite3.

**8. ¿Qué diferencia hay entre git commit, git push y un Pull Request?**

Git commit guarda cambios en el historial local del proyecto. Git push envía esos cambios al repositorio remoto. Un Pull Request permite proponer que los cambios de una rama se integren en otra.

**9. ¿Qué dificultad fue la más grande de la práctica y cómo la resolviste?**

Una de las dificultades fue organizar correctamente las carpetas y conectar la base de datos con el servidor. Lo resolví siguiendo la estructura indicada y revisando las rutas de los archivos.

**10. Si esta API fuera a producción, ¿qué le faltaría?**

Necesitaría autenticación de usuarios, mayor seguridad, pruebas automáticas, validaciones más completas y desplegarse en un servidor para que otras aplicaciones puedan utilizarla.