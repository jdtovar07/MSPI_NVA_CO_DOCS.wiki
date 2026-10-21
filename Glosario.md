# 📖 Glosario

Términos del dominio MSPI y de la plataforma.

| Término | Definición |
|---|---|
| **MSPI** | Modelo de Seguridad y Privacidad de la Información (marco de MinTIC Colombia). |
| **Instrumento** | Hoja de evaluación de la línea base de seguridad que la plataforma automatiza. |
| **Evaluación (assessment)** | Aplicación del instrumento a una organización; agrupa controles, PHVA y puntajes. |
| **Control** | Ítem evaluable del instrumento; se diligencia y califica. |
| **PHVA** | Ciclo Planear–Hacer–Verificar–Actuar aplicado a los controles. |
| **Madurez / NIST** | Escalas de evaluación complementarias del instrumento. |
| **Escala** | Conjunto de niveles/bandas de calificación configurable (ms_catalog). |
| **Banco de preguntas** | Catálogo de preguntas reutilizables en las evaluaciones. |
| **Brecha** | Diferencia entre el estado actual y el objetivo; base de reportes de brechas. |
| **Evidencia** | Archivo o soporte cargado para respaldar un control o solicitud. |
| **Radicado (SOL-\*)** | Número legible de una solicitud (p. ej. `SOL-ELIM-000123`) para su seguimiento. |
| **Solicitud** | Petición que requiere aprobación: eliminación, ampliación, reenvío de contraseña, etc. |
| **Periodo de gracia** | Lapso entre aprobar una eliminación y el borrado efectivo, durante el cual se puede recuperar. |
| **Sweeper** | Proceso programado que ejecuta el borrado lógico de lo vencido en periodo de gracia. |
| **Borrado lógico** | Marcar `deleted_at` sin eliminar físicamente; regla de negocio del proyecto. |
| **Auditoría / trazabilidad** | Registro central (ms_audit) de quién hizo qué y cuándo, consultable por radicado. |
| **Shell / microfrontend** | Aplicación host (mf_shell) y los módulos de UI que embebe por iframe. |
| **Hexagonal (puertos y adaptadores)** | Patrón que aísla el dominio de la infraestructura. |
| **/internal + API-key** | Rutas de comunicación entre microservicios protegidas con una clave compartida. |

Ver también: [Arquitectura](Arquitectura) · [Backend](Backend) · [Frontend](Frontend)
