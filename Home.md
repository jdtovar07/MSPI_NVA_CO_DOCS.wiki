# MSPI · AUDITCYBER — Wiki del proyecto

Plataforma **MSPI** (Modelo de Seguridad y Privacidad de la Información): automatiza el instrumento de línea
base de seguridad de MinTIC con un backend de **microservicios (Spring Boot, arquitectura hexagonal)** y un
frontend de **microfrontends (Angular 19)**.

> Esta wiki es el **punto de entrada navegable**. El contenido detallado vive en el repositorio
> [`MSPI_NVA_CO_DOCS`](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS); aquí lo organizamos por secciones.
> Usa el **menú lateral** para moverte.

---

## Secciones

| Sección | Qué encontrarás |
|---|---|
| 🏛️ **[Arquitectura](Arquitectura)** | Visión general, C4, modelo de dominio, MER, composición del frontend |
| ⚙️ **[Backend](Backend)** | Los 8 microservicios: responsabilidad, puerto, esquema y su documentación SDLC |
| 🖥️ **[Frontend](Frontend)** | Los 6 microfrontends y cómo se componen en el shell |
| ✨ **[Funcionalidades](Funcionalidades)** | Capacidades clave: evaluaciones, solicitudes/radicados, auditoría, reportes |
| 🔁 **[Flujos](Flujos)** | Diagramas de secuencia de los procesos principales |
| 🚀 **[Operación y despliegue](Operacion-y-Despliegue)** | Cómo levantar el stack (Docker), entornos y variables |
| 🔐 **[Seguridad](Seguridad)** | Postura de seguridad, hardening y privacidad |
| 🔑 **[Configuración y secretos](Configuracion-y-Secretos)** | Claves necesarias y manual para crearlas |
| 📘 **[Manual de usuario](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/07-Manual-Usuario.md)** | Acceso, roles y procedimientos paso a paso de cada módulo |
| 🛠️ **[Manual técnico](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/19-Manual-Tecnico.md)** | Instalación, configuración, operación, respaldo y solución de problemas |
| 🔗 **[Trazabilidad](Trazabilidad)** | Cada objetivo → pantallas → endpoints → tablas → pruebas |
| ⚖️ **[Legal](Legal)** | Privacidad, términos, autorización, seguridad, retención, propiedad intelectual y licencias |
| 🎓 **[Académico](Academico)** | Propuesta de grado, cartas de aval y revisión |
| 📖 **[Glosario](Glosario)** | Términos del dominio MSPI |

---

## Mapa del sistema en una vista

```mermaid
flowchart TB
    subgraph FE["Frontend — Angular 19 (iframes + postMessage)"]
      Shell["mf_shell :4200 (host)"]
      MFs["mf_auth · mf_org · mf_assessment · mf_evidence · mf_reports"]
    end
    subgraph BE["Backend — 8 microservicios (Spring Boot, hexagonal)"]
      IAM["ms_iam :8082"]
      ORG["ms_org :8083"]
      ASS["ms_assessment :8084"]
      CAT["ms_catalog :8085"]
      EVI["ms_evidence :8086"]
      REP["ms_reporting :8087"]
      AUD["ms_audit :8088"]
      ADM["ms_admin :8089"]
    end
    KC["Keycloak (IdP)"]
    DB[("PostgreSQL · 8 esquemas")]

    Shell --- MFs
    FE -->|REST + JWT| BE
    FE -->|login| KC
    BE --- DB
    BE -.->|/internal + API-key| AUD
```

**Contexto:** el navegador carga el *shell*, que embebe a los demás microfrontends por iframe y les comparte
la sesión vía `postMessage`. Todas las llamadas de negocio van por REST con token JWT (emitido por Keycloak)
a los 8 microservicios; entre microservicios se usan rutas `/internal` protegidas por una clave compartida.
Una sola base PostgreSQL se particiona en 8 esquemas, uno por dominio.

| En cifras | |
|---|---|
| Microservicios / microfrontends | 8 / 6 |
| Endpoints REST | 158 |
| Rutas de interfaz | 61 |
| Tablas del modelo | 73 (691 columnas, 136 llaves foráneas) |
| Pruebas de backend | 89 clases · 377 casos |
| Casos de prueba funcionales | 33 |

---

Repositorios del proyecto: [DOCS](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS) ·
[Backend](https://github.com/jdtovar07/MSPI_NVA_CO_MR_BACK) ·
[Frontend](https://github.com/jdtovar07/MSPI_NVA_CO_MR_FRONT)
