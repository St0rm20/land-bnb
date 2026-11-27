<div align="center">

# Land BnB | Backend

**API REST para la gestión de alojamientos y reservas de hospedaje.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.5-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-Build-02303A?logo=gradle&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--2.0-blue)

[Documentación de la API](landbnb/src/main/resources/landbnb.yaml) · [Documentación en inglés](landbnb/src/main/resources/landbnb_en.yaml) · [Licencia](LICENSE)

</div>

## Descripción

**Land BnB** es el backend de una plataforma de alojamiento que permite gestionar propiedades, consultar disponibilidad y administrar reservas; también incorpora autenticación de usuarios, perfiles de anfitriones, reseñas y almacenamiento de imágenes. El proyecto expone una API REST desarrollada con **Java 21 y Spring Boot**; su arquitectura separa los controladores, servicios, modelos, repositorios y objetos de transferencia de datos (DTO), lo que facilita el mantenimiento y la incorporación de nuevas funcionalidades.

El sistema contempla dos roles principales, **USER** y **HOST**; las operaciones que requieren autenticación utilizan tokens JWT y se encuentran protegidas mediante Spring Security.

## Funcionalidades

| Módulo | Funcionalidades |
| --- | --- |
| Autenticación | Registro, inicio de sesión, recuperación y restablecimiento de contraseña mediante correo electrónico. |
| Usuarios | Consulta y actualización del perfil, cambio de contraseña, conversión a anfitrión y eliminación de cuenta. |
| Alojamientos | Publicación, edición y eliminación de propiedades; consulta de detalles, búsqueda con filtros y paginación. |
| Reservas | Creación, consulta, confirmación y cancelación de reservas; seguimiento de estados y consulta de fechas no disponibles. |
| Favoritos | Adición y eliminación de alojamientos favoritos; consulta de propiedades guardadas. |
| Reseñas | Publicación, consulta y eliminación de comentarios; respuestas de anfitriones. |
| Imágenes | Carga de imágenes a Cloudinary y eliminación por anfitriones; validación de formato y tamaño. |
| Métricas | Consulta de indicadores relacionados con los alojamientos de un anfitrión. |
| Procesamiento programado | Actualización automática de reservas finalizadas mediante tareas programadas. |

Los estados definidos para las reservas son `PENDING`, `CONFIRMED`, `CANCELLED` y `COMPLETED`; permiten diferenciar las solicitudes pendientes, las reservas confirmadas, las cancelaciones y las estadías completadas.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| Java 21 | Lenguaje de programación. |
| Spring Boot 3.5.5 | Desarrollo de la API REST. |
| Spring Web | Controladores y solicitudes HTTP. |
| Spring Security | Autorización, autenticación y protección de rutas. |
| JWT (JJWT 0.13.0) | Autenticación basada en tokens. |
| Spring Data JPA / Hibernate | Persistencia y acceso a datos. |
| MySQL | Base de datos relacional. |
| Gradle | Gestión de dependencias y construcción. |
| MapStruct y Lombok | Conversión de objetos y reducción de código repetitivo. |
| Cloudinary | Almacenamiento de imágenes. |
| Simple Java Mail | Envío de correos electrónicos. |
| JUnit y Spring Boot Test | Pruebas unitarias y de integración. |
| H2 | Base de datos en memoria para pruebas. |
| Docker | Empaquetado y ejecución en contenedores. |
| OpenAPI 3.0.3 | Especificación de los contratos HTTP de la API. |

## Estructura del proyecto

```text
land-bnb/
├── README.md
├── LICENSE
└── landbnb/
    ├── Dockerfile
    ├── build.gradle
    ├── settings.gradle
    ├── gradlew
    ├── gradlew.bat
    └── src/
        ├── main/
        │   ├── java/com/labndbnb/landbnb/
        │   │   ├── controller/    # Endpoints REST
        │   │   ├── dto/           # Objetos de transferencia de datos
        │   │   ├── exceptions/    # Manejo de errores
        │   │   ├── mappers/       # Conversión entre entidades y DTO
        │   │   ├── model/         # Entidades y enumeraciones
        │   │   ├── security/      # Autenticación y autorización
        │   │   └── service/       # Lógica de negocio y tareas programadas
        │   └── resources/
        │       ├── application.properties
        │       ├── landbnb.yaml
        │       └── landbnb_en.yaml
        └── test/
            ├── java/             # Pruebas unitarias e integración
            └── resources/        # Configuración de pruebas
```

