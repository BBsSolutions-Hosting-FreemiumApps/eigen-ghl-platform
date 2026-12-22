# SPEC.md v0.3 — werkvoorstel

Status: werkvoorstel, geen vastgesteld plan.

## Doel
White-label marketing CRM + automationplatform voor klanten.
Eenmalige prijs €750–1500 (software + setup).
Optionele add-ons €15–45/maand (hosting, support, AI, volume).
SMS niet nodig; rest van GHL-kern wel.

## MVP-scope
- CRM: contacten, tags, custom fields, smart lists
- Pipelines (kanban)
- Forms + lead capture
- Landing pages: blokken-editor, geen free-form builder
- Workflows via WorkflowEngine-interface
- Calendar / booking
- Stripe payments + invoices per tenant
- Multi-user + rollen: owner, admin, member
- White-label basis: logo, kleuren, eigen domein

## Niet in MVP
- SMS
- Per-tenant n8n-instanties
- Klanttoegang tot Coolify of n8n-editor
- Twenty CRM en Mautic
- Courses, communities, geavanceerde AI
- Next.js (naar LATER.md)

## Stack (Gate 0)
- Backend: Laravel (current stable)
- Klantportaal: Inertia + React binnen dezelfde Laravel-app
- Publieke white-label pagina's: Blade SSR, branding per Host-header
- Database: PostgreSQL (current stable) met Row-Level Security
- Cache/queues: Redis
- Deployment: Coolify (intern)
- Integraties: Composio, tenant-prefixed entity-ID's, server-side key

## Tenant-isolatie
- Shared database, shared schema.
- Verplichte tenant_id op alle tenant-tabellen.
- Aparte non-owner runtime-rol zonder BYPASSRLS.
- Middleware zet SET LOCAL app.current_tenant_id binnen een transactie.
- RLS-policies gebruiken USING en WITH CHECK.

## Rollen
- Owner: billing, white-label, teamleden, alle data
- Admin: CRM, pipelines, forms, landing pages, workflows aan/uit, calendar
- Member: eigen toegewezen deals, contacten en afspraken

## White-label
- Klant wijst CNAME naar VPS.
- Laravel/Blade resolvet Host-header naar tenant.
- Server-rendering met tenant-branding zonder flits.

## WorkflowEngine
- Interface met trigger, conditie en actie.
- MVP-fallback: drie Laravel-jobs (e-mail, taak aanmaken, webhook uit).
- n8n-adapter pas na schriftelijke licentiebevestiging en bewezen behoefte.
- n8n praat nooit rechtstreeks met PostgreSQL; alleen via Laravel-API met per-tenant token.
- Trigger/action-contract: gesigneerde webhook met event_id, tenant_id, trigger, data en HMAC; callback met event_id als idempotency key.

## Open besluiten
- Maandbedrag: optioneel of verplicht minimum bij livegang?
- n8n-mail naar license@n8n.io: nog versturen.
