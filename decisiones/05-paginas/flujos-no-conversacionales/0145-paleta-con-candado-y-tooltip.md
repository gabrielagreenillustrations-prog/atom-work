# 0145 — Flujos no conversacionales: la paleta muestra todo y bloquea con candado y tooltip lo que no aplica

**Estado:** propuesta de diseño, por validar con el equipo · excepción a la [0053](../../03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md), como la [0115](../categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md)
**Fecha:** 2026-12-07
**Alcance:** paleta de componentes de Flow Builder, cinco variantes (una por tipo de flujo).
**Componente:** Páginas · Flujos no conversacionales · `❖ atom-tooltip` (rich) · `❖ atom-list-item`

## Contexto

Cada tipo de flujo puede usar solo parte de los componentes de Flowbuilder. La
[0053](../../03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) dice que en un menú de
acciones lo que no aplica se oculta.

## Decisión

- Un componente que existe en Flowbuilder pero que ese tipo de flujo no puede usar **se queda en su
  lugar, en gris, con candado** a la derecha y el motivo en lugar de la descripción.
- Con hover o foco abre `❖ atom-tooltip` rich con el motivo y la salida (qué tipo de flujo crear o qué
  componente usar).
- El ítem usa `aria-disabled`, no `disabled`, para recibir el foco.
- Un componente que no tiene sentido en ese tipo de flujo no aparece («—» en la tabla del módulo).

## Por qué

1. La paleta es un catálogo, no un menú de acciones. En un catálogo, ocultar hace pensar que el
   componente no existe, y la gente lo busca.
2. Hay un solo motivo fijo por tipo de flujo; no depende de datos ni de permisos. Es el caso de la
   [0115](../categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md).
3. El tooltip da la salida. Ocultar el componente no la da.
4. La paleta es la misma en todos los flujos: mismo orden y mismos grupos. Solo cambia el candado.
5. No necesita componentes nuevos.

Objeciones previstas: «son muchos ítems en gris» (entre 1 y 5 por paleta); «va contra la 0053» (es
para menús de acciones; la 0115 ya abrió la excepción).

## Consecuencias

- *Interpretación:* el tooltip va a la derecha del ítem. Global Patterns no tiene patrón de tooltip
  (la página «Tooltip (rich)» está vacía). En Categorías va abajo y sin flecha; en la paleta, abajo
  taparía el siguiente componente.
- Textos de los tooltips en [modulos/automatizaciones/flujos-no-conversacionales.md](../../../modulos/automatizaciones/flujos-no-conversacionales.md).
- Falta dibujar el hover de Fin de flujo en la paleta conversacional.
- Si el equipo la aprueba, se suma a [sistema/acciones-no-disponibles.md](../../../sistema/acciones-no-disponibles.md) como segunda excepción.
