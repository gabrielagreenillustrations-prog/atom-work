# Flujos no conversacionales

Iniciativa: ampliar Flowbuilder más allá de las conversaciones (flujos sin cliente, flujos que
actualizan datos de un cliente y flujos que llama Cortex). Producto: Smarton AI · Flowbuilder · AtomChat.

Archivo de Figma: **ATOM · Test Flujos no conversacionales** (`B2n98mOGTaEkQY9bcn92J5`)
User flow en FigJam: `mqcV50qZQlFsGVcWCckAGt`
Task en Jira: PDT-660 («FB | Flujos no conversacionales sin contacto»)
Última revisión: **2026-12-07**

Las tres propuestas siguen la misma lógica. Lo que cambia entre ellas es la navegación: dónde vive
cada flujo y cómo se llega a crearlo. Lo que sigue abierto está al final, en «Sin decidir».

---

## Vocabulario

| Usar | No usar | Nota |
|---|---|---|
| clientes | contactos | Excepción: los componentes de HubSpot («Crear Contacto», «Contacto Existente») y sus descripciones, porque son nombres de HubSpot. |
| Flujos conversacionales | 1a | |
| Flujos llamados por Cortex | 1b | |
| Flujos para actualizar datos del cliente | 1c | |
| Flujos de trabajo | 2 | Flujos sin cliente. |
| Fin de flujo | Regresar a Cortex | Es el nombre que usa el Tema. |

Los tipos de flujo se nombran por su nombre, nunca por código (1a, 1b, 1c, 2).

## Tipos de flujo

Hay cuatro tipos. Los tres primeros trabajan sobre un cliente y viven juntos. El cuarto no tiene
cliente y vive aparte ([0142](../../decisiones/05-paginas/flujos-no-conversacionales/0142-ubicacion-por-cliente-no-por-canal.md)).

| Tipo de flujo | Disparadores | Qué hace | Resultado que se consulta |
|---|---|---|---|
| Conversacional | Mensaje entrante, Campaña, Webhook (abre una conversación), Tipificación | Conversa con el cliente | Historial de conversaciones |
| Llamado por Cortex | Llamada desde Cortex | Corre dentro de la conversación que maneja Cortex y le devuelve el control con Fin de flujo | Dentro de la conversación de Cortex |
| Para actualizar datos del cliente | Webhook (ubica al cliente, no conversa), Cambio en un cliente | Actualiza datos de un cliente sin conversar | Ejecuciones por cliente y detalle de cada una |
| De trabajo (sin cliente) | Programado, Webhook (no usa cliente) | Procesos de sistema: reportes, respaldos, sincronizaciones | Ejecuciones por fecha y detalle de cada una |

- Programado solo existe en los flujos de trabajo.
- Llamada desde Cortex va con los flujos con cliente, porque corre sobre la conversación de un cliente.
- Cambio en un cliente va con los flujos con cliente, dentro de Actualizar datos.
- Webhook aparece en tres tipos. Lo que los separa es qué hace el flujo: conversar, actualizar un
  cliente o trabajar sin cliente.

## Navegación por propuesta

| | Propuesta 1: Una entrada | Propuesta 2: Submódulos | Propuesta 3: Dos submódulos |
|---|---|---|---|
| Flujos con cliente | Gestión de flujos, pestaña «Con clientes» | Submódulo «Con clientes» | Submódulo «Flujos» |
| Flujos sin cliente | Gestión de flujos, pestaña «En segundo plano» | Submódulo «En segundo plano» | Submódulo «Flujos de trabajo» |
| Historial | «Historial» | «Historial de conversaciones» | No se revisó en esta ronda |
| Página del prototipo | `17015:66` | `17033:81678` | `17532:26049` |

### Lista de flujos con cliente

- Columnas: Nombre, Estado, Disparador, Canal, Tipo, Acciones.
- Tipo: «Conversación» o «Sin conversación». Los flujos para actualizar datos se reconocen por Canal «—»
  y Tipo «Sin conversación».
- Filas de ejemplo: Atención al cliente, Soporte técnico, Actualizar etapa en HubSpot (Cambio en un
  cliente), Promoción Black Friday, Sincronizar leads HubSpot (Webhook) y Encuesta de satisfacción.
  Paginación «1 - 6 de 6».
- En un flujo sin conversación, «Ver ejecuciones» abre el panel de ejecuciones por cliente y «Ver
  detalles» abre la ficha del flujo.

### Lista de flujos sin cliente

- Estado va justo después de Nombre. Ya no hay columna «Corre sobre».
- Los menús de acciones tienen «Probar» (ver «Sin decidir»).
- Filas de ejemplo: Actualizar catálogo desde el ERP (Webhook), Respaldo nocturno de clientes
  (Programado) y Exportar reporte a Google Sheets (Programado).

