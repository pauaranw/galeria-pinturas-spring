# Galería de Pinturas — Spring Boot MVC

Aplicación web MVC desarrollada con **Java 17**, **Spring Boot**, **Spring Data JPA**, **MySQL** y **JSP/JSTL** para la publicación, gestión y compra de pinturas con autenticación de usuarios.

## ✨ Funcionalidades

- **Autenticación de usuarios:** Registro, inicio y cierre de sesión con validación de formularios.
- **Gestión de pinturas (CRUD):** Publicar nuevas pinturas, ver listado y detalle, editar y eliminar publicaciones propias.
- **Flujo de compra:** Compra de pinturas con control de stock disponible e historial de compras por usuario.

## 🛠️ Tecnologías

- **Backend:** Java 17, Spring Boot 4, Spring Web MVC, Spring Data JPA, Hibernate Validator
- **Base de datos:** MySQL (`examen3_db`)
- **Vistas:** Jakarta JSP / JSTL
- **Gestión de dependencias:** Maven

## ⚙️ Configuración y ejecución local

1. Crea una base de datos MySQL llamada `examen3_db`.
2. Configura tus credenciales en `Template-Examen-JavaSpring-Skillnest-main/src/main/resources/application.properties` o define la variable de entorno `DB_PASSWORD`:
   ```bash
   export DB_PASSWORD=tu_password_mysql
   ```
3. Ejecuta el proyecto desde la carpeta `Template-Examen-JavaSpring-Skillnest-main`:
   ```bash
   ./mvnw spring-boot:run
   ```
