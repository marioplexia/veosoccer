# Propuesta de arquitectura — Plataforma de visibilidad de embarques (aguacate / limón, MICH → TX)

> Estado: **BORRADOR PARA APROBACIÓN**. No se ha escrito código de producto todavía.
> Nombre de trabajo: **"Carga Fría"** (placeholder, cámbialo cuando quieras).

---

## 0. Decisiones que necesito de ti antes de la fase (a)

1. **Repositorio.** Este repo (`veosoccer`) es otro producto (torneos de fútbol + transmisión en vivo). Recomiendo un **repositorio nuevo** para no mezclar migraciones, RLS ni despliegues. Alternativa: carpeta `apps/carga-fria` aquí (no recomendado).
2. **Proveedor de mapas.** Recomiendo **MapLibre GL + teselas de MapTiler** (sin lock-in, más barato). Mapbox también funciona (mismo código casi).
3. **Dónde corre el worker** (motor de eventos + envío de WhatsApp): recomiendo un **worker Node en Render** (ya lo usas) consumiendo una cola `pgmq` de Supabase. Alternativa: Edge Functions (Deno) + pg_cron.
4. **Limitación del link del chofer (importante, ver §5.3):** una página web **no puede rastrear en segundo plano de forma confiable en iPhone** (y en Android depende del navegador). El chofer tendrá que dejar la página abierta/pantalla encendida. Mitigamos, pero es un riesgo de producto que debes aceptar o cambiar (p. ej. adelantar la integración con GPS del transportista).

---

## 1. Arquitectura general

```
┌─────────────────────────── Navegador ───────────────────────────┐
│ Dashboard (RSC + client islands)   Link chofer (PWA ligera)      │
│  - Supabase Realtime (shipments)    - Geolocation + IndexedDB    │
└──────────┬───────────────────────────────────┬──────────────────┘
           │ Server Actions / RSC              │ POST /api/v1/pings (token firmado)
┌──────────▼───────────────────────────────────▼──────────────────┐
│ Next.js (App Router, Node runtime)                               │
│  features/* (dominio)  ·  Zod en todos los bordes  ·  pino logs  │
└──────────┬───────────────────────────────────────────────────────┘
           │ supabase-js (anon + JWT de usuario → RLS)
           │ service role SOLO en: ingesta de pings, worker, admin
┌──────────▼───────────────────────────────────────────────────────┐
│ Supabase                                                          │
│  Postgres + PostGIS + RLS · pgmq (colas) · pg_cron · Storage      │
│  Auth (+ MFA TOTP) · Realtime                                     │
└──────────┬───────────────────────────────────────────────────────┘
           │ pgmq.read()
┌──────────▼───────────────────────────────────────────────────────┐
│ Worker Node (Render)                                              │
│  - event-engine: geocercas, paradas, desvío, retraso, ETA         │
│  - notifier: outbox → WhatsApp Cloud API (adaptador)             │
│  - jobs periódicos: docs faltantes, expirar links, recalcular     │
│    estadísticas de tramos                                         │
└──────────────────────────────────────────────────────────────────┘
```

**Principios**

- **Lógica de negocio pura** en `src/core/` (sin React, sin Supabase): reglas del motor de eventos, cálculo de ETA, máquina de estados del embarque, checklist documental. Se prueba con Vitest y se reusa en Next y en el worker.
- **Postgres es la fuente de verdad y el guardián de permisos.** Toda lectura de usuario pasa por RLS. El `service_role` nunca llega al navegador y solo se usa en 3 lugares acotados.
- **Outbox para efectos externos** (WhatsApp): la transacción que crea un evento crea también la notificación pendiente; el worker la envía con idempotencia y reintentos. Nunca se manda WhatsApp desde un request de usuario.
- **Ubicación = dato sensible**: no hay `SELECT` directo a `location_pings` para usuarios; se lee mediante funciones RPC que registran en `audit_log`.

---

## 2. Modelo de datos (Postgres + PostGIS)

Convenciones: `uuid` PK (`gen_random_uuid()`), `timestamptz` siempre en UTC, `created_at/updated_at`, enums de Postgres, `snake_case` en inglés.

