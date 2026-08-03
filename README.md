# Groundwork

Groundwork has the same root as MetroScan. I watched a field rep juggle a dozen browser tabs and
a spreadsheet just to plan one day in the field, and figured the tooling should do that work, not
the person. So I built it.

Groundwork pulls territory, accounts, leads, and visit tracking into one place, so a rep can plan
a day and work it without losing the thread. It started as a passion project and turned into real
client work.

[![Groundwork - territory, pins, and route (illustrative, fictional data)](docs/groundwork-map.png)](https://groundwork-tampa.vercel.app)

## What it does

- **Map-first CRM.** Every account and lead lives as a pin on the territory map, with status,
  notes, and a visit history. The map is the workspace, not a feature bolted onto a list view.
- **Prospecting.** Discover new businesses around the current route and turn them into pins
  without leaving the map.
- **Route planning.** Build the day's route across the pins that matter, then hand off to
  turn-by-turn navigation.
- **Card autofill.** Photograph a business card and AI vision reads it straight into a contact
  record. No retyping in a parking lot.
- **Ask AI.** A built-in assistant that answers questions against the rep's own book of business.

## Two builds

**v1** is a single-file progressive web app, roughly 12,000 lines, built fast and shaped
feature by feature around one rep's actual workday. It is still live:
[groundwork-tampa.vercel.app](https://groundwork-tampa.vercel.app).

**v2** is the ground-up rebuild: Next.js and TypeScript on a Feature-Sliced Design architecture,
Supabase for Postgres and auth with row-level security, Google Maps, and Gemini, packaged for
Android with Capacitor. Pin data syncs across devices with per-user isolation and a tombstone
queue so deletes survive offline gaps.

## In the field

Built for and in daily use by a working account manager at a Tampa-area services firm. Features
earned their place by surviving real field days, and the ones that did not got cut.

## Tech

Next.js, TypeScript, Supabase (Postgres and auth), Google Maps, Gemini, Capacitor.

## Status

Private product and client work, so the code stays private. This is the overview of what it is
and why I built it.

Built by Tracecast LLC.
