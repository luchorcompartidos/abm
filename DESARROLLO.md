# DESARROLLO — ABM Registros

> Archivo para retomar el trabajo en un chat nuevo.
> Uso: *"Seguimos con ABM Registros. Leé `DESARROLLO.md` del repo luchorcompartidos/abm."*
> Mantenerlo corto (idealmente menos de 1 página). Lo viejo va resumido en "Historial".
> Si crece mucho (más de ~30 KB), pasar el detalle a un `DESARROLLO-TECNICO.md` y dejar acá solo el resumen.

---

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | ABM Registros |
| Repo | luchorcompartidos/abm |
| URL publicada | https://luchorcompartidos.github.io/abm/ |
| Tipo | Web HTML (un solo `index.html`, pensado para celular), instalable como app (PWA) |
| Estado | En uso |
| Última versión (Release) | v0.5.4 — 2026-12-06 |
| Se conecta con | Google Sheets (Apps Script como API de sincronización) y API pública de GitHub (versión y Changelog) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |

## 2. Etapa actual
**Etapa 1 — Mejoras de uso a pedido**
- Objetivo de la etapa: ir sumando funciones pedidas sobre la base ya en uso.
- Hecho hasta ahora: ABM con pestañas y sub-pestañas, sincronización, planillas, Agenda, operaciones masivas, mover registros y sub-pestañas, instalable como app (ver Historial).
- En curso: nada a medio hacer.

## 3. Próximos pasos
1. Esperar el próximo pedido de mejora.
2. Probar en el celular lo que no se pudo simular: arrastre con el dedo, botón Atrás de Android e instalación (⚙️ → Instalar la app).

## 4. Decisiones tomadas
- 2026-11-14 Datos locales (`localStorage`) + copia en una Google Sheet vía Apps Script — trabajar sin conexión y desde varios dispositivos.
- 2026-11-14 Sincronización por registro, gana la última modificación (`updatedAt`); las bajas se propagan como marca `deleted` — sumar los cambios de todos los dispositivos.
- 2026-11-14 La pestaña Backlog tiene id fijo `ent_backlog` — que no se duplique entre dispositivos.
- 2026-11-16 Botón Atrás: `CloseWatcher` si existe, si no entrada de historial creada con cada toque; cascada: cerrar ventana → cancelar selección → limpiar búsqueda → volver a la 1ra pestaña → "Atrás otra vez para salir" — Chrome Android ignora el historial agregado sin toque previo.
- 2026-11-16 Sub-pestañas en orden automático (más registros primero, luego A→Z); al arrastrar pasan a orden manual por pestaña (`subOrder`) — pedido del usuario.
- 2026-11-17 Operaciones masivas entre campos: destino vacío se aplica directo; con datos, solo Texto/Texto largo y revisión caso a caso; separador por defecto `\n| |\n`; valores nuevos en Lista se agregan a sus opciones; historial de las últimas 20 (`kind:'oplog'`, se sincroniza) con Deshacer que no pisa registros editados después.
- 2026-11-17 Agenda: campos de fecha por pestaña con prioridad (`agenda` en la pestaña; Backlog por defecto `fechaObjetivo`); entra con fecha ≤ hoy; excluye "Hecho" y "Descartado"; desestimar guarda `_agDesest {f: fecha, at}` en el registro y vuelve a entrar si cambia la fecha. Migración única (`meta.agMig1`): "Descartado" con fecha ≤ 2026-11-17 pasaron a Postergados/Desestimados.
- 2026-12-06 Instalable como PWA (no APK): `manifest.webmanifest` + íconos en `icons/` (192, 512 y 512 *maskable*, `apple-touch-icon`); el service worker guarda una copia inicial al instalarse y, sin conexión, abre `index.html`; botón ⚙️ → "Instalar la app" (usa `beforeinstallprompt`; si el navegador no lo ofrece, muestra los pasos de Chrome/Edge/Safari; se oculta si ya corre instalada) — pedido del usuario; misma URL y mismos datos que el navegador (en iPhone la app instalada guarda aparte).
- 2026-11-16 Mover/copiar sub-pestañas y mover registros entre pestañas: los campos se emparejan por clave o nombre; opcionalmente se agregan al destino los que faltan; los datos sin campo se conservan ocultos.

