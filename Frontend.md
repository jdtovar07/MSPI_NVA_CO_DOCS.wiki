# 🖥️ Frontend — Microfrontends

6 aplicaciones Angular 19 (standalone + signals) compuestas por un *shell* host. La composición real es por
**iframes embebidos + `postMessage`** (no Module Federation).

| Microfrontend | Puerto | Responsabilidad | Rutas | Documentación |
|---|---|---|---|---|
| **mf_shell** | 4200 | Host: dashboard, menú, auditoría, montaje de iframes y sesión compartida | 17 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_shell) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_shell/08-Mapa-Rutas-y-Endpoints.md) |
| **mf_auth** | 4201 | Login, 2FA (TOTP), gestión de usuarios | 8 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_auth) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_auth/08-Mapa-Rutas-y-Endpoints.md) |
| **mf_org** | 4202 | Organizaciones | 4 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_org) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_org/08-Mapa-Rutas-y-Endpoints.md) |
| **mf_assessment** | 4203 | Evaluación, controles, PHVA, madurez, solicitudes | 24 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_assessment) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_assessment/08-Mapa-Rutas-y-Endpoints.md) |
| **mf_evidence** | 4204 | Contexto y levantamiento de evidencias | 3 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_evidence) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_evidence/08-Mapa-Rutas-y-Endpoints.md) |
| **mf_reports** | 4205 | Generación y descarga de reportes | 3 | [SDLC](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/tree/main/Documentacion-Frontend/mf_reports) · [Rutas y endpoints](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-Frontend/mf_reports/08-Mapa-Rutas-y-Endpoints.md) |

## Composición por iframes + postMessage

```mermaid
sequenceDiagram
    participant U as Usuario
    participant S as mf_shell (host)
    participant C as mf_hijo (iframe)
    U->>S: Inicia sesión / navega a un módulo
    S->>C: Monta <iframe src="http://localhost:420x/...">
    C-->>S: onload
    S->>C: postMessage(MSG_AUTH_SESSION, sesión)
    Note over S,C: shell-iframe-bridge valida el origen permitido
    C->>C: Guarda sesión y usa el token en sus llamadas REST
    C-->>S: postMessage(MSP_TOAST, eventos de UI)
```

**Contexto:** el *shell* es la única aplicación que el usuario abre directamente. Cuando entra a un módulo,
el shell monta el microfrontend correspondiente dentro de un **iframe** y le entrega la sesión por
`postMessage` (validando el origen con `shell-iframe-bridge`). Cada hijo usa ese token para sus propias
llamadas REST y puede devolver eventos de UI (como *toasts*) al shell. Esto permite que cada microfrontend se
desarrolle y despliegue por separado manteniendo una sesión única.

> Cada carpeta `Documentacion-Frontend/<mf>/03-Diseno.md` contiene los diagramas de estructura, rutas y
> secuencia específicos del microfrontend.

## Rutas, permisos y endpoints

Cada `08-Mapa-Rutas-y-Endpoints.md` lista las rutas del microfrontend con su permiso, la matriz rol × permiso y los
endpoints de backend que consume. En total son **59 rutas** y **148 llamadas HTTP**, todas contra endpoints
existentes. Las rutas se protegen con `authGuard` y `roleGuard`; la autorización real la valida el backend.

| Rol | Permisos en la interfaz |
|---|---|
| AdminSistema | Todos (usuarios, organizaciones, plantillas, evaluaciones, revisión, reportes, auditoría, parámetros) |
| AdminInstrumento | Plantillas, ver evaluaciones, reportes |
| Evaluador | Editar y ver evaluaciones, reportes |
| Revisor | Revisar y ver evaluaciones, reportes |
| EvaluadorRevisor | Editar, revisar y ver evaluaciones, reportes |
| Lector | Ver evaluaciones, reportes, «Mi organización» |

Ver también: [Arquitectura](Arquitectura) · [Backend](Backend) · [Trazabilidad](Trazabilidad)
