# Muse Agent Setup Template

A personal-secretary Muse setup: daily planning plus verification-first research.
Core habit: **check before answering, evidence per conclusion, inference labelled**.
All personal data removed; placeholders such as `<your name>` are yours to fill in.
Instruction files are in English; reply language is set at the end of SOUL.md.

## Files

| File | Purpose | Install to |
|---|---|---|
| `AGENTS.md` | Operating rules: read NOW.md first, evidence rules, Maps status check before recommending places, no purchasing, ask before reminders | `~/AGENTS.md` |
| `SOUL.md` | Persona and duties: daily planning plus research assistant | `~/SOUL.md` |
| `IDENTITY.md` | Agent name, role, vibe | `~/IDENTITY.md` |
| `NOW.md` | Blank current-state template | `~/NOW.md` |
| `USER.md` | Blank user-profile template | `~/USER.md` |
| `MEMORY.md` | Blank long-term memory template | `~/MEMORY.md` |
| `custom-skills/` | 6 behaviour skills learned from real use | `~/workspace/custom-skills/` |

Short always-on rules live in AGENTS.md. Skills are detailed supplements loaded
for matching tasks; where they overlap, AGENTS.md wins.

## Install

1. Back up your existing `~/AGENTS.md`, `~/SOUL.md`, `~/IDENTITY.md`.
2. Copy `AGENTS.md`, `SOUL.md`, `IDENTITY.md` to `~/`, or paste their contents
   to your Muse and ask it to apply them.
3. Copy `NOW.md`, `USER.md`, `MEMORY.md` to `~/` and fill them in over time.
   **Never share your filled-in versions.**
4. Copy `custom-skills/` to `~/workspace/custom-skills/`.
5. Test in a new conversation: ask a checkable question and see whether it
   checks the official source and cites evidence first.

## Customize

- Replace `<your name>` in SOUL.md and IDENTITY.md.
- SOUL.md ends with a Language section set to Traditional Chinese replies.
  Change it if you want another reply language.
- The Maps link rule in AGENTS.md is a personal preference; delete if unwanted.
- Skills are independent; remove any you do not need.

## Custom skills

| Skill | What it does |
|---|---|
| `verify_same_day_facts` | Check official sources before stating checkable facts; evidence must support the specific claim |
| `place_discovery_live_status` | Verify Maps operating status and that day's hours before recommending a place |
| `verified_vendor_comparison` | Click into booking pages for exact-date totals; points valued in cpp |
| `reconcile_record_before_concluding` | Reconcile records, full sets, and open-item classification before concluding |
| `translation_complete_lists` | Translate every visible item in non-English photos and lists, in order |
| `tracker_space_design` | Tracker spaces as viewing and copying tools; editing stays in chat |

## Notes

- Behaviour rules only. No memory, itinerary, or account data included.
- Results still depend on your own MEMORY and NOW content.
- Edit files directly; changes apply in a new conversation.
