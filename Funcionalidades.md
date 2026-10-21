# ✨ Funcionalidades clave

Resumen de las capacidades principales de la plataforma, incluyendo las más recientes.

## Evaluaciones MSPI
- Creación y diligenciamiento de evaluaciones con **controles, PHVA, madurez y NIST**.
- Cálculo de **puntaje/calificación** y avance, visibles en los listados.
- Escalas y banco de preguntas configurables (ms_catalog).

## Solicitudes con aprobación y radicado
- Operaciones sensibles (eliminación, ampliación, **reenvío de contraseña temporal**) se tramitan como
  **solicitudes aprobables**: PENDING → aprobada/rechazada → ejecutada.
- Cada solicitud recibe un **radicado legible** (`SOL-ELIM-…`, `SOL-AMPL-…`, `SOL-PWD-…`, `SOL-CAT-…`)
  para seguimiento y auditoría.
- Botón **Recuperar** (naranja) con aviso de días restantes antes del borrado definitivo.

## Reenvío de contraseña temporal + reset de 2FA
- Desde la lista de usuarios se puede **solicitar** el reenvío de contraseña temporal (acción con icono de
  llave); al **aprobarse**, el usuario recibe una nueva contraseña por correo y debe **reconfigurar el 2FA**.

## Auditoría y trazabilidad central (ms_audit)
- Eventos estandarizados del ciclo de vida (`*_REQUESTED/APPROVED/REJECTED/CANCELLED/EXECUTED`).
- **Vista centralizada** de auditoría con filtros (fecha, actor, tipo, radicado) y **detalle con línea de
  tiempo** por solicitud.

## Reportes e instrumentos
- Generación de **Excel oficial** (instrumento completo) y **PDF**; descargas con nombre legible, sin
  identificadores internos ni enums crudos.

## Borrado lógico (regla de negocio)
- **Nada se elimina físicamente**: todo es borrado lógico (`deleted_at`), con periodo de gracia y
  posibilidad de recuperación antes del barrido (*sweeper*).

## Notificaciones y correo
- Notificaciones en la plataforma y **correo transaccional** (Brevo) con plantilla profesional para la
  contraseña temporal.

Ver también: [Flujos](Flujos) · [Backend](Backend) · [Seguridad](Seguridad)
