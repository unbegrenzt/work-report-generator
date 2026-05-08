---
name: work-report-generator
description: Generates weekly work activity reports in valid format
license: MIT
version: 1.0.0
tags: [report, work, hours, timesheet]
---

# Work Report Generator

Generates weekly work activity reports in plain text with valid format for import.

## Format Rules

| Field | Requirement |
|-------|-------------|
| Date | DD/MM/YYYY (day/month/year with full year) |
| Separator | Dash `-` between date and description |
| Fields | Only comma `,` as separator (4 required fields) |
| Order | `[Fecha] - [Descripcion], [Actividad], [Horas], [Estado]` |
| Description | Detail of the task performed (max 500 characters) - Be specific and detailed enough to demonstrate actual work done. Avoid vague generic descriptions. |
| Activity | Type of work (Diseño, Desarrollo, Diagnóstico, Reunión, etc.) |
| Hours | Integer between 1 and 24 |
| State | Only: `Completado`, `En progreso`, `Bloqueado` |

## Week Rules

- **Work week**: Monday to Friday
- **Report week**: The week when the report was requested
- If requesting report today (07/05/2026) → week of **05/05/2026 to 09/05/2026**
- If requesting on Thursday → current week (Monday-Friday of that week)

## Triggers

Only activate when user explicitly requests their own work report:

- "Genera mi reporte de horas" (Generate my hours report)
- "Generar reporte de horas" (Generate hours report) - only if user says "my"
- "Crear reporte semanal" (Create weekly report) - only if user says "my" or "para mí"
- "Reporte de actividades de esta semana" (This week's activity report)
- "Dame mi reporte de la semana" (Give me my weekly report)

**Do NOT activate** when:
- Generic discussion about reports or hours
- Someone else asks for a report
- Questions about how reports work

## Validation

Before generating, user must confirm:
1. Report week (start date DD/MM/YYYY and end date DD/MM/YYYY)
2. List of activities with: activity, description, hours, state

**User can provide activities in two ways:**

### Option A: Paragraph format
User writes one paragraph with all their weekly activities. Parse and split into individual activities. Example:
> "Lunes martes y miercoles estuve desarrollando el backend del login con Node.js y JWT, fueron 8 horas cada dia, el jueves estuve en reunion de planning 4 horas y el resto del tiempo estuve diagnosticando un bug en produccion, 4 horas, todo completado"

Parse this into:
```
06/05/2026 - Desarrollo, Desarrollé backend de login con Node.js y JWT, 8, Completado
07/05/2026 - Desarrollo, Desarrollé backend de login con Node.js y JWT, 8, Completado
08/05/2026 - Desarrollo, Desarrollé backend de login con Node.js y JWT, 8, Completado
09/05/2026 - Reunión, Participación en reunión de planning con el equipo, 4, Completado
09/05/2026 - Diagnóstico, Investigación y corrección de bug en producción, 4, Completado
```

### Option B: Explicit list
User provides each activity explicitly with all fields.

If user doesn't specify the week, calculate automatically:
- If Monday → that week (start = current Monday, end = current Friday)
- If Tuesday, Wednesday, Thursday, Friday → current week (find the most recent Monday, end = that Friday)
- If Saturday/Sunday → past week (last Monday and Friday)

## Description Quality Guidelines

**Strong descriptions demonstrate:**
- Specific technical actions taken
- Concrete outcomes or deliverables
- Problems identified and solved
- Tools, technologies, or methods used
- Decisions made and their rationale

**Avoid - weak descriptions:**
- "Trabajé en el proyecto" (vague)
- "Hice tareas varias" (generic)
- "Reuniones" without context
- "Avance con el desarrollo" (what development?)

**Good examples:**
- "Desarrollé endpoint REST /api/users con autenticación JWT, documenté en Swagger y escribí 15 tests unitarios cubriendo casos éxito y error"
- "Investigué y corregí memory leak en servicio de pagos identificando cierre faltante de conexiones DB, reduciendo consumo de memoria 40%"
- "Realicé code review de 3 PRs del equipo, sugerí refactor de lógica duplicada en autenticación y aprobé merge con comentarios"

**If description is too vague, ask user to be more specific before generating the report.**

## Example Output

```
Reporte de actividades: 05/05/2026 al 09/05/2026

05/05/2026 - Scripts de base de datos para mmmis - desarrollo y pruebas en ambiente dev, Desarrollo, 8, Completado
06/05/2026 - Scripts SQL de mmmis - ejecución y ajustes por errores de encoding, Desarrollo, 8, Completado
07/05/2026 - Modificación de proyecto .NET para soportar nueva estructura JSON de mmmis, Desarrollo, 8, Completado
08/05/2026 - Pruebas punto a punto del flujo completo: script -> API -> SP -> archivo, Pruebas, 8, Completado
09/05/2026 - Validación de schema de las tablas contra Stored Procedure de mmis para la nueva integración de datos, Diagnóstico, 8, Completado

Total horas: 40
```

**Style guide:**
- Be concrete and specific without inventing details
- Keep descriptions concise (1-2 sentences max)
- Include relevant technical details (tools, technologies, systems involved)
- Avoid vague terms like "trabajé en el proyecto" or "tareas varias"
- Each line should clearly show what was done, where, and the outcome
- **IMPORTANT**: Each report line is ONE single line - no line breaks within a line. Format: `[Fecha] - [Descripcion], [Actividad], [Horas], [Estado]`

## Language

- **Skill description**: English
- **Generated report**: Spanish (as user requested)

## Notes

- Do not save to file, only generate text
- Warn if format is not valid before delivering
- If state is invalid, ask for correction
- Dates must be within the specified week
- Validate hours are integers (1-24), reject decimals or out of range
- Truncate description to 500 chars max if exceeded
- Total hours per week should not exceed 40 hours