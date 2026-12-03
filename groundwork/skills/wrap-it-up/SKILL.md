---
name: wrap-it-up
description: Úsalo cuando terminas una sesión de trabajo y quieres poder retomar mañana sin recontar toda la historia. También cuando vuelves a algo después de días y no recuerdas en qué quedó, cuando entregas un pendiente a otra persona, o cuando alguien te pregunta "¿en qué va esto?" y tienes que reconstruirlo de memoria.
---

# wrap-it-up

## Qué es

Guarda el estado del trabajo para que quien lo retome —tú mañana, o alguien más— arranque sin volver a contar la historia.

**Principio:** el trabajo no se pierde por falta de esfuerzo, se pierde por falta de continuidad. Cinco minutos de cierre ahorran media hora de reconstrucción.

## Cuándo usarlo

- Terminas una sesión de trabajo, aunque no hayas terminado el trabajo.
- Vas a dejar algo parado varios días.
- Le pasas un pendiente a alguien más.
- Cierras el día y quieres saber mañana por dónde ibas.
- Algo se trabó y vas a dejarlo mientras se destraba.

**Cuándo NO:** para cada tarea chica que sí terminaste completa. Si no hay nada que retomar, no hay nada que cerrar.

## Qué produce — el cierre, siempre en este formato

| Parte | Qué contiene | Por qué |
|---|---|---|
| **Qué quedó** | Lo que quedó terminado, concreto, y lo que se decidió con su porqué | Para no rehacerlo ni volver a discutirlo |
| **Qué falta** | Lo pendiente en orden de importancia; si algo se trabó, con su causa y qué lo destraba | La lista con la que se arranca |
| **Qué te toca** | Lo que le toca a cada persona, con nombre y fecha | Nadie se queda esperando |
| **Dónde retomar** | Lo primero que se hace al volver, y dónde quedaron los archivos | Se arranca sin decidir |

Es el mismo formato en el `CLAUDE.md` y en la bitácora. No lo cambies.

## Lo que casi todos saltan: la causa de lo que se trabó

«Se trabó el tema del proveedor» no sirve de nada mañana. Lo que se trabó va en **Qué falta**, con tres cosas:
1. Qué se trabó exactamente
2. Por qué (la causa, no el síntoma)
3. Qué lo destraba y quién puede hacerlo

Ejemplo malo: *«Falta información de finanzas.»*
Ejemplo útil: *«No podemos cotizar hasta tener el costo real de flete. Lo tiene el jefe de compras en el tarifario del transportista nuevo. Un correo lo resuelve.»*

El segundo se destraba mañana. El primero se queda trabado un mes.

## Dónde se guarda

Un archivo por persona y por día, en la carpeta `bitacora/` de la carpeta común: `bitacora/AAAA-MM-DD-nombre.md` (el nombre en minúsculas y sin acentos; un archivo que empiece con `ejemplo-` es solo un ejemplo y no cuenta entre las entradas recientes). Si esa persona cierra dos veces el mismo día, la segunda entrada va al final de su propio archivo.

Así dos personas nunca escriben en el mismo archivo y git no marca choques. Lo anterior nunca se borra ni se edita. El archivo empieza con `# AAAA-MM-DD · nombre · tema` y sigue con los cuatro bloques de arriba. Enséñale la entrada a la persona y guárdala con su «sí».

Lo que siga vigente para siempre (una regla, una decisión) pasa además a tu archivo de `areas/` (el `CLAUDE.md` lo importa), también con el «sí». El cambio se sube con git.

## Qué quedó: concreto, no adjetivos

«Avanzamos bastante» no es algo que quedó. «Quedaron clasificadas 14 de 20 cuentas» sí.

La prueba: si alguien lee **Qué quedó**, ¿puede saber qué NO tiene que volver a hacer? Si no, escríbelo más concreto.

## Cerrar cuando algo salió mal

Un cierre honesto de un mal día vale más que uno bonito.

Si algo falló, va en **Qué quedó** como lo que es: *«Se probó el enfoque X y no funcionó porque Y.»* Eso es conocimiento ganado: evita que alguien lo intente otra vez en tres semanas.

**No maquilles el cierre.** El cierre es para ti mañana, y tú mañana necesita la verdad, no el reporte.

## Ponle nombre a la conversación

Al terminar, renombra la conversación para encontrarla después en la lista de la izquierda: «DD-mmm · tema» (por ejemplo, «02-dic · tickets de soporte»). Busca entre tus herramientas una cuyo nombre contenga `set_session_title`: existe en la pestaña Code de la app de escritorio y en las sesiones remotas. Si no hay ninguna (terminal o chat normal), escribe el nombre en un bloque de código al final del cierre para que la persona lo copie.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Cerrar solo cuando terminas | Justo el trabajo a medias es el que necesita cierre | Cierra al parar, no al terminar |
| «Qué quedó» en adjetivos | No sabes qué ya está hecho | Números y cosas concretas |
| Lo trabado sin causa ni quién lo destraba | Sigue trabado indefinidamente | Las tres cosas: qué, por qué, quién lo suelta |
| «Qué falta» sin orden | Mañana pierdes 20 minutos decidiendo | Ordénalo, marca lo primero |
| Sin «Dónde retomar» | Retomas y primero tienes que decidir | Déjalo escrito |
| Cierre maquillado | Te mientes a ti mismo con evidencia escrita | Lo que salió mal también se guarda |

## Cómo se conecta

`contexto` → `descargar` → `decidir` → tu aprobación → `aterrizar` → **`wrap-it-up`**

`buenos-dias` abre el día y `wrap-it-up` lo cierra: lo que dejas en «Dónde retomar» es lo primero que ve el arranque de mañana.

`wrap-it-up` alimenta a `contexto`: lo que aprendes de tus procesos y de lo que se traba seguido es contexto que vale mantener. Si lo mismo se trabó en tres cierres, eso ya no es un tropiezo, es un problema de proceso.

Si en la sesión salió una tarea que se repite y nadie la ha vuelto proyecto, ponla en **Qué falta** como propuesta: «Proyecto sugerido: <nombre>, que entregaría <qué>». Así la sugerencia no se pierde aunque nadie la haya aceptado en el momento.

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
