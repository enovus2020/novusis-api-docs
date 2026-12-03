# Novusis API Docs

Documentación de la API de Novusis, la plataforma de capacitación en línea. Permite integrarla con sistemas externos (RR. HH., portales corporativos, BI y reportería): gestionar colaboradores, consultar cursos, inscribir a los colaboradores en capacitaciones, darles acceso directo a la plataforma y exportar su avance.

📖 **Documentación:** https://<organización>.github.io/novusis-api-docs/

## Cómo funciona

- **Dominio:** todas las llamadas se hacen al dominio de su plataforma (`https://<su-dominio>/api/...`).
- **Autenticación:** OAuth2 *client credentials*. Se obtiene un token con `POST /oauth/token` y se envía en cada llamada como `Authorization: Bearer <token>`.
- **Formato:** JSON (UTF-8).
- **Identificadores:** usuarios, cursos y capacitaciones se identifican con un código (*hash*) que entrega la propia API, no con ids numéricos.
- **Límites de uso:** cada endpoint tiene un límite de solicitudes por minuto; al superarlo responde `429`.

## Qué puede hacer

| Área | Endpoints | Descripción |
|---|---|---|
| **Acceso a la plataforma** | `POST /api/user`, `POST /api/user-by-email` | Genera un enlace firmado de inicio de sesión para un colaborador (por RUT o por correo). Dura 15 minutos y puede dirigir directamente a un curso. |
| **Usuarios** | `GET /api/user`, `GET /api/user/find-by`, `GET /api/user/{user}` | Lista (paginada), busca y consulta colaboradores. |
| | `POST /api/user/create`, `PUT /api/user/{user}`, `DELETE /api/user/{user}` | Crea, actualiza y elimina colaboradores. |
| | `GET /api/user/{user}/trainings`, `GET /api/user/{user}/trainings/{training}` | Capacitaciones de un colaborador y el detalle de su avance. |
| **Cursos** | `GET /api/course`, `GET /api/course/{course}` | Catálogo de cursos y el detalle de uno: estructura, módulos y capacitaciones disponibles. |
| **Inscripciones** | `POST /api/training/enroll`, `POST /api/training/unenroll` | Inscribe o desinscribe a un colaborador en una capacitación. |
| **Exportación** | `GET /api/export/training-users` | Avance de todos los colaboradores en sus cursos, casi en tiempo real. Descarga completa hasta 100.000 registros; paginación (`limit`, `cursor`) y sincronización incremental (`updated_since`). |
| | `GET /api/export/show`, `GET /api/export/download` | Información y descarga del archivo CSV de capacitaciones (`type=FULL` o `PARTIAL`). |

## Primeros pasos

1. Solicite sus credenciales (`client_id` y `client_secret`) a su administrador de Novusis.
2. Obtenga un token con `POST /oauth/token`.
3. Pruebe, por ejemplo, `GET /api/course` con `Authorization: Bearer <token>`.

El detalle de parámetros, respuestas y errores de cada endpoint está en la documentación publicada.

## Contenido del repositorio

- `index.html`: documentación generada desde la colección de Bruno.

## Datos personales

Varios endpoints manejan datos personales (RUT, nombre, correo, teléfono). Trátelos según la normativa de protección de datos aplicable y proteja sus credenciales de acceso.

## Soporte

Contacte a su administrador de Novusis.
