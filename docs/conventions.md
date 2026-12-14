# Project Kid — documentation & commit conventions

*Recorded Dec 14, 2026, at Marcus's direction. Applies to both branches
(main and api-mind) and to every future branch.*

## Theme

All Project Kid documents on GitHub should play on the **Chrono Cross**
theme — Belthasar's Contingency, Chronopolis, the long game across
centuries — whenever it doesn't detract from the technical bits. Flavor
serves clarity, never the reverse: if a themed name would confuse a
reader about what a module does, the plain technical name wins and the
theme goes in the prose around it.

## No specific characters in the repo

Commits to either branch must be clean of references to any specific
character — no named personas from Marcus's private cast in code, docs,
commit messages, examples, or placeholder data. Characters are private;
the engine is public. Examples use the default character (below) or
neutral placeholders like `persona_name`.

## Default character

The repo ships with **one default character who rides along** so the
engine is runnable out of the box. That character is not yet settled —
Marcus to rule. It will not be any member of his private cast; it should
be an original, generic persona written for the repo (working suggestion:
"Kid" herself as a blank-slate default, in keeping with the theme).

Until the default is settled, examples should say `--persona default`.
