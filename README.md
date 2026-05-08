# 📋 Work Report Generator

> A Crush skill that generates weekly work activity reports in a valid, import-ready format.

---

## ✨ What it does

Transforms your weekly activities into properly formatted work reports ready for timesheet import.

**Example output:**

```
Reporte de actividades: 05/05/2026 al 09/05/2026

05/05/2026 - Scripts de base de datos para mmmis - desarrollo y pruebas en ambiente dev, Desarrollo, 8, Completado
06/05/2026 - Scripts SQL de mmmis - ejecución y ajustes por errores de encoding, Desarrollo, 8, Completado
07/05/2026 - Modificación de proyecto .NET para soportar nueva estructura JSON de mmmis, Desarrollo, 8, Completado
08/05/2026 - Pruebas punto a punto del flujo completo: script -> API -> SP -> archivo, Pruebas, 8, Completado
09/05/2026 - Validación de schema de las tablas contra Stored Procedure de mmis para la nueva integración de datos, Diagnóstico, 8, Completado

Total horas: 40
```

---

## 🚀 How to use

Simply ask your AI assistant for your weekly report using phrases like:

- *"Genera mi reporte de horas"*
- *"Crear reporte semanal"*
- *"Reporte de actividades de esta semana"*
- *"Dame mi reporte de la semana"*

### Input options

| Option | Description |
|--------|-------------|
| **Paragraph** | Describe your week in natural language and the skill parses it into entries |
| **Explicit list** | Provide each activity with date, description, activity type, hours, and state |

---

## 📐 Format specification

| Field | Requirement |
|-------|-------------|
| **Date** | `DD/MM/YYYY` (day/month/year with full year) |
| **Separator** | Dash `-` between date and description |
| **Fields** | Only comma `,` as separator (4 required fields) |
| **Order** | `[Fecha] - [Descripcion], [Actividad], [Horas], [Estado]` |
| **Description** | Detailed task description (max 500 chars) |
| **Activity** | Work type: `Desarrollo`, `Diseño`, `Diagnóstico`, `Reunión`, etc. |
| **Hours** | Integer between 1 and 24 |
| **State** | Only: `Completado`, `En progreso`, `Bloqueado` |

---

## 🛡️ Validation

The skill validates before generating:

- ✅ Dates are within the specified week
- ✅ Hours are integers (1–24)
- ✅ States are valid
- ✅ Total weekly hours ≤ 40
- ✅ Descriptions are specific and non-vague

---

## 📁 Project structure

```
work-report-generator/
├── SKILL.md                          # Main skill definition
├── aieos.json                        # AIEOS identity profile
├── skills/
│   └── work-report-generator/
│       └── SKILL.md                  # Crush skill manifest
└── README.md                         # This file
```

---

## 🤝 Contributing

This is a personal skill for Crush/AIEOS-powered assistants. Feel free to fork and adapt to your own reporting needs.

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](./LICENSE) for details.

---

<p align="center">
  <sub>Built with 💻 for efficient weekly reporting</sub>
</p>
