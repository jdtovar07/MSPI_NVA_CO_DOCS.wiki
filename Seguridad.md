# 🔐 Seguridad

Resumen de la postura de seguridad de MSPI. El detalle técnico y los hallazgos de hardening se trabajan en
el repositorio backend.

## Controles implementados
- **Autenticación:** Keycloak (OIDC/JWT) + segundo factor **TOTP**; contraseñas no en texto plano.
- **Autorización:** control de acceso por **roles/autoridades** (principio de mínimo privilegio).
- **Validación de token:** firma e *issuer* verificados contra el JWK de Keycloak.
- **Comunicación interna:** rutas `/internal/**` entre microservicios protegidas con **clave compartida**
  (header `X-Internal-Api-Key`); no dependen del token del usuario.
- **CORS:** orígenes permitidos por configuración (variable de entorno), sin comodín.
- **Base de datos:** consultas **parametrizadas** (sin concatenación de entradas).
- **Subida de archivos:** lista blanca de tipos (MIME) y límite de tamaño.
- **Fuerza bruta:** bloqueo por intentos fallidos de inicio de sesión.
- **Auditoría:** eventos centralizados en ms_audit con trazabilidad por radicado.
- **Borrado lógico:** nada se elimina físicamente; se conserva con `deleted_at` para trazabilidad.

## Hardening en curso
- Límite de tasa (*rate limiting*) por IP en endpoints públicos/login.
- Cabeceras de seguridad (HSTS, CSP, X-Content-Type-Options, X-Frame-Options).
- Verificación por *magic bytes* del contenido subido.
- Comparación de la clave interna en tiempo constante.
- Análisis de dependencias (CVEs) en el *build*.

## Privacidad
- 🔒 [Política de privacidad y tratamiento de datos](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-PRIVACIDAD-MSPI.md) (Ley 1581/2012).

Ver también: [Arquitectura](Arquitectura) · [Operación y despliegue](Operacion-y-Despliegue)
