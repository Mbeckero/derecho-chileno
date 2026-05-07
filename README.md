# derecho-chileno

Plugin legal completo para Claude Code especializado en derecho chileno. Diseñado para abogados, arquitectos, notarios, y profesionales que trabajan con derecho inmobiliario, urbanístico y civil en Chile.

## Skills

| Skill | Descripción |
|-------|-------------|
| `derecho-civil` | Revisión de contratos, escrituras y actos jurídicos bajo el Código Civil |
| `derecho-inmobiliario` | Compraventa de inmuebles, hipotecas, copropiedad, DL 2.695 |
| `titulos-dominio` | Estudio de títulos, inscripciones CBR, cadena de dominio, gravámenes |
| `permisos-municipales` | Permisos de edificación, LGUC, OGUC, DOM, regularizaciones |
| `normativa-vigente` | Búsqueda e interpretación de leyes, DFL, DL, DS, jurisprudencia |
| `compliance` | Verificación regulatoria ante MINVU, MOP, SERVIU, DOM, SII, SEA |
| `evaluacion-riesgos` | Due diligence y análisis de riesgo jurídico en operaciones inmobiliarias |
| `poderes-mandato` | Redacción y revisión de poderes notariales y mandatos (Art. 2116-2173 CC) |
| `propiedad-intelectual` | Marcas, patentes, derechos de autor, trámites ante INAPI |

## Comandos

| Comando | Descripción |
|---------|-------------|
| `/analizar-permiso` | Analiza permisos de edificación o municipales |
| `/brief-legal` | Genera un brief legal resumido |
| `/compliance-check` | Verifica cumplimiento normativo de un proyecto u operación |
| `/consulta-normativa` | Consulta normativa vigente aplicable |
| `/redactar-poder` | Redacta un poder o mandato notarial |
| `/revisar-contrato` | Revisa contratos bajo el Código Civil chileno |
| `/revisar-titulo` | Revisa inscripciones CBR y títulos de dominio |

## Referencias incluidas

- `estructura-cbr.md` — Estructura de inscripciones del Conservador de Bienes Raíces
- `glosario-legal-cl.md` — Glosario de términos legales chilenos
- `plazos-legales.md` — Plazos legales relevantes en derecho civil e inmobiliario

## Instalación

Este plugin está diseñado para usarse con [Claude Code](https://claude.ai/code) a través del sistema de plugins local.

Coloca el directorio `derecho-chileno` en la carpeta de plugins de Claude Code y activa el plugin desde la interfaz.

## MCP Servers

El plugin incluye configuración para servidores MCP opcionales:

- **filesystem** — Acceso local para leer contratos y documentos legales
- **google-drive** — (Opcional) Documentos legales en la nube
- **notion** — (Opcional) Gestión de casos y seguimiento de trámites
- **slack** — (Opcional) Coordinación con equipos legales

## Licencia

MIT — Copyright (c) 2026 Matias (Nexados)
