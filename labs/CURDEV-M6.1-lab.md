# 🧪 Lab M6.1 — El plano del equipo

En el capítulo montaste el equipo sobre el papel: qué es un agente, cómo se define en un fichero de agente, y por qué a cada rol se le pone por escrito lo que puede tocar y lo que no. Aquí abres el plano de verdad, el documento donde ese equipo está diseñado entero, y lo lees con lupa. No construyes ningún agente todavía; eso empieza en el capítulo siguiente. Hoy el trabajo es otro, y no menos útil: aprender a leer el diseño de un sistema de agentes antes de tocarlo.

---

## En este lab

- **Overview** — qué practicas
- **Punto de partida** — tu copia de la demo y el documento de diseño
- **Ejercicio 1** — El mapa: quién llama a quién
- **Ejercicio 2** — El contrato de poder, rol por rol
- **Definition of Done**
- **Reto opcional** — diseña el equipo de tu proyecto
- **Lo que has practicado + puente a 6.2**

---

## Overview

En este lab tu trabajo es leer un plano: el documento de diseño del equipo de agentes, el que reparte el trabajo entre el orquestador, el planificador, el desarrollador y el verificador. Aprendes a sacarle lo que importa: quién llama a quién, qué puede tocar cada uno, y por qué ese reparto hace fiable al conjunto. Es la misma lectura que harás con cualquier sistema de agentes ajeno antes de meterle mano: entender el diseño antes que el código. Hoy no escribes ni una línea; solo lees.

Al terminar sabrás recorrer la tabla de roles de un equipo de agentes y decir, de cada uno, qué hace y qué tiene prohibido, leyendo sus límites más que su descripción.

> ⏱️ Tiempo estimado: 20-30 min.

---

## Punto de partida

**Requisitos** (los mismos de todo el curso): Grok Build con la sesión iniciada, y tu copia de la demo del curso, ya clonada en los labs anteriores.

Este lab es de lectura: no construyes nada, y lo único que cambia en tu repositorio es que al final te llevas una copia del plano. Trabajas sobre el documento de diseño del equipo, que está en la demo del curso.

Sitúate en la rama de este capítulo, solo para leer:

```bash
cd AppTodoList-cursor
git checkout submodulo-6.1/que-es-un-agente
```

Abre el documento `docs/ARQUITECTURA-AGENTES.md`. Ahí está el equipo entero diseñado, en dos partes: el mapa, que dice quién llama a quién, y la tabla de roles.

> 💡 **Por qué se lee antes de construir.** Ninguno de estos agentes existe todavía en tu proyecto: los montas uno a uno a partir de 6.2. Este documento es el plano que los describe antes de levantarlos, igual que el plano de una obra existe antes que la casa. Leerlo ahora te pone el mapa completo en la cabeza; cuando construyas cada agente, sabrás dónde encaja.

---

## Ejercicio 1 — El mapa: quién llama a quién

Todo sistema de agentes empieza por una pregunta: ¿quién manda a quién? Un equipo donde cualquiera llama a cualquiera es un caos; uno bien diseñado tiene un solo punto de entrada y un reparto claro. La primera parte del documento te responde eso de un vistazo, con un diagrama. Léelo despacio, que es el esqueleto de todo lo demás.

### Tarea 1.1 — Localiza el punto de entrada

1. En `docs/ARQUITECTURA-AGENTES.md`, busca el primer diagrama, el del mapa. Fíjate en las flechas: de quién salen y a quién llegan.

   → **Qué buscar:** tú, que eres quien pide, hablas con un solo agente, el orquestador. Y es el orquestador, no tú, quien llama a los demás: al planificador, al desarrollador, al verificador. Tú das una orden; él reparte.

   🔎 **Por qué importa.** Un solo punto de entrada es una decisión de diseño, no una casualidad. Te ahorra tener que saber a quién llamar para cada cosa: se lo dices al orquestador y él conoce el orden. Y fíjate en que los especialistas no se llaman entre ellos por su cuenta. Todo pasa por el orquestador.

### Tarea 1.2 — ¿Quién toca git?

2. Sigue las flechas hasta el final del ciclo, donde se hace el commit. ¿De qué agente sale esa flecha?

   → **Qué buscar:** solo el orquestador toca git. El planificador, el desarrollador y el verificador hacen cada uno lo suyo y ninguno guarda nada en el historial: ni el plan, ni el código, ni el veredicto pasan por git. El commit es el último paso, y lo da el orquestador.

   🔎 **Por qué se diseña así.** Que un solo agente cierre con el commit evita que tres manos distintas escriban en el historial a destiempo. Los especialistas se concentran en lo suyo y ni se enteran de que, al final, alguien guarda el resultado: el historial queda con un solo responsable.

---

## Ejercicio 2 — El contrato de poder, rol por rol

La segunda parte del documento es una tabla que le da a cada rol su sitio y, sobre todo, su límite. En el capítulo lo llamaste el contrato de poder. En Grok Build un agente hereda las herramientas del chat que lo llama, así que el contrato se escribe en dos sitios. Uno es su cabecera: `readonly: true` le quita editar ficheros y lanzar comandos que cambien algo. El otro es su propio texto, donde pone qué ficheros puede escribir y a qué agentes puede llamar. Vas a leer la tabla como se lee un contrato, atento sobre todo a lo que niega.

