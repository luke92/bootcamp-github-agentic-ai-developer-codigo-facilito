# Clase 1 · Introducción a la IA agéntica

> Desarrollo con agentes en GitHub. Transcripción en Markdown de la presentación [`presentacion.pdf`](./presentacion.pdf) (91 diapositivas; se quitaron las repeticiones de las animaciones).

## Sección 1: Acerca de este programa

### 6 clases para desarrollar software con agentes en GitHub

1. Introducción a la IA agéntica
2. Integración de agentes con herramientas y entornos de ejecución
3. Gestión de memoria, contexto y estado
4. Evaluación y optimización del desempeño de agentes
5. Coordinación y orquestación de múltiples agentes
6. Seguridad y gobernanza (human-in-the-loop)

### Camino a la certificación

**GH-600: GitHub Agentic AI Developer** — 300 vouchers disponibles para certificarte gratis.

### ¿Por qué esta certificación?

| Dato | Fuente / período |
|---|---|
| **40%** de los PRs en GitHub iniciados por agentes | sep 2025 a sep 2026 |
| **80%** de las bases de datos de Neon creadas por agentes | 2025 |
| **30%** de los despliegues en Vercel iniciados por agentes | — |

### Los problemas

- **La trampa de confiar en la automatización**: funcionó una vez, dos, tres… y dejas de revisar.
- **¿Alguien puede revisar?** Los agentes producen mucho código, muy rápido.
- **¿Cómo reviso lo que está fuera de mi entendimiento**, a una velocidad a la que no puedo llegar?

GitHub es la plataforma para el desarrollo con ingeniería agéntica.

## Sección 2: ¿Qué es la IA agéntica?

> **IA agéntica**: sistemas de IA que reciben un objetivo y pueden **planear, actuar y evaluar** para cumplirlo.

### Asistentes de IA vs. agentes de IA

| Asistentes | Agentes |
|---|---|
| Reactivos | Basados en objetivos |
| Responden a lo que les pides | Deciden los pasos para llegar a la meta |

### El ciclo de vida de los agentes

1. **Planear** — Los planes no esconden estados internos. *Agente de planeación de GitHub Copilot.*
2. **Actuar** — Construye el código. *GitHub Copilot.*
3. **Evaluar** — Verifica el resultado con señales objetivas.

Flujo de trabajo mostrado: **Research → Plan → Assign**.

### ¿Cómo garantizamos el éxito de un agente?

Inspeccionando su ciclo de vida:

- El plan es inspeccionable.
- La acción está ligada a los workflows del repositorio.
- La evaluación usa señales objetivas.
- Un buen sistema de agentes hace visible cada fase.
- **Mejor práctica**: divide cada acción.

## Sección 3: Agentes en GitHub

### ¿Cómo se presentan los agentes en GitHub?

- Abriendo PRs
- Respondiendo issues con PRs
- Revisando planes
- Revisando PRs

### GitHub como sistema de registro de los agentes

Más que alojar el código, GitHub almacena cada etapa del agente.

> "Lo que el agente puede hacer" suele reducirse a lo que pueden hacer el token del workflow y las credenciales de sus herramientas.

### GitHub Actions como sistema de control

Los workflows validan la ejecución, pero los permisos importan tanto como los checks. **Principio del menor privilegio**:

- Permisos por defecto del token conservadores (solo lectura cuando sea posible).
- Permisos más altos solo para los jobs que los necesitan.
- Environments y aprobaciones para secretos y despliegues sensibles.

### Cómo aplica GitHub el control

Un agente abre un PR con un fix de seguridad. GitHub:

1. Hace visible el cambio en el PR.
2. Lo dirige a los revisores correctos con CODEOWNERS.
3. Lo evalúa con checks y workflows obligatorios.
4. Bloquea el merge hasta cumplir las políticas.
5. Protege los secretos del environment hasta que haya aprobaciones.

*Los pasos 2 a 5 aplican cuando están configurados.*

### Los controles de GitHub