### Ejecuciones

| | Flujos para actualizar datos | Flujos de trabajo |
|---|---|---|
| Panel | Lateral, «Ejecuciones» | Lateral, «Ejecuciones» |
| Cada fila muestra | Cliente, teléfono, fecha y hora, Exitosa o Fallida | Fecha y hora, pasos completados, duración o paso en que falló, Exitosa o Fallida |
| Ejemplo | Sincronizar leads HubSpot | Actualizar catálogo desde el ERP |
| Al abrir una ejecución fallida | Flow Builder con la ejecución fallida | Flow Builder con la ejecución fallida |

## Creación de flujos

Crear un flujo con cliente pregunta primero «¿Qué quieres que haga este flujo?»
([0143](../../decisiones/05-paginas/flujos-no-conversacionales/0143-pregunta-previa-al-crear-un-flujo-con-cliente.md)):

1. Conversar con clientes abre «Crear flujo conversacional», con 5 disparadores: Mensaje entrante,
   Campaña, Webhook, Tipificación y Llamada desde Cortex.
2. Actualizar datos de clientes abre «Crear flujo para actualizar datos», con 2 disparadores: Webhook y
   Cambio en un cliente.

| Propuesta | Cómo se llega |
|---|---|
| 1 | «Crear flujo» tiene tres tarjetas: Conversar con clientes, Actualizar datos de clientes y En segundo plano. La tarjeta elegida lleva a su diálogo de disparadores. |
| 2 | En Con clientes, «Crear flujo» y «Flujo desde cero» abren la pregunta previa. El diálogo de disparadores conserva el título «¿Qué dispara este flujo?». |
| 3 | De aquí salieron los diálogos que se copiaron a las propuestas 1 y 2. En esta propuesta no hay pantalla del diálogo con Tipificación seleccionada. |

Los flujos sin cliente se crean desde su propia sección, con Programado o Webhook. En la propuesta 3
«Crear flujo de trabajo» abre directo el diálogo, sin pregunta previa.

## Nodo de inicio por disparador

Como en producción ([0144](../../decisiones/05-paginas/flujos-no-conversacionales/0144-nodo-de-inicio-como-produccion.md)).

| Disparador | Nodo de inicio | Origen |
|---|---|---|
| Mensaje entrante | Nodo del canal (WhatsApp) | Producción |
| Campaña | Círculo azul con ícono de inicio e insignia roja con `message-arrow-up-right` | Producción |
| Webhook | Círculo azul con ícono de inicio e insignia amarilla con `webhook` | Producción |
| Tipificación | Círculo azul con ícono de inicio e insignia naranja | Color de producción; ícono sin decidir |
| Webhook en Actualizar datos | Nodo verde | *Interpretación:* se mantuvo como estaba en la propuesta 3 |

Construcción en Figma: cuerpo de 48 con `Primitive/Blue/600`. Insignia de 24 con `bg/primary`, borde
`border/primary` y grosor `stroke-xs`. Ícono con `❖ atom-icon` en peso Solid y colores `Red/500`,
`Yellow/400` y `Orange/500`.

## Paleta de componentes

Solo componentes que existen en producción: «Pregunta» y «Menú de opciones» salieron de las tres
propuestas ([0146](../../decisiones/05-paginas/flujos-no-conversacionales/0146-paletas-solo-con-componentes-reales.md)).
Lo que existe pero no aplica a un tipo de flujo lleva candado con tooltip
([0145](../../decisiones/05-paginas/flujos-no-conversacionales/0145-paleta-con-candado-y-tooltip.md)).

| Componente | Conversacional | Llamado por Cortex | Actualizar datos | Trabajo: Webhook | Trabajo: Programado |
|---|---|---|---|---|---|
| Bloques de componentes (Biblioteca) | Disponible | Disponible | Disponible | Disponible | Disponible |
| Mensaje | Disponible | Disponible | Candado | Candado | Candado |
| Condicional, Petición HTTP, Formateador, Código | Disponible | Disponible | Disponible | Disponible | Disponible |
| Integración agéntica, Tiempo de espera, Salto | — | — | — | Disponible | Disponible |
| Webhook Response | — | — | — | Disponible | Candado |
| Fin de flujo | Candado | Disponible (le devuelve el control a Cortex) | Disponible | Disponible | Disponible |
| Guardar campo, Etapa del Cliente | — | — | Disponible | — | — |
| Fin de conversación, Tipificación, Asignación | Disponible | Candado | Candado | Candado | Candado |
| HubSpot: Crear Contacto, Contacto Existente, Actualizar Lifecycle Stage, Crear Negocio | Disponible | Disponible | Disponible | — | — |

«—» quiere decir que el componente no aparece en esa paleta. Ítems con candado: 1 en la
conversacional, 3 en Cortex, 4 en Actualizar datos, 4 en Trabajo: Webhook y 5 en Trabajo: Programado.

