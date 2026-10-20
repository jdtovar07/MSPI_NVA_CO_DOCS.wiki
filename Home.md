# MSPI · AUDITCYBER — Wiki del proyecto

Plataforma **MSPI** (Modelo de Seguridad y Privacidad de la Información): evaluaciones de seguridad y
privacidad para entidades, con arquitectura de **microservicios (Spring Boot, hexagonal)** y
**microfrontends (Angular 19, module federation)**.

> La documentación detallada vive en el repositorio
> [`MSPI_NVA_CO_DOCS`](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS). Esta wiki es el **índice navegable**;
> usa el menú lateral para moverte.

---

## 🗺️ Mapa del sistema

**Backend — 8 microservicios** (una base de datos PostgreSQL `MSPI`, un esquema por dominio):

| Microservicio | Puerto | Dominio |
|---|---|---|
| ms_iam | 8082 | Identidad, autenticación (Keycloak + TOTP), usuarios, roles, notificaciones |
| ms_org | 8083 | Organizaciones / entidades |
| ms_assessment | 8084 | Evaluaciones, controles, PHVA, solicitudes (eliminación/ampliación) |
| ms_catalog | 8085 | Escalas, banco de preguntas, catálogos |
| ms_evidence | 8086 | Evidencias y archivos (almacenamiento) |
| ms_reporting | 8087 | Reportes e instrumentos (Excel/PDF) |
| ms_audit | 8088 | Auditoría y trazabilidad central |
| ms_admin | 8089 | Configuración global del sistema |

**Frontend — 6 microfrontends:** `mf_shell` (host) + `mf_auth`, `mf_org`, `mf_assessment`,
`mf_evidence`, `mf_reports`. La composición actual es por **iframes embebidos + `postMessage`** (puente
`shell-iframe-bridge`), no Module Federation (queda como evolución futura).

---

## 🚀 Accesos rápidos

- 📐 [Arquitectura general del sistema](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/01-Arquitectura-General-del-Sistema.md)
- 🧩 [Modelo de dominio](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/02-Modelo-de-Dominio.md)
- 🗄️ [Modelo entidad-relación (MER)](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI.pdf)
- 🚢 [Manual de despliegue](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/05-Manual-Despliegue.md)
- 📖 [Manual de usuario](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/07-Manual-Usuario.md)
- 🔌 [Referencia de API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/08-Referencia-API.md)
- 🔒 [Política de privacidad](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-PRIVACIDAD-MSPI.md)

---

## 📚 Cómo está organizada la documentación

- **General** — visión, arquitectura, modelo de dominio, MER, despliegue, pruebas, manual de usuario, API.
- **Backend** — por cada microservicio, su ciclo de vida: Planificación · Análisis · Diseño · Desarrollo ·
  Pruebas · Implementación/Despliegue · Mantenimiento.
- **Frontend** — mismo ciclo por cada microfrontend.
- **Investigación** — documento de investigación del proyecto de grado.
- **Legal** — política de privacidad y tratamiento de datos.

Usa el **menú lateral** (derecha) para navegar cada sección.
