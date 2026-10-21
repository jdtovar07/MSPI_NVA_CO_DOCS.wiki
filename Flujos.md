# 🔁 Flujos clave

Diagramas de secuencia de los procesos principales de MSPI. Cada uno incluye su contexto.

## 1. Inicio de sesión + 2FA (TOTP)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as mf_auth
    participant IAM as ms_iam
    participant KC as Keycloak
    U->>A: Credenciales
    A->>IAM: POST /auth/login
    IAM->>KC: Valida credenciales (OIDC)
    KC-->>IAM: OK + token
    IAM->>IAM: ¿TOTP habilitado?
    IAM-->>A: Solicita código 2FA
    U->>A: Código TOTP (6 dígitos)
    A->>IAM: Verifica TOTP
    IAM-->>A: Sesión establecida (JWT)
```

**Contexto:** el login delega las credenciales a Keycloak; si el usuario tiene segundo factor, ms_iam exige
el código TOTP antes de entregar la sesión. Un `AuthRateLimitFilter` limita los intentos para frenar fuerza
bruta.

## 2. Evaluación de principio a fin

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as mf_assessment
    participant ASS as ms_assessment
    participant CAT as ms_catalog
    U->>F: Crear evaluación
    F->>ASS: POST evaluación
    ASS->>CAT: Obtiene escala / banco de preguntas
    U->>F: Diligencia controles / PHVA
    F->>ASS: Guarda puntajes
    ASS->>ASS: Calcula score / avance
    ASS-->>F: Estado y calificación actualizados
```

**Contexto:** la evaluación se apoya en los catálogos (escalas, banco de preguntas) de ms_catalog. A medida
que se diligencian controles y PHVA, ms_assessment recalcula el puntaje y el avance que se muestran en los
listados.

## 3. Solicitud → aprobación → ejecución (con radicado y auditoría)

```mermaid
sequenceDiagram
    participant U as Solicitante
    participant F as Frontend
    participant MS as Servicio dueño
    participant AUD as ms_audit
    U->>F: Crea solicitud (eliminación / ampliación / reenvío de contraseña)
    F->>MS: POST solicitud
    MS->>MS: Genera radicado (SOL-ELIM / SOL-AMPL / SOL-PWD)
    MS-->>AUD: /internal/audit/events (*_REQUESTED)
    Note over MS,AUD: Estado PENDING
    U->>F: Un aprobador aprueba / rechaza
    F->>MS: approve / reject
    MS-->>AUD: *_APPROVED / *_REJECTED
    MS->>MS: Ejecuta (sweeper o acción) al cumplirse la condición
    MS-->>AUD: *_EXECUTED
```

**Contexto:** toda operación sensible pasa por el mismo flujo aprobable. Al crearse, recibe un **radicado
legible** (p. ej. `SOL-ELIM-000123`) y cada paso (creación, decisión, ejecución) se registra como evento en
ms_audit, correlacionado por ese radicado. En el caso de reenvío de contraseña, la ejecución además **resetea
el 2FA** del usuario objetivo.

## 4. Generación y descarga de reporte

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as mf_reports
    participant REP as ms_reporting
    U->>F: Solicita reporte (Excel oficial / PDF)
    F->>REP: Crea job de reporte
    REP->>REP: Rellena instrumento + protege / convierte a PDF
    REP-->>F: Job COMPLETADO
    U->>F: Descargar
    F->>REP: Descarga archivo (nombre legible, sin UUID)
```

**Contexto:** la generación es asíncrona (job). ms_reporting arma el instrumento completo y produce el Excel
oficial o el PDF; el archivo se descarga con un nombre legible, sin identificadores internos.

## 5. Trazabilidad / consulta de auditoría

```mermaid
sequenceDiagram
    participant U as Auditor
    participant S as mf_shell (Auditoría)
    participant AUD as ms_audit
    U->>S: Busca por radicado / filtros (fecha, actor, tipo)
    S->>AUD: GET /audit/events (filtros)
    S->>AUD: GET /audit/requests/{requestNumber}
    AUD-->>S: Cabecera + línea de tiempo cronológica
```

**Contexto:** el módulo de Auditoría permite buscar y filtrar eventos y abrir el detalle de una solicitud por
su radicado, mostrando toda su historia (quién, qué, cuándo) en una línea de tiempo.

Ver también: [Funcionalidades](Funcionalidades) · [Arquitectura](Arquitectura)