### 2.1 Tenancy y usuarios

```sql
create type org_kind as enum ('packer','exporter','importer','platform');
create type member_role as enum ('owner','admin','logistics','viewer');

organizations (id, name, kind org_kind, legal_name, tax_id, country char(2),
               timezone text default 'America/Mexico_City', billing_plan, is_active)

profiles      (id = auth.users.id, full_name, phone_e164, locale default 'es-MX',
               whatsapp_opt_in_at timestamptz)          -- opt-in exigido por Meta

memberships   (user_id, org_id, role member_role, unique(user_id, org_id))

platform_admins (user_id)                                -- tú; requiere aal2 (2FA)

org_relationships (packer_org_id, client_org_id, kind 'maquila'|'importer_of')
                                                          -- qué exportadores empaca una empacadora
```

Una persona puede pertenecer a varias organizaciones (p. ej. gerente de empacadora que también es exportador). La organización activa se elige en la UI.

### 2.2 Catálogos operativos

```sql
create type geofence_kind as enum ('packhouse','border_crossing','warehouse','checkpoint','rest_area');

geofences (id, org_id null = global, name, kind geofence_kind,
           area geography(Polygon,4326),               -- círculo se guarda como polígono (ST_Buffer)
           center geography(Point,4326), radius_m int null,
           timezone text)                               -- Pharr/McAllen → America/Chicago
  -- índice GIST en area. Cruces (Pharr, Colombia, Laredo…) son globales (org_id null).

carriers  (id, org_id, name, sct_permit, usdot_number, mc_number, contact_phone)
drivers   (id, org_id, carrier_id, full_name, phone_e164, license_no)  -- NO son usuarios
trucks    (id, org_id, carrier_id, plates_mx, plates_us, reefer_unit_id)

routes    (id, org_id, name, origin_geofence_id, border_geofence_id, destination_geofence_id,
           corridor geography(Polygon,4326) null,       -- buffer del recorrido histórico
           planned_path geography(LineString,4326) null)

route_segment_stats (route_id, segment 'origin_to_border'|'border_wait'|'crossing'|'border_to_destination',
                     sample_count, p50_minutes, p90_minutes, updated_at)
                                                         -- alimenta retrasos y ETA

shipment_templates (id, org_id, name, route_id, exporter_org_id, importer_org_id,
                    carrier_id, product 'avocado'|'lime', default_boxes, default_weight_kg,
                    target_temp_c numeric, temp_tolerance_c numeric,
                    required_document_types document_type[])
```

### 2.3 Embarques

```sql
create type shipment_status as enum
  ('draft','scheduled','loading','in_transit','at_border','crossed','delivered','cancelled');

shipments (
  id, reference text unique per packer,           -- folio legible "UPN-2612-0042"
  packer_org_id, exporter_org_id, importer_org_id, -- tres llaves de visibilidad
  template_id, route_id, carrier_id, driver_id, truck_id,
  plates_mx, plates_us, trailer_no, seal_no,       -- snapshot (no depende de catálogos)
  product, lot_code, boxes int, weight_kg numeric,
  target_temp_c, temp_tolerance_c,
  status shipment_status, eta timestamptz, eta_confidence 'high'|'medium'|'low',
  scheduled_departure_at, departed_at, border_arrived_at, crossed_at, delivered_at,
  -- denormalizado para dashboard/realtime (sin exponer historial):
  last_position geography(Point,4326), last_ping_at, last_speed_kmh,
  open_alerts_count int default 0,
  created_by, created_at, updated_at
)
```

### 2.4 Rastreo y eventos

