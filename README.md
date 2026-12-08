# EventYunks API

API REST con Spring Boot para el storefront de EventYunks: registro e inicio de sesión de asistentes con JWT, catálogo de eventos, compra de boletos con selección de asientos, pago simulado y tickets del asistente. El frontend que la consume está en el repositorio `eventYunksFrontend`.

## Requisitos previos

- Java 21 (JDK)
- MySQL 8 corriendo en `localhost:3306`
- Postman (para probar los endpoints)

No hace falta instalar Maven: el proyecto incluye el wrapper (`mvnw`).

## Configuración

1. Copia `src/main/resources/application.properties.example` y nómbralo `src/main/resources/application.properties` (este archivo está en el `.gitignore`).
2. Edita en ese archivo:
   - `spring.datasource.url`: cambia `TU_BASE_DE_DATOS` por el nombre que quieras (si no existe, se crea sola).
   - `spring.datasource.username` y `spring.datasource.password`: tu usuario y contraseña de MySQL.
   - `jwt.secret`: una llave de al menos 32 caracteres.

No hay que crear tablas ni datos a mano: al arrancar, Hibernate crea las tablas y `data.sql` carga los datos de prueba (eventos, recintos, asientos y usuarios).

## Ejecutar

```bash
./mvnw spring-boot:run
```

En Windows: `mvnw.cmd spring-boot:run`

La API queda en `http://localhost:8080`. Para usar el storefront, después levanta el frontend (ver el README de `eventYunksFrontend`).

## Credenciales de prueba

Todos los usuarios de prueba tienen la contraseña `Prueba2026!`.

| Rol | Correo |
|---|---|
| Asistente | `ana.lopez@correo.com` |
| Asistente | `carlos.ramirez@correo.com` |
| Asistente | `daniela.torres@correo.com` |
| Asistente | `luis.hernandez@correo.com` |
| Asistente | `mariana.perez@correo.com` |

El storefront solo permite iniciar sesión a los asistentes. El administrador (`admin@eventyunks.com`) y los organizadores también se cargan, pero son para el panel web.

## Probar con Postman

1. Importa `EventYunks API - storefront.postman_collection.json` y `EventYunks.postman_environment.json`.
2. Selecciona el environment **EventYunks**.
3. Ejecuta primero `POST /api/sesiones` (carpeta 1): guarda el token JWT en la variable `token`, y las rutas protegidas lo mandan solo en el header `Authorization: Bearer {token}`.

Las peticiones están organizadas por módulo: sesiones y registro, eventos, compras y pago, tickets, y validaciones y manejo de errores.

