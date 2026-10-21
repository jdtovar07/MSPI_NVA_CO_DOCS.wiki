# ⚙️ Backend — Microservicios

8 microservicios Spring Boot con arquitectura hexagonal. Cada uno es dueño de su esquema en PostgreSQL y se
documenta con su ciclo de vida (01 Planificación → 07 Mantenimiento).

| Microservicio | Puerto | Esquema | Responsabilidad | Endpoints | Documentación |
|---|---|---|---|---|---|
| **ms_iam** | 8082 | `iam` | Identidad, autenticación (Keycloak + TOTP), usuarios, roles, notificaciones | 26 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_iam) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_iam/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_iam/05-Pruebas.md) |
| **ms_org** | 8083 | `org` | Organizaciones / entidades y sus áreas | 10 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_org) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_org/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_org/05-Pruebas.md) |
| **ms_assessment** | 8084 | `assessment` | Evaluaciones, controles, PHVA, solicitudes (eliminación/ampliación) | 52 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_assessment) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_assessment/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_assessment/05-Pruebas.md) |
| **ms_catalog** | 8085 | `catalog` | Escalas, banco de preguntas y catálogos | 40 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_catalog) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_catalog/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_catalog/05-Pruebas.md) |
| **ms_evidence** | 8086 | `evidence` | Evidencias y archivos (almacenamiento, borrado lógico) | 17 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_evidence) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_evidence/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_evidence/05-Pruebas.md) |
| **ms_reporting** | 8087 | `reporting` | Generación de reportes e instrumentos (Excel/PDF) | 4 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_reporting) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_reporting/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_reporting/05-Pruebas.md) |
| **ms_audit** | 8088 | `audit` | Auditoría y trazabilidad central (eventos, radicados, timeline) | 3 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_audit) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_audit/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_audit/05-Pruebas.md) |
| **ms_admin** | 8089 | `admin` | Configuración global del sistema | 4 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_admin) · [API](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_admin/08-Referencia-API.md) · [Pruebas](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Backend/ms_admin/05-Pruebas.md) |

## Estructura hexagonal (común a todos)

```mermaid
flowchart LR
    subgraph EP["Entry-points"]
      REST["api-rest (JWT)"]
      INT["internal (API-key)"]
    end
    subgraph DOM["Dominio (sin frameworks)"]
      UC["usecase"]
      MODEL["model + gateways"]
    end
    subgraph DA["Driven-adapters"]
      JPA["jpa-repository"]
      RC["rest-consumer"]
      OTHER["storage / brevo / …"]
    end
    REST --> UC
    INT --> UC
    UC --> MODEL
    MODEL -->|puertos| JPA & RC & OTHER
```

**Contexto:** todos los microservicios siguen el mismo patrón. Las peticiones entran por los *entry-points*
(REST con JWT para el usuario, `/internal` con API-key entre servicios), se orquestan en los **casos de uso**
del dominio, y el dominio habla con el exterior (BD, otros servicios, almacenamiento, correo) solo a través
de **puertos** implementados por los *driven-adapters*. Así el núcleo de negocio no depende de la
infraestructura.

> Cada carpeta `Documentacion-Backend/<ms>/03-Diseno.md` contiene los diagramas de clases y de secuencia
> específicos del microservicio.

## Referencia de API

Los 8 microservicios exponen **158 endpoints** (14 internos). Cada `08-Referencia-API.md` se genera desde el código
y lista método, ruta, acceso, parámetros, cuerpo, código HTTP y caso de uso. La
[referencia consolidada](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/08-Referencia-API.md) incluye el grafo de llamadas entre
servicios y el contraste con las 151 llamadas del frontend (0 rotas).

## Pruebas automatizadas

89 clases y 377 casos de prueba en el backend; el inventario por microservicio está en cada `05-Pruebas.md` y las
brechas priorizadas en la [matriz de trazabilidad](Trazabilidad).

Ver también: [Arquitectura](Arquitectura) · [Frontend](Frontend) · [Trazabilidad](Trazabilidad)