```sql
create type ping_source as enum ('driver_link','gps_provider','manual');

location_pings (id bigint identity, shipment_id, position geography(Point,4326),
                accuracy_m, speed_kmh, heading, recorded_at, received_at, source ping_source,
                device_id text null, battery_pct null)
  -- PARTITION BY RANGE (recorded_at) mensual; índice (shipment_id, recorded_at desc)
  -- unique(shipment_id, recorded_at, source) → idempotencia de reintentos offline

sensor_readings (shipment_id, recorded_at, temperature_c, source)   -- listo, sin UI aún

create type shipment_event_type as enum ('LOADED','DEPARTED','AT_BORDER','CROSSED','RELEASED',
  'DELIVERED','STOPPED_OFF_ROUTE','OFF_ROUTE','DELAYED','TEMP_OUT_OF_RANGE','DOC_MISSING',
  'SIGNAL_LOST','ETA_CHANGED');

shipment_events (id, shipment_id, type, occurred_at, geofence_id null,
                 position geography(Point,4326) null, severity 'info'|'warning'|'critical',
                 payload jsonb, source 'engine'|'user'|'driver'|'system', created_by null,
                 dedupe_key text unique)     -- evita duplicar AT_BORDER si llegan pings tarde

alerts (id, shipment_id, event_id, type, severity, status 'open'|'acknowledged'|'resolved',
        acknowledged_by, acknowledged_at, resolved_at)

engine_state (shipment_id pk, inside_geofence_ids uuid[], stop_started_at, stop_position,
              last_processed_ping_id, off_route_since)   -- estado del detector, por embarque
```

### 2.5 Link del chofer

```sql
driver_links (id, shipment_id, token_hash bytea unique,   -- guardamos SOLO el hash
              phone_e164, created_by, created_at,
              expires_at,                                  -- min(entrega, salida + 96 h)
              revoked_at, first_used_at, last_used_at, last_ip inet, user_agent)
```

Token = 32 bytes aleatorios (base64url) en la URL `/c/<token>`. En BD solo `sha256(token)`. Un link → un embarque. Se revoca automáticamente al `DELIVERED` o `cancelled`. Regenerar link revoca el anterior.

### 2.6 Documentos

```sql
create type document_type as enum ('commercial_invoice','packing_list','carta_porte',
  'phytosanitary_certificate','usda_inspection','pedimento','cla_labor_certificate','other');
create type document_status as enum ('pending','uploaded','validated','rejected');

shipment_documents (id, shipment_id, type, status, required bool,
                    storage_path text null, file_name, mime_type, size_bytes, sha256,
                    uploaded_by, uploaded_at, validated_by, validated_at, rejection_reason,
                    due_before shipment_event_type default 'DEPARTED')
```

Storage: bucket privado `shipment-documents`, ruta `{packer_org_id}/{shipment_id}/{document_id}/{file}`. Políticas de Storage reutilizan `can_view_shipment()`. Descarga solo por URL firmada de 60 s.

### 2.7 Notificaciones

```sql
alert_rules (id, org_id, event_type, enabled, channel 'whatsapp'|'email'|'in_app',
             recipients jsonb,        -- roles y/o contactos ({"roles":["owner"],"phones":[...]})
             threshold jsonb,         -- {"stop_minutes":20} {"delay_minutes":45}
             quiet_hours jsonb null)

notification_contacts (id, org_id, name, phone_e164, locale, opt_in_at, is_active)

notifications (id, org_id, shipment_id, event_id, channel, recipient, template_name,
               template_params jsonb, locale, status 'pending'|'sending'|'sent'|'delivered'|'read'|'failed',
               provider, provider_message_id, attempts, next_attempt_at, last_error,
               idempotency_key unique, created_at, sent_at)      -- outbox
```

### 2.8 Facturación y auditoría

```sql
billable_trips (id, org_id = packer, shipment_id unique, billed_on date, unit_price_cents,
                currency 'USD'|'MXN', invoice_id null)   -- se crea al DEPARTED (configurable)
invoices (id, org_id, period_start, period_end, total_cents, currency, status, external_ref)

audit_log (id bigint, occurred_at, actor_user_id null, actor_kind 'user'|'driver_link'|'system'|'admin',
           org_id null, action text,      -- 'location.view_track','location.view_fleet',
                                          -- 'document.download','shipment.update','driver_link.create'
           entity_type, entity_id, ip inet, user_agent, metadata jsonb)
  -- append-only: sin UPDATE/DELETE para nadie (ni service_role vía trigger que lo bloquea)
```

---

## 3. Seguridad y RLS

### 3.1 Funciones auxiliares (`security definer`, `stable`, en esquema `private`)

