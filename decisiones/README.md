# Decisiones

Una decisión por archivo. **No se editan.** Si cambio de opinión se escribe una nueva y
la vieja pasa a `Estado: reemplazada por NNNN`.

Los archivos están en carpetas por nivel de atomic design y por componente
(`01-fundamentos/` … `06-proceso-y-fuentes/`). El número es global: no se repite entre carpetas y
sigue el orden en que se tomaron. Cuando una decisión toca más de un componente, el archivo vive en
el principal y en los otros aparece en «Ver también».

Hay dos índices:

- **[Por componente](#por-componente)**: el mismo orden que las carpetas, con
  el archivo de `sistema/` o `modulos/` que tiene la regla vigente. En cada componente, la tabla
  lleva las vigentes; «Antes», las que fueron reemplazadas; y «Ver también», las que viven en otro
  componente pero lo tocan.
- **[Por número](#por-número)**: todas, en el orden en que se tomaron, con estado y fecha.

*Interpretación:* el nivel de cada componente (fundamento, átomo, molécula, organismo, página) es una
clasificación mía; no lo comparé con la Web Library.

Las decisiones sobre qué métricas muestra un módulo y cómo se calculan (tabla de Resultados y panel
de métricas) van en `05-paginas/metricas/`, aunque toquen un componente: son del módulo, no del
componente (pedido de diseño).

Al agregar una decisión: el archivo va en la carpeta de su componente (si no existe, se crea), con
el campo **Componente**; se suma su fila en «Por número» y su lugar en «Por componente».

---

## Por componente

### Fundamentos

#### Fechas · regla vigente: [sistema/fechas-y-formatos.md](../sistema/fechas-y-formatos.md)

| # | Decisión |
|---|---|
| [0035](01-fundamentos/fechas/0035-formato-de-fecha-premade.md) | Formato «DD Mmm AA HH:mm», con las columnas premade |
| [0050](01-fundamentos/fechas/0050-fechas-sin-relativas.md) | El mismo formato en todas las fechas, también en textos corridos |

**Antes:** [0003](01-fundamentos/fechas/0003-formato-de-fecha.md) → [0035](01-fundamentos/fechas/0035-formato-de-fecha-premade.md)  
**Ver también:** [0029](04-organismos/atom-data-table/columnas-listas/0029-listas-iconos-y-nombre-de-fechas.md) (Listas: íconos de las fechas), [0129](04-organismos/atom-data-table/0129-catalogos-columnas-segun-table-columns-patterns.md) (Catálogos: fechas premade)  

#### Iconografía · regla vigente: [sistema/iconografia.md](../sistema/iconografia.md)

| # | Decisión |
|---|---|
| [0015](01-fundamentos/iconografia/0015-iconos-de-menus-de-acciones.md) | Íconos de los menús de acciones |
| [0051](01-fundamentos/iconografia/0051-detener-con-stop-circle.md) | Detener: `stop-circle` en todas las acciones |
| [0021](01-fundamentos/iconografia/0021-iconos-de-side-panels.md) | Íconos de los botones de los side panels de métricas |
| [0077](01-fundamentos/iconografia/0077-atom-icon-vigente-en-las-tablas.md) | Celdas de las tablas: el `❖ atom-icon` vigente, no el deprecated |

**Antes:** [0007](01-fundamentos/iconografia/0007-iconografia-activar-desactivar.md) → [0015](01-fundamentos/iconografia/0015-iconos-de-menus-de-acciones.md)  

#### Copy · regla vigente: [sistema/copy.md](../sistema/copy.md)

**Ver también:** [0009](03-moleculas/atom-search-input/0009-copy-del-buscador.md) (buscador), [0024](02-atomos/atom-button/0024-botones-en-loading.md) (botones en loading), [0004](04-organismos/atom-sidepanel-metricas/0004-errores-reemplaza-fallidos.md) («Errores»), [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md) (Detener campaña), [0061](03-moleculas/atom-snackbar/0061-snackbars-sin-nombre.md) (snackbars sin nombre)  

### Átomos

#### ❖ atom-button

| # | Decisión |
|---|---|
| [0024](02-atomos/atom-button/0024-botones-en-loading.md) | Botones en loading: gerundio y spinner |

**Ver también:** [0021](01-fundamentos/iconografia/0021-iconos-de-side-panels.md) (íconos de «Descargar errores» y «Reporte de errores»), [0138](05-paginas/crear-campana/0138-boton-enviar-y-guardar.md) (Crear campaña: «Enviar» / «Guardar»; abierto «Enviando» sin «...»)  

#### ❖ atom-text-field · regla vigente: [sistema/vista-previa-de-plantilla.md](../sistema/vista-previa-de-plantilla.md)

| # | Decisión |
|---|---|
| [0133](02-atomos/atom-text-field/0133-contador-n-de-n-text-field-de-48-px.md) | El contador «n/N» de la navegación de plantillas es un text field Extra Small de solo lectura, de 48 px con el token `4xxl` |

**Ver también:** [0132](05-paginas/crear-campana/0132-navegacion-de-plantillas-arriba-de-la-vista-previa.md) (la navegación en Crear campaña), [0140](05-paginas/crear-campana/0140-errores-se-requiere-y-requerido-en-hora.md) (errores de los campos de Crear campaña)  

#### ❖ atom-tooltip

**Ver también:** [0044](04-organismos/atom-sidepanel-metricas/0044-tooltip-codigo-de-error.md) (código de error en el side panel de métricas), [0145](05-paginas/flujos-no-conversacionales/0145-paleta-con-candado-y-tooltip.md) (tooltip rich de los ítems con candado de la paleta de Flow Builder)  

### Moléculas

#### ❖ atom-search-input · Buscador · regla vigente: [sistema/copy.md](../sistema/copy.md)

| # | Decisión |
|---|---|
| [0009](03-moleculas/atom-search-input/0009-copy-del-buscador.md) | Copy: «Buscar ‹entidad› por nombre» |
| [0055](03-moleculas/atom-search-input/0055-busqueda-deshabilita-filtros.md) | Resultados: al buscar se deshabilitan los filtros |

#### ❖ atom-filter · ❖ atom-filters-panel · Filtros · regla vigente: [sistema/filtros.md](../sistema/filtros.md)

| # | Decisión |
|---|---|
| [0010](03-moleculas/atom-filter/0010-orden-de-opciones.md) | Orden de opciones en filtros |
| [0039](03-moleculas/atom-filter/0039-filtro-canal-conectado-con-descripcion.md) | Filtro «Canal conectado»: con descripción |
| [0018](03-moleculas/atom-filter/0018-listas-filtro-origen.md) | Listas: filtro «Origen» · vigente solo en Handoff v2 |
| [0049](03-moleculas/atom-filter/0049-listas-orden-de-filtros.md) | Listas: orden de las categorías de filtro · vigente solo en Handoff v2 |

**Ver también:** [0055](03-moleculas/atom-search-input/0055-busqueda-deshabilita-filtros.md) (buscador), [0038](05-paginas/gestion-de-flujos/0038-gestion-vista-por-defecto-sin-inactivos.md) (Estado: sin inactivos por defecto), [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md) (filtro «Estado» con `circle-dot`)  

#### ❖ atom-dropdown-menu · Menús de acciones · regla vigente: [sistema/acciones-no-disponibles.md](../sistema/acciones-no-disponibles.md)

| # | Decisión |
|---|---|
| [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) | Las acciones no disponibles se ocultan |
| [0028](03-moleculas/atom-dropdown-menu/0028-mapa-de-menus-de-gestion.md) | Gestión de flujos: mapa de menús por disparador y estado |
| [0012](03-moleculas/atom-dropdown-menu/0012-mensaje-entrante-editar-y-publicar.md) | Mensaje entrante conserva «Editar y publicar» |

**Antes:** [0042](03-moleculas/atom-dropdown-menu/0042-acciones-no-disponibles-y-descargar-errores.md) y [0046](03-moleculas/atom-dropdown-menu/0046-gestion-acciones-no-disponibles-en-disabled.md) → [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) · «Descargar JSON»: [0011](03-moleculas/atom-dropdown-menu/0011-descargar-json-se-mantiene.md) → [0066](05-paginas/gestion-de-flujos/0066-descargar-flujo-y-detalles-del-flujo.md)  
**Ver también:** [0015](01-fundamentos/iconografia/0015-iconos-de-menus-de-acciones.md) y [0051](01-fundamentos/iconografia/0051-detener-con-stop-circle.md) (íconos), [0054](05-paginas/resultados-de-campanas/0054-dinamicas-con-error-detener-y-duplicar.md) (Detener y Duplicar en dinámicas), [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md) (acción de métricas con contador), [0066](05-paginas/gestion-de-flujos/0066-descargar-flujo-y-detalles-del-flujo.md) («Descargar flujo»), [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) (excepción: Inactivar en Disabled con tooltip en Categorías)  

#### ❖ atom-snackbar · regla vigente: [sistema/snackbars.md](../sistema/snackbars.md)

| # | Decisión |
|---|---|
| [0052](03-moleculas/atom-snackbar/0052-snackbars-copy-y-cierre.md) | Copy estándar y cierre según el tipo · el punto de nombres, reemplazado por [0061](03-moleculas/atom-snackbar/0061-snackbars-sin-nombre.md) |
| [0059](03-moleculas/atom-snackbar/0059-snackbars-duracion-3-y-5-s.md) | Duración de 3 s o 5 s |
| [0061](03-moleculas/atom-snackbar/0061-snackbars-sin-nombre.md) | Sin el nombre de la campaña, el flujo o la lista |
| [0092](03-moleculas/atom-snackbar/0092-snackbars-en-atom-snackbars-stack.md) | En `❖ atom-snackbars-stack`, con el tipo visible, abajo a la derecha |

#### ❖ atom-alert

**Ver también:** [0040](05-paginas/gestion-de-flujos/0040-alertas-03-6-eliminadas.md) (Gestión de flujos: se eliminan las alertas de `03.6`), [0014](04-organismos/atom-sidepanel-metricas/0014-ejemplo-calidad-baja.md) (alerta de calidad baja), [0050](01-fundamentos/fechas/0050-fechas-sin-relativas.md) (fechas en alertas)  

### Organismos

#### ❖ atom-data-table · Tablas

*General*

| # | Decisión |
|---|---|
| [0017](04-organismos/atom-data-table/0017-tablas-sticky-new.md) | Tablas con `❖ atom-table` · *Sticky New* |
| [0031](04-organismos/atom-data-table/0031-historial-tablas-sticky-new.md) | Historial: tablas con `❖ atom-data-table` · *Sticky New* |
| [0081](04-organismos/atom-data-table/0081-empty-state-paginacion-no-data-y-centrado.md) | Tablas en empty state: paginación `no-data` («Sin registros», «Sin páginas») y empty state centrado |
| [0083](04-organismos/atom-data-table/0083-tags-de-las-columnas-en-m.md) | Tags de las columnas de tags en Size m (Campañas, columna Estado); no la columna Canal. Gestión de flujos: ver 0089 |
| [0089](04-organismos/atom-data-table/0089-tags-de-estado-de-gestion-de-flujos-en-m.md) | Gestión de flujos: tags de la columna Estado en Size m |
| [0090](04-organismos/atom-data-table/0090-toolbar-dentro-de-la-tabla-fuera-de-filtros.md) | Toolbar dentro de la tabla; separado solo en los casos de filtros |
| [0091](04-organismos/atom-data-table/0091-scroll-de-las-tablas-segun-resultados.md) | Scroll vertical con la página llena; horizontal con columnas fijas |
| [0093](04-organismos/atom-data-table/0093-paginadores-de-listas-segun-el-contexto.md) | Listas: paginador «1 – 10 de 21 registros · Página 1 de 3» y `loading` en la pantalla Cargando |
| [0129](04-organismos/atom-data-table/0129-catalogos-columnas-segun-table-columns-patterns.md) | Catálogos: cada columna se revisa contra Table Columns Patterns; fechas en las premade «F. Creación» y «F. Actualización» |

*Columna Canal (Gestión de flujos)*

| # | Decisión |
|---|---|
| [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) | Un número o una cuenta que se copia va como texto, con `copy` en hover (también Teléfono de Historial y Resultados; Historial · Canal, ver [0073](05-paginas/historial-de-conversaciones/0073-historial-canal-con-menu-y-telefono-con-copiar.md)) |

**Antes:** [0020](04-organismos/atom-data-table/columna-canal/0020-columna-canal-en-boton.md) → [0023](04-organismos/atom-data-table/columna-canal/0023-columna-canal-boton-y-tags.md) → [0034](04-organismos/atom-data-table/columna-canal/0034-columna-canal-tabla-de-referencia.md) → [0037](04-organismos/atom-data-table/columna-canal/0037-columna-canal-caso-edge-con-detalle.md) → [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md)

*Columnas de Resultados*

Vigentes en [Métricas](#métricas--regla-vigente-sistemametricasmd): [0063](05-paginas/metricas/0063-metricas-de-resultados.md) y [0064](05-paginas/metricas/0064-valores-de-resultados-coherentes.md).

**Antes:** [0006](04-organismos/atom-data-table/columnas-resultados/0006-columnas-campanas-estaticas.md) → [0026](04-organismos/atom-data-table/columnas-resultados/0026-fecha-de-envio-en-resultados.md) → [0033](04-organismos/atom-data-table/columnas-resultados/0033-fecha-de-creacion-en-dinamicas.md) → [0036](04-organismos/atom-data-table/columnas-resultados/0036-no-entregados-visible.md) → [0063](05-paginas/metricas/0063-metricas-de-resultados.md)

*Columnas de Listas*

| # | Decisión |
|---|---|
| [0030](04-organismos/atom-data-table/columnas-listas/0030-listas-tabla-completa.md) | La tabla completa, con Origen, es `02.1 · 07` |
| [0032](04-organismos/atom-data-table/columnas-listas/0032-listas-origen-en-todas-las-tablas.md) | Origen en todas las tablas · vigente solo en Handoff v2 |
| [0029](04-organismos/atom-data-table/columnas-listas/0029-listas-iconos-y-nombre-de-fechas.md) | «F. Actualización» y los íconos de las fechas |

**Ver también:** [0038](05-paginas/gestion-de-flujos/0038-gestion-vista-por-defecto-sin-inactivos.md) (vista por defecto sin inactivos), [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md) (Canal y «No conectado» en Gestión de flujos)

#### ❖ atom-sidepanel · Panel de métricas · regla vigente: [sistema/metricas.md](../sistema/metricas.md)

| # | Decisión |
|---|---|
| [0004](04-organismos/atom-sidepanel-metricas/0004-errores-reemplaza-fallidos.md) | «Errores» reemplaza a «Fallidos» |
| [0014](04-organismos/atom-sidepanel-metricas/0014-ejemplo-calidad-baja.md) | La calidad se documenta con un ejemplo de «Calidad baja» |
| [0041](04-organismos/atom-sidepanel-metricas/0041-side-panels-de-metricas-con-overlay.md) | Con overlay |
| [0044](04-organismos/atom-sidepanel-metricas/0044-tooltip-codigo-de-error.md) | Tooltip con el código de error |
| [0057](04-organismos/atom-sidepanel-metricas/0057-panel-de-metricas-v2.md) | Handoff v2: cinco cambios · salvo el punto 5, reemplazado por [0060](04-organismos/atom-sidepanel-metricas/0060-panel-v2-icono-de-informacion-arriba-a-la-derecha.md) |
| [0060](04-organismos/atom-sidepanel-metricas/0060-panel-v2-icono-de-informacion-arriba-a-la-derecha.md) | Handoff v2: ícono de información arriba a la derecha |
| [0058](04-organismos/atom-sidepanel-metricas/0058-automatizaciones-dos-versiones-del-panel.md) | Automatizaciones: las mismas dos versiones que Campañas |
| [0062](04-organismos/atom-sidepanel-metricas/0062-panel-v1-solo-el-panel-de-origen.md) | v1: del archivo de origen solo queda el panel |

**Antes:** [0005](04-organismos/atom-sidepanel-metricas/0005-contador-en-metricas.md) → [0025](04-organismos/atom-sidepanel-metricas/0025-titulos-de-side-panels-de-metricas.md) → [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md)  
**Ver también:** [0021](01-fundamentos/iconografia/0021-iconos-de-side-panels.md) (íconos de los botones), [0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md) (page Handoff v2), [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) (métricas y errores del panel v1), [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md) (nombre), [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) (el panel vive en su archivo), [0069](05-paginas/metricas/0069-panel-sin-reporte-de-errores-e-iconos.md) (sin «Reporte de errores», íconos), [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) (el panel que se entrega), [0084](05-paginas/metricas/0084-cards-del-panel-en-2x2.md) (cards en 2 × 2), [0085](05-paginas/metricas/0085-entrega-de-metricas-alineada-al-frd.md) (la entrega, por HU del FRD), [0086](05-paginas/metricas/0086-panel-check-plantillas-y-anterior.md) (check, «plantillas», «Anterior»)  

#### ❖ atom-sidebar-complete · Sidebar

| # | Decisión |
|---|---|
| [0080](04-organismos/atom-sidebar/0080-sidebar-nuevo-visible.md) | El sidebar nuevo (288 px) queda visible; el contenido empieza en x = 288 y lo suelto se realinea |

#### ❖ atom-dialog · Modales · regla vigente: [sistema/modales-y-overlay.md](../sistema/modales-y-overlay.md)

| # | Decisión |
|---|---|
| [0008](04-organismos/atom-dialog/0008-centrado-de-modales.md) | Se centran sobre el área de contenido (con el sidebar nuevo, de 288: [0080](04-organismos/atom-sidebar/0080-sidebar-nuevo-visible.md)) |
| [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md) | Detener campaña: las conversaciones vuelven al «flujo de Mensaje entrante» |
| [0095](04-organismos/atom-dialog/0095-dialogos-centrados-en-el-frame.md) | Centrado respecto al frame completo (Etiquetas) |

**Antes:** [0043](04-organismos/atom-dialog/0043-copy-de-detener-campana.md) → [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md)  
**Ver también:** [0041](04-organismos/atom-sidepanel-metricas/0041-side-panels-de-metricas-con-overlay.md) (el mismo backdrop en los side panels de métricas), [0135](05-paginas/crear-campana/0135-bloqueo-por-facturacion-con-dialogo-al-entrar.md) (Crear campaña: bloqueo por facturación al entrar), [0139](05-paginas/crear-campana/0139-validaciones-al-enviar-solo-salir-sin-guardar.md) (Crear campaña: solo «Salir sin guardar»; los dos aplican la 0095)  

#### atom-chat · Chat · regla vigente: [sistema/atom-chat.md](../sistema/atom-chat.md)

| # | Decisión |
|---|---|
| [0080](04-organismos/atom-chat/0080-un-template-por-superficie.md) | Chat: un template por superficie (inbox, assistant, wizard) sobre un kit compartido |
| [0081](04-organismos/atom-chat/0081-simulador-es-inbox-observer.md) | El simulador es la bandeja en vista observador |
| [0082](04-organismos/atom-chat/0082-reutilizar-componentes-de-la-web-library.md) | Chat: íconos, filas y enlaces con `❖ atom-icon`, `❖ atom-list-item` y `❖ atom-link-button` |
| [0083](04-organismos/atom-chat/0083-prototipo-storybook-con-la-nueva-ui.md) | Prototipo del chat: storybook con la nueva UI |
| [0084](04-organismos/atom-chat/0084-logs-de-ia-sueltos-o-agrupados.md) | Logs de IA: catálogo de verbos y vista suelta o agrupada |
| [0085](04-organismos/atom-chat/0085-wizard-pastilla-con-pulso-sutil.md) | Wizard: la pastilla con un pulso de sombra sutil |

### Páginas (módulos)

#### Métricas · regla vigente: [sistema/metricas.md](../sistema/metricas.md)

| # | Decisión |
|---|---|
| [0063](05-paginas/metricas/0063-metricas-de-resultados.md) | Resultados: Clientes · Enviados · Errores · Entregados · Leídos · Respondidos, con tooltips · salvo los colores ([0082](05-paginas/metricas/0082-colores-de-metricas-en-resultados.md)) |
| [0082](05-paginas/metricas/0082-colores-de-metricas-en-resultados.md) | Resultados: Clientes, Enviados y Entregados en `fg/secondary`; Errores en rojo; Leídos en azul; Respondidos en verde |
| [0064](05-paginas/metricas/0064-valores-de-resultados-coherentes.md) | Resultados: los valores cumplen la relación entre métricas |
| [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) | Panel de métricas v1: cuatro métricas y solo errores de Meta · salvo botones e ícono de Enviados ([0069](05-paginas/metricas/0069-panel-sin-reporte-de-errores-e-iconos.md)) |
| [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md) | «Métricas de plantilla» en todas las superficies; «(N)» solo en el menú |
| [0069](05-paginas/metricas/0069-panel-sin-reporte-de-errores-e-iconos.md) | Panel: sin «Reporte de errores»; Enviados con `check` |
| [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) | El panel que se entrega: dentro de la entrega del archivo de métricas; los handoffs llevan la apertura y el panel abierto · salvo la grilla ([0084](05-paginas/metricas/0084-cards-del-panel-en-2x2.md)) y las pantallas ([0085](05-paginas/metricas/0085-entrega-de-metricas-alineada-al-frd.md)) |
| [0084](05-paginas/metricas/0084-cards-del-panel-en-2x2.md) | Panel: las cuatro cards en 2 × 2, porcentaje en ancho automático y caso «Números largos» |
| [0085](05-paginas/metricas/0085-entrega-de-metricas-alineada-al-frd.md) | La entrega de métricas sigue las HU del FRD del 28-sep, con las pantallas de los handoffs; lo demás, como casos de uso o casos edge |
| [0086](05-paginas/metricas/0086-panel-check-plantillas-y-anterior.md) | Panel: Enviados con `check`, «5 plantillas» en Errores Meta, tooltips «Anterior» y «Siguiente», tooltip de Errores Meta con «nos devuelve» |
| [0087](05-paginas/metricas/0087-tooltips-de-las-cards-en-la-entrega.md) | La entrega lleva los tooltips de Entregados, Leídos y Respondidos (HU-02) |
| [0088](05-paginas/metricas/0088-mismo-panel-campana-webhook-tipificacion-y-flujo-sin-plantillas.md) | Campaña, Webhook y Tipificación abren el mismo panel; un flujo sin plantillas muestra solo el empty |

**Antes:** columnas de Resultados: [0036](04-organismos/atom-data-table/columnas-resultados/0036-no-entregados-visible.md) → [0063](05-paginas/metricas/0063-metricas-de-resultados.md)  
**Ver también:** el panel de métricas en [Organismos](#-atom-sidepanel--panel-de-métricas--regla-vigente-sistemametricasmd) ([0004](04-organismos/atom-sidepanel-metricas/0004-errores-reemplaza-fallidos.md), [0044](04-organismos/atom-sidepanel-metricas/0044-tooltip-codigo-de-error.md), [0062](04-organismos/atom-sidepanel-metricas/0062-panel-v1-solo-el-panel-de-origen.md)); dónde está el panel: [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md)  

#### Resultados de campañas · regla vigente: [modulos/campanas/resultados-de-campanas.md](../modulos/campanas/resultados-de-campanas.md)

| # | Decisión |
|---|---|
| [0054](05-paginas/resultados-de-campanas/0054-dinamicas-con-error-detener-y-duplicar.md) | Dinámicas: estado «Con error» y reglas de Detener y Duplicar |

**Antes:** tab Dinámicas: [0016](05-paginas/resultados-de-campanas/0016-campanas-dinamicas-filtros-y-estados.md) → [0022](05-paginas/resultados-de-campanas/0022-campanas-dinamicas-tres-estados.md) → [0027](05-paginas/resultados-de-campanas/0027-dinamicas-misma-tabla-que-estaticas.md) → [0033](04-organismos/atom-data-table/columnas-resultados/0033-fecha-de-creacion-en-dinamicas.md) (hoy, [0063](05-paginas/metricas/0063-metricas-de-resultados.md) y [0054](05-paginas/resultados-de-campanas/0054-dinamicas-con-error-detener-y-duplicar.md))  
**Ver también:** [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) (copiar en Canal), [0063](05-paginas/metricas/0063-metricas-de-resultados.md) y [0064](05-paginas/metricas/0064-valores-de-resultados-coherentes.md) (métricas), [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) (menús), [0055](03-moleculas/atom-search-input/0055-busqueda-deshabilita-filtros.md) (buscador), [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md) (Detener campaña)  

#### Crear campaña · `/campaigns/results/create` · regla vigente: [modulos/campanas/crear-campana.md](../modulos/campanas/crear-campana.md)

| # | Decisión |
|---|---|
| [0130](05-paginas/crear-campana/0130-vista-previa-contenedor-inline.md) | La vista previa es un contenedor de contenido inline (Form + Preview Panel), no un side panel; con plantilla elegida, siempre el nombre y «Ver métricas de plantilla» |
| [0131](05-paginas/crear-campana/0131-responsive-formulario-600-y-vista-previa-con-clamp.md) | Formulario de hasta 600 px con margen mínimo de 24; vista previa con clamp según el área (992 px de corte) |
| [0132](05-paginas/crear-campana/0132-navegacion-de-plantillas-arriba-de-la-vista-previa.md) | La navegación entre plantillas va arriba de la vista previa, fuera del chat |
| [0134](05-paginas/crear-campana/0134-hora-en-12-h-y-finalizacion-como-hoy.md) | La hora sigue en 12 h con AM/PM en un select; la finalización se cuenta como hoy (Día 1–30, Hora 1–168) |
| [0135](05-paginas/crear-campana/0135-bloqueo-por-facturacion-con-dialogo-al-entrar.md) | El bloqueo por facturación es un diálogo informativo al entrar |
| [0136](05-paginas/crear-campana/0136-labels-placeholders-y-ayudas-de-los-selectores.md) | Labels, placeholders «Selecciona un/una…» y textos de ayuda de los selectores |
| [0137](05-paginas/crear-campana/0137-reanudar-automaticamente-marcado-por-defecto.md) | «Reanudar automáticamente…» viene marcado por defecto |
| [0138](05-paginas/crear-campana/0138-boton-enviar-y-guardar.md) | El botón principal dice «Enviar» al crear y «Guardar» al editar |
| [0139](05-paginas/crear-campana/0139-validaciones-al-enviar-solo-salir-sin-guardar.md) | De las validaciones al enviar queda solo «Salir sin guardar» |
| [0140](05-paginas/crear-campana/0140-errores-se-requiere-y-requerido-en-hora.md) | Errores «Se requiere…», salvo Hora y Minuto, que siguen con «Requerido» |
| [0141](05-paginas/crear-campana/0141-flujo-elegido-muestra-su-plantilla.md) | Con un flujo elegido, la vista previa muestra su plantilla (estado inicial) |

**Ver también:** [0133](02-atomos/atom-text-field/0133-contador-n-de-n-text-field-de-48-px.md) (contador «n/N»), [0095](04-organismos/atom-dialog/0095-dialogos-centrados-en-el-frame.md) (diálogos centrados en el frame), [0024](02-atomos/atom-button/0024-botones-en-loading.md) (botones en loading)  

#### Listas · regla vigente: [modulos/campanas/listas.md](../modulos/campanas/listas.md)

**Ver también:** [0018](03-moleculas/atom-filter/0018-listas-filtro-origen.md), [0029](04-organismos/atom-data-table/columnas-listas/0029-listas-iconos-y-nombre-de-fechas.md), [0030](04-organismos/atom-data-table/columnas-listas/0030-listas-tabla-completa.md), [0032](04-organismos/atom-data-table/columnas-listas/0032-listas-origen-en-todas-las-tablas.md), [0049](03-moleculas/atom-filter/0049-listas-orden-de-filtros.md) (Origen, fechas y filtros; Origen, solo en Handoff v2)  

#### Gestión de flujos · regla vigente: [modulos/automatizaciones/gestion-de-flujos.md](../modulos/automatizaciones/gestion-de-flujos.md)

| # | Decisión |
|---|---|
| [0038](05-paginas/gestion-de-flujos/0038-gestion-vista-por-defecto-sin-inactivos.md) | La vista por defecto no muestra flujos inactivos |
| [0040](05-paginas/gestion-de-flujos/0040-alertas-03-6-eliminadas.md) | Se eliminan las alertas de `03.6` |
| [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md) | Canal, «No conectado» y filtro «Estado» con `circle-dot` |
| [0066](05-paginas/gestion-de-flujos/0066-descargar-flujo-y-detalles-del-flujo.md) | «Descargar flujo», modal «Detalles del flujo» y sin snackbar de simular |
| [0071](05-paginas/gestion-de-flujos/0071-editar-el-nombre-en-detalles-del-flujo.md) | El nombre de «Detalles del flujo» se edita como los campos del preview channel |
| [0076](05-paginas/gestion-de-flujos/0076-cerrar-detalles-con-el-nombre-en-edicion.md) | «Detalles del flujo»: cerrar con el nombre en edición descarta el cambio, como Esc o `close` |
| [0078](05-paginas/gestion-de-flujos/0078-nombre-vacio-en-detalles-del-flujo.md) | «Detalles del flujo»: con el nombre vacío, Enter muestra error y un clic fuera descarta |

**Antes:** [0019](05-paginas/gestion-de-flujos/0019-gestion-canal-y-estado-de-flujo.md) → [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md)  
**Ver también:** [0012](03-moleculas/atom-dropdown-menu/0012-mensaje-entrante-editar-y-publicar.md), [0028](03-moleculas/atom-dropdown-menu/0028-mapa-de-menus-de-gestion.md) (menús), [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) (columna Canal), [0039](03-moleculas/atom-filter/0039-filtro-canal-conectado-con-descripcion.md) (filtro Canal conectado)  

#### Historial de conversaciones · regla vigente: [modulos/automatizaciones/historial-de-conversaciones.md](../modulos/automatizaciones/historial-de-conversaciones.md)

| # | Decisión |
|---|---|
| [0070](05-paginas/historial-de-conversaciones/0070-historial-nombre-del-cliente-y-busqueda.md) | «Nombre del cliente», búsqueda por nombre o teléfono y Telegram |
| [0073](05-paginas/historial-de-conversaciones/0073-historial-canal-con-menu-y-telefono-con-copiar.md) | Canal vuelve al ícono con menú; Teléfono con `copy` en hover y tooltip «Copiar» |

**Ver también:** [0031](04-organismos/atom-data-table/0031-historial-tablas-sticky-new.md) (tablas), [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) (copiar en Canal y Teléfono)  

#### Flujos no conversacionales · regla vigente: [modulos/automatizaciones/flujos-no-conversacionales.md](../modulos/automatizaciones/flujos-no-conversacionales.md)

| # | Decisión |
|---|---|
| [0142](05-paginas/flujos-no-conversacionales/0142-ubicacion-por-cliente-no-por-canal.md) | Cada flujo se ubica según si trabaja sobre un cliente, no según si tiene canal |
| [0143](05-paginas/flujos-no-conversacionales/0143-pregunta-previa-al-crear-un-flujo-con-cliente.md) | Crear un flujo con cliente pregunta primero «¿Qué quieres que haga este flujo?» |
| [0144](05-paginas/flujos-no-conversacionales/0144-nodo-de-inicio-como-produccion.md) | El nodo de inicio de cada disparador es igual al de producción |
| [0145](05-paginas/flujos-no-conversacionales/0145-paleta-con-candado-y-tooltip.md) | La paleta bloquea con candado y tooltip lo que no aplica (excepción a la 0053) · propuesta, por validar con el equipo |
| [0146](05-paginas/flujos-no-conversacionales/0146-paletas-solo-con-componentes-reales.md) | Paletas solo con componentes reales, «Fin de flujo» y «cliente» |

**Ver también:** [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) y [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) (acciones no disponibles y su excepción)  

#### Etiquetas · `/settings/tags`

| # | Decisión |
|---|---|
| [0094](05-paginas/etiquetas/0094-etiquetas-dos-propuestas-y-solo-lo-que-existe.md) | Buscador y solo los estados que existen (las dos propuestas pasaron a la 0111) |
| [0111](05-paginas/etiquetas/0111-solo-atom-list-item.md) | La vista es solo `❖ atom-list-item`, sin tabs ni selector de vista |
| [0112](05-paginas/etiquetas/0112-grilla-fluida-de-list-items.md) | Grilla fluida: ítems de 240 a 320 px, con wrap |
| [0113](05-paginas/etiquetas/0113-buscador-buscar-etiquetas-por-nombre.md) | Buscador: «Buscar etiquetas por nombre»; «...» solo en el placeholder |
| [0117](05-paginas/etiquetas/0117-tres-propuestas-de-vista-para-decidir.md) | Propuesta: tres vistas para decidir (tabla, list items, tabla con look de list items); el handoff no cambia |
| [0098](05-paginas/etiquetas/0098-dialogos-de-etiquetas-copy-y-validacion.md) | Diálogos: copy normalizado y validación de Forms |
| [0099](05-paginas/etiquetas/0099-errores-del-campo-segun-text-field-patterns.md) | Errores: «Mínimo 3 caracteres requeridos» y «El nombre ya está en uso.» |
| [0100](05-paginas/etiquetas/0100-editar-y-eliminar-segun-dialog-patterns.md) | Editar: botón «Editar»; Eliminar: cuerpo con la consecuencia |
| [0101](05-paginas/etiquetas/0101-snackbars-en-etiquetas.md) | Snackbars de éxito y error en crear, editar y eliminar |
| [0102](05-paginas/etiquetas/0102-error-cierra-el-dialogo.md) | Con error, el diálogo se cierra y queda el snackbar |

**Antes:** [0096](05-paginas/etiquetas/0096-tabla-de-etiquetas-main-con-icono-y-acciones-visibles.md) (tabla) y [0097](05-paginas/etiquetas/0097-grilla-de-etiquetas-acciones-en-menu-de-la-card.md) (grilla de cards) → [0111](05-paginas/etiquetas/0111-solo-atom-list-item.md)  
**Ver también:** [0009](03-moleculas/atom-search-input/0009-copy-del-buscador.md) (copy del buscador)

#### Categorías · `/settings/categories`

| # | Decisión |
|---|---|
| [0103](05-paginas/categorias/0103-categorias-handoff-desde-qa-y-solo-lo-que-existe.md) | Handoff armado desde QA (sin FRD) y solo con lo que existe |
| [0104](05-paginas/categorias/0104-una-columna-asociada-a-con-un-tag.md) | Una columna «Asociada a» con un tag por celda y tooltip; Activo pasa a Estado |
| [0105](05-paginas/categorias/0105-crear-y-editar-segun-forms-patterns.md) | Crear y Editar según Forms Patterns: submit gate y «Se requiere el nombre» |
| [0106](05-paginas/categorias/0106-snackbars-y-errores-de-categorias.md) | Snackbars de crear, editar e inactivar; error por asociación sin Reintentar |
| [0108](05-paginas/categorias/0108-colores-por-tipo-filtros-y-propuesta-unica.md) | Tags con color por tipo y tooltip por tipo; un frame por filtro; una sola propuesta |
| [0116](05-paginas/categorias/0116-asociada-a-info-success-neutral-y-datos-parejos.md) | «Asociada a» en Info (`bolt`), Success (`message`) y Neutral; 6 respuestas rápidas, 6 plantillas y 2 ambas en los datos de ejemplo |
| [0109](05-paginas/categorias/0109-filters-panel-segun-patterns.md) | Filters panel completo y de tamaño fijo, según Filters panel patterns |
| [0114](05-paginas/categorias/0114-editar-opcion-en-uso-bloqueada-sin-conteo.md) | Editar: la opción en uso va bloqueada con «En uso en …», sin conteo ni link |
| [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) | Inactivar en uso: Disabled con tooltip «No puedes inactivarla porque está en uso» (excepción a la 0053) |

**Antes:** [0107](05-paginas/categorias/0107-propuesta-b-categoria-en-uso-bloqueada.md) y [0110](05-paginas/categorias/0110-inactivar-en-uso-con-dialogo-y-todos-los-casos.md) (propuestas de Editar e Inactivar) → [0114](05-paginas/categorias/0114-editar-opcion-en-uso-bloqueada-sin-conteo.md) y [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md)  

**Ver también:** [0099](05-paginas/etiquetas/0099-errores-del-campo-segun-text-field-patterns.md) (nombre duplicado), [0101](05-paginas/etiquetas/0101-snackbars-en-etiquetas.md) y [0102](05-paginas/etiquetas/0102-error-cierra-el-dialogo.md) (snackbars), [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) (regla de menús de la que se exceptúa la 0115)

#### Stickers · `/settings/stickers`

| # | Decisión |
|---|---|
| [0118](05-paginas/stickers/0118-stickers-handoff-desde-qa-grilla-de-atom-card.md) | Handoff desde QA; grilla fluida de `❖ atom-card` de 140 a 168 px, sin frames contenedores |
| [0123](04-organismos/atom-card/0123-acciones-de-la-card-siempre-visibles.md) | Acciones de la card en un ⋮ siempre visible con menú (estándar de `❖ atom-card`) |
| [0119](05-paginas/stickers/0119-stickers-snackbars-y-errores-de-subida.md) | Alertas inline pasan a snackbars; errores de subida como Warning |
| [0120](05-paginas/stickers/0120-stickers-editar-en-dialog.md) | Editar en dialog; vacío y nombre en uso (por validar con desarrollo) |
| [0121](05-paginas/stickers/0121-stickers-eliminar-con-dialog-destructivo.md) | Propuesta: Eliminar con dialog destructivo |
| [0122](05-paginas/stickers/0122-stickers-empty-states-y-carga.md) | Empty states con los textos del Web Library, en Fill y centrados; carga con skeleton |
| [0125](05-paginas/stickers/0125-stickers-imagen-en-la-card.md) | Imagen en la card: todo archivo es 512 × 512; contain, centrada (cómo va en la card: 0128) |
| [0126](05-paginas/stickers/0126-stickers-cards-de-ancho-fijo.md) | Cards de 168 px fijos; la última fila puede quedar incompleta |
| [0127](05-paginas/stickers/0127-stickers-editar-solo-desde-el-menu.md) | El nombre se edita solo desde el menú ⋮, en el dialog; sin edición en la card |
| [0128](05-paginas/stickers/0128-stickers-imagenes-de-internet-como-relleno-de-la-card.md) | Imágenes de ejemplo de internet (Fluent Emoji, MIT) como relleno del `↳ ImageSlot`; sin componentes locales |

**Antes:** [0124](05-paginas/stickers/0124-stickers-imagenes-de-ejemplo.md) → [0128](05-paginas/stickers/0128-stickers-imagenes-de-internet-como-relleno-de-la-card.md)  
**Ver también:** [0099](05-paginas/etiquetas/0099-errores-del-campo-segun-text-field-patterns.md) (nombre en uso), [0102](05-paginas/etiquetas/0102-error-cierra-el-dialogo.md) (con error se cierra el diálogo), [0113](05-paginas/etiquetas/0113-buscador-buscar-etiquetas-por-nombre.md) (buscador)

### Proceso y fuentes

#### Fuentes · regla vigente: [entregas/README.md](../entregas/README.md)

| # | Decisión |
|---|---|
| [0001](06-proceso-y-fuentes/fuentes/0001-epica-2-reemplaza-epica-1.md) | La Épica 2 reemplaza a la Épica 1 |
| [0002](06-proceso-y-fuentes/fuentes/0002-fuente-valida-epica-3.md) | De la Épica 3 manda la página *Actual UI* |

#### Handoff

| # | Decisión |
|---|---|
| [0013](06-proceso-y-fuentes/handoff/0013-reglas-sin-ui-no-se-llevan.md) | Las reglas sin representación visual no se llevan al handoff |
| [0045](06-proceso-y-fuentes/handoff/0045-handoff-orden-de-la-grilla.md) | La numeración sigue el orden de la grilla |
| [0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md) | Campañas: page «Handoff v2» con lo nuevo; la page «Campañas» queda como producción |
| [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) | El panel de métricas vive en su archivo; los handoffs llevan solo la apertura · en parte, reemplazada por [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) |
| [0074](06-proceso-y-fuentes/handoff/0074-estructura-del-handoff-como-conversaciones.md) | La estructura del archivo de Conversaciones · Adopción DS 1.0: título por caso de uso, card por HU y descripción por fila |

**Ver también:** [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) (el panel se entrega dentro de la entrega del archivo de métricas; los handoffs llevan la apertura y el panel abierto)

#### Documentación

| # | Decisión |
|---|---|
| [0079](06-proceso-y-fuentes/documentacion/0079-un-documento-por-submodulo.md) | Campañas y Automatizaciones: un documento por submódulo, similar al de Bandeja |
| [0080](04-organismos/atom-chat/0080-un-template-por-superficie.md) | Chat: un template por superficie (inbox, assistant, wizard) sobre un kit compartido | vigente | 2026-10-05 |
| [0081](04-organismos/atom-chat/0081-simulador-es-inbox-observer.md) | El simulador es la bandeja en vista observador | vigente | 2026-10-05 |
| [0082](04-organismos/atom-chat/0082-reutilizar-componentes-de-la-web-library.md) | Chat: íconos, filas y enlaces con `❖ atom-icon`, `❖ atom-list-item` y `❖ atom-link-button` | vigente | 2026-10-05 |
| [0083](04-organismos/atom-chat/0083-prototipo-storybook-con-la-nueva-ui.md) | Prototipo del chat: storybook con la nueva UI | vigente | 2026-10-05 |
| [0084](04-organismos/atom-chat/0084-logs-de-ia-sueltos-o-agrupados.md) | Logs de IA: catálogo de verbos y vista suelta o agrupada | vigente | 2026-10-05 |
| [0085](04-organismos/atom-chat/0085-wizard-pastilla-con-pulso-sutil.md) | Wizard: la pastilla con un pulso de sombra sutil | vigente en el prototipo; sin aplicar en Figma | 2026-10-05 |

---

## Por número

| # | Decisión | Estado | Fecha |
|---|---|---|---|
| [0001](06-proceso-y-fuentes/fuentes/0001-epica-2-reemplaza-epica-1.md) | La Épica 2 reemplaza a la Épica 1 | vigente | 2026-09-23 |
| [0002](06-proceso-y-fuentes/fuentes/0002-fuente-valida-epica-3.md) | De la Épica 3 manda la página *Actual UI* | vigente | 2026-09-23 |
| [0003](01-fundamentos/fechas/0003-formato-de-fecha.md) | Formato de fecha: 24 h sin sufijo | reemplazada por [0035](01-fundamentos/fechas/0035-formato-de-fecha-premade.md) | 2026-09-23 |
| [0004](04-organismos/atom-sidepanel-metricas/0004-errores-reemplaza-fallidos.md) | "Errores" reemplaza a "Fallidos" en métricas | vigente | 2026-09-23 |
| [0005](04-organismos/atom-sidepanel-metricas/0005-contador-en-metricas.md) | Contador `(N)` cuando hay más de un elemento | reemplazada por [0025](04-organismos/atom-sidepanel-metricas/0025-titulos-de-side-panels-de-metricas.md) | 2026-09-23 |
| [0006](04-organismos/atom-data-table/columnas-resultados/0006-columnas-campanas-estaticas.md) | Columnas de campañas estáticas: las 12 de la Épica 2 | reemplazada por [0026](04-organismos/atom-data-table/columnas-resultados/0026-fecha-de-envio-en-resultados.md) | 2026-09-23 |
| [0007](01-fundamentos/iconografia/0007-iconografia-activar-desactivar.md) | Iconografía de activar, desactivar y ver detalles | reemplazada por [0015](01-fundamentos/iconografia/0015-iconos-de-menus-de-acciones.md) | 2026-09-23 |
| [0008](04-organismos/atom-dialog/0008-centrado-de-modales.md) | Los modales se centran sobre el área de contenido | vigente | 2026-09-23 |
| [0009](03-moleculas/atom-search-input/0009-copy-del-buscador.md) | Copy del buscador: "Buscar \<entidad\> por nombre" | vigente | 2026-09-23 |
| [0010](03-moleculas/atom-filter/0010-orden-de-opciones.md) | Orden de opciones en filtros | vigente | 2026-09-23 |
| [0011](03-moleculas/atom-dropdown-menu/0011-descargar-json-se-mantiene.md) | "Descargar JSON" se mantiene aunque la épica no lo tenga | reemplazada por [0066](05-paginas/gestion-de-flujos/0066-descargar-flujo-y-detalles-del-flujo.md) | 2026-09-23 |
| [0012](03-moleculas/atom-dropdown-menu/0012-mensaje-entrante-editar-y-publicar.md) | Mensaje entrante conserva "Editar y publicar" | vigente | 2026-09-23 |
| [0013](06-proceso-y-fuentes/handoff/0013-reglas-sin-ui-no-se-llevan.md) | Las reglas sin representación visual no se llevan al handoff | vigente | 2026-09-23 |
| [0014](04-organismos/atom-sidepanel-metricas/0014-ejemplo-calidad-baja.md) | La calidad del panel de métricas se documenta con un ejemplo de «Calidad baja» | vigente | 2026-09-23 |
| [0015](01-fundamentos/iconografia/0015-iconos-de-menus-de-acciones.md) | Íconos de los menús de acciones | vigente | 2026-09-23 |
| [0016](05-paginas/resultados-de-campanas/0016-campanas-dinamicas-filtros-y-estados.md) | Campañas dinámicas: mismos filtros que estáticas y cuatro estados | reemplazada por [0022](05-paginas/resultados-de-campanas/0022-campanas-dinamicas-tres-estados.md) | 2026-09-23 |
| [0017](04-organismos/atom-data-table/0017-tablas-sticky-new.md) | Tablas con `❖ atom-table` · *Sticky New* | vigente | 2026-09-23 |
| [0018](03-moleculas/atom-filter/0018-listas-filtro-origen.md) | Listas: filtro nuevo «Origen» | vigente solo en «Handoff v2» ([0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md)) | 2026-09-23 |
| [0019](05-paginas/gestion-de-flujos/0019-gestion-canal-y-estado-de-flujo.md) | Gestión de flujos: Canal, «No conectado» y Estado de flujo | reemplazada por [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md) | 2026-09-23 |
| [0020](04-organismos/atom-data-table/columna-canal/0020-columna-canal-en-boton.md) | Columna Canal en variante botón | reemplazada por [0023](04-organismos/atom-data-table/columna-canal/0023-columna-canal-boton-y-tags.md) | 2026-09-23 |
| [0021](01-fundamentos/iconografia/0021-iconos-de-side-panels.md) | Íconos de los botones de los side panels de métricas | vigente | 2026-09-23 |
| [0022](05-paginas/resultados-de-campanas/0022-campanas-dinamicas-tres-estados.md) | Campañas dinámicas: mismos filtros que estáticas y tres estados | reemplazada por [0027](05-paginas/resultados-de-campanas/0027-dinamicas-misma-tabla-que-estaticas.md) | 2026-09-24 |
| [0023](04-organismos/atom-data-table/columna-canal/0023-columna-canal-boton-y-tags.md) | Columna Canal: botón y tags de conexión | reemplazada por [0034](04-organismos/atom-data-table/columna-canal/0034-columna-canal-tabla-de-referencia.md) | 2026-09-24 |
| [0024](02-atomos/atom-button/0024-botones-en-loading.md) | Botones en loading: gerundio y spinner | vigente | 2026-09-24 |
| [0025](04-organismos/atom-sidepanel-metricas/0025-titulos-de-side-panels-de-metricas.md) | Títulos de side panels de métricas: tipo + nombre completo, sin contador | reemplazada por [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md) | 2026-09-24 |
| [0026](04-organismos/atom-data-table/columnas-resultados/0026-fecha-de-envio-en-resultados.md) | Columnas de Resultados: las 12 de la Épica 2, con «Fecha de envío» | reemplazada por [0033](04-organismos/atom-data-table/columnas-resultados/0033-fecha-de-creacion-en-dinamicas.md) | 2026-09-24 |
| [0027](05-paginas/resultados-de-campanas/0027-dinamicas-misma-tabla-que-estaticas.md) | Campañas dinámicas: misma tabla que estáticas, con sus filtros y tres estados | reemplazada por [0033](04-organismos/atom-data-table/columnas-resultados/0033-fecha-de-creacion-en-dinamicas.md) | 2026-09-24 |
| [0028](03-moleculas/atom-dropdown-menu/0028-mapa-de-menus-de-gestion.md) | Menús de fila de Gestión: mapa por disparador y estado | vigente | 2026-09-24 |
| [0029](04-organismos/atom-data-table/columnas-listas/0029-listas-iconos-y-nombre-de-fechas.md) | Listas: «F. Actualización» y los íconos de las fechas | vigente | 2026-09-24 |
| [0030](04-organismos/atom-data-table/columnas-listas/0030-listas-tabla-completa.md) | Listas: la tabla completa, con Origen, es `02.1 · 07` | vigente | 2026-09-24 |
| [0031](04-organismos/atom-data-table/0031-historial-tablas-sticky-new.md) | Historial: tablas con `❖ atom-data-table` · *Sticky New* | vigente | 2026-09-24 |
| [0032](04-organismos/atom-data-table/columnas-listas/0032-listas-origen-en-todas-las-tablas.md) | Listas: Origen en todas las tablas, igual que `02.1 · 07` | vigente solo en «Handoff v2» ([0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md)) | 2026-09-24 |
| [0033](04-organismos/atom-data-table/columnas-resultados/0033-fecha-de-creacion-en-dinamicas.md) | Resultados: «Fecha de envío» en estáticas, «F. Creación» en dinámicas | reemplazada por [0036](04-organismos/atom-data-table/columnas-resultados/0036-no-entregados-visible.md) | 2026-09-24 |
| [0034](04-organismos/atom-data-table/columna-canal/0034-columna-canal-tabla-de-referencia.md) | Columna Canal: la tabla de referencia de diseño | reemplazada por [0037](04-organismos/atom-data-table/columna-canal/0037-columna-canal-caso-edge-con-detalle.md) | 2026-09-24 |
| [0035](01-fundamentos/fechas/0035-formato-de-fecha-premade.md) | Formato de fecha «DD Mmm AA HH:mm», con las columnas premade | vigente | 2026-09-24 |
| [0036](04-organismos/atom-data-table/columnas-resultados/0036-no-entregados-visible.md) | Resultados: No entregados visible, al lado de Fallidos | reemplazada por [0063](05-paginas/metricas/0063-metricas-de-resultados.md) | 2026-09-24 |
| [0037](04-organismos/atom-data-table/columna-canal/0037-columna-canal-caso-edge-con-detalle.md) | Columna Canal: el caso edge «No conectado» abre un detalle | reemplazada por [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) | 2026-09-24 |
| [0038](05-paginas/gestion-de-flujos/0038-gestion-vista-por-defecto-sin-inactivos.md) | Gestión de flujos: la vista por defecto no muestra flujos inactivos | vigente | 2026-09-24 |
| [0039](03-moleculas/atom-filter/0039-filtro-canal-conectado-con-descripcion.md) | Filtro «Canal conectado»: con descripción | vigente | 2026-09-24 |
| [0040](05-paginas/gestion-de-flujos/0040-alertas-03-6-eliminadas.md) | Gestión de flujos: se eliminan las alertas de 03.6 | vigente | 2026-09-24 |
| [0041](04-organismos/atom-sidepanel-metricas/0041-side-panels-de-metricas-con-overlay.md) | Side panels de métricas: con overlay | vigente | 2026-09-24 |
| [0042](03-moleculas/atom-dropdown-menu/0042-acciones-no-disponibles-y-descargar-errores.md) | Menús de Resultados: acciones no disponibles en Disabled y «Descargar errores» según Fallidos | reemplazada por [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) | 2026-09-24 |
| [0043](04-organismos/atom-dialog/0043-copy-de-detener-campana.md) | Detener campaña: las conversaciones vuelven al «flujo de Mensajes entrantes» | reemplazada por [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md) | 2026-09-24 |
| [0044](04-organismos/atom-sidepanel-metricas/0044-tooltip-codigo-de-error.md) | Side panel de métricas: tooltip con el código de error | vigente | 2026-09-24 |
| [0045](06-proceso-y-fuentes/handoff/0045-handoff-orden-de-la-grilla.md) | Handoff: la numeración sigue el orden de la grilla | vigente | 2026-09-24 |
| [0046](03-moleculas/atom-dropdown-menu/0046-gestion-acciones-no-disponibles-en-disabled.md) | Menús de Gestión de flujos: las acciones no disponibles se muestran en Disabled | reemplazada por [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) | 2026-09-25 |
| [0047](04-organismos/atom-dialog/0047-detener-campana-flujo-de-mensaje-entrante.md) | Detener campaña: las conversaciones vuelven al «flujo de Mensaje entrante» | vigente | 2026-09-25 |
| [0048](05-paginas/gestion-de-flujos/0048-gestion-filtro-estado.md) | Gestión de flujos: Canal, «No conectado» y filtro «Estado» con `circle-dot` | vigente | 2026-09-25 |
| [0049](03-moleculas/atom-filter/0049-listas-orden-de-filtros.md) | Listas: orden de las categorías de filtro | vigente solo en «Handoff v2» ([0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md)) | 2026-09-25 |
| [0050](01-fundamentos/fechas/0050-fechas-sin-relativas.md) | Todas las fechas siguen el formato «DD Mmm AA HH:mm», también en textos corridos | vigente | 2026-09-25 |
| [0051](01-fundamentos/iconografia/0051-detener-con-stop-circle.md) | Detener: ícono `stop-circle` en todas las acciones | vigente | 2026-09-25 |
| [0052](03-moleculas/atom-snackbar/0052-snackbars-copy-y-cierre.md) | Snackbars: copy estándar y cierre según el tipo | vigente; el punto de nombres, reemplazado por la [0061](03-moleculas/atom-snackbar/0061-snackbars-sin-nombre.md) | 2026-09-26 |
| [0053](03-moleculas/atom-dropdown-menu/0053-acciones-no-disponibles-se-ocultan.md) | Menús de acciones: las acciones no disponibles se ocultan | vigente | 2026-09-26 |
| [0054](05-paginas/resultados-de-campanas/0054-dinamicas-con-error-detener-y-duplicar.md) | Campañas dinámicas: estado «Con error» y reglas de Detener y Duplicar | vigente | 2026-09-26 |
| [0055](03-moleculas/atom-search-input/0055-busqueda-deshabilita-filtros.md) | Resultados: al buscar se deshabilitan los filtros | vigente | 2026-09-26 |
| [0056](06-proceso-y-fuentes/handoff/0056-handoff-v2.md) | Campañas: page «Handoff v2» con lo nuevo; la page «Campañas» queda como producción | vigente; la [0058](04-organismos/atom-sidepanel-metricas/0058-automatizaciones-dos-versiones-del-panel.md) lleva el panel a Automatizaciones; la [0062](04-organismos/atom-sidepanel-metricas/0062-panel-v1-solo-el-panel-de-origen.md) acota «tal como está» al panel; la [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) cambia el contenido del panel v1; la [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) lleva el panel a su archivo | 2026-09-26 |
| [0057](04-organismos/atom-sidepanel-metricas/0057-panel-de-metricas-v2.md) | Panel de métricas (Handoff v2): cinco cambios | vigente, salvo el punto 5 ([0060](04-organismos/atom-sidepanel-metricas/0060-panel-v2-icono-de-informacion-arriba-a-la-derecha.md)) | 2026-09-26 |
| [0058](04-organismos/atom-sidepanel-metricas/0058-automatizaciones-dos-versiones-del-panel.md) | Automatizaciones: el panel de métricas en las mismas dos versiones que Campañas | vigente; la [0062](04-organismos/atom-sidepanel-metricas/0062-panel-v1-solo-el-panel-de-origen.md) acota «tal como está» al panel; la [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) cambia el contenido del panel v1; la [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) lleva el panel a su archivo | 2026-09-26 |
| [0059](03-moleculas/atom-snackbar/0059-snackbars-duracion-3-y-5-s.md) | Snackbars: duración de 3 s o 5 s, sin excepciones de 8 s | vigente | 2026-09-26 |
| [0060](04-organismos/atom-sidepanel-metricas/0060-panel-v2-icono-de-informacion-arriba-a-la-derecha.md) | Panel de métricas (Handoff v2): ícono de información arriba a la derecha | vigente | 2026-09-26 |
| [0061](03-moleculas/atom-snackbar/0061-snackbars-sin-nombre.md) | Snackbars sin el nombre de la campaña, el flujo o la lista | vigente | 2026-09-28 |
| [0062](04-organismos/atom-sidepanel-metricas/0062-panel-v1-solo-el-panel-de-origen.md) | Panel de métricas v1: del archivo de origen solo queda el panel | vigente; la [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) cambia el contenido del panel; la [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) lleva el panel a su archivo | 2026-09-28 |
| [0063](05-paginas/metricas/0063-metricas-de-resultados.md) | Resultados: métricas Clientes · Enviados · Errores · Entregados · Leídos · Respondidos, con tooltips | vigente; los colores, reemplazados por [0082](05-paginas/metricas/0082-colores-de-metricas-en-resultados.md) | 2026-09-28 |
| [0064](05-paginas/metricas/0064-valores-de-resultados-coherentes.md) | Resultados: los valores de las métricas cumplen su relación | vigente | 2026-09-28 |
| [0065](05-paginas/metricas/0065-panel-v1-cuatro-metricas-y-errores-meta.md) | Panel de métricas v1: cuatro métricas y solo errores de Meta | vigente; la [0069](05-paginas/metricas/0069-panel-sin-reporte-de-errores-e-iconos.md) cambia los botones y el ícono de Enviados | 2026-09-28 |
| [0066](05-paginas/gestion-de-flujos/0066-descargar-flujo-y-detalles-del-flujo.md) | Gestión de flujos: «Descargar flujo» y modal «Detalles del flujo» | vigente | 2026-09-28 |
| [0067](05-paginas/metricas/0067-metricas-de-plantilla-en-todas-las-superficies.md) | «Métricas de plantilla» en todas las superficies | vigente | 2026-09-28 |
| [0068](06-proceso-y-fuentes/handoff/0068-panel-de-metricas-en-su-archivo.md) | El panel de métricas vive en su archivo; los handoffs llevan solo la apertura | vigente; dónde se entrega el panel y qué llevan los handoffs, reemplazado por [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) | 2026-09-28 |
| [0069](05-paginas/metricas/0069-panel-sin-reporte-de-errores-e-iconos.md) | Panel de métricas: sin «Reporte de errores» e íconos de las cards | vigente | 2026-09-28 |
| [0070](05-paginas/historial-de-conversaciones/0070-historial-nombre-del-cliente-y-busqueda.md) | Historial: «Nombre del cliente», búsqueda por nombre o teléfono y Telegram | vigente | 2026-09-28 |
| [0071](05-paginas/gestion-de-flujos/0071-editar-el-nombre-en-detalles-del-flujo.md) | «Detalles del flujo»: el nombre se edita como los campos del preview channel | vigente; el pendiente de cerrar el modal, en la [0076](05-paginas/gestion-de-flujos/0076-cerrar-detalles-con-el-nombre-en-edicion.md) | 2026-09-28 |
| [0072](04-organismos/atom-data-table/0072-numero-copiable-en-tablas.md) | Tablas: un número o una cuenta que se copia va como texto, con copiar en hover | vigente; Historial · Canal, reemplazado por [0073](05-paginas/historial-de-conversaciones/0073-historial-canal-con-menu-y-telefono-con-copiar.md) | 2026-09-28 |
| [0073](05-paginas/historial-de-conversaciones/0073-historial-canal-con-menu-y-telefono-con-copiar.md) | Historial: Canal vuelve al ícono con menú; solo Teléfono usa el pattern de copiar | vigente | 2026-09-28 |
| [0074](06-proceso-y-fuentes/handoff/0074-estructura-del-handoff-como-conversaciones.md) | Handoff: la estructura del archivo de Conversaciones · Adopción DS 1.0 | vigente | 2026-09-28 |
| [0075](05-paginas/metricas/0075-panel-oficial-en-la-entrega.md) | El panel de métricas que se entrega: la grilla A, dentro de la entrega del archivo de métricas | vigente; la grilla, reemplazada por [0084](05-paginas/metricas/0084-cards-del-panel-en-2x2.md); las pantallas y el menú, por [0085](05-paginas/metricas/0085-entrega-de-metricas-alineada-al-frd.md) | 2026-09-28 |
| [0076](05-paginas/gestion-de-flujos/0076-cerrar-detalles-con-el-nombre-en-edicion.md) | «Detalles del flujo»: cerrar con el nombre en edición descarta el cambio | vigente; el campo vacío, en la [0078](05-paginas/gestion-de-flujos/0078-nombre-vacio-en-detalles-del-flujo.md) | 2026-09-28 |
| [0077](01-fundamentos/iconografia/0077-atom-icon-vigente-en-las-tablas.md) | Íconos: el `❖ atom-icon` vigente en las celdas de las tablas | vigente | 2026-09-28 |
| [0078](05-paginas/gestion-de-flujos/0078-nombre-vacio-en-detalles-del-flujo.md) | «Detalles del flujo»: con el nombre vacío, Enter muestra error y un clic fuera descarta | vigente | 2026-09-28 |
| [0079](06-proceso-y-fuentes/documentacion/0079-un-documento-por-submodulo.md) | Documentación: un documento por submódulo, como la de Bandeja | vigente | 2026-09-29 |
| [0080](04-organismos/atom-sidebar/0080-sidebar-nuevo-visible.md) | El sidebar nuevo (`❖ atom-sidebar-complete`) queda visible en los dos archivos | vigente | 2026-09-29 |
| [0081](04-organismos/atom-data-table/0081-empty-state-paginacion-no-data-y-centrado.md) | Tablas en empty state: paginación «no-data» y empty state centrado | vigente | 2026-09-29 |
| [0082](05-paginas/metricas/0082-colores-de-metricas-en-resultados.md) | Resultados: colores de las métricas en la tabla | vigente | 2026-09-29 |
| [0083](04-organismos/atom-data-table/0083-tags-de-las-columnas-en-m.md) | Tags de las columnas de tags en tamaño m | vigente para Campañas; la excepción de Gestión de flujos, reemplazada por 0089 | 2026-09-29 |
| [0084](05-paginas/metricas/0084-cards-del-panel-en-2x2.md) | Panel de métricas: las cuatro cards en 2 × 2 | vigente | 2026-09-29 |
| [0085](05-paginas/metricas/0085-entrega-de-metricas-alineada-al-frd.md) | La entrega de métricas por plantilla, alineada al FRD del 28-sep | vigente | 2026-09-29 |
| [0086](05-paginas/metricas/0086-panel-check-plantillas-y-anterior.md) | Panel de métricas: Enviados con check, «plantillas» en Errores Meta y tooltip «Anterior» | vigente | 2026-09-29 |
| [0087](05-paginas/metricas/0087-tooltips-de-las-cards-en-la-entrega.md) | Los tooltips de las cards, en la entrega de métricas | vigente | 2026-09-29 |
| [0088](05-paginas/metricas/0088-mismo-panel-campana-webhook-tipificacion-y-flujo-sin-plantillas.md) | Gestión de flujos: Campaña, Webhook y Tipificación abren el mismo panel; sin plantillas, solo el empty | vigente | 2026-09-29 |
| [0089](04-organismos/atom-data-table/0089-tags-de-estado-de-gestion-de-flujos-en-m.md) | Gestión de flujos: tags de la columna Estado en tamaño m | vigente | 2026-09-29 |
| [0090](04-organismos/atom-data-table/0090-toolbar-dentro-de-la-tabla-fuera-de-filtros.md) | Toolbar dentro de `atom-data-table`, salvo en los casos de filtros | vigente | 2026-09-29 |
| [0091](04-organismos/atom-data-table/0091-scroll-de-las-tablas-segun-resultados.md) | Scroll de las tablas según los resultados | vigente | 2026-09-29 |
| [0092](03-moleculas/atom-snackbar/0092-snackbars-en-atom-snackbars-stack.md) | Snackbars en `❖ atom-snackbars-stack`, abajo a la derecha | vigente | 2026-09-29 |
| [0093](04-organismos/atom-data-table/0093-paginadores-de-listas-segun-el-contexto.md) | Paginadores de Listas según el contexto | vigente | 2026-09-29 |
| [0094](05-paginas/etiquetas/0094-etiquetas-dos-propuestas-y-solo-lo-que-existe.md) | Etiquetas: dos propuestas (grilla y tabla) y solo los estados que existen | vigente | 2026-10-06 |
| [0095](04-organismos/atom-dialog/0095-dialogos-centrados-en-el-frame.md) | Diálogos centrados respecto al frame completo | vigente | 2026-10-06 |
| [0096](05-paginas/etiquetas/0096-tabla-de-etiquetas-main-con-icono-y-acciones-visibles.md) | Tabla de Etiquetas: Main (premade) con ícono y acciones visibles | reemplazada por [0111](05-paginas/etiquetas/0111-solo-atom-list-item.md); retomada como propuesta A en la [0117](05-paginas/etiquetas/0117-tres-propuestas-de-vista-para-decidir.md) | 2026-10-06 |
| [0097](05-paginas/etiquetas/0097-grilla-de-etiquetas-acciones-en-menu-de-la-card.md) | Grilla de Etiquetas: acciones en el menú de la card | reemplazada por [0111](05-paginas/etiquetas/0111-solo-atom-list-item.md) | 2026-10-06 |
| [0098](05-paginas/etiquetas/0098-dialogos-de-etiquetas-copy-y-validacion.md) | Diálogos de Etiquetas: copy normalizado y validación | vigente | 2026-10-06 |
| [0099](05-paginas/etiquetas/0099-errores-del-campo-segun-text-field-patterns.md) | Etiquetas: errores del campo según Text Field Patterns | vigente | 2026-10-06 |
| [0100](05-paginas/etiquetas/0100-editar-y-eliminar-segun-dialog-patterns.md) | Etiquetas: Editar y Eliminar según Dialog Patterns | vigente | 2026-10-06 |
| [0101](05-paginas/etiquetas/0101-snackbars-en-etiquetas.md) | Etiquetas: snackbars de éxito y error | vigente | 2026-10-06 |
| [0102](05-paginas/etiquetas/0102-error-cierra-el-dialogo.md) | Etiquetas: con error, el diálogo se cierra | vigente | 2026-10-06 |
| [0103](05-paginas/categorias/0103-categorias-handoff-desde-qa-y-solo-lo-que-existe.md) | Categorías: handoff desde QA y solo lo que existe | vigente | 2026-10-06 |
| [0104](05-paginas/categorias/0104-una-columna-asociada-a-con-un-tag.md) | Categorías: una columna «Asociada a» con un tag | vigente | 2026-10-06 |
| [0105](05-paginas/categorias/0105-crear-y-editar-segun-forms-patterns.md) | Categorías: Crear y Editar según Forms Patterns | vigente | 2026-10-06 |
| [0106](05-paginas/categorias/0106-snackbars-y-errores-de-categorias.md) | Categorías: snackbars de crear, editar e inactivar | vigente | 2026-10-06 |
| [0107](05-paginas/categorias/0107-propuesta-b-categoria-en-uso-bloqueada.md) | Categorías: propuesta de opciones en uso bloqueadas | reemplazada por [0114](05-paginas/categorias/0114-editar-opcion-en-uso-bloqueada-sin-conteo.md) y [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) | 2026-10-06 |
| [0108](05-paginas/categorias/0108-colores-por-tipo-filtros-y-propuesta-unica.md) | Categorías: color por tipo de asociación, un frame por filtro y una sola propuesta | vigente | 2026-10-06 |
| [0109](05-paginas/categorias/0109-filters-panel-segun-patterns.md) | Categorías: filters panel completo, según Filters panel patterns | vigente | 2026-10-06 |
| [0110](05-paginas/categorias/0110-inactivar-en-uso-con-dialogo-y-todos-los-casos.md) | Categorías: Inactivar en uso con aviso y todos los casos de uso | reemplazada por [0114](05-paginas/categorias/0114-editar-opcion-en-uso-bloqueada-sin-conteo.md) y [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) | 2026-10-06 |
| [0111](05-paginas/etiquetas/0111-solo-atom-list-item.md) | Etiquetas: la vista es solo `❖ atom-list-item` | vigente | 2026-10-08 |
| [0112](05-paginas/etiquetas/0112-grilla-fluida-de-list-items.md) | Etiquetas: grilla fluida de list items, de 240 a 320 px | vigente | 2026-10-08 |
| [0113](05-paginas/etiquetas/0113-buscador-buscar-etiquetas-por-nombre.md) | Etiquetas: buscador «Buscar etiquetas por nombre», con «...» solo en el placeholder | vigente | 2026-10-08 |
| [0114](05-paginas/categorias/0114-editar-opcion-en-uso-bloqueada-sin-conteo.md) | Categorías: Editar bloquea la opción en uso, sin conteo ni link | vigente | 2026-10-08 |
| [0115](05-paginas/categorias/0115-inactivar-en-uso-deshabilitado-con-tooltip.md) | Categorías: Inactivar en uso en Disabled con tooltip (excepción a la 0053) | vigente | 2026-10-08 |
| [0116](05-paginas/categorias/0116-asociada-a-info-success-neutral-y-datos-parejos.md) | Categorías: «Asociada a» en Info, Success y Neutral, con íconos y datos de ejemplo parejos | vigente | 2026-10-08 |
| [0117](05-paginas/etiquetas/0117-tres-propuestas-de-vista-para-decidir.md) | Etiquetas: tres propuestas de vista para decidir, sin tocar el handoff | propuesta | 2026-10-08 |
| [0118](05-paginas/stickers/0118-stickers-handoff-desde-qa-grilla-de-atom-card.md) | Stickers: handoff desde QA, grilla de `❖ atom-card` responsive | vigente | 2026-10-12 |
| [0119](05-paginas/stickers/0119-stickers-snackbars-y-errores-de-subida.md) | Stickers: snackbars y errores de subida | vigente | 2026-10-12 |
| [0120](05-paginas/stickers/0120-stickers-editar-en-dialog.md) | Stickers: Editar en un dialog | vigente · fila actual reemplazada por 0127 | 2026-10-12 |
| [0121](05-paginas/stickers/0121-stickers-eliminar-con-dialog-destructivo.md) | Stickers: Eliminar con dialog destructivo | propuesta | 2026-10-12 |
| [0122](05-paginas/stickers/0122-stickers-empty-states-y-carga.md) | Stickers: empty states con los textos del Web Library y carga con skeleton | vigente | 2026-10-12 |
| [0123](04-organismos/atom-card/0123-acciones-de-la-card-siempre-visibles.md) | `❖ atom-card`: las acciones van en un ⋮ siempre visible | vigente | 2026-10-12 |
| [0124](05-paginas/stickers/0124-stickers-imagenes-de-ejemplo.md) | Stickers: imágenes de ejemplo como stickers de negocio | reemplazada por 0128 | 2026-10-12 |
| [0125](05-paginas/stickers/0125-stickers-imagen-en-la-card.md) | Stickers: cómo se ajusta la imagen en la card | vigente · imagen en la card reemplazada por 0128 | 2026-10-12 |
| [0126](05-paginas/stickers/0126-stickers-cards-de-ancho-fijo.md) | Stickers: cards de ancho fijo; la última fila puede quedar incompleta | vigente | 2026-10-12 |
| [0127](05-paginas/stickers/0127-stickers-editar-solo-desde-el-menu.md) | Stickers: el nombre se edita solo desde el menú, en un dialog | vigente | 2026-10-12 |
| [0128](05-paginas/stickers/0128-stickers-imagenes-de-internet-como-relleno-de-la-card.md) | Stickers: imágenes de internet como relleno del ImageSlot de la card | vigente | 2026-10-12 |
| [0129](04-organismos/atom-data-table/0129-catalogos-columnas-segun-table-columns-patterns.md) | Catálogos: columnas según Table Columns Patterns, con las fechas premade | vigente | 2026-11-23 |
| [0130](05-paginas/crear-campana/0130-vista-previa-contenedor-inline.md) | Crear campaña: la vista previa es un contenedor de contenido inline, no un side panel | vigente | 2026-10-19 |
| [0131](05-paginas/crear-campana/0131-responsive-formulario-600-y-vista-previa-con-clamp.md) | Crear campaña: formulario de hasta 600 px y vista previa con clamp según el área | vigente | 2026-10-19 |
| [0132](05-paginas/crear-campana/0132-navegacion-de-plantillas-arriba-de-la-vista-previa.md) | Crear campaña: la navegación entre plantillas va arriba de la vista previa, fuera del chat | vigente | 2026-10-19 |
| [0133](02-atomos/atom-text-field/0133-contador-n-de-n-text-field-de-48-px.md) | El contador «n/N» es un text field de solo lectura de 48 px (`4xxl`) | vigente | 2026-10-19 |
| [0134](05-paginas/crear-campana/0134-hora-en-12-h-y-finalizacion-como-hoy.md) | Crear campaña: la hora sigue en 12 h y la finalización se cuenta como hoy | vigente | 2026-10-19 |
| [0135](05-paginas/crear-campana/0135-bloqueo-por-facturacion-con-dialogo-al-entrar.md) | Crear campaña: el bloqueo por facturación es un diálogo informativo al entrar | vigente | 2026-10-19 |
| [0136](05-paginas/crear-campana/0136-labels-placeholders-y-ayudas-de-los-selectores.md) | Crear campaña: labels, placeholders y ayudas de los selectores | vigente | 2026-10-19 |
| [0137](05-paginas/crear-campana/0137-reanudar-automaticamente-marcado-por-defecto.md) | Crear campaña: «Reanudar automáticamente…» viene marcado por defecto | vigente | 2026-10-19 |
| [0138](05-paginas/crear-campana/0138-boton-enviar-y-guardar.md) | Crear campaña: «Enviar» al crear y «Guardar» al editar | vigente · abierto el copy de carga | 2026-10-19 |
| [0139](05-paginas/crear-campana/0139-validaciones-al-enviar-solo-salir-sin-guardar.md) | Crear campaña: de las validaciones al enviar queda solo «Salir sin guardar» | vigente | 2026-10-19 |
| [0140](05-paginas/crear-campana/0140-errores-se-requiere-y-requerido-en-hora.md) | Crear campaña: errores «Se requiere…», salvo Hora y Minuto con «Requerido» | vigente | 2026-10-19 |
| [0141](05-paginas/crear-campana/0141-flujo-elegido-muestra-su-plantilla.md) | Crear campaña: con un flujo elegido, la vista previa muestra su plantilla | vigente | 2026-10-19 |
| [0142](05-paginas/flujos-no-conversacionales/0142-ubicacion-por-cliente-no-por-canal.md) | Flujos no conversacionales: cada flujo se ubica según si trabaja sobre un cliente, no según si tiene canal | vigente | 2026-12-07 |
| [0143](05-paginas/flujos-no-conversacionales/0143-pregunta-previa-al-crear-un-flujo-con-cliente.md) | Flujos no conversacionales: crear un flujo con cliente pregunta primero «¿Qué quieres que haga este flujo?» | vigente | 2026-12-07 |
| [0144](05-paginas/flujos-no-conversacionales/0144-nodo-de-inicio-como-produccion.md) | Flujos no conversacionales: el nodo de inicio de cada disparador es igual al de producción | vigente | 2026-12-07 |
| [0145](05-paginas/flujos-no-conversacionales/0145-paleta-con-candado-y-tooltip.md) | Flujos no conversacionales: la paleta bloquea con candado y tooltip lo que no aplica (excepción a la 0053) | propuesta, por validar | 2026-12-07 |
| [0146](05-paginas/flujos-no-conversacionales/0146-paletas-solo-con-componentes-reales.md) | Flujos no conversacionales: paletas solo con componentes reales, «Fin de flujo» y «cliente» | vigente | 2026-12-07 |

## Formato

```
# NNNN — Título

**Estado:** vigente | reemplazada por NNNN
**Fecha:** AAAA-MM-DD
**Alcance:** a qué archivos / módulos afecta
**Componente:** nivel y componente, como en «Por componente»

## Contexto        ← qué problema había
## Decisión        ← qué se decidió, en una frase
## Por qué         ← el razonamiento, incluidas las alternativas descartadas
## Consecuencias   ← qué hay que hacer o mantener por esta decisión
```
