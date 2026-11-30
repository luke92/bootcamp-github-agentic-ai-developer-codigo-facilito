# Bootcamp GitHub Agentic AI Developer — Código Facilito

Apuntes, presentaciones y recursos del [Bootcamp GitHub Agentic AI Developer](https://codigofacilito.com/bootcamps/gh-600/) de Código Facilito, que prepara para la certificación **GH-600: GitHub Agentic AI Developer**.

El programa son 6 clases en vivo (martes y jueves, 20:00) sobre cómo desarrollar software con agentes en GitHub: planear, actuar y evaluar con Copilot, GitHub Actions, pull requests y los controles de la plataforma.

## Temario y grabaciones

### Módulo 1: Fundamentos y arquitectura del desarrollo con IA agéntica

*26 de noviembre – 3 de diciembre*

| # | Clase | Fecha | Estado | Material |
|---|---|---|---|---|
| 1 | [Introducción a la IA agéntica](./clases/01-introduccion-ia-agentica/) | Jueves 26/11 | ✅ Grabación disponible | [Presentación](./clases/01-introduccion-ia-agentica/presentacion.md) · [Resumen](./clases/01-introduccion-ia-agentica/resumen-ia.md) · [Notas](./clases/01-introduccion-ia-agentica/notas.md) |
| 2 | [Integración de agentes con herramientas y entornos de ejecución](./clases/02-integracion-agentes-herramientas/) | Martes 01/12 | 🔜 En vivo | — |

### Módulo 2: Gestión de sistemas agénticos

*3 de diciembre – 10 de diciembre*

| # | Clase | Fecha | Estado | Material |
|---|---|---|---|---|
| 3 | [Gestión de memoria, contexto y estado](./clases/03-memoria-contexto-estado/) | Jueves 03/12 | 🔜 En vivo | — |
| 4 | [Evaluación y optimización del desempeño de agentes](./clases/04-evaluacion-optimizacion-agentes/) | Martes 08/12 | 🔜 En vivo | — |

### Módulo 3: Diseño y gobernanza de sistemas multiagente

*10 de diciembre – 16 de diciembre*

| # | Clase | Fecha | Estado | Material |
|---|---|---|---|---|
| 5 | [Coordinación y orquestación de múltiples agentes](./clases/05-orquestacion-multiagente/) | Jueves 10/12 | 🔜 En vivo | — |
| 6 | [Seguridad y gobernanza (human-in-the-loop)](./clases/06-seguridad-gobernanza-hitl/) | Martes 15/12 | 🔜 En vivo | — |

## PDFs semanales

| Semana | Fechas | Clases | Material |
|---|---|---|---|
| 0 | 23 – 27 de noviembre | Introducción a la IA agéntica | [Markdown](./semanas/semana-0.md) · [PDF](./semanas/semana-0.pdf) |
| 1 | 30 de noviembre – 4 de diciembre | Integración de agentes con herramientas y entornos de ejecución · Gestión de memoria, contexto y estado | [Markdown](./semanas/semana-1.md) · [PDF](./semanas/semana-1.pdf) |

## Certificación GH-600

- El bootcamp prepara para el examen **GH-600: GitHub Agentic AI Developer**.
- Hay 300 vouchers disponibles para certificarse gratis.
- El examen final del bootcamp se aprueba con 9 o más.

## Enlaces del bootcamp

- [Panel del bootcamp](https://codigofacilito.com/bootcamps/gh-600/dashboard)
- [Temario y grabaciones](https://codigofacilito.com/bootcamps/gh-600/grabaciones) (las grabaciones tardan hasta 3 días hábiles en publicarse)
- [Grupo de Telegram](https://codigofacilito.com/bootcamps/gh-600/telegram) y [canal de anuncios](https://codigofacilito.com/bootcamps/gh-600/telegram?channel=true)
- [Carpeta de Google Drive con PDFs y recursos](https://drive.google.com/drive/folders/1rt81cJ0K7oG0b6CgdFLnR7mK1in3POhL?usp=sharing)

## Estructura del repositorio

```
.
├── README.md
├── semanas/
│   └── semana-N.pdf / semana-N.md     # PDF semanal de actividades y su versión en Markdown
└── clases/
    └── NN-tema/
        ├── README.md                  # Fecha, link a la clase en vivo y grabación
        ├── presentacion.pdf / .md     # Diapositivas de la clase y su transcripción
        ├── resumen-ia.pdf / .md       # Resumen de la clase generado por Código Facilito
        └── notas.md                   # Notas de la clase en vivo / grabación
```

Cada PDF tiene al lado un `.md` con el mismo nombre para poder leerlo y buscarlo más fácil. Los nombres de carpetas y archivos van sin espacios ni tildes.

La configuración de VS Code en `.vscode/` hace que cSpell revise en inglés y español. Necesita la extensión de diccionario en español, que VS Code ofrece instalar al abrir el repo.
