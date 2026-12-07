# 0143 — Flujos no conversacionales: crear un flujo con cliente pregunta primero qué hará

**Estado:** vigente
**Fecha:** 2026-12-07
**Alcance:** creación de flujos con cliente en las tres propuestas.
**Componente:** Páginas · Flujos no conversacionales · `❖ atom-dialog` · `❖ atom-card`

## Contexto

Webhook es disparador de tres tipos de flujo. En un solo diálogo de disparadores aparecían juntos el
Webhook que abre una conversación y el que solo actualiza datos, y no se distinguían.

## Decisión

Al crear un flujo con cliente se pregunta primero **«¿Qué quieres que haga este flujo?»**, con dos
opciones: Conversar con clientes o Actualizar datos de clientes. Después aparece solo el diálogo de esa
opción:

- «Crear flujo conversacional», con 5 disparadores: Mensaje entrante, Campaña, Webhook, Tipificación y
  Llamada desde Cortex.
- «Crear flujo para actualizar datos», con 2 disparadores: Webhook y Cambio en un cliente.

Los flujos sin cliente se crean desde su propia sección, con Programado o Webhook.

## Por qué

Pedido de diseño: la pregunta previa separa los dos Webhook sin explicarlos en el diálogo. El usuario
elige primero qué quiere lograr y después cómo empieza.

## Consecuencias

- Propuesta 1: la pantalla «Crear flujo» tiene tres tarjetas (Conversar, Actualizar datos y En segundo plano).
- Propuesta 2: «Flujo desde cero» abre la pregunta; el diálogo de disparadores conserva «¿Qué dispara este flujo?».
- Propuesta 3: es el origen de los dos diálogos, que se copiaron a las propuestas 1 y 2.
