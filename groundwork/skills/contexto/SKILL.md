---
name: contexto
description: Úsalo cuando la IA no conoce tu negocio y tienes que re-explicarle quién eres, qué vendes, cómo se llaman las cosas o con quién trabajas en cada conversación. También cuando sus respuestas suenan genéricas, inventan procesos que no existen, o le hablan a tu cliente con palabras que tu empresa no usa.
---

# contexto

## Qué es

La base de conocimiento sobre tu negocio que la IA consulta antes de trabajar. Vive en el `CLAUDE.md` de la carpeta común y en los archivos de `areas/` que ese archivo importa: Claude los lee solo cada vez que alguien abre la carpeta. Se levanta una vez y se mantiene viva.

**Principio:** una IA sin contexto de tu empresa te da respuestas de manual. Con contexto te da respuestas de tu empresa.

## Cuándo usarlo

- Empiezas a trabajar con IA y no le has dicho nada de tu negocio.
- Te descubres re-explicando lo mismo cada conversación.
- Las respuestas están bien escritas pero no sirven: usan palabras que ustedes no usan, asumen procesos que no tienen.
- Entró alguien nuevo al equipo y hay que explicarle cómo trabaja tu área.

**Cuándo NO:** para una pregunta suelta que no depende de tu empresa ("cómo se calcula el IVA"). No cargues contexto para eso.

## Antes de cargar nada: la regla de datos

Todo lo que entra a la base lo lee todo el equipo y Claude lo usa en cada pedido. Trabajen en la cuenta de la empresa, sin datos de clientes ni código fuente.

- **Entra:** lo público, procesos, vocabulario, plantillas y documentos propios.
- **No entra:** datos de clientes ni código fuente, ni contraseñas. Si la tarea los trae, van con corchetes: [CLIENTE], [MONTO], [CONTRATO].

## Qué contiene la base

| Bloque | Qué va | Ejemplo de lo que resuelve |
|---|---|---|
| **Empresa** | A qué se dedica, tamaño, mercado, cómo gana dinero | Deja de proponerte tácticas de otra industria |
| **Oferta** | Qué vendes exactamente, precios, condiciones, qué NO vendes | Deja de prometer cosas que no ofreces |
| **Tipos de cliente** | Qué tipos de cliente atienden, qué les duele, cómo compran, objeciones típicas. Sin nombres ni datos de ningún cliente | Los correos dejan de sonar a plantilla |
| **Procesos** | Cómo se hace el trabajo hoy, quién aprueba qué, dónde se traba | Los planes que produce sí se pueden ejecutar |
| **Vocabulario** | Cómo le llaman ustedes a las cosas | Deja de inventar nombres para lo que ya tiene nombre |
| **Reglas y límites** | Qué no se puede hacer, qué requiere autorización, restricciones legales | No te propone algo que tu cumplimiento va a tumbar |
| **Documentos fuente** | Políticas, manuales y plantillas. Nada con datos de clientes ni contratos firmados | Puede citarte en vez de suponer |
| **Equipo** (opcional, solo con el consentimiento de cada quien) | Perfiles operativos (ver abajo) | Sabe a quién le toca qué |

## Perfiles de equipo — qué sí y qué no

Un perfil operativo describe **cómo trabajar con esa persona**, no cómo es esa persona.

Solo se escribe con el consentimiento de cada quien: la persona escribe el suyo o dice que sí a que se escriba.

**Sí va:**
- Rol y responsabilidades
- Qué decisiones toma esa persona (y cuáles no)
- Qué entregables produce
- De quién depende y quién depende de ella
- Cómo trabajar con esa persona: cómo prefiere recibir la información, qué necesita para decidir
- Qué NO asumir sobre su trabajo

**No va:**
- Perfil psicológico, personalidad, "es difícil", "no le gusta que le digan"
- Evaluación de desempeño encubierta
- Nada que no le dirías a esa persona en la cara

**Por qué importa:** un perfil operativo hace que la IA sepa a quién dirigir un entregable y qué le hace falta para aprobarlo. Un perfil psicológico solo crea un expediente sobre tu gente y no mejora un solo entregable.

## Cómo levantarlo

**Antes de preguntar,** Claude busca los documentos que ya existen en la carpeta común y los que tú le adjuntes, sin expedientes ni carteras de clientes. Luego pregunta solo lo que falte: máximo 3 preguntas, una a la vez. Lo que siga sin respuesta queda `[FALTA]`.

1. **Empieza por donde duele.** No documentes toda la empresa. Documenta el área donde vas a usar IA primero.
2. **Una fuente a la vez.** Un documento real (una política, un manual, una plantilla) vale más que media hora de descripción de memoria.
3. **Pega lo que ya existe.** Si tienes un brochure, un catálogo o una política escrita, ese es tu primer bloque de contexto. No lo reescribas.
4. **Marca lo que no sabes.** "No tenemos proceso escrito de cobranza" es contexto útil: la IA deja de asumir que existe.
5. **Actualízalo cuando cambie algo.** Precio nuevo, política nueva, alguien entra o sale.
6. **Anota los choques.** Si un documento dice algo distinto de lo que hacen hoy, vale lo de hoy y la diferencia va en una tabla con `[CONFIRMAR]`. Entre dos documentos, vale el más reciente.
7. **Guárdalo y compártelo.** Enseña el cambio y, con el «sí» de la persona, va a tu archivo de `areas/` (el `CLAUDE.md` lo importa) y se sube con git: así todos parten del mismo lugar y nadie pisa lo de otro.

**Criterio de suficiente:** la IA produce algo que un colega tuyo reconocería como "así trabajamos aquí". Si todavía suena a folleto genérico, falta contexto.

## Errores comunes

| Error | Qué pasa | Qué hacer |
|---|---|---|
| Vaciar todos los archivos de la empresa | La IA se pierde entre 400 documentos y usa el equivocado | Carga solo lo del área en que vas a trabajar |
| Describir la empresa como quisieras que fuera | Los planes que produce no se pueden ejecutar en la empresa real | Documenta cómo es hoy, con sus trabas |
| Contexto escrito una vez y nunca tocado | Al mes trabaja con precios viejos | Revísalo cuando cambie algo importante |
| Meter perfiles psicológicos del equipo | No mejora nada y crea un problema si alguien lo lee | Solo perfiles operativos |
| Omitir las reglas y límites | Te propone cosas que no puedes hacer | Escribe explícitamente qué no se puede |
| Meter datos de clientes «para que entienda mejor» | Rompe la regla de datos y queda en la carpeta para todos | Tipos de cliente, nunca clientes con nombre |

## Cómo se conecta

`contexto` es la base de todo lo demás. Se levanta primero y los otros lo consultan:
`contexto` → `descargar` → `decidir` → tu aprobación → `aterrizar` → `wrap-it-up`

## Cómo aprende este skill

- **Antes de empezar**, lee `learnings.md` en esta misma carpeta y aplica lo que diga.
- **Al terminar**, si en la conversación te corrigieron («así no, hazlo así») o algo funcionó y vale repetirlo, propón una entrada para `learnings.md` con el formato que trae ese archivo. Enséñala y escríbela solo con el «sí» de la persona.
- Nunca anotes datos de clientes, nombres, montos, contraseñas ni código.
