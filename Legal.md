# ⚖️ Legal

Marco legal de la plataforma para el contexto colombiano. Cubre dos escenarios: el **prototipo académico** actual
(datos de prueba) y la **adopción por una entidad**, que pasa a ser la responsable del tratamiento y diligencia
los datos marcados con `[[ … ]]`.

> Los documentos son una base técnico-jurídica del equipo del proyecto. Antes de usarlos con datos reales deben
> revisarlos el área jurídica de la entidad y, en lo académico, CORHUILA.

## Documentos

| Documento | Para qué sirve |
|---|---|
| 📄 [Índice y marco normativo](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/README.md) | Normas aplicables y relación entre documentos |
| 🔒 [Política de privacidad](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-PRIVACIDAD-MSPI.md) | Exigida por la Ley 1581 de 2012; publicada en `/privacidad` |
| 📢 [Aviso de privacidad](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/AVISO-PRIVACIDAD.md) | Versión corta al recolectar datos |
| ✍️ [Autorización de tratamiento](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/AUTORIZACION-TRATAMIENTO-DATOS.md) | Formato de autorización previa, expresa e informada |
| 📜 [Términos y condiciones](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/TERMINOS-Y-CONDICIONES.md) | Reglas de uso, conductas prohibidas (Ley 1273 de 2009) |
| 🍪 [Cookies y almacenamiento local](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-COOKIES-ALMACENAMIENTO.md) | Inventario real de lo que guarda el navegador |
| 🛡️ [Seguridad de la información](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-SEGURIDAD-INFORMACION.md) | Controles, riesgos conocidos y gestión de incidentes |
| 🗂️ [Retención y borrado lógico](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/POLITICA-RETENCION-Y-BORRADO.md) | Plazos y regla de no borrado físico |
| 🤝 [Acuerdo de confidencialidad](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/ACUERDO-CONFIDENCIALIDAD.md) | Para evaluadores, revisores y administradores |
| ©️ [Propiedad intelectual y licencia](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/PROPIEDAD-INTELECTUAL-Y-LICENCIA.md) | Autoría, derechos y uso de ISO, NIST y MinTIC |
| 📦 [Licencias de terceros](https://github.com/jdtovar07/MSPI_NVA_CO_DOCS/blob/main/legal/LICENCIAS-TERCEROS.md) | Componentes libres y sus obligaciones |

## Cómo se relacionan

```mermaid
flowchart TB
  T["Titular (usuario)"] -- "acepta" --> A["Autorización + Términos"]
  A --> P["Política de privacidad"]
  P --> R["Responsable: entidad que opera MSPI"]
  R -- "contrato de transmisión" --> E["Encargados: correo, alojamiento"]
  R --> S["Seguridad + incidentes"]
  R --> RT["Retención y borrado lógico"]
  S -- "reporte de incidentes" --> SIC["Superintendencia de Industria y Comercio"]
  T -- "consultas y reclamos" --> R
```

**Contexto:** el usuario entrega sus datos al aceptar la autorización y los términos; el responsable los trata
según la política, se apoya en encargados con contrato y aplica las políticas de seguridad y retención. Los
titulares ejercen sus derechos ante el responsable y, si no obtienen respuesta, ante la SIC.

## Decisiones y pendientes

- **Licencia definida:** todos los derechos reservados; titulares CORHUILA, Bairon Alexander Suarez Camacho, Juan
  Diego Tovar Rodriguez y Luis Ángel Vargas Narvaez. Falta aplicar el reglamento de propiedad intelectual de CORHUILA
  y, si se desea, registrar el software ante la Dirección Nacional de Derecho de Autor.
- Agregar en la aplicación la casilla de aceptación de la autorización con registro de fecha y versión antes de
  operar con datos reales.

Ver también: [Seguridad](Seguridad) · [Académico](Academico)
