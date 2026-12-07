# 0144 — Flujos no conversacionales: el nodo de inicio de cada disparador es igual al de producción

**Estado:** vigente
**Fecha:** 2026-12-07
**Alcance:** editores de Flow Builder de las tres propuestas.
**Componente:** Páginas · Flujos no conversacionales · `❖ atom-icon`

## Contexto

Campaña, Webhook y Tipificación usaban el nodo de WhatsApp como inicio.

## Decisión

- Mensaje entrante sigue con el nodo del canal.
- Campaña, Webhook y Tipificación: círculo azul con el ícono de inicio y una insignia con el ícono del
  disparador (roja en Campaña, amarilla en Webhook, naranja en Tipificación).

## Por qué

*Dato verificado:* los nodos de Campaña y Webhook se compararon con producción. El handoff no inventa
un nodo nuevo donde producción ya tiene uno.

## Consecuencias

- Construcción: cuerpo de 48 con `Primitive/Blue/600`; insignia de 24 con `bg/primary`, borde
  `border/primary` y `stroke-xs`; ícono Solid con `Red/500`, `Yellow/400` y `Orange/500`.
- Abierto: el ícono de la insignia de Tipificación (en producción es una «T»; en el diseño, `screen-users`).
- *Interpretación:* el nodo verde del Webhook de Actualizar datos se mantuvo como estaba en la propuesta 3.