### Tarea 2.1 — Recorre las columnas de los límites

1. Busca la tabla de roles, la de «quién hace qué». Quédate con las cuatro primeras filas, las del orquestador, el planificador, el desarrollador y el verificador, que son el equipo del ciclo. Lee, de cada uno, las columnas «¿Toca código?» y `readonly`.

   → **Qué buscar:** el desarrollador es el único que toca código. El planificador escribe un solo fichero, el plan en Markdown. El verificador es el único con `readonly: true`: mira y señala. Y el orquestador no toca código, pero hace algo que ningún otro hace: llama a los demás y cierra con el commit.

   💡 **Fíjate en lo que falta.** La gracia de un contrato de poder está en las ausencias: apunta, para cada agente, qué no puede hacer y dónde está escrito, si en su cabecera o en su texto. Ahí, en el hueco, está la garantía.

### Tarea 2.2 — Las dos ausencias que sostienen el capítulo

2. Fíjate ahora en dos filas concretas, las que viste en el capítulo. El verificador: ¿puede editar? El planificador: ¿puede tocar código?

   → **Qué buscar:** el verificador no puede editar. Lleva `readonly: true`, así que no modifica un fichero ni queriendo: lee, comprueba y señala. El planificador sí escribe, porque tiene que dejar su plan en `docs/`, y el límite de no tocar nada más va en su texto.

   🔎 **La separación entre hacer y juzgar, por escrito.** Junta las dos ausencias y verás el principio del capítulo, «quien diseña no aprueba», hecho tabla. El que verifica no puede arreglar lo que encuentra, porque su cabecera se lo impide, así que no cae en la tentación de darse el visto bueno a sí mismo. El que planifica no construye. Cada frontera separa a quien hace de quien juzga. Y las dos clases de límite no pesan igual: `readonly` lo impone la herramienta, mientras que el del texto es una instrucción. Por eso se escribe clara y se revisa lo que el agente deja.

### Tarea 2.3 — Llévate el plano a tu proyecto

3. Los agentes que montas a partir de 6.3 se construyen mirando este documento, así que tiene que estar en tu repositorio. Desde la carpeta de tu proyecto, cópialo de la demo (ajusta la ruta si la clonaste en otro sitio):

   ```bash
   cp ../AppTodoList-cursor/docs/ARQUITECTURA-AGENTES.md docs/
   ```

   Y súbelo, como siempre:

   > **«Sube los cambios.»**

> 💡 **El plano crece con el equipo.** Hoy el documento tiene solo las dos partes que acabas de leer. El ciclo completo paso a paso, el bucle de verificación, el trabajo con GitHub y los tres agentes que faltan se le añaden más adelante, cuando ya los has construido.

---

## Definition of Done

Aquí no hay entregable de código: lo que te llevas es criterio para leer un diseño. Lo has terminado cuando:

- [ ] Sabes decir, sin mirar, con qué único agente hablas tú (el orquestador) y cuál es el único que toca git (también el orquestador).
- [ ] Puedes recorrer los cuatro roles del ciclo y decir, de cada uno, qué puede tocar y qué tiene prohibido.
- [ ] Sabes explicar por qué el verificador va en `readonly: true` y qué garantiza ese límite.
- [ ] Tienes una copia de `docs/ARQUITECTURA-AGENTES.md` en tu repositorio.
- [ ] Entiendes que este documento es un plano: describe un equipo que aún no has construido, y que empezarás a levantar en el capítulo siguiente.

---

## Reto opcional — diseña el equipo de tu proyecto

Sal del proyecto de ejemplo, la lista de tareas de la demo, y piensa en un proyecto tuyo. Si tuvieras que montar un equipo de agentes para desarrollarlo, ¿qué roles pondrías? Y para cada uno, la pregunta que de verdad importa: ¿qué le dejarías tocar y qué le negarías? Escríbelo como una tabla de cuatro columnas: rol, qué hace, límites, qué entrega. No hay una respuesta única, y lo interesante está en decidir qué le niegas a cada uno. Cuando lo tengas, ponlo al lado de la tabla del documento y mira en qué coincides y en qué no.

---

## Lo que has practicado

Has leído un plano de agentes como se lee un sistema ajeno: empezando por el mapa, quién llama a quién y quién toca git, y siguiendo por el contrato de poder de cada rol. Y te llevas el gesto que más vas a repetir: leer el reparto de permisos de un equipo fijándote en lo que le niega a cada rol, porque en las ausencias está la garantía. El verificador en solo lectura no es un descuido; es el diseño.

**Puente a 6.2.** Hasta aquí has mirado el plano. En el capítulo siguiente coges las herramientas y levantas tu primer agente con las manos. Y no uno cualquiera: el `prompt-engineer`, que va en **solo lectura**. Un agente que no puede tocar nada, que solo aconseja, suena a contradicción después de todo lo que acabas de ver sobre el contrato de poder. Ese es justo el punto por donde entra 6.2.