| Control | Qué asegura | Por qué importa con agentes |
|---|---|---|
| Pull requests | Los cambios se proponen antes del merge | El trabajo del agente se puede revisar y discutir |
| Revisiones obligatorias | Aprobación de humanos y agentes | Evita merges sin revisar y define responsables |
| Status checks obligatorios | Evidencia de CI antes del merge | Convierte la evaluación en una política obligatoria |
| CODEOWNERS | Revisores asignados por ruta | Los expertos correctos supervisan los cambios de alto impacto |
| Rulesets / branch protection | Políticas centralizadas por rama | Evita merges inseguros y mantiene guardrails consistentes |
| Environments | Aprobaciones para despliegues y secretos | Controla la ejecución sensible y el acceso a secretos |

## Sección 4: Riesgos y antipatrones

### El agente participa, pero no es responsable

Los responsables siguen siendo las personas y equipos que:

- Definieron la tarea
- Configuraron los permisos
- Eligieron y configuraron los controles
- Aprobaron el cambio

### Riesgos comunes

| Riesgo | Cómo se ve en GitHub | Mitigación con controles de GitHub |
|---|---|---|
| Actuar sin un plan | El PR tiene un diff, pero no un plan ni una justificación | Sección de plan en la plantilla del PR; revisión obligatoria antes del merge |
| Agentes con demasiados permisos | Workflows que escriben en el repo o acceden a secretos sin restricción | `GITHUB_TOKEN` con menor privilegio; environments con revisores; limitar quién dispara workflows |
| Razonamiento oculto | Sin supuestos, alcance ni registro de decisiones | Exigir el plan, enlazar las ejecuciones de workflows y registrar decisiones en el PR |
| Confianza ciega en la automatización | "Pasó el CI, súbelo" | Combinar checks con CODEOWNERS, revisiones obligatorias y aprobaciones según el riesgo |

### Trazabilidad y observabilidad

Necesitas más que revisar los cambios del código:

- Historial de commits y pull requests
- Comentarios de revisión y aprobaciones
- Ejecuciones de workflows
- Escaneos de código automatizados
- Escaneos de seguridad (secretos, alertas)

### Auditoría mínima para contribuciones de agentes

- **Un objetivo claro**: issue enlazado o descripción del PR.
- **Un plan inspeccionable**: sección o archivo de plan en el PR.
- **Cambios acotados**: rama y commits.
- **Evidencia automatizada**: ejecución del workflow y artefactos.
- **Juicio humano**: revisión y aprobación.
- **Un resultado claro**: merge, revert o escalamiento.

## Sección 5: El modelo del contribuidor aplicado a agentes

### El PR es la unidad de contribución

Sin importar si lo escribió una persona o un agente, debe responder:

- ¿Resuelve el problema que buscaba resolver?
- ¿El alcance es adecuado y está explicado?
- ¿Pasan los checks y validaciones obligatorios?
- ¿Lo revisan los responsables de las áreas afectadas?
- ¿Está alineado con los estándares, la arquitectura y las políticas?

### Evita dos errores opuestos

| Sospecha excesiva | Confianza excesiva |
|---|---|
| Rechazar el trabajo porque "lo escribió la IA" | Aceptar el trabajo porque lo produjo la automatización |

### Rúbrica para revisar PRs de agentes

- **Intención**: ¿hay un objetivo claro y un plan visible?
- **Alcance**: ¿los archivos modificados coinciden con el plan?
- **Evidencia**: ¿pasan los checks? ¿hay logs y artefactos?
- **Responsables**: ¿CODEOWNERS revisó las áreas sensibles?
- **Políticas**: ¿cumple con rulesets, reglas de rama y environments?
- **Respaldo**: ¿el rollback o escalamiento es claro en cambios de alto riesgo?

## Sección 6: Práctica

### El ciclo de vida en GitHub

**Planear** (agente de planeación de Copilot) → **Actuar** (implementar con Copilot) → **Evaluar** (agente · humano · workflows)

### Evaluador agente: Copilot code review

- Todos tus PRs: <https://github.com/settings/copilot/code_review>
- Por repositorio, con rulesets: `github.com/codigofacilito/bankfacilito/settings/rules`

### Evaluador humano: CODEOWNERS

1. Requiere la revisión de Code Owners en el ruleset.
2. Agrega las ramas objetivo.
3. Activa el ruleset.

### Checks de los workflows

- **Ejecuciones y status checks**: build, pruebas, linters.
- **Feedback de code review**: cambios solicitados, aprobaciones.
- **Señales de seguridad**: code scanning, secret scanning, alertas de dependencias.

Ejemplo con Brakeman: `bankfacilito/.github/workflows/ci.yml`
