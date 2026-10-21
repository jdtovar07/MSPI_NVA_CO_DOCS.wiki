# 🏛️ Arquitectura

Visión arquitectónica de MSPI. Para el detalle y la trazabilidad contra el código, ver los documentos
fuente enlazados en cada bloque.

## Estilo arquitectónico
- **Backend:** microservicios en Java/Spring Boot con **arquitectura hexagonal** (puertos y adaptadores):
  el dominio (`domain/model`, `domain/usecase`) no depende de frameworks; la infraestructura
  (`entry-points`, `driven-adapters`) se conecta por puertos.
- **Frontend:** 6 microfrontends Angular 19 compuestos por un *shell* host mediante **iframes embebidos +
  `postMessage`** (puente `shell-iframe-bridge`); la sesión se comparte del shell a los hijos. Module
  Federation queda como evolución futura, no es la composición actual.
- **Datos:** una sola instancia PostgreSQL particionada en **8 esquemas**, uno por microservicio.
- **Identidad:** delegada a **Keycloak** (JWT); segundo factor TOTP en ms_iam.

## Vista de contenedores (C4 nivel 2)

```mermaid
flowchart LR
    U(["Usuario / rol"]) --> Shell["mf_shell :4200"]
    Shell -. iframe + postMessage .-> Auth["mf_auth :4201"]
    Shell -. iframe .-> Org["mf_org :4202"]
    Shell -. iframe .-> Ass["mf_assessment :4203"]
    Shell -. iframe .-> Evi["mf_evidence :4204"]
    Shell -. iframe .-> Rep["mf_reports :4205"]

    Shell & Auth & Org & Ass & Evi & Rep -->|REST + JWT| API{{"Microservicios"}}
    Auth -->|OIDC| KC["Keycloak"]

    API --> IAM["ms_iam :8082"] & ORG["ms_org :8083"] & ASS["ms_assessment :8084"] & CAT["ms_catalog :8085"]
    API --> EVI["ms_evidence :8086"] & REP["ms_reporting :8087"] & AUD["ms_audit :8088"] & ADM["ms_admin :8089"]
    ASS -. /internal + API-key .-> AUD
    ASS -. /internal .-> ADM
    IAM --> DB[("PostgreSQL · esquemas iam/org/assessment/catalog/evidence/reporting/audit/admin")]
```

**Contexto:** este diagrama muestra los contenedores en ejecución y cómo se comunican. El usuario interactúa
con el *shell*, que embebe los microfrontends. Toda operación de negocio viaja por REST con JWT a los 8
microservicios; la comunicación servidor-a-servidor (por ejemplo, registrar un evento de auditoría o leer la
configuración global) usa rutas `/internal` protegidas con una clave compartida. Cada microservicio es dueño
de su esquema en la base de datos.

## Documentos fuente
- 📐 [Arquitectura general del sistema](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/01-Arquitectura-General-del-Sistema.md) — incluye diagramas C4 detallados.
- 🧩 [Modelo de dominio](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/02-Modelo-de-Dominio.md)
- 🗄️ [Modelo de datos (MER)](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/Modelo-Datos-MER.md) — diagrama SVG vectorial + `erDiagram` por esquema con las **73 tablas, 684 columnas y 135 llaves foráneas**, el propósito de cada tabla y las dependencias entre esquemas.
  - Alta calidad (dbdocs.io): [SVG](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI-dbdocs.svg) · [PDF](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI-dbdocs.pdf)
  - Fuentes: [SVG](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI.svg) · [SQL](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI.sql) · [DBML](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/MER-MSPI.dbml) · [dbdocs](https://dbdocs.io/jdtovar-2021a/MER-MSPI)
- 🧱 [Decisiones técnicas y registro ADR (14 decisiones)](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/04-Decisiones-Tecnicas-Complementarias.md)
- 🔌 [Referencia de API y grafo de llamadas entre servicios](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/08-Referencia-API.md)

Ver también: [Backend](Backend) · [Frontend](Frontend) · [Seguridad](Seguridad)
