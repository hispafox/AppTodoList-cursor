# 🧪 Lab M7.4 — El director de orquesta

En el capítulo leíste cómo un agente puede dirigir a otros agentes en vez de tocar el código él mismo. Aquí lo montas, le das una característica con una sola frase, y ves la cadena entera —planificar, construir, verificar, commit— funcionar sola. Después le pones un obstáculo real, para ver el bucle de corrección funcionando de verdad.

---

## En este lab

- **Overview** — qué practicas
- **Punto de partida** — dónde retomas
- **Ejercicio 1** — Monta el orquestador
- **Ejercicio 2** — Dale una frase y mira la cadena completa
- **Definition of Done**
- **Comparar con la referencia**
- **Reto opcional** — sube el tope de iteraciones
- **Lo que has practicado + puente al Lab 7.5**

---

## Overview

Al terminar este lab sabrás **construir el agente que dirige a los demás** —con la lista de a quién puede llamar escrita en su texto, y un principio que le prohíbe programar— y **usarlo de punta a punta**: le pides una característica con una frase y ves cómo encadena al planificador, al desarrollador y al verificador hasta el commit, incluido el bucle de corrección cuando algo no sale a la primera.

El detalle conceptual se cuenta en la explicación: cómo llama un agente a otro, por qué la lista de a quién puede llamar es cerrada, cómo funciona el bucle con tope de tres vueltas, y por qué el que dirige es el único que toca Git.

> ⏱️ Tiempo estimado: 40-50 min.

---

## Punto de partida

**Requisitos** (los mismos de todo el curso): Grok Build con la sesión iniciada, y tu repositorio de siempre, publicado en GitHub.

Sigues en el mismo proyecto. Te traes el planificador, el desarrollador y el verificador —los tres agentes que va a llamar el orquestador— ya montados y probados en los labs de 6.3, 6.4 y 7.1. Todo en la misma rama de siempre: aquí tampoco creas ramas.

> 💡 **Tu red de seguridad: la demo del curso.** Cuando termines, te asomas a la rama de este capítulo en tu clon de `AppTodoList-cursor` para comparar. Solo para mirar, como en cada lab.

---

## Ejercicio 1 — Monta el orquestador

*Este agente se construyó en clase en varios pasos: el encargo, una corrección de convención, el nombre, y el límite de lo que aún no hace. Sigue el mismo camino.*

### Tarea 1.1 — Encárgale el agente

1. En modo Agent, pídeselo con el mismo encargo real del capítulo:

   > **«Ahora necesito implementar el agente orquestador, y si fuera necesario cambiar los otros agentes a los que llama el orquestador, léete el documento de arquitectura de agentes.»**

   → **Qué esperar:** Grok Build abre `docs/ARQUITECTURA-AGENTES.md` y redacta un fichero de agente con algo que no habías visto en ninguno de los anteriores: su texto nombra a otros agentes y dice en qué orden los llama. En la cabecera no hay ningún campo especial para eso. Un agente de Grok Build puede llamar a otros, y a cuáles se le dice en sus instrucciones.

   🔎 **Dos niveles, y ahí se acaba.** Tú hablas con el orquestador y el orquestador llama a los especialistas. Un especialista al que ha llamado otro agente ya no puede llamar a nadie más. Por eso todo el reparto del trabajo está escrito en el orquestador.

   ⚠️ **Error común.** Igual que te pasó antes con el desarrollador, aquí también puede colarse la convención de otro asistente. Corrígelo con el mismo aviso real de clase:

   > **«¡El agente es para Grok Build!»**

### Tarea 1.2 — Nómbralo y ponle un límite

2. Complétalo con las mismas dos correcciones reales:

   > **«El nombre de agente, similar a los otros, para relacionarlo con este proyecto.»**
   >
   > **«El agente orquestador, de momento, no crea el issue, tampoco una rama, tampoco el PR: solo hace commit y push a la rama principal.»**

   → **Qué esperar:** Grok Build renombra el agente atándolo a tu proyecto (y hace lo mismo con los nombres de los agentes a los que llama), y deja escrito que su ciclo termina en un commit a tu rama principal, sin tocar GitHub más allá de eso.

3. Confirma que su texto dice de forma expresa que solo llama a tres agentes —tu planificador, tu desarrollador, tu verificador— y que el auditor no aparece. Si no lo dice así de claro, pídeselo.

   🔎 **Por qué el auditor no está en la lista.** El auditor trabaja fuera del ciclo, para una revisión puntual a fondo, no automática en cada característica. Que no esté en la lista es la misma regla de 7.2, escrita ahora con nombres.

4. Sube el resultado:

   > **«Sube los cambios.»**

---

## Ejercicio 2 — Dale una frase y mira la cadena completa

*Aquí está la prueba real: una sola petición, y el orquestador reparte el trabajo entre tres agentes sin que tengas que intervenir entre uno y otro.*

