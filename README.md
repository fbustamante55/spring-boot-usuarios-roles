# Usuarios y roles con Spring Boot

Aplicación web para gestionar los usuarios de una plataforma académica, con acceso distinto según el rol. Proyecto de curso.

## Tecnologías
Java 17, Spring Boot 3.2.0, Spring Security, Spring Data JPA, Spring Mail, Thymeleaf, MySQL y Bootstrap 5.

## Qué incluye
- Crear, ver, editar y eliminar usuarios y roles.
- Inicio y cierre de sesión con Spring Security.
- Contraseñas cifradas con BCrypt al crear o editar un usuario desde la aplicación.
- Correo de confirmación al crear un usuario.
- Consultas por rol, por rango de fechas y por coincidencia en nombre, apellido o correo, y conteo de usuarios activos e inactivos.

| Rol | Acceso |
|---|---|
| `ADMIN` | Usuarios, roles y consultas |
| `PROFESOR` | Reportes y consultas |
| `ESTUDIANTE` | Su perfil |

## Cómo ejecutarlo
1. Crear la base de datos con el script incluido:
   ```bash
   mysql -u root -p < src/main/resources/sql/plataforma.sql
   ```
2. En `src/main/resources/application.properties`, poner el usuario de MySQL y el correo. Las contraseñas se leen de las variables de entorno `DB_PASSWORD` y `MAIL_PASSWORD`.
3. Ejecutar `mvn spring-boot:run` y abrir `http://localhost:78`.

## Usuarios de prueba
El script crea tres usuarios ficticios, uno por rol, con la contraseña `12345` en texto plano. Spring Security espera un hash de BCrypt, así que **no pueden iniciar sesión hasta reemplazar ese valor** en la tabla `usuario` por un hash BCrypt.

## Alcance
Es un proyecto académico para usar en local.
