# Agent rules
- Tracker data lives in browser localStorage via src/lib/tracker/store.ts (Lovable Cloud is disabled for this workspace); bump VERSION when seed/config shape changes.
- Business validation lives only in src/lib/tracker/validation.ts with tests beside it, so every save path (form, AI capture, CSV load) applies the same rules.
- AI features call one server function (src/lib/ai.functions.ts) with fixed modes; never expose a generic AI proxy.
- People and contracts are picked from directory/ITRAC lists in src/lib/tracker/config.ts, never typed free-text.
