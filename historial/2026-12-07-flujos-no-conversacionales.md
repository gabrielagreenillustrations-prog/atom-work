# 2026-12-07 · Flujos no conversacionales: handoff para producto, user flow y Maze

Archivo: *ATOM · Test Flujos no conversacionales* (`B2n98mOGTaEkQY9bcn92J5`). User flow: FigJam
`mqcV50qZQlFsGVcWCckAGt`. Estado de la iniciativa en
[modulos/automatizaciones/flujos-no-conversacionales.md](../modulos/automatizaciones/flujos-no-conversacionales.md).

## Contexto guardado

- Módulo nuevo con los tipos de flujo, la navegación de cada propuesta, la creación con pregunta previa,
  los nodos de inicio, la paleta con candados y lo que sigue sin decidir.
- Decisiones [0142](../decisiones/05-paginas/flujos-no-conversacionales/0142-ubicacion-por-cliente-no-por-canal.md)
  a [0146](../decisiones/05-paginas/flujos-no-conversacionales/0146-paletas-solo-con-componentes-reales.md). La 0145
  (candado con tooltip en la paleta) queda como propuesta, por validar con el equipo.

## Handoff para producto

- Pedido de diseño: ordenar el archivo para PM y PO sin tocar los prototipos, que se usan en la prueba de Maze.
- Tres pages nuevas, «Handoff - Propuesta 1/2/3», con copias de las pantallas ordenadas por recorrido
  (secciones A a G) y tarjetas `internal-sections`. Las arma el plugin local `handoff-flujos-nc-plugin`.
- *Dato verificado:* el editor de Figma en la nube no tiene Font Awesome 7 Pro ni PP Neue Montreal. No
  puede mover pantallas con íconos FA7 ni escribir en las tarjetas. Por eso el armado va por plugin local.
- Una page de prueba creada desde la nube (dos secciones) se borró antes de pasar al plugin. Las pages de
  los prototipos no se tocaron.

## User flow en FigJam

- Reordenado en carriles: conversacional, Cortex, actualizar datos y sin cliente. Los cuatro tipos de flujo
  quedaron dentro de la sección «Flowbuilder · cambian los componentes» (Actualizar datos estaba afuera).
- Los conectores se rehicieron de izquierda a derecha: varios entraban por el lado equivocado o daban vueltas.
- «No salta a un flujo conversacional» era una flecha hacia Webhook; pasó a ser texto del nodo de
  Actualizar datos, porque una flecha decía lo contrario.
- La conexión interina (tool HTTP al webhook) sale de Llamada desde Cortex hacia el Webhook sin cliente,
  punteada. *Interpretación:* antes salía de «Cortex lo llama…» y cruzaba todo el tablero.
- Textos: «Crear flujo con cliente», «Crear flujo sin cliente» y «Flujo conversacional · todos los
  componentes menos Fin de flujo». Título y leyenda arriba a la izquierda.

## Maze

Estudios A, B y C (borradores, 0 participantes) en *Tests de usabilidad - PDT Atom*:

- Prototipo refrescado en los tres (07/12 10:13).
- Situación 1 (lead de HubSpot que se crea como cliente): la meta pasó del editor de Webhook en segundo
  plano al editor de Actualizar datos · Webhook, por la [0142](../decisiones/05-paginas/flujos-no-conversacionales/0142-ubicacion-por-cliente-no-por-canal.md).
  En A se quitó la segunda meta (Programado) y el inicio pasó a «Con clientes», como en B y C.
- La descripción dice «cliente» en lugar de «contacto». La pregunta 5 («crear contactos desde HubSpot…»)
  se dejó porque habla de contactos del CRM.
- Sin cambios: el resto de las situaciones; sus metas siguen existiendo después del refresco.
