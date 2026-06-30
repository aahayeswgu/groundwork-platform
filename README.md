# Groundwork

Groundwork has the same root as MetroScan. I watched a field rep juggle a dozen browser tabs and
a spreadsheet just to plan one day in the field, and figured the tooling should do that work, not
the person. So I built it.

Groundwork pulls territory, accounts, leads, and visit tracking into one place, so a rep can plan
a day and work it without losing the thread. It started as a passion project and turned into real
client work.

![Groundwork - territory, pins, and route (illustrative, fictional data)](docs/groundwork-map.png)

## How it's put together

High level only.

```
groundwork/
├── web/     Next.js + TypeScript app (territory, accounts, leads, visits)
├── api/     server routes and auth
├── db/      hosted Postgres (Supabase)
└── jobs/    background sync and enrichment
```

## Tech

Next.js, TypeScript, Supabase (Postgres and auth), hosted APIs.

## Status

Private product and client work, so the code stays private. This is a short overview of what it
is and why I built it.

Built by Tracecast LLC.

---

![Tracecast LLC - custom signal engines for B2B](docs/tracecast-logo.png)