### Estados de un ítem

- **Disponible, hover:** cursor de arrastre (`hand-grab`).
- **Bloqueado:** ícono y texto en gris, candado a la derecha y el motivo en lugar de la descripción.
- **Bloqueado, hover o foco:** cursor de flecha y `❖ atom-tooltip` en variante rich, a la derecha del ítem.

### Tooltips

| Dónde aparece | Título | Texto |
|---|---|---|
| Mensaje en Actualizar datos y en flujos de trabajo | Este flujo no conversa con tus clientes | Para enviar mensajes, crea un flujo conversacional. |
| Fin de conversación, Tipificación y Asignación en Actualizar datos y en flujos de trabajo | Este flujo no abre una conversación | Asignar, tipificar y cerrar solo aplica en flujos conversacionales. |
| Fin de conversación, Tipificación y Asignación en flujos llamados por Cortex | La conversación la maneja Cortex | Usa Fin de flujo para devolverle el control a Cortex. |
| Webhook Response en flujos programados | Solo en flujos que inician por Webhook | Un flujo programado no tiene a quién responder. |
| Fin de flujo en la paleta conversacional | (sin dibujar) | Motivo en la descripción: «Este flujo termina con Fin de conversación.» |

La sección «Paleta de componentes · variantes y candados (sin prototipo)» de la propuesta 3
(`17719:466340`) muestra todo esto sin interacciones.

## Dónde está cada cosa en Figma

| Page | Para qué |
|---|---|
| `propuesta 1 - Una entrada`, `propuesta 2 - Submódulos`, `propuesta 3 - Dos submódulos` | Prototipos de la prueba con usuarios en Maze. **No se editan mientras corre la prueba.** |
| `Handoff - Propuesta 1 - Una entrada`, `Handoff - Propuesta 2 - Submódulos`, `Handoff - Propuesta 3 - Dos submódulos` | Copias de las pantallas ordenadas por recorrido, para producto. Las arma el plugin local `handoff-flujos-nc-plugin`. |
| `Maze · Referencias` | Capturas y masters de referencia para la prueba. |
| `Fuera de la prueba · propuesta 3` | Lo que no entra en la prueba. |

Cada page de handoff tiene siete secciones, iguales en las tres propuestas: A Dónde vive cada flujo,
B Crear un flujo conversacional, C Crear un flujo para actualizar datos, D Crear un flujo sin cliente,
E Ver ejecuciones de un flujo para actualizar datos, F Ver ejecuciones de un flujo sin cliente y
G Paleta de componentes. La tarjeta oscura (`internals-sections_divison-flow`) nombra el recorrido, la
verde (`internals-sections_name-cases`) explica el caso y las pantallas siguen de izquierda a derecha.
Las ramas que salen de un diálogo son las opciones que puede elegir el usuario.

## User flow (FigJam)

Lógica común a las tres propuestas, en carriles: conversacional, Cortex, actualizar datos y sin
cliente. Líneas punteadas: opcional (Probar), interino (Cortex llama por HTTP a un Webhook sin cliente
mientras no existe Llamada desde Cortex) y por validar (riesgo de bucle entre un flujo que actualiza
datos y Cambio en un cliente). Un flujo para actualizar datos no salta a un flujo conversacional.

## Cómo se trabaja este archivo

- Las ediciones del archivo se hacen con plugins locales de desarrollo, porque el editor de Figma en la
  nube no tiene **Font Awesome 7 Pro** ni **PP Neue Montreal** (las fuentes de los íconos y de
  `internal-sections`). Sin esas fuentes no se puede mover una pantalla con íconos ni escribir en las
  tarjetas.
- Conviene dividir el trabajo por página y por pocos clones para que Figma no se recargue.
- Los frames de pantalla se quedan en 720 de alto (pedido de diseño).

## Sin decidir

| Punto | Detalle |
|---|---|
| Ícono de la insignia de Tipificación | En producción lleva una «T». En el diseño se usó `screen-users` de `❖ atom-icon`. |
| Código en la paleta de Actualizar datos | Contradice el Tema. |
| Catálogo de cada paleta | Se tomó de las paletas que ya tenía el archivo. Falta compararlo con producción: Datos del cliente no aparece en la conversacional ni en Cortex, y Integración agéntica, Tiempo de espera y Salto solo aparecen en flujos de trabajo. |
| «Probar» en los menús | Producción tiene «Simular» y «Duplicar». |
| Tooltip de Fin de flujo en la paleta conversacional | Falta dibujar el estado hover. |
| Deducciones de diseño | Nodo verde en Actualizar datos: Webhook, ícono de engranes en la tarjeta En segundo plano, descripciones de Integración agéntica y Webhook Response, y tooltip a la derecha del ítem. |