## 5. Pendientes / dudas abiertas
- [ ] Probar en el celular: arrastre de chips con el dedo, botón Atrás recién abierta la app e instalarla como app (y el botón Atrás dentro de la app instalada).
- [ ] En Postergados/Desestimados se prevén más acciones con selección múltiple (por ahora solo "Volver a Del día").
- [ ] El historial de operaciones masivas guarda todo en una celda de la Sheet (máx. ~50.000 caracteres): operaciones muy grandes podrían no sincronizarse.

## 6. Datos técnicos clave
- Archivos principales: `index.html` (toda la app: HTML, CSS y JS), `sw.js` (service worker, red primero, copia inicial para abrir sin conexión), `manifest.webmanifest` + `icons/` (instalación como app; los íconos se generaron con un script de Python/Pillow, color `#1f5f9e`), `apps-script/Codigo.gs` (API de sincronización que se pega en la Google Sheet).
- Modelo de datos (`localStorage` clave `abmRegistros.v1`): `items` con `kind` = `entity` (pestaña: nombre, orden, `subLabel`, `prefix`, `fields`, `subOrder`, `agenda`), `subtab`, `record` (`parentId` = sub-pestaña, `entityId` = pestaña, `d` = valores por clave de campo) y `oplog`. Todos con `id`, `updatedAt`, `deleted`, `dev`. `meta.dirty` = pendientes de subir.
- Sheet: hoja `_datos` (base de sincronización, no editar) + hojas `V · <pestaña>` de solo lectura que se regeneran en cada sincronización. La URL de la Web App y la clave opcional se cargan en ⚙️ de la app (no van en el repo).
- Export/import: `.xlsx` con una hoja por pestaña + `_estructura` (usa SheetJS desde CDN, necesita conexión la primera vez) y respaldo completo `.json`.
- Cómo se publica: push a `main` → GitHub Pages. Versión escrita en `<meta name="app-version">` (hay que subirla en cada Release).
- Cómo se prueba: `node --check` del script extraído y Playwright con `/usr/bin/google-chrome` (viewport de celular, simulando la API de GitHub con `page.route`). Instalable: servir local, registrar `sw.js` a mano (la app solo lo registra en https) y con contexto persistente (no incógnito) `Page.getInstallabilityErrors` por CDP debe dar `[]`.
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit; cambios que no tocan la app van sin release).

## 7. Historial (resumido)
- v0.1–v0.2 2026-11-14 — Base: ABM con pestañas y sub-pestañas, Backlog por App, sincronización con Google Sheets, export/import .xlsx y .json.
- v0.3–v0.3.2 2026-11-16 — Botón Atrás de Android (cascada + doble toque), versión en el encabezado con fecha y Changelog.
- v0.4 2026-11-16 — Mover o copiar sub-pestañas entre pestañas; orden automático, destacado, arrastrar y soltar, flechas y totales por pestaña.
- v0.4.1 2026-11-17 — Estándar de versiones (número en el HTML, aviso de versión nueva).
- v0.5.0 2026-11-17 — Copiar o mover datos entre campos en forma masiva, con revisión caso a caso e historial con Deshacer.
- v0.5.1 2026-11-17 — Agenda: Del día y vencidos, Postergados/Desestimados, selección múltiple.
- v0.5.2 2026-11-18 — Diálogo de versión: reconsulta GitHub y mensajes precisos.
- v0.5.3 2026-11-28 — Mover un registro a otra pestaña principal.
- v0.5.4 2026-12-06 — Instalable como app (PWA): manifest, íconos, abre sin conexión y ⚙️ → Instalar la app.

---
*Al cerrar cada sesión: actualizar secciones 1, 2, 3 y 7, y subir el archivo al repo.*
