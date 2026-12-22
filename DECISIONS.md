# DECISIONS.md v0.5 — werkvoorstel

## Vastgesteld
- Enhance stopt niet; cPGuard X stopt. Coolify gekozen om Docker/deployment.
- Geen per-tenant n8n in MVP.
- Geen klanttoegang tot Coolify of n8n-editor.
- n8n praat nooit direct met PostgreSQL; alleen via Laravel-API + per-tenant token.
- Twenty CRM en Mautic naar LATER.md.
- Coolify alleen interne beheerlaag; white-label is eigen schil.
- Documentatie minimaal: README, SPEC, DECISIONS, TASKS, LATER.
- Geen versienummers pinnen; gebruik "current stable".
- Stack (Gate 0): Laravel + Inertia/React + Blade SSR. Next.js naar LATER.md.
- WorkflowEngine-interface; MVP-fallback drie Laravel-jobs; n8n-adapter later.

## n8n-licentie (stand 22-12-2026)
- Agency-use in één gedeeld cluster zonder klanttoegang: hoog geverifieerd via officiële FAQ.
- Embedden in eigen product en hosten van klantcredentials: laag/niet geverifieerd; mail naar license@n8n.io.
- Multi-instance beheer: officieel grijs; niet in MVP.
- Coolify n8n queue-template bevestigd; worker op tweede VPS niet bevestigd.

## Composio
- Publieke DPA bestaat; tegenstrijdigheid over Enterprise-only navragen.
- Prijs bij 30+ tenants niet publiek; offerte/platform-pricing navragen.

## Netcup (geverifieerd 22-12-2026, incl. 21% btw)
- Pico G11.5s: 1 vCore, 1 GB RAM, 30 GB SSD, €2,24
- Nano G11.5s: 2 vCore, 2 GB RAM, 60 GB SSD, €3,76
- Lite 1 G12.5s: 2 vCore, 4 GB RAM, 80 GB SSD, €5,96
- Lite 2 G12.5s: 4 vCore, 8 GB RAM, 160 GB SSD, €9,66
- Lite 3 G12.5s: 8 vCore, 16 GB RAM, 320 GB SSD, €16,95
- Lite 4 G12.5s: niet in bezit, niet nodig.

## Infra-indeling
- Lite 3: primaire app + PostgreSQL + Redis.
- Lite 2: later n8n-adapter/staging.
- Lite 1: Prometheus/Grafana in ander datacenter.
- Pico: alleen Uptime Kuma; te klein voor Prometheus+Grafana.
- Nano: reserve.

## Open
- WorkflowEngine: Laravel-jobs fallback + n8n-adapter later?
- Maandbedrag: optioneel of verplicht minimum bij livegang?
- n8n-mail: opstellen en versturen op expliciete go.
- Composio: DPA zonder Enterprise en prijs 30+ tenants navragen.
