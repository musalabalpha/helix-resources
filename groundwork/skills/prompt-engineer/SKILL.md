---
name: prompt-engineer
description: Úsalo cuando necesites un prompt («hazme el prompt para…», «ayúdame a pedirle a Claude X»), cuando un prompt no te da lo que quieres y hay que mejorarlo («audita este prompt»), o cuando vas a dejar una instrucción fija para un flujo que se repite. No lo uses para contestar la pregunta de fondo: si es una pregunta, contéstala.
---

# prompt-engineer

> Versión para el equipo de un skill que uso todos los días. La técnica es la misma.

## Qué es

Diseña, mejora y revisa prompts para que Claude entregue lo que quieres, en la forma que quieres, a la primera. Menos vueltas de «no, así no».

**Principio:** un buen prompt dice para quién es, qué sale y cómo se ve terminado. Todo lo demás es ayuda.

## Cuándo usarlo

- Pides un prompt: para ti, para otra persona o para un flujo que se va a repetir.
- Un prompt no te funciona: «no entiende lo que quiero», «siempre me sale genérico».
- Vas a guardar una instrucción fija (en el `CLAUDE.md`, en una plantilla o en un skill nuevo).

**Cuándo NO:** si es una pregunta, se contesta; no se escribe un prompt sobre ella. Si ya sabes exactamente qué quieres, pídelo directo con R-CORE.

## Cómo trabaja

### Modo rápido (el normal)

Arma el prompt con lo que ya hay en la conversación y en el `CLAUDE.md`. Antes de escribir, saca 4 cosas:

1. **Objetivo:** qué debe producir Claude.
2. **Para quién y dónde se usa.**
3. **Formato:** cómo se ve la salida.
4. **Éxito:** cómo sabes que salió bien.

Lo que no esté claro, lo decide y lo marca `[ASUNCIÓN: …]` para que lo corrijas. Si una palabra es vaga («que sea profesional»), la traduce a algo concreto y también la marca.

**Preguntar es la excepción:** solo si falta algo que cambia el prompt de fondo. Entonces, una sola tanda de máximo 3 preguntas.

### Modo revisión

Cuando le das un prompt que ya existe para mejorarlo (ver «Revisar un prompt», abajo).

## Las técnicas, en el orden de R-CORE

No van todas en cada prompt: solo las que ayudan en el caso.

| R-CORE | Técnica | Cómo se ve |
|---|---|---|
| **R · Rol** | Un rol concreto al inicio | «Actúa como analista de crédito con 15 años en SOFOMES mexicanas», no «dime sobre crédito». Industria, nivel y país; nada de «el mejor del mundo» |
| **C · Contexto** | Separar el contexto de la instrucción con etiquetas | `<contexto>…</contexto>`, `<tarea>…</tarea>`, `<reglas>…</reglas>`. Claude respeta etiquetas inventadas |
| **O · Objetivo** | La tarea en una o dos oraciones | Qué producir, no cómo pensar |
| **R · Resultado** | El formato exacto de la salida | «Máximo 120 palabras, en prosa, de usted», o una tabla con sus columnas |
| **E · Ejemplo** | 1 a 3 ejemplos resueltos | Uno bueno vale más que describir el formato. Si son varios, que varíen |

Y tres más cuando hacen falta:

- **Reglas en positivo:** di qué hacer, no solo qué no. «Usa palabras de todos los días», mejor que «no uses jerga». Si va una negativa, di por qué.
- **Pensar antes de contestar:** en análisis o decisiones, pide que primero razone en `<razonamiento>` y luego dé la respuesta.
- **Empezar la respuesta:** si necesitas un formato estricto, pide «empieza directo con `{`, sin introducción».

## Si el prompt produce un análisis o una decisión

Nombra el marco que usa (por ejemplo, «Las 5 fuerzas de Porter») y que cada parte cambie una conclusión. Si un marco no cambia nada, se quita: un marco de adorno no hace más serio el resultado.

## Plantilla base

```
Actúa como [rol concreto].

<contexto>
[Antecedentes, datos, situación de hoy]
</contexto>

<tarea>
[Qué producir, en una o dos oraciones]
</tarea>

<reglas>
- [Límite 1]
- [Límite 2]
</reglas>

<formato>
[Cómo se ve exactamente la salida]
</formato>

<ejemplos>
[1 a 3 ejemplos, si los hay]
</ejemplos>
```

## Cómo lo entrega

1. El prompt completo en un bloque de código, listo para copiar.
2. Dos o tres líneas: qué técnicas usó y por qué.
3. Una variante solo si hay una duda real (por ejemplo, más formal o más cercano).

Antes de entregar revisa que todo lo que el prompt nombra existe (archivos, skills, plantillas) y corre el prompt una vez con datos inventados; si la salida no cumple, lo corrige. Si el prompt es para otra persona o para un flujo que se repite, lo guarda como archivo en `prompts/AAAA-MM-DD-tema.md` de la carpeta común, con el «sí» de la persona, y dice la ruta.

## Revisar un prompt

1. ¿Tiene rol? Si no, agrégalo.
2. ¿Separa contexto e instrucción? Si no, ordénalo.
3. ¿Dice el formato de la salida? Si no, agrégalo.
4. ¿Necesita ejemplos? Si la tarea es difícil y no los tiene, agrégalos.
5. ¿Las reglas están en positivo?
6. ¿Hay palabras vagas («bueno», «claro», «profesional»)? Tradúcelas.
7. ¿La tarea pide razonar? Agrega el paso de pensar antes.
8. ¿Hay algo repetido o que se contradice? Quítalo.
9. ¿Mezcla varias tareas? Sepáralas.

Entrega el prompt reescrito, **los 3 cambios que más pesan** y por qué. Si el problema no era el prompt sino la tarea, dilo.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Sobreinstruir: 500 líneas de «SIEMPRE» y «NUNCA» | Claude rinde peor, no mejor | Un prompt limpio que explique el porqué |
| Palabras vagas («hazlo bonito») | Cada quien entiende otra cosa | Di qué significa en concreto |
| Varias tareas mezcladas | Ninguna sale bien | Una por prompt, o por pasos |
| Contexto que falta («redacta el correo») | Sale genérico | A quién, para qué, qué pasó antes |
| Ejemplos que se contradicen | Claude no sabe cuál seguir | Que todos sigan el mismo tono |

## Cómo se conecta

`prompt-engineer` es la herramienta de la etapa Pedir: cuando un pedido se va a repetir, aquí se escribe bien una vez. Si lo que tienes es una idea sin forma, primero `descargar`; si alguien lo pidió 3 veces igual, el prompt se vuelve plantilla o skill.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
