# SPEC.md v0.4 — werkvoorstel

Status: werkvoorstel, geen vastgesteld plan.

## Doel
White-label marketing CRM + automationplatform voor klanten.
Eenmalige prijs €750–1500 (software + setup).
Verplicht minimum €15–25/maand voor hosting/support zodra een klant live gaat.
AI en extra volume zijn optionele add-ons.
SMS niet nodig; rest van GHL-kern wel.

## MVP-scope
- CRM: contacten, tags, custom fields, smart lists
- Pipelines (kanban)
- Forms + lead capture
- Landing pages: blokken-editor, geen free-form builder
- Vaste workflows via WorkflowEngine-interface; klant kan alleen aan/uit zetten
- Platformfacturatie via Laravel Cashier: BBs Solutions factureert software, setup en abonnement
- Calendar / booking
- Multi-user + rollen: owner, admin, member
- White-label basis: logo, kleuren, eigen domein

## Niet in MVP
- SMS
- Per-tenant n8n-instanties
- Klanttoegang tot Coolify of n8n-editor
- Twenty CRM en Mautic
- Courses, communities, geavanceerde AI
- Next.js (naar LATER.md)
- Composio (naar LATER.md / achter een gate)
- Stripe Connect en betalingen van klant naar diens eigen klanten
- Workflow-builder of workflowconfiguratie door klanten
- Klanttoegang tot n8n via editor, API of MCP

## Stack (Gate 0)
- Backend: Laravel (current stable)
- Klantportaal: Inertia + React binnen dezelfde Laravel-app
- Publieke white-label pagina's: Blade SSR, branding per Host-header
- Database: PostgreSQL (current stable) met Row-Level Security
- Cache/queues: Redis
- Deployment: Coolify (intern)
- Integraties: alleen directe integraties die de MVP echt nodig heeft.
  Composio pas na een concrete integratiebehoefte, DPA-acceptatie,
  gebruiks-/kostenmodel en exitplan.

## Tenant-isolatie
- Shared database, shared schema.
- Verplichte tenant_id op alle tenant-tabellen.
- Aparte non-owner runtime-rol zonder BYPASSRLS.
- De actieve tenant komt autoritatief uit authenticatie, geverifieerde
  Host-header, per-tenant API-token of server-side vastgelegde jobcontext.
- Tenant_id uit een request-, webhook- of callback-payload is nooit
  autorisatiebron en wordt alleen als controlewaarde gebruikt.
- Elke ingang zet de RLS-context binnen een transactie met
  SET LOCAL app.current_tenant_id: webrequests, API, queue jobs,
  scheduler, artisan-commands, callbacks en websockets.
- Zonder geldige tenantcontext faalt verwerking gesloten, behalve expliciet
  benoemde systeemtaken met aparte rol en auditlog.
- RLS-policies gebruiken USING en WITH CHECK.
- Member-beperkingen bovenop RLS worden met applicatie-policies afgedwongen.
- Cross-tenant tests zijn verplicht voor lezen, schrijven, API-tokens,
  jobs, callbacks, exports en bestandsopslag.

## Rollen
- Owner: billing, white-label, teamleden, alle data
- Admin: CRM, pipelines, forms, landing pages, vaste workflows aan/uit, calendar.
  Geen workflow-builder, geen workflowconfiguratie en geen n8n-toegang.
- Member: eigen toegewezen deals, contacten en afspraken

## White-label en custom domains
- Subdomein: klant wijst CNAME naar het platform.
- Apex-domein: ALIAS/ANAME indien beschikbaar, anders A/AAAA volgens
  de dan geldende platforminstructie.
- Domein wordt pas actief na eigendomsverificatie, bijvoorbeeld via TXT-record.
- TLS-certificaat wordt automatisch aangevraagd, vernieuwd en gemonitord
  via de reverse proxy; mislukte vernieuwing geeft een alert.
- Cloudflare-proxy aan/uit wordt per domein vastgelegd en getest.
- Laravel/Blade resolvet alleen een geverifieerde Host-header naar een tenant.
- Onbekende of niet-geverifieerde hosts krijgen een neutrale 404 zonder
  tenantdata of tenantbranding.
- Cache, assets, formulieren en meta/OG-tags zijn tenantgescheiden.
- Server-rendering met tenant-branding zonder flits.

## WorkflowEngine
- Interface met trigger, conditie en vaste actie.
- MVP-fallback: drie Laravel-jobs (e-mail, taak aanmaken, webhook uit).
- Klant kan vaste workflows alleen aan- of uitzetten; geen builder,
  geen configuratie en geen n8n-editor/API/MCP.
- n8n-adapter pas na schriftelijke licentiebevestiging en bewezen behoefte.
  Die bevestiging moet expliciet dekken: gedeeld cluster, klantcredentials,
  white-label productcontext en vaste workflows aan/uit in de klant-UI.
- n8n praat nooit rechtstreeks met PostgreSQL; alleen via Laravel-API.
- Bij callbacks bepaalt het per-tenant token de tenant. Een tenant_id in
  de payload is alleen controlewaarde en nooit autorisatiebron.
- Trigger/action-contract: gesigneerde webhook met event_id, trigger,
  data, timestamp en HMAC; callback met event_id als idempotency key.
- Retries, replaybescherming en dead-letterafhandeling zijn verplicht.

## Open besluiten
- Exact maandminimum binnen €15–25 en wat hosting/support precies dekt.
- n8n-mail naar license@n8n.io: nog versturen, alleen op expliciete go.
- E-mailprovider en SPF/DKIM/DMARC per afzenderdomein.
- Calendar-synchronisatie, tijdzones, conflicten en annuleringen.
- Backupdoelen, restore-test, data-export en verwijdering bij vertrek.
- Pilotklant/eerste klantflow met acceptatiecriteria.