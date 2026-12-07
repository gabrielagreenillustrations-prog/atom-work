# 0142 — Flujos no conversacionales: cada flujo se ubica según si trabaja sobre un cliente, no según si tiene canal

**Estado:** vigente
**Fecha:** 2026-12-07
**Alcance:** las tres propuestas del archivo *ATOM · Test Flujos no conversacionales* (`B2n98mOGTaEkQY9bcn92J5`).
**Componente:** Páginas · Flujos no conversacionales

## Contexto

- Hay cuatro tipos de flujo: conversacional, llamado por Cortex, para actualizar datos del cliente y
  de trabajo (sin cliente).
- Los flujos para actualizar datos no tienen canal, pero sí trabajan sobre un cliente. Había que
  decidir si van con los conversacionales o con los flujos de trabajo.
- *Dato verificado:* el Tema y las notas del 1 de diciembre separan por cliente, no por canal.

## Decisión

Los tres tipos que trabajan sobre un cliente viven juntos («Con clientes» o «Flujos», según la
propuesta). Los flujos de trabajo viven aparte («En segundo plano» o «Flujos de trabajo»). Los flujos
para actualizar datos se reconocen en la lista por Canal «—» y Tipo «Sin conversación».

Por la misma regla:

- Llamada desde Cortex pasó de los flujos sin cliente a los flujos con cliente: corre sobre la
  conversación de un cliente.
- Cambio en un cliente pasó a los flujos con cliente, dentro de Actualizar datos.
- Programado solo existe en los flujos sin cliente.
- Sincronizar leads HubSpot (Webhook sin conversación) pasó a los flujos con cliente. El ejemplo de
  los flujos sin cliente es «Actualizar catálogo desde el ERP».

## Por qué

Pedido de diseño: los flujos para actualizar datos se quedan con los flujos con cliente y no pasan a
flujos de trabajo. La alternativa «conversa / no conversa» fue una deducción y no se tomó.

## Consecuencias

- La lista de flujos con cliente lleva la columna Tipo («Conversación» o «Sin conversación»).
- Los flujos para actualizar datos tienen su panel de ejecuciones por cliente; los de trabajo, por fecha.
- Estado vigente en [modulos/automatizaciones/flujos-no-conversacionales.md](../../../modulos/automatizaciones/flujos-no-conversacionales.md).
