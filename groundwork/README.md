# groundwork

Los 7 skills base para trabajar con Claude Code. Un skill es una instrucción guardada que Claude sigue igual cada vez. Son solo texto: no traen programas ni conexiones, y no piden contraseñas.

## Los 7 skills

| Skill | Para qué |
|---|---|
| [`contexto`](skills/contexto/SKILL.md) | Que Claude conozca tu empresa: a qué se dedica, cómo le llaman a las cosas, sus reglas. |
| [`descargar`](skills/descargar/SKILL.md) | Traes una idea sin forma: te hace hasta 3 preguntas y la deja como un encargo claro. |
| [`prompt-engineer`](skills/prompt-engineer/SKILL.md) | Necesitas un prompt bueno, o uno que tienes no funciona. |
| [`decidir`](skills/decidir/SKILL.md) | Hay una pregunta abierta: tres caminos, lo que cuesta cada uno y una recomendación. Espera tu «sí». |
| [`aterrizar`](skills/aterrizar/SKILL.md) | Ya se dijo que sí: pasos con responsable, fecha y cómo se mide. |
| [`buenos-dias`](skills/buenos-dias/SKILL.md) | Arrancas el día: tus 3 prioridades y qué puedes delegar. |
| [`wrap-it-up`](skills/wrap-it-up/SKILL.md) | Terminas de trabajar: qué quedó, qué falta, qué te toca y dónde retomar. |

## Cómo instalarlos

1. Abre la app de Claude y entra a la pestaña **Code**.
2. Copia el texto de abajo, pégalo y envíalo.
3. Cuando Claude pida permiso para descargar y copiar, dale click a «Sí».

```
Instala los 7 skills de https://github.com/musalabalpha/helix-resources/tree/main/groundwork/skills en mi carpeta personal de skills de Claude Code (~/.claude/skills en Mac, %USERPROFILE%\.claude\skills en Windows).

Hazlo así:
1. Descarga el repositorio https://github.com/musalabalpha/helix-resources en una carpeta temporal. Usa git clone; si no hay git, baja https://github.com/musalabalpha/helix-resources/archive/refs/heads/main.zip y descomprímelo (la carpeta se llamará helix-resources-main).
2. Crea mi carpeta de skills si no existe.
3. Copia ahí las 7 carpetas de groundwork/skills: aterrizar, buenos-dias, contexto, decidir, descargar, prompt-engineer y wrap-it-up. Cada una lleva SKILL.md y learnings.md.
4. Si ya tengo un skill con el mismo nombre, no lo sobrescribas: pregúntame primero.
5. Borra solo la carpeta temporal que tú creaste.
6. Al final lista lo que instalaste y dime cómo se llama a cada skill.

No instales nada más y no cambies ningún otro archivo.
```

Sirve igual en Mac y en Windows.

## Cómo se usan

Escribe el nombre con una diagonal (`/descargar`) o describe lo que necesitas. Si no aparecen, abre una conversación nueva.

El orden: `contexto` → `descargar` → `decidir` → tu «sí» → `aterrizar` → `wrap-it-up`. `buenos-dias` abre el día y `wrap-it-up` lo cierra. `prompt-engineer` entra cuando un pedido se va a repetir.

## Qué escriben

Todos te enseñan lo que van a guardar y esperan tu «sí».

- Cada skill anota lo que aprende de tus correcciones en su `learnings.md`.
- `wrap-it-up` guarda tu cierre en `bitacora/`, dentro de la carpeta donde trabajas.
- `contexto` guarda lo de tu área en `areas/`.
- `prompt-engineer` guarda los prompts que se repiten en `prompts/`.
- `aterrizar` guarda la ficha del flujo en `plano.md` y `catalogo-kit.md`.

Regla de datos: no pegues datos de clientes, contraseñas ni código fuente. Si la tarea los trae, van con corchetes: [CLIENTE], [MONTO], [CONTRATO].

Hechos por Antonio.
