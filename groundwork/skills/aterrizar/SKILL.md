---
name: aterrizar
description: Úsalo cuando ya decidiste algo y necesitas convertirlo en pasos con responsable y fecha. También cuando una decisión lleva semanas aprobada y nadie la ha ejecutado, cuando un proyecto arrancó y nadie sabe quién hace qué, o cuando te preguntan "¿en qué va?" y no sabes contestar.
---

# aterrizar

## Qué es

Convierte una decisión ya aprobada en una secuencia que alguien puede ejecutar sin volver a preguntarte.

**Principio:** una decisión sin plan es una intención. El plan es lo que la vuelve trabajo.

## Cuándo usarlo

- Dijiste "sí" a algo y no ha pasado nada en tres semanas.
- Un proyecto arrancó y cada quien entendió algo distinto.
- Te preguntan el estatus y no sabes.
- Vas a delegar algo grande y quieres que se ejecute sin ti encima.

**Cuándo NO:** todavía no decides → usa `decidir`. Aterrizar algo no decidido produce planes que se tiran.

## La frontera

**Propuesta = antes del "sí". Plan = después del "sí".**

Si estás escribiendo un plan y todavía dice "podríamos hacer A o B", no es un plan. Regresa a `decidir`.

Un plan tiene una sola ruta: la que escogiste.

## Qué produce — el plan

| Parte | Qué contiene | Por qué |
|---|---|---|
| **Alcance** | Qué sí incluye | Define contra qué se mide |
| **Fuera de alcance** | Qué NO incluye, explícito | Es lo que evita que crezca solo |
| **Pasos** | En orden, con lo que hay que hacer | Ejecutable sin interpretarte |
| **Responsable** | Una persona por paso, con nombre | Dos responsables = cero responsables |
| **Fecha** | Para cada paso, la fecha en que arranca y la fecha en que termina | Sin fecha, el paso espera para siempre |
| **Insumos** | Qué se necesita para arrancar cada paso | Un paso sin su insumo no arranca |
| **Dependencias** | Qué tiene que estar listo antes | Descubre el orden real |
| **Riesgos** | Qué puede salir mal y qué harías | Riesgo sin plan B es solo preocupación |
| **Validación** | Cómo compruebas que cada paso quedó bien | Sin esto, "ya quedó" no significa nada |
| **Cómo se mide** | El número que dice si funcionó, con su valor de antes (p. ej. horas por semana antes y después) | Sin número, «acordado» no se puede comprobar |
| **Definición de terminado** | La prueba de que el proyecto cerró | Sin esto no cierra nunca |
| **Siguiente acción** | La primera cosa concreta, hoy | Un plan sin primer paso no arranca |

## Los dos campos que la gente salta

**"Fuera de alcance"** — es el campo que evita que un proyecto de tres semanas se vuelva de tres meses. Escribe explícitamente lo que NO vas a hacer, sobre todo lo que alguien podría razonablemente asumir que sí.

**"Siguiente acción"** — un plan de 14 pasos sin primera acción concreta se queda en el cajón. Debe ser algo que alguien pueda hacer hoy, en menos de una hora, sin pedir permiso.

## La ficha del primer flujo

Si el plan es el primer flujo del equipo, además del plan llena la ficha del flujo con los mismos datos: nombre del flujo · qué tarea quita y a quién · dueño (una sola persona) · fecha de arranque · cómo se mide (horas por semana antes y después) · dónde vive la plantilla · primera revisión. El dueño es el «Responsable», la fecha de arranque es la «Fecha» del primer paso y «Cómo se mide» es el mismo renglón del plan. Una idea queda **acordada** cuando tiene dueño, fecha y cómo se mide.

Con el «sí» de la persona, guarda la ficha en `plano.md` (sección «Ficha del flujo acordado»), mueve la idea a la columna «Acordado» del tablero de ideas de ese archivo y agrega la fila del flujo a `catalogo-kit.md`. Si esos archivos no existen, propón crearlos. Si la carpeta usa git, el cambio se sube con git.

## Un responsable por paso

No "el equipo de ventas". No "Pedro y María". **Una persona con nombre.**

Esa persona puede delegar. Pero cuando preguntas por ese paso, hay una sola persona que contesta.

Si esa persona todavía no ha dicho que sí, va marcada «(propuesto)» y el primer paso es preguntarle.

Si no hay a quién ponerle el nombre, ese paso todavía no se puede ejecutar y el plan te lo acaba de decir.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Plan con opciones adentro | Nadie ejecuta, todos esperan que decidas | Decide antes, aterriza después |
| Sin "fuera de alcance" | El proyecto crece hasta que nadie lo termina | Escríbelo, aunque parezca obvio |
| Responsable colectivo | Nadie lo hace | Nombre y apellido por paso |
| Pasos del tamaño de un proyecto | "Implementar el sistema" no es un paso | Si no cabe en una semana, pártelo |
| Sin validación por paso | Todo "ya quedó" y nada funciona | Cada paso lleva su forma de comprobarse |
| Fechas sin dependencias | Se atora en el paso 2 y el calendario ya no sirve | Marca qué depende de qué antes de poner fechas |

## Errores de tamaño

Un plan de 40 pasos casi siempre es tres planes. Un plan de 2 pasos casi siempre es una tarea, no un plan.

**Rango sano: 5 a 15 pasos.** Fuera de ahí, revisa si estás aterrizando una o varias cosas.

## Cómo se conecta

`contexto` → `descargar` → `decidir` → tu aprobación → **`aterrizar`** → elegir formato del entregable → `wrap-it-up`

El plan dice *qué se hace*. El formato del entregable (correo, propuesta, manual, deck, checklist) es una decisión aparte y viene después.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
