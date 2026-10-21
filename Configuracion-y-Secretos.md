# 🔑 Configuración y secretos

Todas las claves y secretos se inyectan por **variable de entorno** (en despliegue vía **Infisical**); nunca
se escriben en el código ni se suben al repositorio.

## Claves necesarias (resumen)

| Variable | Para qué | Origen |
|---|---|---|
| `INTERNAL_API_KEY` | Proteger `/internal/**` entre microservicios | La generas tú (aleatoria) |
| `BREVO_API_KEY` / `BREVO_FROM_EMAIL` | Correo transaccional | Cuenta Brevo |
| `KEYCLOAK_CLIENT_ID` / `KEYCLOAK_CLIENT_SECRET` / `KEYCLOAK_TOKEN_URI` | Cliente admin de usuarios | Keycloak |
| `JWT_ISSUER_URI` | Issuer del realm (validación de token) | Keycloak (URL) |
| `LOCATION_API_KEY` / `BASE_URL_LOCATION_API` | Países/estados/ciudades | Country State City API |
| `DB_CREDENTIAL` | Conexión a PostgreSQL (JSON) | Infisical |
| `REPORT_PROTECTION_PASSWORD` | Protección del Excel oficial | La eliges tú |
| `CORS_ALLOWED_ORIGINS` | Orígenes permitidos (config) | Lista de dominios |

## Manual paso a paso

📘 **[Manual — API keys y secretos necesarios](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/Manual-API-Keys-y-Secretos.md)** — cómo crear/obtener cada clave, dónde
configurarla y buenas prácticas (rotación, mínimo privilegio, no subir al repo).

Ver también: [Seguridad](Seguridad) · [Operación y despliegue](Operacion-y-Despliegue)
