---
name: buenos-dias
description: Úsalo cuando arrancas el día y tienes agenda, pendientes y correos sin orden, y necesitas saber por dónde empezar. También cuando el día ya viene lleno de juntas y no sabes qué se cae si algo se mueve, cuando traes diez cosas «urgentes» y ninguna prioridad, o cuando cargas tú algo que alguien más podría llevar.
---

# buenos-dias

## Qué es

Arranca el día: con tu agenda y tus pendientes, te devuelve **3 prioridades** y qué puedes **delegar y a quién**. Es el espejo de `wrap-it-up`: ese cierra el día en la noche, este lo abre en la mañana.

**Principio:** un día con diez prioridades no tiene ninguna. Tres se pueden cumplir; diez se negocian a las 4 de la tarde.

## Cuándo usarlo

- Empiezas el día y tu agenda, tus pendientes y tu bandeja no se ven como un solo plan.
- La agenda está llena y no sabes qué se cae si una junta se mueve.
- Traes una lista larga y todo parece urgente.
- Sospechas que estás haciendo cosas que le tocan a otra persona.
- Vuelves de un viaje o de un día fuera y hay que reordenar.

**Cuándo NO:**
- Tu día ya es una sola cosa clara (un evento, un viaje) → no hay qué ordenar.
- Quieres decidir entre rutas grandes (contratar, subir precio) → usa `decidir`.
- Ya hay un plan acordado y falta ejecutarlo → usa `aterrizar`.

## Qué necesita de ti

Pega dos cosas, sin adornos:
1. **Tu agenda de hoy:** hora y tema de cada compromiso.
2. **Tus pendientes:** lo que traes abierto, tal cual lo tengas.

Antes de pegar, pasa todo por la regla de datos del `CLAUDE.md`: **datos de clientes y código fuente no se pegan.** Quita nombres de clientes, montos y cualquier dato que identifique a una persona o a una cuenta. «Junta con el cliente de cobranza» sirve; el nombre del cliente no hace falta. Si llegan a pegarse datos de clientes o código fuente, Claude te avisa, no los usa y te pide la versión con corchetes.

## Qué produce — el arranque, siempre en este formato

| Parte | Qué contiene | Por qué |
|---|---|---|
| **Tus 3 prioridades** | Tres, no más, cada una con una frase de porqué y cuánto tiempo pide | Sabes qué tiene que quedar hecho hoy |
| **Qué puedes delegar** | Lo que no es tuyo o no necesita tu criterio, y a quién según el `CLAUDE.md` | Sueltas peso desde la mañana |
| **Qué choca** | Lo que pelea por el mismo horario, o depende de algo que no está listo | Lo ves antes de que pase |
| **Qué se cae** | Lo que no va a caber hoy, dicho en claro | Es una decisión tuya, no un descuido |

Máximo 10 renglones en total. Si necesita más, el día está sobrecargado y eso es lo primero que te dice.

## Cómo escoge las 3 prioridades

Una prioridad cumple dos cosas: **si no pasa hoy, cuesta algo real**, y **solo tú puedes moverla** (o nadie más lo haría a tiempo).

- Lo que otra persona espera de ti hoy para poder seguir sube.
- Lo que tiene fecha de hoy sube.
- Lo urgente que no es tuyo no es prioridad: es delegación.
- Lo que «sería bueno» no entra.

Si todo empata, Claude te lo dice y te pregunta cuál pesa más. Una pregunta, no cinco.

## Cómo decide qué delegar

Solo delega a quien aparece en el `CLAUDE.md` y para lo que ese rol hace. No inventa nombres ni responsabilidades. Si no hay a quién, lo marca `[FALTA]`: ahí hay un hueco que conviene cerrar en otro momento.

Lo que se delega sale con tres cosas: qué se pide, para cuándo y qué significa «terminado». Si falta una, el que recibe tiene que adivinar.

Delegar es una **propuesta**. Claude no manda nada: si quieres avisarle a alguien, te deja el mensaje como borrador.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Pegar datos de clientes «para dar contexto» | Rompe la regla de datos | Tipos de cliente y temas, sin nombres |
| Aceptar 6 prioridades porque «todas importan» | Vuelves a tener diez | Exige tres; lo demás es delegar o soltar |
| No leer «qué se cae» | Se cae por descuido | Decide hoy qué sueltas, con nombre |
| Delegar sin fecha ni «terminado» | Vuelve a ti a las 5 | Pedido, fecha y cómo se ve terminado |
| Correrlo a media tarde | El plan ya no sirve | Úsalo al arrancar; después, `wrap-it-up` |

## Cómo se conecta

`buenos-dias` abre el día y `wrap-it-up` lo cierra. En medio, lo de siempre: `contexto` → `descargar` → `decidir` → tu aprobación → `aterrizar`.

`wrap-it-up` te deja el «dónde retomar» de ayer; `buenos-dias` lo usa como punto de partida si lo tienes a la mano (la última entrada de `bitacora/`, sin contar el ejemplo). Si una prioridad se repite varios días sin avanzar, no es un problema de agenda: es algo que hay que pasar por `decidir`.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