```sql
private.user_org_ids()                -- orgs del usuario actual
private.can_view_shipment(sid uuid)   -- true si alguna de sus orgs es packer/exporter/importer del embarque
private.can_edit_shipment(sid uuid)   -- packer (owner/admin/logistics) o exporter (owner/admin/logistics)
private.is_platform_admin()           -- platform_admins + auth.jwt()->>'aal' = 'aal2'
```

### 3.2 Matriz de visibilidad

| Tabla | Empacadora | Exportador (maquila) | Importador | Chofer |
|---|---|---|---|---|
| shipments | `packer_org_id` ∈ mis orgs | `exporter_org_id` ∈ mis orgs | `importer_org_id` ∈ mis orgs, **vía vista `importer_shipments`** (sin datos de chofer/costos) | — |
| location_pings | sin SELECT directo; RPC `get_shipment_track()` audita | igual | igual (solo embarques en camino o entregados < 7 días) | INSERT solo vía `/api/v1/pings` con token |
| shipment_events / alerts | si `can_view_shipment` | igual | eventos públicos para importador (sin `STOPPED_OFF_ROUTE` detallado si así lo decides) | — |
| shipment_documents | si `can_view_shipment` | igual | solo tipos marcados `share_with_importer` | — |
| geofences, templates, routes, carriers, drivers | su org | su org | — | — |
| audit_log | solo lectura de su org (owner/admin) | igual | — | — |

- RLS **habilitado y forzado** en todas las tablas; la migración final incluye un test que falla si alguna tabla de `public` no tiene RLS.
- Tests de RLS con **pgTAP** (`supabase test db`): usuario de empacadora A no ve B; exportador X no ve embarques maquilados de Y; importador no ve otros importadores; anónimo no ve nada.
- **2FA**: MFA TOTP de Supabase. Roles `owner/admin` y `platform_admins` exigen `aal2` (middleware + chequeo en RLS para acciones de admin).
- **Realtime**: el dashboard se suscribe a cambios de `shipments` (respetan RLS), **no** a `location_pings`. El historial de ruta solo se obtiene vía RPC auditada.
- **Rate limit** del endpoint de pings por token (máx. 1 cada 10 s) y validación de coordenadas (descarta saltos imposibles > 200 km/h).
- Secretos solo en variables de entorno; `SUPABASE_SERVICE_ROLE_KEY`, `WHATSAPP_TOKEN`, `DRIVER_LINK_PEPPER` nunca con prefijo `NEXT_PUBLIC_`.
- Cabeceras: CSP estricta, `Referrer-Policy: no-referrer` en `/c/*` (para que el token no se filtre), `X-Robots-Tag: noindex`.

---

## 4. Motor de eventos (fase d)

Flujo: `INSERT location_pings` → trigger actualiza `shipments.last_*` y hace `pgmq.send('pings', {shipment_id})` → worker agrupa por embarque y procesa en orden.

Detectores (funciones puras en `src/core/engine`, entrada = estado + pings nuevos + contexto, salida = eventos + nuevo estado):

| Detector | Regla (umbral configurable por `alert_rules`) |
|---|---|
| Geocercas | entrada/salida con histéresis (2 pings consecutivos dentro/fuera) → `DEPARTED` (sale de empacadora), `AT_BORDER`, `CROSSED` (entra a lado US), `DELIVERED` (entra a bodega + permanece 10 min) |
| Parada sospechosa | velocidad < 5 km/h por > 20 min fuera de geocercas conocidas → `STOPPED_OFF_ROUTE` (crítica) |
| Desvío | punto fuera de `routes.corridor` (buffer 3 km del recorrido histórico) por > 2 pings → `OFF_ROUTE` |
| Retraso | tiempo en tramo > p90 de `route_segment_stats` → `DELAYED`; recalcula ETA |
| Sin señal | sin pings por > 15 min en ruta → `SIGNAL_LOST` (aviso al operador, no al dueño) |
| Temperatura | `sensor_readings` fuera de `target ± tolerance` → `TEMP_OUT_OF_RANGE` (listo, sin fuente aún) |
| Docs | job cada 15 min: documento requerido `pending` y el embarque está a < 2 h de su `due_before` → `DOC_MISSING` |

