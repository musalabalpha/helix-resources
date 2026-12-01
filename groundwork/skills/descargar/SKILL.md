---
name: descargar
description: Úsalo cuando tienes una idea en la cabeza pero no sabes cómo pedirla, cuando dictaste o escribiste algo desordenado y quieres convertirlo en un encargo claro, o cuando le pediste algo a la IA y te entregó lo que no querías. También cuando arrancas un pendiente y no tienes claro qué es "terminado".
---

# descargar

> En The Helix Way esta técnica se llama **inverse prompting**.

## Qué es

Convierte una idea desordenada —lo que traes en la cabeza, un audio transcrito, notas de una junta— en un encargo claro que cualquiera pueda ejecutar.

**Principio:** cuando no sabes cómo pedirlo, el skill te entrevista hasta que el encargo queda claro: en vez de que tú redactes el prompt perfecto, la IA te hace las preguntas que faltan. Cuando ya sabes qué quieres, pídelo directo con R-CORE.

## Cuándo usarlo

- Traes algo en la cabeza y no sabes por dónde empezar a pedirlo.
- Dictaste 4 minutos de audio y quedó un montón de texto sin forma.
- Pediste algo y te llegó lo que no querías (casi siempre el problema fue el encargo, no la IA).
- Vas a delegarle algo a una persona y quieres que quede sin ambigüedad.
- Salieron 12 pendientes de una junta y ninguno tiene forma de tarea.

**Cuándo NO:** ya sabes exactamente qué quieres y cómo se ve terminado. Pídelo directo.

## Cómo funciona

**Máximo 3 preguntas, una a la vez.** No un cuestionario de 10 campos. La IA pregunta, tú contestas, pregunta lo siguiente. Si no sabes algo, dilo — "no sé" es una respuesta válida y se registra como incertidumbre.

1. Suelta todo como salga. Desordenado está bien. Ese es el punto.
2. La IA te devuelve lo que entendió y pregunta lo que falta.
3. Contestas y pregunta lo siguiente, hasta 3 preguntas. Si con 3 no queda claro, el encargo es demasiado grande: pártelo.
4. Sale el brief.

**Si pides dos cosas:** un brief por encargo. Si comparten la misma definición de listo, puede ser uno solo con una regla para cada una.

## Qué produce — el brief

| Campo | Qué responde |
|---|---|
| **Problema** | Qué está mal hoy |
| **Objetivo** | Qué queremos lograr |
| **Resultado deseado** | Cómo se ve concretamente cuando esté hecho |
| **Audiencia** | Para quién es, quién lo va a leer o usar |
| **Restricciones** | Presupuesto, tiempo, personas, políticas, lo que no se puede tocar |
| **Decisiones ya tomadas** | Lo que ya está definido y no se vuelve a discutir |
| **Incertidumbres** | Lo que todavía no sabemos y hay que averiguar |
| **Definición de listo** | La prueba concreta de que está terminado |
| **Siguiente pregunta** | Lo único que hace falta para avanzar |

**El campo que más se salta y más duele:** *definición de listo*. Sin él, el trabajo nunca cierra — siempre se puede pulir un poco más.

## Ejemplo

**Lo que sueltas:**
> "Necesito algo para los clientes que no pagan, ya son varios, y no sé si mandarles correo o hablarles, el año pasado hicimos un descuento pero no funcionó, hay uno que debe desde marzo"

**Lo que pregunta:**
- ¿Cuántos clientes son y cuánto suman?
- ¿Qué pasó con el descuento del año pasado — no pagaron, o pagaron menos?
- ¿Qué resultado te dejaría satisfecho: que paguen, que negocien, o saber cuáles ya son pérdida?

**Lo que sale** (el ejemplo es inventado): un brief donde "necesito algo" se volvió *"clasificar 14 cuentas vencidas en tres cubetas — cobrable, negociable, pérdida — con una acción por cubeta, listo cuando cada cuenta tenga dueño y fecha"*.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Contestar el cuestionario completo de un jalón | Vuelves a escribir un encargo mal hecho, ahora más largo | Una pregunta a la vez, deja que te guíe |
| Inventar respuestas para "quedar bien" | El brief queda basado en algo que no es cierto | "No sé" es respuesta válida |
| Saltarse "definición de listo" | El trabajo no cierra nunca | Exígete la prueba concreta |
| Meter la solución en el problema | Cierras opciones antes de verlas | El problema es qué duele; la solución viene en `decidir` |
| Un brief para cinco cosas distintas | Nada avanza | Un brief por encargo |

## Cómo se conecta

`contexto` → **`descargar`** → `decidir` → tu aprobación → `aterrizar` → `wrap-it-up`

Si el brief ya trae la decisión tomada, puedes saltarte `decidir` y pasar directo a `aterrizar`.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
