---
name: decidir
description: Úsalo cuando tienes una pregunta abierta sin respuesta obvia y necesitas ver las rutas reales antes de comprometerte — contratar o subcontratar, subir precio o aguantar, qué sistema comprar, cerrar una línea o sostenerla. También cuando llevas días dándole vueltas a lo mismo, o cuando la IA empezó a ejecutar algo que tú nunca aprobaste.
---

# decidir

## Qué es

Ante una pregunta abierta, pone sobre la mesa tres rutas reales con sus consecuencias y una recomendación. Tú decides.

**Principio:** el trabajo de la IA es que decidas informado, no decidir por ti. Se detiene y espera tu "sí".

## Cuándo usarlo

- La pregunta tiene más de una respuesta defendible.
- Llevas días dándole vueltas sin decidir.
- Alguien te pide "una propuesta" y no sabes cuántas opciones presentar.
- Vas a comprometer dinero, gente o tiempo y quieres ver el costo de cada camino.

**Cuándo NO:**
- Ya decidiste y solo falta ejecutar → usa `aterrizar`.
- Es una pregunta con una sola respuesta correcta (un dato, un cálculo) → pregunta directo.
- Es reversible y barato → decídelo tú en 30 segundos, no montes un proceso.

## Antes de empezar: una pregunta

Claude pregunta primero: **«¿Ya decidiste, o todavía dudas?»** Si ya decidiste, pasa a `aterrizar`. Si dudas, arma la propuesta.

## La regla que no se rompe

**La propuesta se detiene para aprobación humana. La IA no ejecuta la propuesta que acaba de hacer.**

Esto no es formalidad. Una IA que propone y ejecuta en el mismo paso te quita el único momento en que puedes cambiar de opinión barato — antes de gastar.

Si te llega trabajo hecho cuando pediste una propuesta, el proceso falló. Devuélvelo.

## Qué produce — la propuesta

| Parte | Qué contiene |
|---|---|
| **La pregunta** | Qué se está decidiendo, en una frase |
| **Qué sabemos** | Los hechos que soportan la decisión, con su fuente |
| **Qué no sabemos** | Lo que falta y si vale la pena averiguarlo antes de decidir |
| **Rutas (tres)** | Cada una con: en qué consiste, qué cuesta, qué ganas, qué arriesgas, qué tiene que ser cierto para que funcione |
| **Recomendación** | Cuál y por qué — una, no tres |
| **Qué cambiaría la recomendación** | El dato que, si aparece, te haría escoger otra |

## Por qué tres rutas y no siete

Una ruta no es decidir: es que te digan qué hacer.
Siete rutas tampoco: es descargarte el trabajo de filtrar.

**Tres rutas genuinamente distintas.** Distintas en el fondo, no en el adorno — "hacerlo rápido" y "hacerlo bien" no son dos rutas si el resultado es el mismo trabajo.

Una ruta que siempre vale considerar, y que puede ser una de las tres: **no hacer nada todavía**. A veces esperar es la jugada, y casi nunca aparece en las propuestas si no la pides.

## La recomendación es obligatoria

Presentar tres opciones sin recomendar es devolverte el problema con más páginas.

Quien hizo el análisis vio cosas que tú no vas a ver en el resumen. Debe decir cuál escogería y por qué. Tú puedes ignorarla — para eso decides tú.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Opciones falsas (una obviamente buena, dos de relleno) | No decidiste, te empujaron | Exige que cada ruta sea defendible por alguien serio |
| Sin recomendación | Sigues igual de atorado, con más lectura | Pídela explícitamente |
| Ejecutar sin esperar el "sí" | Gastaste antes de decidir | Corta y regresa a propuesta |
| Decidir sin el dato que falta | Decisión sobre suposición | Si el dato es barato de conseguir, consíguelo primero |
| Propuesta sin costos | Todo suena bien sin precio | Cada ruta lleva su costo, aunque sea aproximado |

## Cómo se conecta

`contexto` → `descargar` → **`decidir`** → **tu aprobación** → `aterrizar` → `wrap-it-up`

La frontera importa: **propuesta = antes del "sí". Plan = después del "sí".** Son dos momentos distintos y se hacen con dos skills distintos.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
