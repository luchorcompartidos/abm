# DESARROLLO — ABM Registros

> Se carga solo en cada chat (lo importa `CLAUDE.md`). Corto, solo lo vigente. Historial: `CHANGELOG.md`.

---

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | ABM Registros |
| Repo | luchorcompartidos/abm |
| URL publicada | https://luchorcompartidos.github.io/abm/ |
| Tipo | Web HTML (un solo `index.html`, pensado para celular), instalable como app (PWA) |
| Estado | En uso |
| Última versión (Release) | v0.6.0 — 2026-12-12 |
| Se conecta con | Google Sheets (Apps Script como API de sincronización) y API pública de GitHub (versión y Changelog) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md; GUIA-TECNICA.md: Entorno de Claude para probar, Web instalable (PWA), Fechas "hoy" en JavaScript |

## 2. Etapa actual
**Etapa 1 — Mejoras de uso a pedido** (y v0.6.0: actualización según la plataforma, Etapa 4 del estándar de la caja de apps; cerrada, falta la prueba del usuario)
- Hecho en la v0.6.0: bloque de Versión nuevo de `plantilla/version-bloque.html` (reemplaza al que estaba dentro del script: aviso al abrir, al volver y cada 30 min; recarga sola una vez por versión en los primeros 8 s si llegó una copia vieja; texto propio de la app instalada) y `sw.js` de `plantilla/sw.js` (página y archivos propios primero de la red; copia solo sin conexión; se registra como `sw.js?v=<versión>`).
- En curso: nada a medio hacer.

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. Probar la v0.6.0 — listo cuando: con la app abierta (pestaña e instalada), al salir una Release nueva aparece el aviso; al abrirla después carga sola la última; sin conexión abre la copia guardada.
2. Esperar el próximo pedido de mejora.
3. Probar en el celular lo que no se pudo simular: arrastre con el dedo, botón Atrás de Android e instalación (⚙️ → Instalar la app).

## 4. Decisiones vigentes
- 2026-12-12 v0.6.0 Bloque de Versión de la plantilla (el botón del encabezado sigue con su estilo `.ver`) y `sw.js` de la plantilla (caché `abm-<versión>`; borra la vieja `abm-registros-v1`). Apps Script: es solo la API de sincronización (no sirve la página), así que la app nunca corre dentro de Apps Script; si algún día lo hiciera, el bloque ya pide «actualizá el script de Apps Script».
- 2026-11-14 Datos locales (`localStorage`) + copia en una Google Sheet vía Apps Script — trabajar sin conexión y desde varios dispositivos.
- 2026-11-14 Sincronización por registro, gana la última modificación (`updatedAt`); las bajas se propagan como marca `deleted` — sumar los cambios de todos los dispositivos.
- 2026-11-14 La pestaña Backlog tiene id fijo `ent_backlog` — que no se duplique entre dispositivos.
- 2026-11-16 Botón Atrás: `CloseWatcher` si existe, si no entrada de historial creada con cada toque; cascada: cerrar ventana → cancelar selección → limpiar búsqueda → volver a la 1ra pestaña → "Atrás otra vez para salir" — Chrome Android ignora el historial agregado sin toque previo.
- 2026-11-16 Sub-pestañas en orden automático (más registros primero, luego A→Z); al arrastrar pasan a orden manual por pestaña (`subOrder`) — pedido del usuario.
- 2026-11-17 Operaciones masivas entre campos: destino vacío se aplica directo; con datos, solo Texto/Texto largo y revisión caso a caso; separador por defecto `\n| |\n`; valores nuevos en Lista se agregan a sus opciones; historial de las últimas 20 (`kind:'oplog'`, se sincroniza) con Deshacer que no pisa registros editados después.
- 2026-11-17 Agenda: campos de fecha por pestaña con prioridad (`agenda` en la pestaña; Backlog por defecto `fechaObjetivo`); entra con fecha ≤ hoy; excluye "Hecho" y "Descartado"; desestimar guarda `_agDesest {f: fecha, at}` en el registro y vuelve a entrar si cambia la fecha. Migración única (`meta.agMig1`): "Descartado" con fecha ≤ 2026-11-17 pasaron a Postergados/Desestimados.
- 2026-12-06 Instalable como PWA (no APK): `manifest.webmanifest` + íconos en `icons/` (192, 512 y 512 *maskable*, `apple-touch-icon`); el service worker guarda una copia inicial al instalarse y, sin conexión, abre `index.html`; botón ⚙️ → "Instalar la app" (usa `beforeinstallprompt`; si el navegador no lo ofrece, muestra los pasos de Chrome/Edge/Safari; se oculta si ya corre instalada) — pedido del usuario; misma URL y mismos datos que el navegador (en iPhone la app instalada guarda aparte).
- 2026-11-16 Mover/copiar sub-pestañas y mover registros entre pestañas: los campos se emparejan por clave o nombre; opcionalmente se agregan al destino los que faltan; los datos sin campo se conservan ocultos.

## Dudas abiertas / bugs conocidos
- [ ] Probar en el celular: arrastre de chips con el dedo, botón Atrás recién abierta la app e instalarla como app (y el botón Atrás dentro de la app instalada).
- [ ] En Postergados/Desestimados se prevén más acciones con selección múltiple (por ahora solo "Volver a Del día").
- [ ] El historial de operaciones masivas guarda todo en una celda de la Sheet (máx. ~50.000 caracteres): operaciones muy grandes podrían no sincronizarse.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html` (toda la app: HTML, CSS y JS), `sw.js` (service worker de `plantilla/sw.js`: todo lo propio primero de la red, copia solo sin conexión; se registra con `?v=<versión>`), `manifest.webmanifest` + `icons/` (instalación como app; los íconos se generaron con un script de Python/Pillow, color `#1f5f9e`), `apps-script/Codigo.gs` (API de sincronización que se pega en la Google Sheet).
- Modelo de datos (`localStorage` clave `abmRegistros.v1`): `items` con `kind` = `entity` (pestaña: nombre, orden, `subLabel`, `prefix`, `fields`, `subOrder`, `agenda`), `subtab`, `record` (`parentId` = sub-pestaña, `entityId` = pestaña, `d` = valores por clave de campo) y `oplog`. Todos con `id`, `updatedAt`, `deleted`, `dev`. `meta.dirty` = pendientes de subir.
- Sheet: hoja `_datos` (base de sincronización, no editar) + hojas `V · <pestaña>` de solo lectura que se regeneran en cada sincronización. La URL de la Web App y la clave opcional se cargan en ⚙️ de la app (no van en el repo).
- Export/import: `.xlsx` con una hoja por pestaña + `_estructura` (usa SheetJS desde CDN, necesita conexión la primera vez) y respaldo completo `.json`.
- Cómo se publica: push a `main` → GitHub Pages. Versión escrita en `<meta name="app-version">` (hay que subirla en cada Release); bloque de Versión al final del `<body>` (entre `<!-- ===== Versión (estándar caja de apps)` y `<!-- ===== fin bloque Versión ===== -->`).
- Cómo se prueba: `node --check` del script extraído y Playwright con `/usr/bin/google-chrome` (viewport de celular, simulando la API de GitHub con `page.route`). Instalable: servir local, registrar `sw.js` a mano (la app solo lo registra en https) y con contexto persistente (no incógnito) `Page.getInstallabilityErrors` por CDP debe dar `[]`.
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit; cambios que no tocan la app van sin release).
