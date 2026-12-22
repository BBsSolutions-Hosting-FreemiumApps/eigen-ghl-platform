# DECISIONS.md v0.6 — werkvoorstel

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
- Composio uit de MVP-stack; naar LATER.md / achter een gate. Alleen
  toevoegen als een concrete MVP-integratie het echt nodig heeft.
- Stripe alleen als platformfacturatie via Laravel Cashier.
  Stripe Connect naar LATER.md.
- Klanten zetten alleen vaste workflows aan/uit. Geen builder,
  geen configuratie en geen n8n-editor/API/MCP voor klanten.
- Verplicht minimum €15–25/maand hosting/support zodra een klant
  live gaat. AI en volume blijven optioneel.
- Tenant wordt autoritatief afgeleid uit authenticatie, geverifieerde
  Host-header, per-tenant token of server-side jobcontext; nooit uit payload.
- RLS-context is verplicht in requests, jobs, scheduler/commands,
  callbacks en websockets. Zonder context: gesloten falen.
- Custom domains vereisen verificatie, passende DNS-instructie voor
  subdomein én apex, automatische TLS en vernieuwingsmonitoring.

## n8n-licentie (stand 22-12-2026)
- Agency-use in één gedeeld cluster zonder klanttoegang: hoog geverifieerd via officiële FAQ.
- Embedden in eigen product en hosten van klantcredentials: laag/niet geverifieerd; mail naar license@n8n.io.
- Multi-instance beheer: officieel grijs; niet in MVP.
- Coolify n8n queue-template bevestigd; worker op tweede VPS niet bevestigd.

## Composio
- Niet in MVP; naar LATER.md / achter een gate.
- Publieke DPA bestaat; acceptatie is beschikbaar voor Pro en Enterprise.
- Prijs hangt vooral af van tool calls, triggers en connected accounts,
  niet alleen van tenant-aantal.
- Vóór invoering: concrete integratie, DPA-acceptatie, subprocessorstatus,
  gebruiksmodel per tenant, kostenplafond en exitplan vastleggen.

## Netcup
- Specificaties hieronder zijn publiek geverifieerd op 22-12-2026.
- Werkelijke prijs, btw-behandeling, contractduur en datacenterlocatie
  uit het klantportaal zijn leidend; publieke pagina is alleen indicatie.
- Pico en Nano zijn publiek alleen in Neurenberg vermeld.
- "Monitoring in ander datacenter" geldt pas als de werkelijke locaties
  van primaire server en monitoringserver in het portaal zijn bevestigd.
- Pico G11.5s: 1 vCore, 1 GB RAM, 30 GB SSD
- Nano G11.5s: 2 vCore, 2 GB RAM, 60 GB SSD
- Lite 1 G12.5s: 2 vCore, 4 GB RAM, 80 GB SSD
- Lite 2 G12.5s: 4 vCore, 8 GB RAM, 160 GB SSD
- Lite 3 G12.5s: 8 vCore, 16 GB RAM, 320 GB SSD
- Lite 4 G12.5s: niet in bezit, niet nodig
- Portaalprijs en locatie per server nog vastleggen

## Infra-indeling (voorlopig)
- Lite 3: primaire app + PostgreSQL + Redis.
- Lite 2: later n8n-adapter/staging.
- Lite 1: Prometheus/Grafana; locatie bevestigen in portaal.
- Pico: alleen Uptime Kuma; te klein voor Prometheus+Grafana; locatie bevestigen.
- Nano: reserve.

## Open
- Exact maandminimum binnen €15–25 en supportgrenzen.
- n8n-mail opstellen en versturen op expliciete go.
- Netcup-portaalprijzen en werkelijke locaties vastleggen.
- E-mailprovider, calendar-sync, backup/restore en data-export uitwerken.
- Pilotklant/eerste klantflow met acceptatiecriteria kiezen.