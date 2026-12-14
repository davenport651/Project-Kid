# Project Kid as the home-bot interface — api-mind branch

Branch created 2026-12-14 at Marcus's direction. This branch builds Matrix and OpenCode Go plugins for Kid-as-interface; only pieces that push the larger project forward merge back to main.
Project Kid notes and not a build order until Marcus says so.

## The idea in one line

Kid does not have to mean "tiny local model only." The Body (Python nervous
system: memory, consolidation, dreaming, emotion, scheduling) can drive a
capable Mind through an API — OpenCode Go / GPT-6-Luna first — with the Soul
still coming from persona files. Local models remain an option for the
research track, not a prerequisite for the interface track.

Open ruling this creates: Project Kid's stated thesis has been local-first,
no cloud. This splits it into two modes that share modules:
- **Interface mode** (return-for-someone): cloud/API Mind, runs a home bot
  reliably, honest consolidation, no meter leaks.
- **Research mode** (passion): local Mind, persona-expansion research, dreaming/REM,
  Soul-as-LoRA. Runs on top of interface-mode plumbing when time allows.

## Why now, in Marcus's own test

Return-for-someone: the fleet just lost DavForge to OpenClaw session bloat
and cache-write burn (monthly meter 26% in ~28h, 35% by Dec 14 morning,
flat since the gateway stopped). The missing plumbing — session sizing,
honest consolidation, cache-stable prompt prefixes — is exactly what Kid
needs anyway. Building it once, modular and documented, serves both the
bots and the research.

## Sequence (bridge first, Kid on its lessons)

0. **Matrix bridge → OpenCode V2** (already Marcus's plan; days, not weeks).
   Done looks like: DavForge and Chef can come back on the one method.
   Who it's for: the fleet. This is the unblock; Kid does not jump it.

1. **Session manager with honest consolidation** (2–3 evenings).
   Done looks like: context measured as input + cache.read + cache.write;
   consolidation reports consolidated / skipped / failed truthfully (never
   a ritual success message); size alarm around 100k tokens; prompt prefix
   kept cache-stable (no timestamps or heartbeat content high in context).
   Who it's for: every bot, immediately — this is the anti-Forge module.

2. **Matrix adapter** (a few evenings, mostly reuse of bridge patterns).
   Done looks like: one Kid-driven bot answers in a test room, then
   #general, with per-room sessions that cannot bleed into each other.
   Who it's for: Marcus, as the single interface he maintains.

3. **Soul loading from persona files** (~1 evening; formats already exist).
   Done looks like: swapping the persona file swaps the bot, no code edit.
   Who it's for: Forge/Chef return, and the research persona later.

4. **Tool execution through OpenCode sessions** (2–4 evenings; fiddliest).
   Done looks like: the bot runs a real tool task end-to-end and reports
   what it actually did, with the session staying inside its size budget.
   Who it's for: making the interface useful, not just chatty.

5. **Chat frame (GUI)** (Marcus, Dec 14, 2026: both modes need it —
   chatting with Kid through the scrolling visual log was always
   difficult; a dedicated interface is required, not optional).
   Starting spec exists: the Amy chat-window scope doc (Nov 21, 2026,
   updated Dec 2 for OpenCode v2) — chat left, animated avatar + status
   bar right, one pinned session, big text/buttons, localhost-first.
   Avatar base art done; idle GIF verified; no interface code built yet.
   The frame is just another client of the session manager, alongside
   Matrix and the TUI: build it once and Amy (Clara's PC), Forge, Chef,
   and eventually the research persona all wear it. Avatar states (idle / thinking /
   working / done) map onto the OpenPET mood system.
   Done looks like: a window a kid can use unaided and Marcus can use
   for Kid in both modes, with session size visible in the status bar.
   Who it's for: Clara first, every bot after.

Minimum viable Kid-as-interface: roughly **two to three weeks of evenings**
if it is the active build (chat frame adds ~1 evening for a prototype
against the session manager, more for avatar polish). Dreaming,
vector-memory curiosity, emotion engine, and the persona-expansion experiment stay
research-mode, months-scale, and do not gate the MVP.

## Guardrails learned the expensive way

- Never trust a consolidation ritual message; verify the token math.
- Cache read should dwarf cache write; if writes dominate, stop and find
  the prefix invalidator before spending more.
- Heartbeats and routine turns ride cheap/free models; the good model is
  for interactive work. (Luna is cheap per token — $0.10/$0.50 per M —
  but a bloated, cache-busting session makes any model expensive.)
- One active build at a time; blocked-on-external is parked, not behind.
- Every module documented so Marcus, Sera, or another agent can resume
  without re-deriving context.

## Decisions only Marcus can make

1. File this in the Project Kid notes, or leave it a Monday musing?
2. Does interface mode formally relax "local-first, no cloud," or is Kid
   still local-only and the bridge stays the fleet interface?
3. When the bridge is done, is Kid MVP the next active build — ahead of
   or behind OpenPET Release 1 chunks?
