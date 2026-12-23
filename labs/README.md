# Laboratorios

Construyes **AppTodoList**, una lista de tareas en ASP.NET Core y React, desde una carpeta vacía y dirigiendo al agente. Primero le das las instrucciones del proyecto. Después fabricas los skills, uno por capa, y el que los encadena. Con eso en marcha montas los agentes, hasta que uno solo dirige a los demás. Y al final llegan el frontend, la documentación, GitHub, las pruebas y la integración continua.

Son 33 y van en orden: cada uno parte de lo que dejó hecho el anterior.

| N.º | Laboratorio | Qué montas | Rama de la referencia |
|---|---|---|---|
| 1.1 | [Contexto, setup y las reglas de tu equipo](CURDEV-M1.1-lab.md) | Las instrucciones del proyecto | `submodulo-1.1/setup` |
| 2.1 | [Tu primer skill: `commit-message`](CURDEV-M2.1-lab.md) | El primer skill | `submodulo-2.1/commit-message` |
| 2.2 | [Ecosistema y seguridad de los skills](CURDEV-M2.2-lab.md) | Dónde encontrar skills de otros | `submodulo-2.2/ecosistema` |
| 3.1 | [El documento de análisis](CURDEV-M3.1-lab.md) | El documento de análisis y diseño | `submodulo-3.1/analisis` |
| 3.2 | [Del documento al código: el modelo](CURDEV-M3.2-lab.md) | Las entidades | `submodulo-3.2/modelo` |
| 4.1 | [La capa HTTP: el controlador](CURDEV-M4.1-lab.md) | Los endpoints | `submodulo-4.1/controlador` |
| 4.2 | [Los contratos: el DTO](CURDEV-M4.2-lab.md) | Los contratos de entrada y salida | `submodulo-4.2/dto` |
| 4.3 | [La orquestación: el servicio](CURDEV-M4.3-lab.md) | La capa de servicios | `submodulo-4.3/servicio` |
| 4.4 | [Las reglas: la lógica de negocio](CURDEV-M4.4-lab.md) | Las reglas y el acceso a datos | `submodulo-4.4/logica-negocio` |
| 4.5 | [La persistencia: la base de datos](CURDEV-M4.5-lab.md) | Entity Framework Core y SQLite | `submodulo-4.5/base-de-datos` |
| 4.6 | [Las validaciones](CURDEV-M4.6-lab.md) | Las validaciones | `submodulo-4.6/validaciones` |
| 4.7 | [La arquitectura de los skills](CURDEV-M4.7-lab.md) | El mapa de los skills | `submodulo-4.7/orquestacion-skills` |
| 5.1 | [Orquestar los skills: `nueva-feature`](CURDEV-M5.1-lab.md) | El skill que orquesta a los demás | `submodulo-5.1/nueva-feature` |
| 5.2 | [Depurar lo que el orquestador rompe](CURDEV-M5.2-lab.md) | Arreglar el código y el skill que lo generó | `submodulo-5.2/depurar` |
| 6.1 | [El plano del equipo](CURDEV-M6.1-lab.md) | El plano del equipo de agentes | `submodulo-6.1/que-es-un-agente` |
| 6.2 | [El agente sin manos](CURDEV-M6.2-lab.md) | El primer agente | `submodulo-6.2/prompt-engineer` |
| 6.3 | [El jefe de obra](CURDEV-M6.3-lab.md) | El agente que escribe el plan | `submodulo-6.3/planificador` |
| 6.4 | [De albañil a encargado de obra](CURDEV-M6.4-lab.md) | El agente que construye | `submodulo-6.4/desarrollador` |
| 7.1 | [El inspector con las manos atadas](CURDEV-M7.1-lab.md) | El agente que comprueba | `submodulo-7.1/verificador` |
| 7.2 | [El abogado del diablo](CURDEV-M7.2-lab.md) | El agente que audita | `submodulo-7.2/auditor` |
| 7.3 | [El molde, no la copia](CURDEV-M7.3-lab.md) | Del hallazgo al skill que lo causó | `submodulo-7.3/circulo-virtuoso` |
| 7.4 | [El director de orquesta](CURDEV-M7.4-lab.md) | El agente que dirige a los demás | `submodulo-7.4/orquestador` |
| 7.5 | [De una frase a `main` (o al freno honesto)](CURDEV-M7.5-lab.md) | El equipo entero, documentado | `submodulo-7.5/sistema-en-marcha` |
| 8.1 | [Ponle cara a tu API](CURDEV-M8.1-lab.md) | La documentación de la API | `submodulo-8.1/scalar` |
| 8.2 | [La pantalla que le faltaba a tu API](CURDEV-M8.2-lab.md) | El frontend en React | `submodulo-8.2/frontend-react` |
| 8.3 | [El catálogo que confiesa su propio hueco](CURDEV-M8.3-lab.md) | Un skill de fuera, leído antes de usarlo | `submodulo-8.3/ui-ux-pro-max` |
| 9.1 | [Pon la documentación al día con el código](CURDEV-M9.1-lab.md) | La documentación al día con el código | `submodulo-9.1/actualizar-documentacion` |
| 9.2 | [El análisis, en el formato que cada uno sabe abrir](CURDEV-M9.2-lab.md) | El análisis en Word, PDF y PowerPoint | `submodulo-9.2/exportar-formatos` |
| 9.3 | [Un agente que documenta para quien no programa](CURDEV-M9.3-lab.md) | El agente del manual de usuario | `submodulo-9.3/documentador-usuario` |
| 9.4 | [Las capturas del manual, como código que se regenera](CURDEV-M9.4-lab.md) | Las capturas del manual, como código | `submodulo-9.4/capturas-playwright` |
| 10.1 | [GitHub: del hallazgo al merge](CURDEV-M10.1-lab.md) | Del issue al pull request | `submodulo-10.1/github-flow` |
| 10.2 | [La pirámide de pruebas](CURDEV-M10.2-lab.md) | Las pruebas unitarias | `submodulo-10.2/tests` |
| 10.3 | [Integración continua](CURDEV-M10.3-lab.md) | La integración continua | `submodulo-10.3/ci` |

## Dos carpetas

Trabajas en **tu proyecto**, una carpeta que creas en el laboratorio 1.1, en una sola rama. La otra carpeta es la **referencia**, `AppTodoList-cursor`, que clonas una vez y solo miras:

```bash
git clone https://github.com/hispafox/AppTodoList-cursor.git
```

Tiene una rama por laboratorio, con el proyecto tal como queda al terminarlo. La 11.1 no lleva laboratorio: es la hoja con lo que costó el proyecto.

Las ramas de 4.1 a 4.4 no compilan, y es lo esperado: a cada una le falta la capa siguiente.

## Si te quedas atrás

Sitúa la referencia en la rama del laboratorio anterior al que vas a empezar, copia a tu carpeta lo que te falte, menos la carpeta `.git`, y haz un commit. Por ejemplo, para empezar el 4.2:

```bash
cd AppTodoList-cursor
git checkout submodulo-4.1/controlador
```

**Una norma para todos:** solo datos inventados. Nada de código, clientes ni nombres reales de tu empresa.