## Requisitos previos

Para ejecutar la aplicación localmente se requiere **JDK 21**, **MySQL**, **Git** y acceso a los servicios externos configurados; Gradle no necesita instalarse por separado porque el repositorio incluye Gradle Wrapper. También se requieren credenciales de Cloudinary y una cuenta de correo con configuración SMTP; se utilizan para administrar imágenes y recuperar contraseñas.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/St0rm20/land-bnb.git
cd land-bnb/landbnb
```

### 2. Preparar la base de datos

Crear una base de datos de MySQL para la aplicación; por ejemplo, desde el cliente de MySQL.

```sql
CREATE DATABASE landbnb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

La configuración del proyecto utiliza por defecto `spring.jpa.hibernate.ddl-auto=update`; Hibernate puede actualizar el esquema a partir de las entidades al iniciar la aplicación. En entornos productivos se recomienda controlar los cambios de esquema mediante migraciones versionadas.

### 3. Configurar las variables de entorno

El archivo `src/main/resources/application.properties` obtiene la conexión a la base de datos, la clave JWT y las credenciales de servicios externos a través de variables de entorno; no deben almacenarse contraseñas reales en el repositorio.

| Variable | Descripción |
| --- | --- |
| `MYSQLHOST` | Dirección del servidor MySQL. |
| `MYSQLPORT` | Puerto de MySQL, normalmente `3306`. |
| `MYSQLDATABASE` | Nombre de la base de datos. |
| `MYSQLUSER` | Usuario de MySQL, `root` por defecto. |
| `MYSQLPASSWORD` | Contraseña de MySQL. |
| `PASSWORD_SPRING` | Secreto utilizado para firmar o validar tokens JWT. |
| `MAIL_PASSWORD` | Contraseña o clave de aplicación del servicio SMTP configurado. |
| `CLOUD_NAME` | Nombre del entorno de Cloudinary. |
| `CLOUD_API_KEY` | Clave de API de Cloudinary. |
| `CLOUD_API_SECRET` | Secreto de API de Cloudinary. |
| `CORS_ORIGINS` | Orígenes permitidos para solicitudes del frontend, por defecto `http://localhost:4200`. |
| `DDL_AUTO` | Estrategia de actualización del esquema, por defecto `update`. |
| `SQL_INIT_MODE` | Inicialización SQL, por defecto `never`. |
| `SECURITY_LOG_LEVEL` | Nivel de registro de Spring Security, por defecto `INFO`. |

Ejemplo de configuración en Linux o macOS; reemplazar los valores de ejemplo por las credenciales correspondientes.

```bash
export MYSQLHOST=localhost
export MYSQLPORT=3306
export MYSQLDATABASE=landbnb
export MYSQLUSER=root
export MYSQLPASSWORD='CAMBIAR_CONTRASENA'
export PASSWORD_SPRING='CAMBIAR_POR_UN_SECRETO_LARGO_Y_ALEATORIO'
export MAIL_PASSWORD='CAMBIAR_CLAVE_SMTP'
export CLOUD_NAME='CAMBIAR_CLOUD_NAME'
export CLOUD_API_KEY='CAMBIAR_API_KEY'
export CLOUD_API_SECRET='CAMBIAR_API_SECRET'
export CORS_ORIGINS='http://localhost:4200'
```

**Nota.** El servidor SMTP está configurado para Gmail en `application.properties`; para utilizar otro proveedor de correo se deben ajustar los parámetros correspondientes.

### 4. Iniciar la aplicación

En Linux o macOS.

```bash
./gradlew bootRun
```

En Windows.

```powershell
.\gradlew.bat bootRun
```

De manera predeterminada, Spring Boot se inicia en `http://localhost:8080`; las rutas de negocio se encuentran bajo el prefijo `/api`.

## Ejecución con Docker

El repositorio incluye un `Dockerfile` de varias etapas que compila la aplicación mediante Gradle y ejecuta el archivo JAR sobre Java 21; la conexión MySQL y las credenciales deben proporcionarse mediante variables de entorno.

Desde la carpeta `landbnb/`, construir la imagen.

```bash
docker build -t landbnb-api .
```

Ejemplo de ejecución utilizando un archivo local de variables llamado `.env`, creado fuera del control de versiones.

```bash
docker run --rm --name landbnb-api \
  --env-file .env \
  -p 8080:8080 \
  landbnb-api
```

