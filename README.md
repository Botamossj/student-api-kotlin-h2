# API REST de Estudiantes con Spring Boot, Kotlin y H2

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de una API REST para la gestión básica de estudiantes, utilizando **Spring Boot**, **Kotlin**, **Gradle**, **Spring Data JPA** y una base de datos en memoria **H2**.

La aplicación permite realizar dos operaciones principales:

* Registrar un nuevo estudiante.
* Consultar todos los estudiantes registrados.

El proyecto fue desarrollado siguiendo una **arquitectura por capas**, separando las responsabilidades del sistema en:

* **Controller**: encargado de recibir las peticiones HTTP.
* **Service**: encargado de manejar la lógica de negocio.
* **Repository**: encargado del acceso a datos mediante Spring Data JPA.
* **Entity**: representación de la tabla en la base de datos.
* **DTO**: objetos utilizados para recibir y devolver información desde la API.

Esta estructura permite mantener el código organizado, claro y fácil de mantener.

---

## 2. Objetivo

Desarrollar una API REST utilizando Spring Boot y Kotlin para gestionar estudiantes, aplicando una arquitectura por capas y utilizando H2 como base de datos.

La API permite únicamente:

1. Crear estudiantes.
2. Listar todos los estudiantes registrados.

---

## 3. Tecnologías utilizadas

| Tecnología          | Uso dentro del proyecto                            |
| ------------------- | -------------------------------------------------- |
| Spring Boot         | Framework principal para construir la API REST     |
| Kotlin              | Lenguaje de programación utilizado                 |
| Gradle              | Gestor de dependencias y construcción del proyecto |
| Spring Web          | Creación de endpoints REST                         |
| Spring Data JPA     | Acceso a datos mediante repositorios               |
| H2 Database         | Base de datos en memoria                           |
| Jakarta Persistence | Mapeo de la entidad Student como tabla             |
| Postman             | Pruebas de los endpoints                           |

---

## 4. Estructura del proyecto

La estructura principal del proyecto es la siguiente:

```text
src/main/kotlin/com/example/demo
├── controller
│   └── StudentController.kt
├── service
│   └── StudentService.kt
├── repository
│   └── StudentRepository.kt
├── entity
│   └── Student.kt
├── dto
│   ├── StudentRequest.kt
│   └── StudentResponse.kt
└── DemoApplication.kt
```

También se incluye la configuración de la aplicación en:

```text
src/main/resources/application.yml
```

Y la colección de Postman en:

```text
postman/Student API.postman_collection.json
```

---

## 5. Arquitectura por capas

El proyecto implementa una arquitectura por capas para separar responsabilidades y facilitar el mantenimiento del código.

### 5.1 Controller

El controller se encarga de recibir las solicitudes HTTP y devolver las respuestas correspondientes al cliente.

Archivo:

```text
controller/StudentController.kt
```

Responsabilidades:

* Recibir solicitudes `POST /students`.
* Recibir solicitudes `GET /students`.
* Enviar la información recibida hacia el service.
* Retornar las respuestas generadas por la capa de servicio.

---

### 5.2 Service

El service contiene la lógica principal de la aplicación.

Archivo:

```text
service/StudentService.kt
```

Responsabilidades:

* Crear un nuevo estudiante.
* Consultar todos los estudiantes registrados.
* Convertir los datos entre entidad y DTO.
* Coordinar el uso del repository.

---

### 5.3 Repository

El repository se encarga del acceso a la base de datos.

Archivo:

```text
repository/StudentRepository.kt
```

Este repository extiende de `JpaRepository`, lo que permite utilizar métodos ya preparados por Spring Data JPA, como:

* `save()`
* `findAll()`

De esta manera, no es necesario escribir consultas SQL manuales para las operaciones básicas solicitadas.

---

### 5.4 Entity

La entidad `Student` representa la tabla que se almacena en la base de datos H2.

Archivo:

```text
entity/Student.kt
```

La entidad contiene únicamente los campos solicitados en el enunciado:

| Campo | Tipo   |
| ----- | ------ |
| id    | Long   |
| name  | String |
| email | String |

No se agregaron campos adicionales, cumpliendo con la restricción del deber.

---

### 5.5 DTOs

Los DTOs se utilizan para controlar la información que entra y sale de la API.

Archivos:

```text
dto/StudentRequest.kt
dto/StudentResponse.kt
```

#### StudentRequest

Se utiliza para recibir la información enviada por el cliente al crear un estudiante.

Campos:

```text
name
email
```

#### StudentResponse

Se utiliza para devolver la información del estudiante como respuesta de la API.

Campos:

```text
id
name
email
```

El uso de DTOs evita exponer directamente la entidad en las solicitudes y respuestas HTTP.

---

## 6. Configuración de la base de datos H2

La configuración se encuentra en el archivo:

```text
src/main/resources/application.yml
```

Configuración utilizada:

```yaml
spring:
  application:
    name: student-api-kotlin-h2

  datasource:
    url: jdbc:h2:mem:studentsdb
    driver-class-name: org.h2.Driver
    username: sa
    password:

  h2:
    console:
      enabled: true
      path: /h2-console

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

server:
  port: 8080
```

La base de datos utilizada es H2 en memoria, por lo que los datos se almacenan mientras la aplicación se encuentra en ejecución.

---

## 7. Entidad Student

La entidad principal del sistema es `Student`.

```kotlin
@Entity
data class Student(
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    val name: String,

    val email: String
)
```

Esta entidad se convierte en una tabla dentro de la base de datos H2.

La tabla generada contiene las columnas:

```text
ID
NAME
EMAIL
```