ETA = ahora + duración p50 restante del tramo actual + espera p50 en frontera (si aún no cruza), ajustado por velocidad media reciente. Los tiempos se muestran en `America/Mexico_City` para la empacadora y en `America/Chicago` para el importador (México ya no tiene horario de verano y Texas sí: la diferencia cambia entre 0 y 1 h según la temporada, y `date-fns-tz` lo maneja).

`route_segment_stats` y `routes.corridor` se recalculan cada noche a partir de embarques entregados (en el seed arrancan con datos sintéticos).

---

## 5. Módulos funcionales

### 5.1 Alta rápida
Elegir plantilla → solo pedir **chofer/teléfono, placas, cajas/peso, lote** (los demás vienen prellenados) → crear → se genera el link y se envía por WhatsApp al chofer (o se copia). Meta: < 30 s.

### 5.2 Dashboard
- Escritorio: mapa a la izquierda (pins cuadrados por estatus, clustering), panel derecho con KPIs del día + lista filtrable (estatus, importador, exportador, búsqueda por folio/placas).
- Celular: KPIs arriba, lista primero, mapa como pestaña. Cada tarjeta abre el detalle.
- Tiempo real vía Supabase Realtime sobre `shipments` y `alerts`.

### 5.3 Link del chofer (`/c/[token]`)
- Página mínima (< 50 KB JS), sin login, en español, botones grandes.
- `navigator.geolocation.watchPosition` + envío cada 30–60 s (adaptativo: más seguido cerca de geocercas).
- **Cola local en IndexedDB** con reintentos exponenciales; envía en lote al recuperar señal (los pings llevan `recorded_at` del dispositivo → idempotentes).
- Screen Wake Lock para que no se apague la pantalla; aviso visible si se pierde el permiso.
- Botones de acción del chofer: "Cargado", "En fila de cruce", "Entregado" (eventos manuales, `source = driver`).
- **Riesgo**: iOS Safari pausa la geolocalización si la página pasa a segundo plano. El motor emite `SIGNAL_LOST` para que el operador llame. Solución de fondo: integración GPS del transportista (interfaz `LocationProvider` lista en el MVP).

### 5.4 Detalle del embarque
Encabezado editorial (folio + ruta), stepper de tramos (Empacadora → Frontera → Cruce → Bodega), mapa con recorrido, línea de tiempo de eventos, ETA, checklist documental, alertas, y botón "Exportar PDF".

### 5.5 WhatsApp
- Interfaz `MessagingProvider { sendTemplate(), parseWebhook() }`, implementación `MetaWhatsAppProvider` (Cloud API Graph v2x) y `ConsoleProvider` para desarrollo/tests.
- Plantillas categoría *utility* en `es_MX` (y `en_US` para importadores): `shipment_departed`, `shipment_at_border`, `shipment_crossed`, `shipment_delivered`, `shipment_suspicious_stop`, `shipment_delayed`, `shipment_document_missing`, `driver_tracking_link`. Textos en `src/features/notifications/templates.ts` para someterlos a aprobación de Meta.
- Webhook `/api/webhooks/whatsapp` (verifica firma `X-Hub-Signature-256`) actualiza estado entregado/leído.
- Los mensajes **no incluyen coordenadas**; llevan link a la app (requiere login).

### 5.6 Documentos
Checklist generado desde la plantilla; subir arrastrando o con cámara del celular; estados pendiente → cargado → validado/rechazado; vista previa PDF/imagen; descarga con URL firmada y registro en audit_log.

### 5.7 Importador
Mismo shell, navegación reducida: "En camino", "Entregados", detalle de solo lectura, documentos compartidos. Inglés disponible (next-intl).

### 5.8 Reporte PDF
`@react-pdf/renderer` en route handler: datos del embarque, mapa estático del recorrido, línea de tiempo con horas en ambas zonas, estado documental, alertas y su resolución, hash del reporte para integridad (útil para aseguradora).

