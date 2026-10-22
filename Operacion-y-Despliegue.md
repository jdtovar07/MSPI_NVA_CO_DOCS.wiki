# 🚀 Operación y despliegue

El stack se levanta con Docker Compose (repositorio backend, carpeta `docker-config/docker/`). Hay archivos
separados para backend, frontend, Keycloak y PostgreSQL.

## Componentes en ejecución

```mermaid
flowchart TB
    subgraph compose["docker-compose"]
      subgraph front["front.yml"]
        MFS["mf_shell :4200"] --- MFA["mf_auth :4201"] --- MFO["mf_org :4202"] --- MFAS["mf_assessment :4203"] --- MFE["mf_evidence :4204"] --- MFR["mf_reports :4205"]
      end
      subgraph apps["apps.yml — 8 microservicios"]
        S1["ms_iam 8082 · ms_org 8083 · ms_assessment 8084 · ms_catalog 8085"]
        S2["ms_evidence 8086 · ms_reporting 8087 · ms_audit 8088 · ms_admin 8089"]
      end
      KC["keycloak"]
      PG[("postgres · 8 esquemas")]
    end
    front --> apps --> PG
    apps --> KC
```

**Contexto:** cada microfrontend y microservicio corre en su propio contenedor (imágenes `mspi/*:dev`). El
frontend se sirve como estáticos tras nginx; los microservicios exponen sus puertos; Keycloak provee la
identidad y PostgreSQL almacena los 8 esquemas. **Importante:** tras cambiar código de un microfrontend hay
que **reconstruir su imagen** (`docker compose ... up -d --build mf-<nombre>`), no basta con recompilar.

## Cambios de esquema en una base existente

Cada cambio de base de datos llega como un `patch-*.sql` idempotente. Al actualizar el código **sin** reiniciar el
volumen de Postgres hay que aplicarlos, o los servicios responden 500 con `relation "…" does not exist`:

```bash
cd MSPI_NVA_CO_MR_BACK/docker-config/docker/postgres/scripts
./apply-schema-patches.sh        # Windows: .\apply-schema-patches.ps1
```

Ejemplo real: tras agregar la aceptación de política y términos, el inicio de sesión falló hasta aplicar
`patch-iam-user-consent.sql`. Detalle en el
[manual de despliegue](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/05-Manual-Despliegue.md).

> Guía completa de instalación, operación, respaldo y solución de problemas: [manual técnico](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/19-Manual-Tecnico.md).

## Documentos fuente
- 🚢 [Manual de despliegue](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/05-Manual-Despliegue.md)
- ✅ [Guía de pruebas funcionales](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/06-Guia-Pruebas-Funcionales.md)
- 🔁 [Validación end-to-end](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/Documentacion-General/11-Validacion-End-to-End.md)

Ver también: [Arquitectura](Arquitectura) · [Seguridad](Seguridad)
