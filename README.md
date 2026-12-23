# AppTodoList con Cursor: la solución de referencia del curso

**AppTodoList** es una lista de tareas que crece desde una carpeta vacía hasta una aplicación completa: ASP.NET Core, React, Entity Framework Core con SQLite y xUnit. Se construye dirigiendo al agente de Cursor, que hoy se llama Grok Build, laboratorio a laboratorio.

## Tu proyecto y este

Tu trabajo no se hace aquí. Tú construyes en **tu propia carpeta**, desde cero. Este repositorio es la **solución de referencia**: lo clonas una vez, en otra carpeta, y lo miras cuando quieras comparar.

```bash
git clone https://github.com/hispafox/AppTodoList-cursor.git
```

## Los laboratorios

Los 33 laboratorios guiados están en [`labs/`](labs/README.md), en la rama `main`. Van en orden, y cada uno te dice qué pedirle al agente, qué tiene que salir y con qué rama compararlo.

Si cambias de rama, la carpeta `labs/` no se ve hasta que vuelves a `main`. Por eso lo más cómodo es leerlos aquí, en GitHub.

## Una rama por laboratorio

Cada rama deja el proyecto tal como queda al terminar ese laboratorio.

```bash
cd AppTodoList-cursor
git checkout submodulo-1.1/setup
```

| Laboratorio | Rama | Qué añade |
|---|---|---|
| 1.1 | `submodulo-1.1/setup` | Las instrucciones del proyecto |
| 2.1 | `submodulo-2.1/commit-message` | El primer skill |
| 2.2 | `submodulo-2.2/ecosistema` | Dónde encontrar skills de otros |
| 3.1 | `submodulo-3.1/analisis` | El documento de análisis y diseño |
| 3.2 | `submodulo-3.2/modelo` | Las entidades |
| 4.1 | `submodulo-4.1/controlador` | Los endpoints |
| 4.2 | `submodulo-4.2/dto` | Los contratos de entrada y salida |
| 4.3 | `submodulo-4.3/servicio` | La capa de servicios |
| 4.4 | `submodulo-4.4/logica-negocio` | Las reglas y el acceso a datos |
| 4.5 | `submodulo-4.5/base-de-datos` | Entity Framework Core y SQLite |
| 4.6 | `submodulo-4.6/validaciones` | Las validaciones |
| 4.7 | `submodulo-4.7/orquestacion-skills` | El mapa de los skills |
| 5.1 | `submodulo-5.1/nueva-feature` | El skill que orquesta a los demás |
| 5.2 | `submodulo-5.2/depurar` | Arreglar el código y el skill que lo generó |
| 6.1 | `submodulo-6.1/que-es-un-agente` | El plano del equipo de agentes |
| 6.2 | `submodulo-6.2/prompt-engineer` | El primer agente |
| 6.3 | `submodulo-6.3/planificador` | El agente que escribe el plan |
| 6.4 | `submodulo-6.4/desarrollador` | El agente que construye |
| 7.1 | `submodulo-7.1/verificador` | El agente que comprueba |
| 7.2 | `submodulo-7.2/auditor` | El agente que audita |
| 7.3 | `submodulo-7.3/circulo-virtuoso` | Del hallazgo al skill que lo causó |
| 7.4 | `submodulo-7.4/orquestador` | El agente que dirige a los demás |
| 7.5 | `submodulo-7.5/sistema-en-marcha` | El equipo entero, documentado |
| 8.1 | `submodulo-8.1/scalar` | La documentación de la API |
| 8.2 | `submodulo-8.2/frontend-react` | El frontend en React |
| 8.3 | `submodulo-8.3/ui-ux-pro-max` | Un skill de fuera, leído antes de usarlo |
| 9.1 | `submodulo-9.1/actualizar-documentacion` | La documentación al día con el código |
| 9.2 | `submodulo-9.2/exportar-formatos` | El análisis en Word, PDF y PowerPoint |
| 9.3 | `submodulo-9.3/documentador-usuario` | El agente del manual de usuario |
| 9.4 | `submodulo-9.4/capturas-playwright` | Las capturas del manual, como código |
| 10.1 | `submodulo-10.1/github-flow` | Del issue al pull request |
| 10.2 | `submodulo-10.2/tests` | Las pruebas unitarias |
| 10.3 | `submodulo-10.3/ci` | La integración continua |
| 11.1 | `submodulo-11.1/estimacion` | La hoja de estimación del proyecto |

No busques que coincida palabra por palabra con lo tuyo. Cada uno dirige al agente a su manera y el resultado sale algo distinto. Lo que tiene que coincidir son las decisiones de fondo.

Las ramas de 4.1 a 4.4 dejan el proyecto a medias a propósito: falta la capa siguiente, y el propio error de compilación te dice cuál.

## Dónde está cada cosa

- `AGENTS.md`: las instrucciones del proyecto, que el agente lee en cada encargo.
- `.cursor/skills/`: los skills, uno por carpeta. Se llaman escribiendo `/` y su nombre.
- `.cursor/agents/`: los agentes, uno por fichero. También se llaman con `/`.
- `docs/`: el análisis, los planes y el mapa de los skills y de los agentes.

Los skills `docx`, `pdf`, `pptx` y `xlsx`, que aparecen desde la 9.2, son de Anthropic y van sin cambios. Su licencia es Apache 2.0 y está en el `LICENSE.txt` de cada carpeta.
