# World of Warcraft: Forever - our own private realm  <br> __NEW PROJECT - WORK IN PROGRESS (WIP)__

**NEW - WORK IN PROGRESS (WIP).** Brand-new project, research stage only. Nothing released, nothing downloadable, no ETA.
**Fully separate from the MidnightCore (12.1) stack - different client, different game.**

> **What this is:** our plan and progress toward a self-hosted realm for *World of Warcraft:
> Forever* - Blizzard's new Classic+ branch (client line **1.60.1**, 2004 Azeroth, level cap 60,
> beta since Sep 17 2026, release Nov 4 2026).
>
> **What this is not:** a download, a released server, or a promise of a date. No game files or
> server software are hosted in this hub - same policy as every other guide here.

---

## The short version

| | Fact |
|---|---|
| Is Forever the same as MidnightCore (12.1)? | No. Different client line, different game, different server core. Nothing is shared. |
| Can our client-side toolkit handle it? | Yes, in principle - Forever is the same *class* of modern client that our launcher already drives (protected executable, signed network key, local portal). Build-to-build fingerprints differ. |
| Does a Forever server core exist? | **No public one yet.** The game is brand new; we are tracking the scene and will adopt a core when a usable one appears. |
| Can you play a Forever-like realm today? | Yes, via Route B below - a level-60, 2004-flavored realm on a stack we already own. |

## Our route (proposed: A + B)

| Route | What it means | Status |
|---|---|---|
| **A - Ready for Forever** | Keep our client-side toolkit current with 1.60.1 beta builds, so we can hook up the day a community core lands | planned |
| **B - A Forever-like realm you can play now** | A level-60, 2004-flavored realm on a stack we already own (AzerothCore 1.12 vanilla + community bots), fully self-hosted, runs forever | planned |
| C - Watch | Track only | alternative |

A+B is the recommended combination: pursue the real client slowly while running a playable,
fully-owned realm in the meantime (the Turtle-WoW model).

## What happens next

1. **Decide the route** (A / B / A+B / C) and the realm name.
2. **Phase 0:** a completely separate workspace (own folders, database, ports - zero overlap
   with the 12.1 stack).
3. **Phase B build-out:** vanilla realm + bots + starter setup + optional one custom zone later.
4. **Phase A:** archive beta client builds and extend the patch toolkit per build, ready for the
   first usable core.

## Honest fine print

- This page tracks research. It will say **released** when it is released.
- Nothing here changes the MidnightCore (12.1) stack - that keeps its own updates, unchanged.
- As with every hub guide: you supply your own licensed client; we document and tool, we don't
  host game files.

---

*Related: [MidnightCore Launcher](10-launcher.md) - the same class of client tooling, already
released for 12.1.*