### 5.9 Admin (tú)
`/admin`: organizaciones, usuarios/membresías, viajes facturables por mes, exportar CSV, impersonar en solo-lectura (auditado). Requiere `platform_admins` + 2FA.

---

## 6. Estructura de carpetas

```
.
├─ src/
│  ├─ app/
│  │  ├─ (auth)/login, mfa, invitacion/[token]
│  │  ├─ (app)/[orgSlug]/
│  │  │   ├─ page.tsx                     # dashboard
│  │  │   ├─ embarques/nuevo/page.tsx
│  │  │   ├─ embarques/[id]/page.tsx
│  │  │   ├─ embarques/[id]/reporte/route.ts  # PDF
│  │  │   ├─ plantillas/, geocercas/, alertas/, choferes/, configuracion/
│  │  ├─ (importer)/[orgSlug]/envios/...
│  │  ├─ admin/...
│  │  ├─ c/[token]/page.tsx               # link chofer (layout propio, sin shell)
│  │  └─ api/
│  │     ├─ v1/pings/route.ts             # ingesta del chofer
│  │     ├─ v1/gps/[provider]/route.ts    # stub para proveedores GPS
│  │     └─ webhooks/whatsapp/route.ts
│  ├─ core/                    # lógica pura, sin dependencias de framework
│  │  ├─ engine/  (geofence.ts, stops.ts, off-route.ts, delay.ts, eta.ts, index.ts)
│  │  ├─ shipment-state.ts     # máquina de estados y transiciones válidas
│  │  ├─ documents.ts          # checklist y reglas de vencimiento
│  │  └─ time.ts               # zonas horarias MX / CT
│  ├─ features/                # por dominio: server (queries/actions) + ui + schemas
│  │  ├─ auth/  orgs/  shipments/  tracking/  driver-link/  geofences/
│  │  ├─ events/  alerts/  notifications/  documents/  reports/  billing/  audit/
│  │  └─ <feature>/{schemas.ts, queries.ts, actions.ts, components/, *.test.ts}
│  ├─ components/ui/           # shadcn/ui personalizado al sistema visual
│  ├─ components/map/          # MapLibre: FleetMap, TrackMap, StatusPin, clusters
│  ├─ lib/ (supabase/{server,client,admin}.ts, logger.ts, env.ts (Zod), errors.ts)
│  ├─ i18n/ (es-MX.json, en-US.json, config.ts)
│  └─ types/database.ts        # generado: supabase gen types
├─ worker/
│  ├─ index.ts                 # loop pgmq + jobs
│  ├─ process-pings.ts  dispatch-notifications.ts  jobs/
├─ supabase/
│  ├─ migrations/ 0001_extensions … 00NN_*.sql
│  ├─ tests/ *.test.sql        # pgTAP RLS
│  ├─ seed.sql                 # 3 empacadoras, 2 importadores, 20 embarques
│  └─ config.toml
├─ e2e/ (Playwright: login, alta rápida, link chofer, detalle, importador)
├─ docs/ (arquitectura, runbook, plantillas de WhatsApp)
└─ README.md
```

---

## 7. Sistema visual (a partir de tus referencias)

Tomo el **lenguaje visual** de las capturas — no el logo, nombre ni assets de esa marca.

| Elemento | Decisión |
|---|---|
| Títulos | Serif editorial (**Newsreader** o **Source Serif 4**), tamaño grande, peso regular: "Seguimiento de embarque", "Estado", "Reporte" |
| UI / cuerpo | Sans grotesca legible (**Figtree** / **Inter**), 14 px base en escritorio, 16 px en celular |
| Etiquetas meta | **Mono en mayúsculas con tracking amplio** (Geist Mono / JetBrains Mono): `MIS EMBARQUES / TERRESTRE`, `RUTA`, `EL RIESGO` |
| Superficies | Fondo blanco; tarjetas gris cálido `#F2F1EE`; bordes 1 px; **esquinas rectas** (radio 0–2 px) |
| Acento | Verde menta `#8EF0A0` para "activo/actual" (punto actual del stepper, tag "RESUELTO", subrayado de links) |
| CTA primario | Taupe `#B08A75` con texto blanco ("Nuevo embarque") |
| Secundario | Gris azulado `#A9C1CC` (botones secundarios, puntos del mapa) |
| Iconografía | lucide-react + marcadores **cuadrados** estilo pixel; checks dentro de cuadrados en la línea de tiempo |
| Stepper | `■──■──■──✓──□` horizontal para tramos del embarque |
| Mapas | Mapa base gris muy claro y desaturado; en vista resumen/celular, mapa de **puntos tipo matriz** (Michoacán → Pharr) con ruta punteada y etiquetas mono en recuadro (`URUAPAN (UPN)` → `PHARR (PHR)`) |
| Bloques KPI | Tarjetas grises con número en serif grande y etiqueta mono abajo (como "1 a 2 días / TRÁNSITO AÉREO ESTIMADO") |

