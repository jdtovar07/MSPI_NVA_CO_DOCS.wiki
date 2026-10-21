# ⚙️ Backend — Microservicios

8 microservicios Spring Boot con arquitectura hexagonal. Cada uno es dueño de su esquema en PostgreSQL y se
documenta con su ciclo de vida (01 Planificación → 07 Mantenimiento).

| Microservicio | Puerto | Esquema | Responsabilidad | Documentación |
|---|---|---|---|---|
| **ms_iam** | 8082 | `iam` | Identidad, autenticación (Keycloak + TOTP), usuarios, roles, notificaciones | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_iam) |
| **ms_org** | 8083 | `org` | Organizaciones / entidades y sus áreas | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_org) |
| **ms_assessment** | 8084 | `assessment` | Evaluaciones, controles, PHVA, solicitudes (eliminación/ampliación) | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_assessment) |
| **ms_catalog** | 8085 | `catalog` | Escalas, banco de preguntas y catálogos | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_catalog) |
| **ms_evidence** | 8086 | `evidence` | Evidencias y archivos (almacenamiento, borrado lógico) | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_evidence) |
| **ms_reporting** | 8087 | `reporting` | Generación de reportes e instrumentos (Excel/PDF) | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_reporting) |
| **ms_audit** | 8088 | `audit` | Auditoría y trazabilidad central (eventos, radicados, timeline) | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_audit) |
| **ms_admin** | 8089 | `admin` | Configuración global del sistema | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Backend/ms_admin) |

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

Ver también: [Arquitectura](Arquitectura) · [Frontend](Frontend)
