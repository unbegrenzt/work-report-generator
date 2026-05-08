---
name: work-report-generator
description: Genera reportes de actividades laborales semanales en formato válido
license: MIT
version: 1.0.0
tags: [report, work, hours, timesheet]
---

# Work Report Generator

Genera reportes de actividades laborales semanales en texto plano con formato válido para importación.

## Reglas del Formato

| Campo | Requisito |
|-------|-----------|
| Fecha | DD/MM/YYYY (día/mes/año con año completo) |
| Separador | Guion `-` entre fecha y actividad |
| Campos | Solo coma `,` como separador (4 campos obligatorios) |
| Actividad | Tipo de trabajo (Diseño, Desarrollo, Diagnóstico, Reunión, etc.) |
| Descripción | Detalle de la tarea realizada |
| Horas | Número entre 1 y 24 |
| Estado | Solo: `Completado`, `En progreso`, `Bloqueado` |

## Reglas de la Semana

- **Semana laboral**: Lunes a Viernes
- **Semana del reporte**: La semana en que se solicitó el reporte
- Si se pide reporte hoy (07/05/2026) → semana del **05/05/2026 al 09/05/2026**
- Si se pide reporte el jueves → semana actual (lunes-vierno de esa semana)

## Triggers

- "Generar reporte de horas"
- "Crear reporte semanal"
- "Reporte de actividades"
- "Horas trabajadas esta semana"
- "Darme mi reporte de la semana"

## Validación

Antes de generar, el usuario debe confirmar:
1. Semana del reporte (año/mes/día inicio y fin)
2. Lista de actividades con: actividad, descripción, horas, estado

Si el usuario no especifica la semana, calcular automáticamente:
- Si es lunes → esa semana
- Si es martes, miércoles, jueves, viernes → semana actual
- Si es sábado/domingo → semana pasada (último viernes)

## Formato de Salida

```
Reporte de actividades: [DD/MM/YYYY] al [DD/MM/YYYY]

[Fecha] - [Actividad], [Descripción], [Horas], [Estado]
[Fecha] - [Actividad], [Descripción], [Horas], [Estado]
...

Total horas: [suma]
```

## Notas

- No guardar en archivo, solo generar texto
- Advertir si el formato no es válido antes de entregar
- Si hay estado inválido, pedir corrección
- Las fechas deben ser dentro de la semana especificada