**Colores de estatus** (siempre acompañados de ícono + texto, nunca solo color; contraste AA verificado en claro y oscuro):

| Estatus | Claro | Pin |
|---|---|---|
| En ruta | gris azulado `#5F8796` | cuadrado relleno |
| En frontera | taupe `#9A7258` | cuadrado con borde doble |
| Retrasado | ámbar `#C58A00` | cuadrado + reloj |
| Alerta | rojo `#D23C2A` | cuadrado + "!" (círculo de alerta como en "Pago retrasado") |
| Entregado | verde menta oscuro `#2F9E55` (fondo `#8EF0A0`) | cuadrado + check |

Modo oscuro: fondo `#0F1110`, tarjetas `#181A19`, bordes `#2A2D2B`; el menta se mantiene como acento.

---

## 8. Calidad, pruebas y operación

- TypeScript `strict` + `noUncheckedIndexedAccess`; ESLint; tipos de BD generados (`supabase gen types`).
- **Vitest**: motor de eventos con trazas GPS reales/sintéticas (Uruapan → Pharr → McAllen), ETA, zonas horarias, máquina de estados, cola offline del chofer, adaptador WhatsApp.
- **pgTAP**: RLS por tabla y rol.
- **Playwright**: login + 2FA, alta desde plantilla, link chofer (geolocalización simulada), alertas en dashboard, vista importador, descarga de PDF.
- Logs estructurados JSON (`pino`) con `request_id`, `org_id`, `shipment_id`; errores de dominio tipados (`AppError` con código).
- Migraciones versionadas en `supabase/migrations`; CI (GitHub Actions): lint, typecheck, vitest, `supabase db start` + pgTAP, Playwright.
- Seeds: 3 empacadoras (Uruapan, Tancítaro, Peribán), 2 exportadores en maquila, 2 importadores (McAllen, Pharr), geocercas reales de empacadoras ficticias, puente Pharr–Reynosa, 20 embarques en distintos estados con trazas plausibles.

## 9. Fases y entregables

| Fase | Entrega | Pruebas |
|---|---|---|
| a | Proyecto base, diseño (tokens + shadcn), auth + MFA, orgs/memberships, RLS base, selector de organización, admin mínimo | pgTAP RLS, Vitest env/roles, Playwright login |
| b | Catálogos, plantillas, alta rápida, link chofer (cola offline), ingesta de pings | Vitest cola offline + validación pings, Playwright alta + chofer |
| c | Dashboard con mapa, clustering, KPIs, realtime, detalle con recorrido (RPC auditada) | Playwright dashboard, pgTAP auditoría |
| d | Worker + pgmq, geocercas, paradas, desvío, retraso, ETA, alertas | Vitest con trazas |
| e | WhatsApp: proveedor, plantillas, outbox, webhooks, reglas de alerta | Vitest con proveedor mock |
| f | Expediente documental + Storage | pgTAP storage policies, Playwright carga |
| g | Vista importador, i18n inglés, PDF, facturación por viaje | Playwright importador + PDF |

## 10. Supuestos y fuera de alcance
- GPS de transportista y sensores: solo interfaces, tipos y endpoint stub.
- Sin cobro automático con tarjeta: el admin genera la relación de viajes facturables; la facturación CFDI queda fuera.
- La validación de documentos es manual (humano marca "validado"); OCR fuera de alcance.