**Importante.** En un contenedor, `localhost` apunta al propio contenedor; `MYSQLHOST` debe referirse a un servidor MySQL accesible desde la red de Docker. No se incluye un archivo `docker-compose.yml` en el repositorio.

## API REST

La API utiliza el prefijo `/api` y expone las siguientes rutas principales; los endpoints restringidos requieren autenticación mediante un token JWT.

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Registrar una cuenta. |
| `POST` | `/api/auth/login` | Iniciar sesión y obtener el token JWT. |
| `POST` | `/api/auth/forgot-password` | Solicitar recuperación de contraseña. |
| `POST` | `/api/auth/reset-password` | Restablecer contraseña. |
| `GET` | `/api/users/profile` | Consultar el perfil autenticado. |
| `PUT` | `/api/users/profile` | Actualizar el perfil. |
| `POST` | `/api/users/become-host` | Solicitar el cambio al rol de anfitrión. |
| `GET` | `/api/accommodations` | Consultar alojamientos con paginación. |
| `GET` | `/api/accommodations/{id}` | Consultar un alojamiento específico. |
| `POST` | `/api/accommodations/search` | Buscar alojamientos mediante filtros. |
| `POST` | `/api/accommodations` | Publicar un alojamiento, requiere `HOST`. |
| `GET` | `/api/accommodations/favorites` | Consultar alojamientos favoritos. |
| `GET` | `/api/accommodations/{id}/metrics` | Consultar métricas de un alojamiento, requiere `HOST`. |
| `POST` | `/api/booking` | Crear una reserva. |
| `GET` | `/api/booking/user` | Consultar reservas propias. |
| `GET` | `/api/booking/host` | Consultar reservas recibidas, requiere `HOST`. |
| `POST` | `/api/booking/{id}/confirm` | Confirmar una reserva, requiere `HOST`. |
| `POST` | `/api/booking/{id}/cancel` | Cancelar una reserva. |
| `POST` | `/api/comments` | Publicar una reseña. |
| `GET` | `/api/comments/accommodation/{AccommodationsId}` | Consultar reseñas de un alojamiento. |
| `POST` | `/api/comments/reply` | Responder una reseña, requiere `HOST`. |
| `POST` | `/api/images` | Subir una imagen autenticada. |
| `DELETE` | `/api/images?id={id}` | Eliminar una imagen, requiere `HOST`. |

El catálogo completo de endpoints, parámetros, respuestas y esquemas se encuentra en la [especificación OpenAPI en español](landbnb/src/main/resources/landbnb.yaml); también se incluye una [versión en inglés](landbnb/src/main/resources/landbnb_en.yaml). Los archivos YAML pueden importarse en un visor OpenAPI compatible; su presencia en el repositorio no implica que Swagger UI esté habilitado en el servidor.

### Ejemplo de autenticación

Una solicitud de inicio de sesión puede realizarse mediante `curl`.

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"usuario@ejemplo.com","password":"Password123"}'
```

La respuesta exitosa contiene un campo `token`; debe enviarse en las rutas protegidas mediante la cabecera `Authorization: Bearer <TOKEN>`.

## Seguridad

La aplicación utiliza **Spring Security** y **JWT** para controlar el acceso a los recursos; los permisos se establecen según el estado de autenticación y los roles `USER` y `HOST`. Se emplea BCrypt para el tratamiento de contraseñas; la configuración de CORS permite definir los orígenes autorizados para el frontend.

La carga de imágenes admite archivos **JPG, PNG y WEBP** con un tamaño máximo de **5 MB**; la eliminación de imágenes se encuentra restringida a anfitriones. No deben publicarse claves JWT, contraseñas de correo, credenciales de base de datos ni secretos de Cloudinary.

## Pruebas

El proyecto contiene pruebas unitarias y de integración para autenticación, permisos, alojamientos, reservas, reseñas y seguridad; las pruebas de integración disponen de una configuración con **H2 en memoria**, sin necesidad de utilizar la base de datos MySQL principal.

Para ejecutar las pruebas configuradas con Gradle.

```bash
./gradlew test
```

Para generar el archivo JAR.

```bash
./gradlew bootJar
```

## Licencia

El repositorio incluye la **GNU General Public License, versión 2 (GPL-2.0)**; las condiciones de uso, distribución y modificación se encuentran en el archivo [LICENSE](LICENSE).

---

<div align="center">

**Land BnB** · Proyecto de programación avanzada

[Repositorio de GitHub](https://github.com/St0rm20/land-bnb)

</div>
