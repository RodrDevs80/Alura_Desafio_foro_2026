# API Foro Alura

Esta es una API REST sencilla para una aplicación tipo foro, desarrollada como parte del desafío de Alura. Permite crear, listar, actualizar y eliminar tópicos, junto con una respuesta incorporada para cada tópico. La API está construida con Spring Boot y utiliza MySQL como base de datos.

## Características

- Crear un nuevo tópico con una respuesta inicial.
- Listar todos los tópicos activos con paginación.
- Obtener detalles de un tópico específico por ID.
- Actualizar un tópico existente (se permiten actualizaciones parciales).
- Eliminación lógica de un tópico (desactivación marcando como inactivo).
- Eliminación física de un tópico (borrado permanente de la base de datos).
- Validación de entrada y manejo personalizado de errores.

## Tecnologías

- **Java 17**
- **Spring Boot 3.1.0**
  - Spring Web
  - Spring Data JPA
  - Spring Boot DevTools
  - Validation
- **MySQL** (dependencia de runtime)
- **Lombok**
- **Maven** (con wrapper)

## Requisitos previos

- Java 17 o superior
- Servidor MySQL
- Maven (opcional, el wrapper está incluido)

## Configuración

1. **Clonar el repositorio** (si aplica) o extraer los archivos del proyecto.

2. **Configurar la base de datos**  
   Crear una base de datos MySQL, por ejemplo `foro_alura6`.  
   Actualizar el archivo `application.properties` con sus credenciales de base de datos:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost/nombre_de_tu_base_de_datos
   spring.datasource.username=tu_usuario
   spring.datasource.password=tu_contraseña
   ```

   Por defecto, el esquema se generará automáticamente (puede descomentar `spring.jpa.hibernate.ddl-auto=update` si es necesario).

3. **Construir y ejecutar la aplicación**

   Usando el wrapper de Maven:

   ```bash
   ./mvnw spring-boot:run
   ```

   (En Windows use `mvnw.cmd` en su lugar)

   La aplicación se iniciará en `http://localhost:8080`.

## Endpoints de la API

Todos los endpoints tienen el prefijo `/topicos`.

### 1. Crear un nuevo tópico

**POST** `/topicos`

Crea un tópico con una respuesta incrustada.

**Cuerpo de la solicitud (JSON):**

```json
{
  "titulo": "Dúvida sobre Spring Boot",
  "mensajeTopico": "Como configurar o Spring Data JPA?",
  "autorTopico": "João Silva",
  "cursoDelTopico": "Spring Framework",
  "status": "SIN_RESPUESTA",
  "respuestas": {
    "respuestaMensaje": "Você pode adicionar a dependência no pom.xml",
    "autorMensajeRespuesta": "Maria Oliveira",
    "solucion": false
  }
}
```

**Respuesta:** `201 Created` con los detalles del recurso creado.

---

### 2. Listar todos los tópicos activos

**GET** `/topicos`

Devuelve una lista paginada de tópicos donde `activo = true`.  
El tamaño de página predeterminado es 12. Soporta parámetros de paginación: `?page=0&size=10&sort=id,asc`.

**Respuesta:** `200 OK` con una página de tópicos.

---

### 3. Obtener un tópico por ID

**GET** `/topicos/{id}`

Devuelve los detalles de un tópico específico.

**Respuesta:** `200 OK` con los datos del tópico, o `404 Not Found` si el tópico no existe.

---

### 4. Actualizar un tópico

**PUT** `/topicos`

Actualiza un tópico existente. Solo se actualizarán los campos proporcionados en la solicitud.

**Cuerpo de la solicitud (JSON):**

```json
{
  "id": 1,
  "titulo": "Dúvida sobre Spring Boot (atualizado)",
  "mensajeTopico": "Como configurar o Spring Data JPA corretamente?",
  "autorTopico": "João Silva",
  "cursoDelTopico": "Spring Framework",
  "status": "NO_SOLUCIONADO"
}
```

**Respuesta:** `200 OK` con los detalles del tópico actualizado.

---

### 5. Eliminación lógica de un tópico

**DELETE** `/topicos/{id}`

Realiza una eliminación lógica estableciendo `activo = false`. El tópico permanece en la base de datos pero ya no aparecerá en la lista.

**Respuesta:** `204 No Content`

---

### 6. Eliminación física de un tópico

**DELETE** `/topicos/eliminarDeBaseDeDatos/{id}`

Elimina permanentemente el tópico de la base de datos.

**Respuesta:** `200 OK` (sin cuerpo)

## Manejo de errores

La API utiliza un manejador global de excepciones (`TratadorDeErrores`) para devolver respuestas de error coherentes:

- **404 Not Found** – Cuando la entidad solicitada no existe.
- **400 Bad Request** – Cuando falla la validación (por ejemplo, campos obligatorios faltantes). Devuelve una lista de errores de campo.

Ejemplo de respuesta de error de validación:

```json
[
  {
    "campo": "titulo",
    "error": "no debe estar vacío"
  }
]
```

## Estructura del proyecto

```
com.API.alura.foro.simple.APIForoAlura
├── ApiForoAluraApplication.java
├── controller
│   └── TopicoController.java
├── domain
│   ├── respuestas
│   │   ├── DatosRespuesta.java
│   │   └── Respuesta.java
│   └── topicos
│       ├── DatosActualizarTopicos.java
│       ├── DatosListadoTopicos.java
│       ├── DatosRegistroTopico.java
│       ├── DatosRespuestaTopico.java
│       ├── StatusTopico.java
│       ├── Topico.java
│       └── TopicoRepository.java
└── infra
    └── errores
        └── TratadorDeErrores.java
```

## Licencia

Este proyecto es con fines educativos como parte del desafío de Alura.

---

¡Siéntase libre de contribuir o reportar problemas!
