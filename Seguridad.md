# 🔐 Seguridad

Postura de seguridad de MSPI. El detalle técnico vive en el repositorio backend.

## Controles implementados
- **Autenticación:** Keycloak (OIDC/JWT) + segundo factor **TOTP**; contraseñas no en texto plano.
- **Autorización:** control de acceso por **roles/autoridades** (mínimo privilegio).
- **Validación de token:** firma e *issuer* verificados contra el JWK de Keycloak.
- **Comunicación interna:** rutas `/internal/**` protegidas con **clave compartida** (`X-Internal-Api-Key`),
  comparada en **tiempo constante** (`MessageDigest.isEqual`).
- **Límite de tasa:** `AuthRateLimitFilter` en los endpoints de autenticación (defensa anti fuerza bruta → 429).
- **Cabeceras de seguridad:** HSTS, CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy en nginx.
- **CORS:** orígenes permitidos por configuración (variable de entorno), sin comodín.
- **Base de datos:** consultas **parametrizadas** (sin concatenación de entradas).
- **Subida de archivos:** lista blanca de tipos (MIME) + validación por **magic bytes**
  (`ContentMagicValidator`) + límite de tamaño.
- **Fuerza bruta de login:** bloqueo por intentos fallidos (lockout).
- **Dependencias:** análisis de CVEs (SCA) integrado en el *build* (Gradle).
- **Auditoría:** eventos centralizados en ms_audit con trazabilidad por radicado.
- **Borrado lógico:** nada se elimina físicamente; se conserva con `deleted_at` para trazabilidad.

## Gestión de secretos
- Todos los secretos se inyectan por **variable de entorno** (en despliegue vía **Infisical**), nunca en
  el código ni en el repositorio.
- 📘 **[Manual — API keys y secretos necesarios](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/Manual-API-Keys-y-Secretos.md)**: cómo crear/obtener y configurar
  `INTERNAL_API_KEY`, Brevo, Keycloak, Country State City, `DB_CREDENTIAL`/Infisical y
  `REPORT_PROTECTION_PASSWORD`.

## Privacidad
- 🔒 [Política de privacidad y tratamiento de datos](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-PRIVACIDAD-MSPI.md) (Ley 1581/2012).

Ver también: [Arquitectura](Arquitectura) · [Configuración y secretos](Configuracion-y-Secretos) · [Operación y despliegue](Operacion-y-Despliegue)
