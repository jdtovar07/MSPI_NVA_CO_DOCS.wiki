# 🔗 Trazabilidad

Cada objetivo específico del proyecto, con la evidencia que lo materializa: pantallas, endpoints, tablas y pruebas.
El detalle completo está en la
[matriz de trazabilidad](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/18-Matriz-Trazabilidad.md).

```mermaid
flowchart LR
  O["Objetivo"] --> P["Pantalla<br/>(mf + ruta)"]
  P --> E["Endpoint<br/>(ms + controlador)"]
  E --> U["Caso de uso"]
  U --> T["Tablas"]
  U --> Q["Prueba automatizada"]
  O --> C["Caso funcional CP-xx"]
```

**Contexto:** un objetivo se considera cumplido cuando existe una pantalla que el usuario usa, un endpoint que la
atiende, un caso de uso con la regla de negocio, tablas donde persiste y una prueba que la verifica.

| # | Objetivo | Microfrontend | Microservicio | Pruebas |
|---|---|---|---|---|
| 1 | Configuración y levantamiento | mf_assessment, mf_evidence | ms_assessment, ms_evidence, ms_catalog | CP-14, CP-21, CP-22 |
| 2 | Áreas y responsables | mf_assessment | ms_assessment, ms_org | CP-09, CP-16 |
| 3 | Controles del Anexo A | mf_assessment | ms_assessment | 4 clases + CP-17, CP-19 |
| 4 | Avance PHVA | mf_assessment | ms_assessment | 1 clase + CP-18 |
| 5 | Nivel de madurez | mf_assessment | ms_assessment | 1 clase + CP-18 |
| 6 | NIST CSF 2.0 | mf_assessment | ms_assessment | 2 clases + CP-18 |
| 7 | Tablero de diagnóstico y brechas | mf_reports, mf_assessment | ms_assessment | 2 clases + CP-28, CP-31 |
| 8 | Identidad, 2FA y auditoría | mf_auth, mf_shell | ms_iam, ms_audit | 11 clases + CP-01…CP-08, CP-27, CP-32, CP-33 |
| 9 | Reportes Excel y PDF | mf_reports | ms_reporting, ms_evidence | 6 clases + CP-29…CP-31 |

## Cobertura de un vistazo

| Indicador | Valor |
|---|---|
| Endpoints de backend | 156 (14 internos) |
| Rutas de frontend | 59 |
| Llamadas HTTP del frontend verificadas contra el backend | 148, 0 rotas |
| Tablas del modelo | 73 en 8 esquemas |
| Pruebas automatizadas de backend | 83 clases · 354 casos |
| Casos de prueba funcionales | 33 (CP-01…CP-33) |

## Brechas de cobertura automatizada

Solicitudes de eliminación, ampliación y recuperación; reenvío de contraseña con reinicio de 2FA; carga de
evidencias; eliminación de catálogo; notificaciones; y 5 de los 6 microfrontends. Hoy se verifican con la
[guía de pruebas funcionales](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/06-Guia-Pruebas-Funcionales.md).

Ver también: [Backend](Backend) · [Frontend](Frontend) · [Académico](Academico)