---

## 8. Endpoints de la API

La API expone únicamente los endpoints solicitados.

---

### 8.1 Crear estudiante

Permite registrar un nuevo estudiante en la base de datos.

```http
POST /students
```

URL completa:

```text
http://localhost:8080/students
```

Body de ejemplo:

```json
{
  "name": "Ana Torres",
  "email": "ana.torres@email.com"
}
```

Respuesta esperada:

```json
{
  "id": 1,
  "name": "Ana Torres",
  "email": "ana.torres@email.com"
}
```

Código HTTP esperado:

```text
201 Created
```

---

### 8.2 Listar estudiantes

Permite consultar todos los estudiantes registrados.

```http
GET /students
```

URL completa:

```text
http://localhost:8080/students
```

Respuesta esperada:

```json
[
  {
    "id": 1,
    "name": "Ana Torres",
    "email": "ana.torres@email.com"
  }
]
```

Código HTTP esperado:

```text
200 OK
```

---

## 9. Ejecución del proyecto

Para ejecutar el proyecto en Windows, se debe abrir una terminal dentro de la carpeta raíz del proyecto y ejecutar:

```bash
gradlew.bat bootRun
```

Si la aplicación inicia correctamente, se mostrará un mensaje similar a:

```text
Started DemoApplicationKt
Tomcat started on port 8080
```

La API quedará disponible en:

```text
http://localhost:8080
```

---

## 10. Pruebas con curl

Además de Postman, los endpoints pueden probarse desde la terminal usando `curl`.

### 10.1 Listar estudiantes

```bash
curl.exe http://localhost:8080/students
```

Respuesta inicial esperada si no existen estudiantes:

```json
[]
```

---

### 10.2 Crear estudiante

```bash
curl.exe -X POST http://localhost:8080/students -H "Content-Type: application/json" -d "{\"name\":\"Ana Torres\",\"email\":\"ana.torres@email.com\"}"
```

Respuesta esperada:

```json
{
  "id": 1,
  "name": "Ana Torres",
  "email": "ana.torres@email.com"
}
```

---

### 10.3 Listar estudiantes después de crear uno

```bash
curl.exe http://localhost:8080/students
```

Respuesta esperada:

```json
[
  {
    "id": 1,
    "name": "Ana Torres",
    "email": "ana.torres@email.com"
  }
]
```

---

## 11. Pruebas con Postman

El repositorio incluye una colección de Postman ubicada en:

```text
postman/Student API.postman_collection.json
```

La colección contiene dos solicitudes:

| Nombre             | Método | Endpoint    |
| ------------------ | ------ | ----------- |
| Crear estudiante   | POST   | `/students` |
| Listar estudiantes | GET    | `/students` |

Para usar la colección:

1. Abrir Postman.
2. Seleccionar la opción **Import**.
3. Importar el archivo ubicado en la carpeta `postman`.
4. Ejecutar las solicitudes contra `http://localhost:8080`.

---

## 12. Consola H2

La consola web de H2 está habilitada en:

```text
http://localhost:8080/h2-console
```

Datos de conexión:

| Campo        | Valor                  |
| ------------ | ---------------------- |
| Driver Class | org.h2.Driver          |
| JDBC URL     | jdbc:h2:mem:studentsdb |
| User Name    | sa                     |
| Password     | vacío                  |

Después de conectarse, se puede ejecutar la siguiente consulta:

```sql
SELECT * FROM STUDENT;
```

Esta consulta permite verificar que los estudiantes creados desde la API se almacenan correctamente en la base de datos.

---

## 13. Evidencia de funcionamiento

Para evidenciar el correcto funcionamiento del proyecto, se realizaron las siguientes pruebas:

1. Ejecución correcta del proyecto con `gradlew.bat bootRun`.
2. Creación de un estudiante mediante el endpoint `POST /students`.
3. Consulta de estudiantes mediante el endpoint `GET /students`.
4. Verificación del registro en la consola H2 mediante la consulta:

```sql
SELECT * FROM STUDENT;
```

La tabla `STUDENT` muestra los campos:

```text
ID
EMAIL
NAME
```

Y contiene el estudiante registrado desde la API.

---

## 14. Cumplimiento de requisitos

| Requisito                                | Estado   |
| ---------------------------------------- | -------- |
| Proyecto creado con Spring Boot y Kotlin | Cumplido |
| Uso de Gradle                            | Cumplido |
| Uso de H2 como base de datos             | Cumplido |
| Uso de Spring Data JPA                   | Cumplido |
| Arquitectura por capas                   | Cumplido |
| Controller implementado                  | Cumplido |
| Service implementado                     | Cumplido |
| Repository implementado                  | Cumplido |
| Entidad Student implementada             | Cumplido |
| DTOs implementados                       | Cumplido |
| Endpoint para crear estudiantes          | Cumplido |
| Endpoint para listar estudiantes         | Cumplido |
| Consola H2 habilitada                    | Cumplido |
| Colección Postman incluida               | Cumplido |
| Documentación en README                  | Cumplido |

---

## 15. Conclusión

El proyecto cumple con los requerimientos establecidos para el desarrollo de una API REST de estudiantes utilizando Spring Boot, Kotlin y H2.

La aplicación implementa correctamente una arquitectura por capas, separando las responsabilidades entre controller, service y repository. Además, utiliza DTOs para manejar la información de entrada y salida, y almacena los datos mediante Spring Data JPA en una base de datos H2.

Las funcionalidades implementadas corresponden únicamente a las solicitadas en el enunciado: crear estudiantes y listar todos los estudiantes registrados.