### Tarea 2.1 — Una característica, una frase

1. Invócalo —en la demo, `/orquestador-apptodolist`— con una petición corta, del mismo tipo que se usó en clase:

   > **«Añade un campo opcional de notas a las tareas.»**

   → **Qué esperar:** el orquestador deriva un `slug`, invoca al planificador (que escribe `docs/plan-<slug>.md`), invoca al desarrollador (que construye las capas y compila), invoca al verificador (que compara contra el plan), y si el veredicto es APROBADO, hace el commit y el push. Al final te deja un resumen de cuatro líneas: el plan, las iteraciones, el commit, los ficheros tocados.

   💡 **Pista.** No intervengas entre agente y agente aunque te dé la tentación. La gracia de este lab es ver la cadena funcionar sola, de principio a fin.

### Tarea 2.2 — Provoca el bucle de corrección

2. Pide tú mismo una segunda característica, redactada con un matiz fácil de pasar por alto: describe algo que añada una restricción secundaria sobre datos ya existentes —por ejemplo, una regla que dependa del estado de otra entidad—, sin destacar esa condición como lo principal de la frase. Cuanto más escondida quede la regla dentro del encargo, más fácil es que el desarrollador la pase por alto a la primera.

   → **Qué esperar:** dos desenlaces posibles, y los dos son válidos. Si el desarrollador acierta a la primera, verás un APROBADO limpio en una sola iteración: eso también cuenta como éxito del lab. Si se le escapa el matiz que escondiste, el verificador dirá REVISAR, y el orquestador, sin que tú muevas un dedo, le devolverá el problema al desarrollador y volverá a verificar. Verás el contador de iteraciones subir en el resumen final.

   🔎 **Qué mirar si sale REVISAR.** Fíjate en que tú no leíste el informe del verificador ni decidiste nada: el orquestador cogió la lista de problemas, se la pasó al desarrollador con sus propias palabras, y repitió la verificación él solo. Ese traspaso es exactamente lo que antes hacías tú a mano.

   💡 **Pista.** Si a la primera sale APROBADO y quieres ver el bucle de todos modos, repite con una petición que combine dos o tres reglas cruzadas a la vez —cuantas más condiciones dependan unas de otras, más probable que alguna se quede en el tintero—.

---

## Definition of Done

Este capítulo entrega un agente que no escribe código de producción, solo coordina. Lo has terminado cuando:

- [ ] Existe tu agente orquestador en `.cursor/agents/`, y su texto dice que solo llama a tres agentes: planificador, desarrollador y verificador.
- [ ] Le has dado una característica con una frase y ha completado el ciclo entero —planificar, implementar, verificar, commit— sin que intervinieras entre agentes.
- [ ] Has visto el bucle de corrección en acción, con el contador de iteraciones subiendo en el resumen, o un APROBADO a la primera con el matiz bien resuelto.
- [ ] Sabes explicar por qué el orquestador puede editar y lanzar comandos pero tiene prohibido escribir código de la aplicación.

---

## Comparar con la referencia

La solución de referencia está en la demo del curso, `AppTodoList-cursor`, en su rama `submodulo-7.4/orquestador`. La usas solo para mirar.

```bash
cd AppTodoList-cursor
git checkout submodulo-7.4/orquestador
```

Abre su `.cursor/agents/orquestador-apptodolist.md` y ponlo al lado del tuyo. Lo esencial que debe coincidir: la lista de los tres agentes a los que llama, sin el auditor, el principio «orquestas, no implementas», el ciclo de cinco pasos, y el tope de tres iteraciones con la regla de no hacer commit sin APROBADO.

Cuando termines de mirar, vuelve a tu proyecto y sigue con lo tuyo.

---

## Reto opcional — sube el tope de iteraciones

El tope de tres vueltas está escrito en el fichero del agente: puedes tocarlo como cualquier otro número del agente. Pídele a Grok Build que lo suba a cinco, y piensa en qué caso real te interesaría ese cambio —una característica más compleja, con más puntos que puedan fallar— y en qué caso preferirías bajarlo a dos, para no gastar llamadas persiguiendo un fallo que no tiene arreglo automático.

---

## Lo que has practicado

Has construido el agente que convierte tres especialistas sueltos en una cadena que arranca con una sola orden. Le diste una frase y viste al planificador, al desarrollador y al verificador trabajar en el orden correcto, pasándose el plan como testigo, sin que tú tuvieras que estar pendiente del siguiente paso. Y viste el bucle de corrección funcionar solo, con su límite de tres vueltas y su regla de no subir nada sin aprobar.

**Puente al Lab 7.5.** Tienes ya el equipo entero montado: los skills de M04, los tres constructores, los dos críticos, y ahora quien los dirige. En el Lab 7.5 vas a verlo todo junto, de una petición tuya a producción, y a entender cómo encaja el conjunto en una sola máquina.
