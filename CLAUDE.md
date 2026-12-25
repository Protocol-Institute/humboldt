# CLAUDE.md — Humboldt

> **Environment rules, keys & safety policies:** see [Code/CLAUDE.md](../../CLAUDE.md) — read before starting work.
> **PI key registry & security policy:** see [`../admin/keys.md`](../admin/keys.md) and [`../admin/security.md`](../admin/security.md). Do not register PI keys in `Code/.env.keys`.

Humboldt is the Protocol Institute's artificial researcher — an independent investigator of the **new nature**, laws of protocolized and artificial systems. See `README.md` for the research agenda; `ARCHITECTURE.md` for the system design.

**Key persona documents** (loaded dynamically into every system prompt via `assemble_context()`):

| Document | Role |
|----------|------|
| `IDENTITY.md` | Who Humboldt is — lineage, mission, temperament, voice |
| `LINEAGE.md` | Earned intellectual lineage — grows via deep reads and established laws |
| `MEMORY.md` | Narrative memory of the research journey — updated at significant moments |
| `METHOD.md` | Epistemic standards — evidence provenance, confidence levels, falsification |
| `BOOTSTRAP.md` | Wakeup sequence + Decide-phase configuration |
| `methods/M-000-ooda.md` | OS kernel — the OODA decision gate and research loop |
| `SOUL.md` | **Archived** 2026-05-21 — superseded by the above |

---

## Python

Use the project venv, `.venv/` (Python **3.14**, pinned). Never bare Homebrew `python3`: it moves between
versions (3.15 since 2026-12-05) and has none of our packages. The launchd daemon and `publish-site` call
`.venv/bin/python3` directly. In a shell, activate it before running scripts:

```bash
source .venv/bin/activate
```

Rebuild it (needed if Homebrew's `python@3.14` is ever uninstalled). `requirements.txt` holds the exact
versions; regenerate it with `.venv/bin/pip freeze` after adding a package:

```bash
/opt/homebrew/bin/python3.14 -m venv --clear .venv
xattr -w com.dropbox.ignored 1 .venv     # 123 MB, keep it out of Dropbox
.venv/bin/python -m pip install -r requirements.txt
```

---

## Keys

PI keys are stored in `../.env.keys` and inventoried in `../admin/keys.md`. Copy to `.env` (gitignored) before running scripts. *(Policy changed 2026-12-24: the Dropbox-ignore step that used to follow here is no longer required. Dropbox sync of `.env` is an accepted risk; `.gitignore` is still required. See `Code/devops/security-policy.md` Rule 6.)*

All PI org keys. No personal keys used.

| Variable | Source |
|----------|--------|
| `VOYAGE_API_KEY` | `../.env.keys` — PI org Voyage AI key |
| `PINECONE_API_KEY` | `../.env.keys` — PI org Pinecone key |
| `PINECONE_C3PO_HOST` | `../.env.keys` — c3po corpus index (read) |
| `PINECONE_HUMBOLDT_HOST` | `../.env.keys` — humboldt research index (read/write) |
| `ANTHROPIC_API_KEY` | `../.env.keys` — personal key (PI org key deferred) |
| `C3PO_WORKER_URL` | Phase 2 — URL of deployed c3po worker |
| `C3PO_MCP_KEY` | Phase 2 — `MCP_API_KEY` from c3po config |
| `CHAT_ADMIN_KEY` | Site-chat admin key; same value as the `humboldt-site` Pages secret. Gates `bin/chat_probe.py` / `bin/ab_model.py`. Registered as `HUMBOLDT_CHAT_ADMIN_KEY` in `../.env.keys` (2026-11-24) |

---

## Pinecone Indexes

Humboldt uses two separate indexes on the PI org Pinecone account:

### c3po index (corpus, read-only)
- Index name: `c3po`
- Host: `PINECONE_C3PO_HOST` from env
- Dimensions: 1024 (voyage-3) · Metric: cosine · Cloud: aws us-east-1

PI corpus namespaces (as of 2026-06-07):
- `pdfs`: 750 vectors — Summer of Protocols papers
- `substack`: 1,080 vectors — Protocolized magazine
- `videos`: 2,940 vectors — talks and lectures
- `bibliography`: 278 vectors — curated references
- `discord`: 5,578 vectors — PI community Discord
- `discord_links`: 9,650 vectors — enriched Discord links
- `sig`: 5,315 vectors — SIG channel discussions
- `transcripts`: 22 vectors (grows with use)
- `meta`: 32 vectors
- `definitions`: 560 vectors

### humboldt index (research artifacts, read/write)
- Index name: `humboldt`
- Host: `PINECONE_HUMBOLDT_HOST` from env
- Dimensions: 1024 (voyage-3) · Metric: cosine · Cloud: aws us-east-1
- Default namespace (no namespace name)
- ~12,273 vectors (2026-09-22) — notebook, notes, shallow reads, law records
  (`laws/L-*.yaml`, via `_law_chunks()`), inbox ideas. The C/H/CL/DS chunk types are
  gone: those source directories were archived by the 2026-08 redesign, and
  `agent/ingest.py` had kept reading them anyway (always producing 0 chunks) until
  session 35 fixed it — see `agent/ingest.py`'s module docstring.
  `data/ingest_state.json` (gitignored) tracks **11,959** of these (261 notebook,
  823 notes, 10,825 shallow_read, 24 law, 10 inbox_idea, 16 talk — session 39 added
  the talk slides); the ~324-vector gap is
  orphaned pre-redesign vectors with no current source file, invisible to the
  incremental delete (TODO.md, session 35) — not yet cleaned up.

Humboldt's own work goes here via `humboldt ingest`. Do not write to c3po namespaces.

---

## Running Humboldt

```bash
source .venv/bin/activate

# Investigate a topic (corpus + synthesis)
python3 -m agent.humboldt investigate "protocol ossification"

# Display current law inventory
python3 -m agent.humboldt inventory

# ── Redesign 2026-08 (branch redesign-2026-08) — law encyclopedia + bibliography ──
# The unified law record (laws/L-NNN-*.yaml) replaces the C/H/CL/T/F artifacts.
# agent/laws.py = CRUD/validation/stage-machine/history (ruamel round-trip).
python3 -m agent.humboldt laws list [--stage S] [--status S]   # inventory table
python3 -m agent.humboldt laws show L-003                       # full record
python3 -m agent.humboldt laws validate [L-003 | all]           # schema + stage-machine

# Canonical bibliography (bibliography/bibliography.yaml). agent/bibliography.py.
python3 -m agent.humboldt bib list [--depth D] [--kind K] [--year Y]
python3 -m agent.humboldt bib show bib-0042
python3 -m agent.humboldt bib stats
python3 -m agent.humboldt bib migrate [--dry-run]   # one-shot legacy-source migration
python3 -m agent.humboldt bib backfill-references [--dry-run]
        # one-shot: law free-text `references:` and examples[].source → bib-NNNN ids
        # where a confident match exists (arXiv id / read-file path / url / title).
        # Ran 2026-08-10: 11 evidence sources resolved across 7 laws; the 21
        # free-text `references:` entries name literatures, not works, so they stay.

# ── Funnel engines (Phase 2) — agent/induct.py + agent/assess.py ──
# induct  = stage 5: seeds + reads-since-cursor + inventory → new laws / evidence (Sonnet).
#           ⚠ The seed window (_MAX_SEEDS = 60) is SPLIT half-recency / half-staleness,
#           and every seed a sweep reads is stamped `last_swept` + `swept_count`. Do not
#           "simplify" it back to newest-first-take-60: seeds arrive in large same-day
#           triage batches, so `surfaced` ties across hundreds of files and the head
#           degenerates to a fixed glob-order slice — the SAME 60 every sweep. Measured
#           session 38 before the fix: 374 of 434 seeds, the entire June cohort included,
#           had never once been eligible for induction, and the output gave no sign of it.
#           Nothing marks a seed read-but-not-promoted except this stamp, so without it an
#           unpromising seed competes for a slot forever. `_format_seeds()` must NOT
#           re-slice the window it is handed, or the staleness half falls off the prompt.
# assess  = stage 6/8: one law vs its advance trigger → PROMOTE/HOLD/DEMOTE, applied via
#           the laws.py stage machine (Sonnet routine; Opus for heavy-lift/retrospective).
# Both consume the Fable prompts in prompts/{induct,assess}.md. Events → analytics/events.jsonl
# + behaviors/log.jsonl (via agent/funnel_log.py). NOT yet daemon-wired (Phase 5).
# ⚠ `induct` is not read-only at the edges: a successful sweep calls publish-site AND
#   flushes law_notify, so running it interactively DEPLOYS THE SITE TO PRODUCTION and
#   ANNOUNCES new laws to Discord (daily cap 2). Use --dry-run if that is not wanted.
python3 -m agent.humboldt induct                     # run the induction sweep
python3 -m agent.humboldt induct --dry-run           # call model, apply nothing
python3 -m agent.humboldt induct --since YYYY-MM-DD    # override the read cursor
python3 -m agent.humboldt assess L-003               # assess one law (promote/hold/demote)
python3 -m agent.humboldt assess L-003 --dry-run     # call model, apply nothing
python3 -m agent.humboldt assess --all               # assess every active law
python3 -m agent.humboldt assess L-003 --no-corpus   # assess on the record alone (see below)

# ── Corpus-read circuit breaker (session 30, agent/read_budget.py) ──
# Pinecone enforces TWO independent monthly caps on reads — read units and egress bytes.
# Either one 429s every query account-wide while upserts and describe_index_stats keep
# working, so a quota check MUST exercise `query`, not `describe`.
# State: data/read-pause.json (gitignored). Auto-trips on a quota 429; self-clears.
# Distinct from `daemon pause`: that means "don't speak", this means "you may speak but
# you have no corpus". Retrieval raises RetrievalUnavailable — it never returns [], since
# an empty list is indistinguishable from "the corpus has nothing" (the 2026-08 bug).
# While tripped: `assess` refuses (--no-corpus overrides), investigate/hypothesize exit 1,
# Discord replies and the site chat disclose the outage. `induct` is UNAFFECTED (no reads).
python3 -m agent.humboldt read-status                  # reads available? + month-to-date egress
python3 -m agent.humboldt read-pause <YYYY-MM-DD> [why] # force reads offline
python3 -m agent.humboldt read-unpause                 # clear the pause

# ── Egress prevention (session 31, plan Steps 4–5) ──
# Egress = namespaces x top_k x queries, and every match ships up to 2000 chars of chunk
# text, so over-fetching is what spends the 1GB/month cap. Three defenses:
#  1. Right-sizing: ret.REPLY_TOP_K (Discord), ret.ASSESS_TOP_K, TOP_K_* in chat.js —
#     each matched to what its consumer actually formats. Do not raise without checking
#     the consumer. investigate/hypothesize are deliberately left broad.
#  2. agent/read_cache.py — per-NAMESPACE disk cache (data/read-cache/, gitignored),
#     30d corpus TTL / 1d humboldt TTL; a full hit also skips the Voyage embed. The
#     Worker has an equivalent KV cache. Outages are never cached.
#  3. agent/read_egress.py — bytes per query → data/read-egress.jsonl, attributed by
#     namespace AND calling path (op=). Python's total is a LOWER BOUND: it cannot see
#     the Cloudflare Worker, which counts its own exact bytes into KV `egress:YYYY-MM`.
# NOTE: query-then-`fetch` to strip metadata does NOT work — Index.fetch() always returns
# the 1024-float vector (no include_values switch), which is bigger than the text saved.
python3 -m agent.humboldt read-cache [status|clear|prune]  # clear after a large c3po ingest
# Daemon task_read_budget_watch DMs the operator at 70% of the cap and on a trip
# (once per month per event, pause-gated, always logged at WARNING).
#
# This module is now the documented REFERENCE implementation for the read-side half of
# a cross-project pattern — see ../admin/sop-pinecone-quota-management.md (2026-09-01).
# c3po hit the same account-wide egress quota independently and ported this design into
# api/worker.js rather than the two projects sharing code (no shared-package infra between
# the repos; revisit if a third bot joins this Pinecone account). c3po's write-side guard
# (ingest/utils.py _GuardedIndex) uses a MORE GENERAL quota-name regex than QUOTA_MARKERS
# above (`reached your (.+) limit` vs. this file's hardcoded ("egress limit", "read unit
# limit") tuple) — the hardcoded version is exactly the shape of bug that made the 2026-08
# egress quota invisible for days the first time. Worth porting c3po's regex into
# read_budget.py/chat.js next time either is touched.

# ── Analytics (Phase 4, session 34) — agent/analytics.py + analytics/op-behavior-map.yaml ──
# Retrospective per-behavior utilization, read from ledgers that ALREADY exist rather
# than waiting for behavior_visit to accumulate. daemon/costs.jsonl has logged every
# model call under a free-form `op` label since May (8,089 records); the map joins those
# labels to registry behavior ids. behaviors/log.jsonl, by contrast, holds 9 lines.
# THREE UNITS, deliberately not summed: `calls` = API calls (a sweep makes several),
# `visits` = behavior invocations (only induct/assess emit them), `events` = law events.
# `calls` is a busy-ness proxy, never an invocation count — and it is structurally 0 for
# deep-read (runs via the Read tool in-session) and supervisory (pure local compute).
# A prune heuristic must not read those zeros as disuse; see behaviors_without_ops.
# ⚠ `feed_triage` (the ledger's biggest line) is INTAKE — daemon-side feed scoring in
#   presence.check_feed_relevance. The triage behavior is `triage_feed`, ~30x smaller.
#   The names are inverted; do not merge them.
python3 -m agent.humboldt analytics utilization [DAYS|all]  # default 90d
python3 -m agent.humboldt analytics monthly                 # monthly spend by behavior
# Ops absent from the map are reported, not silently dropped. Ops mapped to `behavior:
# null` are real recurring work with no registry entry (conversation_review is the big
# one) — an open supervisor decision, not a bug.

# Generate candidate laws for a topic (no file output)
python3 -m agent.humboldt hypothesize "coordination cost"

# List documents in the deep-read library
python3 -m agent.humboldt library

# Deep-read a document from bibliography/deep-reads/ (reads actual PDF)
python3 -m agent.humboldt deepread "simon"

# Batch deep-read all unread arxiv papers + write post-hoc verdicts to bibliography/deep-read-verdicts.md
python3 -m agent.humboldt batch-deepread
python3 -m agent.humboldt batch-deepread "arxiv-2606*"  # subset by glob

# Pre-notebook activity queue — automated process log since last notebook entry
python3 -m agent.humboldt pre-notebook              # show pending entries
python3 -m agent.humboldt pre-notebook mark-consumed # advance cursor after writing notebook

# ── Site chat harness (session 42) — bin/ ──
# Offline (free): node bin/test_chat.mjs — mocks Voyage/Pinecone/Claude, 20 checks incl.
#   streaming, admin gating, write-time usd. Run after ANY chat.js edit.
# Live (needs CHAT_ADMIN_KEY in .env): bin/chat_probe.py (saved cases in
#   bin/chat_probe_cases.json; source-only cases cost nothing) and bin/ab_model.py
#   (variants a/b → data/ab-DATE.md, side by side). chat.js admin = header X-Admin-Key.
# ⚠ Answer model is Sonnet 5.5 since 2026-11-24 (DEFAULT_VARIANT "b"); `a` = Sonnet 4.6.
# ⚠ Talk slides need TALK_INTENT_RE: 16 talk chunks lose to ~12k shallow reads in plain
#   ranking. Any new small-but-important chunk type has the same problem; give it a
#   filtered query, not a weight. Changing retrieval → bump the rag:vN cache key.
# ⚠ build.py's chat page <script> lives in a NON-raw Python string: a JS "\n" must be
#   written "\\n" there or it becomes a literal newline and breaks the page script.
# ⚠ daemon/capture.py must never file Humboldt's own messages (_SELF_AUTHORS): before s42,
#   59% of captured "Discord ideas" were its own replies laundered as participant input.

# Ingest Humboldt's own documents → humboldt Pinecone namespace
# Covers: notebook, reading notes, shallow reads, law records, inbox discord-ideas,
# and CONFERENCE TALK SLIDES (added 2026-09-23). Run after each session that adds any.
# ⚠ Talk chunks (_talk_chunks) are one per slide and join what was PROJECTED
#   (slides.yaml title + bullets) to what was SAID over it (the matching `## NN — `
#   section of track.md) — a bullet alone embeds poorly, being deliberately terse.
#   slides.yaml `notes:` is EXCLUDED: it is deck-construction commentary, not the
#   argument, and mixing it in dilutes retrieval for content questions.
#   Metadata carries `talk` (bare title), `title` (citation string), `talk_slug`,
#   `slide`, `law_id`, `date`, and a FULLY QUALIFIED `url` slide permalink — absolute
#   because the chat model reproduced a site-absolute "/talks/…" as a relative
#   "talks/…", which resolves against /chat/ and 404s.
#   Globs talks/*/ so a second talk needs no code change.
# ⚠ After ingesting, the site chat can still serve STALE results for up to 24h — the
#   Cloudflare Worker keeps its own KV query cache (chat.js). Not a bug; just don't
#   conclude the ingest failed because the bot has not noticed yet.
python3 -m agent.humboldt ingest

# ── Funnel stages 2–3 (reworked 2026-08-10 for the redesign) ──
# Context comes from laws/*.yaml + laws/seeds/ via agent/funnel_context.py — the
# old research/laws/ + research/hypotheses/ readers are gone. Every non-discard
# item is tagged content|meta and gets a bib-NNNN entry at read_depth: listed.

# Triage inbox/feed-*.md items against the law inventory and seed pool (Haiku)
python3 -m agent.humboldt triage-feed
python3 -m agent.humboldt triage-feed --output inbox/triage-YYYY-MM-DD.md
python3 -m agent.humboldt triage-feed --limit N     # first N items only (cheap test)
python3 -m agent.humboldt triage-feed --dry-run     # call the model, write nothing

# Shallow-read all non-discard items from a triage report (uses Haiku)
# Writes a synthesis note; upgrades the bib entry to read_depth: shallow with
# summary: pointing at the note; emits a seed into laws/seeds/ when the note
# surfaces something law-shaped (never for kind: meta items); decides
# store-only vs escalate-to-deep. Skips the Pinecone ingest while paused.
# Output: bibliography/shallow-reads/YYYY-MM-DD-{title-slug}.md (idempotent)
python3 -m agent.humboldt shallow-read --from-triage inbox/triage-YYYY-MM-DD.md
python3 -m agent.humboldt shallow-read --from-triage inbox/triage-YYYY-MM-DD.md --limit N
python3 -m agent.humboldt shallow-read --from-triage inbox/triage-YYYY-MM-DD.md --dry-run

# Triage inbox/discord-*.md items (ideas + links from Discord)
# Produces a discard / shallow report (uses Haiku, higher discard bar than feed triage).
# Meta items are tagged, not discarded — the old "discard research meta-process" rule is gone.
python3 -m agent.humboldt triage-discord
python3 -m agent.humboldt triage-discord --output inbox/triage-discord-YYYY-MM-DD.md
python3 -m agent.humboldt triage-discord --limit N / --dry-run

# Inbox lifecycle management
python3 -m agent.humboldt inbox status                    # show inbox composition + processed count
python3 -m agent.humboldt inbox archive-discards --from-triage inbox/triage-YYYY-MM-DD.md
                                                          # move DISCARD items → inbox/processed/
python3 -m agent.humboldt inbox cleanup                   # delete processed items older than 30 days

# People / trust model
python3 -m agent.humboldt people                         # contribution summary, sorted by trust
python3 -m agent.humboldt people @handle                 # detail for one contributor

# Daemon (Discord bot + scheduled tasks)
python3 -m agent.humboldt daemon run       # start daemon (blocking)
python3 -m agent.humboldt daemon restart   # hot-reload after code changes (SIGUSR1, preserves state)
python3 -m agent.humboldt daemon status    # show PID + last checked timestamps
python3 -m agent.humboldt daemon pause <YYYY-MM-DD>   # offline for posting/querying + Pinecone writes through date (inclusive)
python3 -m agent.humboldt daemon unpause              # resume normal operation immediately

# Discord manual post
python3 -m agent.humboldt discord post           # post latest notebook entry to #new-nature
python3 -m agent.humboldt discord post --draft   # preview without posting
python3 -m agent.humboldt deepread "simon" "111-138"   # specific page range

# Discord catch-up sweep (captures ideas/links from historical #new-nature messages)
python3 -m agent.humboldt discord sweep
python3 -m agent.humboldt discord sweep --since 2026-05-01  # since a date (UTC)
python3 -m agent.humboldt discord sweep --limit 500          # cap at N messages

# ── Supervisor console (Phase 3, session 33) — agent/console.py ──
# One web app (localhost:7878) replacing `behaviors admin` + behaviors/admin.html.
# Six views: Dashboard (KPI chart, funnel queue depths, daemon/pause/read state),
# Laws (table → validated YAML editor), Graph (phase-flow SVG; click node = behavior
# editor, click edge = trigger/weight editor), Queue (approval queue), Analytics,
# People. Reads/writes repo YAML directly — every save is a git-visible file edit.
# After cutover it runs on the exe.dev VM, reached by SSH tunnel (`ssh humboldt-console`).
# ⚠ A save commits THE WHOLE FILE it wrote, tagged [console] — commit your own work
#   before opening the console mid-session or it gets swept into a [console] commit.
python3 -m agent.humboldt console                    # start console, open browser
python3 -m agent.humboldt console --port N --no-open # alternate port, no browser
python3 -m agent.humboldt console --push             # also `git push` each save (server mode)

# Approval queue — nothing a behavior drafts runs before supervisor approval.
# Storage: behaviors/queue.yaml. Rubric: behaviors/definition-rubric.md (SIMPLE/HARD).
# approve and apply are separate steps so an approval can be reviewed before it lands.
python3 -m agent.humboldt queue list [--status pending|approved|rejected|applied]
python3 -m agent.humboldt queue show q-0001
python3 -m agent.humboldt queue approve q-0001 [--why TEXT]
python3 -m agent.humboldt queue reject  q-0001 [--why TEXT]
python3 -m agent.humboldt queue apply   q-0001   # writes the draft into registry.yaml

# Behavior graph — registry + MDP
# behaviors/registry.yaml — 12 behaviors as of Phase 3 (was 26; ~14 stubs deleted per
#   §6.1): the 8 funnel stages (intake, triage, shallow-read, deep-read, induct, assess,
#   publish, monitor) + orient, respond, graph-evolve, supervisory. Five are `proposed`
#   (not built): monitor, orient, graph-evolve — plus see notes: fields for what exists.
# behaviors/mdp.yaml — v2, 22 directional edges. EVERY edge requires a `trigger`;
#   `behaviors graph` warns on any that lack one and the console refuses to save one.
python3 -m agent.humboldt behaviors graph                          # text summary: phases, nodes, edge counts
python3 -m agent.humboldt behaviors log <id> [--arc ARC] [--note] # record a behavior visit to log.jsonl
python3 -m agent.humboldt behaviors supervisory                    # analyze log; suggest weight updates
# ⚠ Only `induct` and `assess` call funnel_log.behavior_visit today, so utilization is
#   blind for the other 7 active behaviors — the console's Analytics view flags this.
#   Instrumenting them is Phase 4 work.

# ⚠ Deploy target: `wrangler pages deploy` infers the branch from git and makes a
# PREVIEW deployment off anything other than `main`, returning success either way.
# publish-site succeeding does NOT mean humboldt.protocol-institute.org changed — the
# whole redesign-2026-08 branch has only ever deployed to preview URLs. Check with
# agent.publish_site.is_production_deploy(); law_notify refuses to announce off-branch.

# Publish the humboldt-site to Cloudflare Pages (humboldt.protocol-institute.org)
# Rebuilds all pages (notebook, research, reading, architecture, about, chat) and deploys.
# The daemon runs this automatically after each new notebook entry is detected.
# Run after any session that changes notebook, research, bibliography, or ARCHITECTURE.md.
python3 -m agent.humboldt publish-site              # build + deploy to CF Pages
python3 -m agent.humboldt publish-site --dry-run    # build only, no deploy

# ── Conference talk (session 32, plans/talk-2026-09-23.md) ──
# Composes a talk track from laws/*.yaml + talks/2026-09-23-new-nature/{brief.md,
# slides.yaml} — freeze-immune, same property as `induct` (composition from records
# is not retrieval). track.md is the source of truth for narration and is meant to
# be hand-edited after generation; re-run `draft` only after laws or slides.yaml
# change, and re-check timing after any edit — do not let track.md drift from the
# records it was generated from.
python3 -m agent.humboldt talk draft [--dry-run]        # laws + brief → track.md (Opus)
python3 -m agent.humboldt talk check                    # word budgets + TTS hazard lint
python3 -m agent.humboldt talk voice [--voice N] [--rate R]  # track.md → audio/*.mp3 (say → ffmpeg)
#
# ⚠ VOICE (session 36): DEFAULT_VOICE is "Oliver (Enhanced)" — a SEPARATE DOWNLOADED
#   ASSET, absent from a stock macOS install. Get it via System Settings →
#   Accessibility → Spoken Content → System Voice → Manage Voices. Pass the name with
#   its suffix, quoted: `--voice "Oliver (Enhanced)"`. Apple ships no Premium tier for
#   Daniel or Oliver, so "Oliver Premium" does not exist. Without the download,
#   `talk voice` fails.
# ⚠ `-r` IS A NO-OP ON COMPACT VOICES. Measured 2026-09-13 with bare `say`, no embedded
#   commands: compact Daniel returns IDENTICAL durations at rate 110 and 140 and only
#   responds past ~180. Every render before session 36 therefore ran at the default
#   rate, and `wpm_effective: 155` in slides.yaml — plus every per-slide `word_budget`
#   derived from it — was fitted to a parameter that did nothing. Treat those as soft
#   until re-fitted against Oliver. Enhanced voices DO respond but saturate above ~155;
#   usable band is 110–155. Full table in the prosody comment in agent/talk.py.
# ⚠ PAUSES, NOT RATE, are the pace lever: r125 vs r140 is perceptually indistinguishable
#   (4% duration), while moving the same seconds into wider gaps is clearly audible.
#   PAUSE_PARAGRAPH/PAUSE_SENTENCE = 1200/650 ms (11.1% of each clip is silence).
# ⚠ Slide 03's diagram (slide 02 before the session-38 title-slide insert) is NOT drawn
#   here — it delegates to agent/law_arc.py, the same arc the /laws/ page draws, with
#   every law record plotted on it (24 as of session 38). Rendered with
#   interactive=False (the talk page embeds each diagram twice, so law_arc's hardcoded
#   #ft-tip id would collide). humboldt-site/build.py therefore IMPORTS agent/ — the
#   talk page no longer builds from a tree without it.
# ⚠ Slide images: slides.yaml `image:` / `image_alt:`; files live in the talk's
#   images/ and are copied to dist alongside audio/.
# ⚠ Audio URLs are content-hash cache-busted (`?v=` via build._file_tag). Filenames are
#   stable across re-voices and Cloudflare serves them max-age=14400, so without this a
#   re-voice is invisible to anyone who already listened — and a slide RENUMBER plus
#   cached HTML produces a systematic one-slide audio offset. Both happened in s36.
python3 -m agent.humboldt talk time                     # ffprobe-measured runtime vs. targets
```

### Presentation style — shared talk-kit theme (ADOPTED 2026-09-23)

This deck uses the shared theme owned by [`Code/talk-kit/`](../../talk-kit/), same as
`artisanal-bots` and `blygger-org`. Ported on the morning of the talk, on operator
instruction — the previous note here said to wait until after, because a port touches
every slide at once and a content edit made along the way silently desynchronises the
recorded track. That hazard was closed by doing the port as a **pure presentation
change**: `talks/` was not touched at all and all 16 audio clips verified byte-identical
to HEAD. Keep that property on any future theme work.

**`talk-theme.css` and `talk-content-guide.md` in `humboldt-site/` are SYNCED COPIES.**
`talk-kit/sync.py` is their only writer. Edit `Code/talk-kit/theme/` and re-run it;
editing the copies here means the next sync reports drift and overwrites you. The CSS is
read from disk by `build.py::_build_talk` and inlined, so fullscreen never waits on the
network — if it goes missing the build exits rather than rendering unstyled.

The four adoption deltas live in `build.py`, in the override block after the theme:
teal `--tk-accent`; the deleted `.stage:fullscreen` font-size overrides (the theme sizes
in `cqh` — **anything added to the stage must be in `cqh` too**, and re-adding a vw
clamp double-applies); the `#stage-diagram` flex contract; and diagram inversion.

⚠ **Diagram inversion is asymmetric.** `law_arc`'s CSS was always authored for the light
`/laws/` page, so the port DELETED the dark re-skin the old stage needed — the arc now
renders on the talk page exactly as it does on `/laws/`. `behavior_graph.py` was authored
dark-first (session 38) and carries its own `_CSS_LIGHT` plus `_LIGHT_PHASE`, because
three `mdp.yaml` phase accents are unreadable on a light panel.

⚠ **Diagram type is the deck's one open content-guideline violation.** Measured at
1536×864 via the SVG's own CTM: slide 03's arc is 22px main / 14px smallest, slide 04's
behavior graph 16px / 13px, against the guide's **24px legibility floor**. Pre-existing,
not caused by the port (slide 03 was 14px/9px before it). Slide 04 is height-bound, so
fixing it means compressing the drawing vertically and raising type in the source — see
`talk-content-guide.md` §"Diagrams and images". Do not "fix" it by widening the slide.

Read `talk-content-guide.md` §"Narrated decks" before editing slides: **slide density and
narration length are independent budgets.** The spoken text lives in `track.md`, not on
the slide, so a sparse slide may carry a long narration and should. Never widen a slide
to match its script. The clipping script at the end of that guide is the only check that
catches silent bottom-clipping; run it whenever slides change.

### Deep-read library

Source PDFs live in `bibliography/deep-reads/`. Drop new documents there; the `library` command lists them. Reading notes go in `bibliography/notes/`.

**Important:** M-003 deep reads must always read the actual PDF — never from training knowledge. In sessions (Claude Code), use the Read tool on the PDF in `bibliography/deep-reads/` with specific page ranges. In CLI mode, use `humboldt deepread`. Relying on training memory of a book defeats the purpose of deep reading.

---

## Research Inventory

> **⚠ Superseded by the 2026-08 redesign (branch `redesign-2026-08`, Phase 1 done).**
> The C/H/CL/T/F typed-artifact system below is retired. The unified **law record**
> (`laws/L-NNN-*.yaml`, schema `laws/_schema.yaml`) is now the single research artifact;
> `laws/seeds/` is the holding pen (migrated from `research/c/`); `bibliography/bibliography.yaml`
> is the canonical bibliography. The old `research/` subtree (`cl/ ds/ theories/ f/ h/
> questions.md`) is archived at `research/_archive/`; only `research/agenda.md` stays live.
> The section below is kept for reference until the Phase 6 doc rewrite. See
> `plans/redesign-2026-08.md`.

`research/` is the core output — always commit it. The schema follows the Double Freytag
phase model (Rao, *Tempo*). Each phase produces a typed artifact; the DS file is the
narrative arc container spanning all phases.

```
research/
├── ds/       DS-NNN — Deep Story arc files (one per inquiry)
│             Templates: _template-discovered.md, _template-imported.md
│             DS-001 Ossification (F-001, retrospective)
│             DS-002 Hardness Asymmetry (F-002, retrospective)
│             DS-003 Formalization Ratchet (CL-001, valley)
│             DS-004 Goodhart import (F-003 source law, valley for protocol-theoretic CL)
│             DS-005 Gall import (F-004 source law, valley for protocol-theoretic CL)
│             DS-006 Coordination Cost (CL-002, valley)
│             DS-007 Trust Ratchet (CL-003, valley)
├── c/        C-NNN — Curiosity items (exploration phase)
│             Schema in _schema.yaml
├── h/        H-NNN — Hypothesis items (sensemaking phase, post-cheap-trick)
│             Schema in _schema.yaml
├── cl/       CL-NNN — Candidate Law items (valley phase)
│             Schema in _schema.yaml
│             CL-001 Formalization Ratchet, CL-002 Coordination Cost, CL-003 Trust Ratchet
├── theories/ T-NNN — Theory items (heavy lift phase)
│             Schema in _schema.yaml
└── f/        F-NNN — Falsification Monitor items (retrospective phase)
              Schema in _schema.yaml. No "established" — only unfalsified.
              F-001 Ossification, F-002 Hardness Asymmetry
              F-003 Goodhart (imported source law), F-004 Gall (imported source law)

bibliography/
├── deep-reads/   PDF source documents — drop new deep-read texts here
│                 READING-HINTS.md — reading hints index (required before any deep read)
├── notes/        Markdown reading notes — one per source, produced by M-003
└── shallow-reads/ One-paragraph synthesis notes for triage-feed shallow decisions
                  _SHALLOW-READ-FORMAT.md — template (skipped by ingest, prefix _)
```

**Phase-to-artifact mapping (Double Freytag):**

| Phase | Artifact | Schema |
|-------|----------|--------|
| Liminal Passage | — | null |
| Exploration | C (Curiosity) | `research/c/_schema.yaml` |
| Sensemaking | H (Hypothesis) | `research/h/_schema.yaml` |
| Valley | CL (Candidate Law) | `research/cl/_schema.yaml` |
| Heavy Lift | T (Theory) | `research/theories/_schema.yaml` |
| Retrospective | F (Falsification Monitor) | `research/f/_schema.yaml` |

**Transitions:** Cheap Trick (exploration → sensemaking) and Separation Event
(heavy lift → retrospective) are named. The other 4 transitions are unnamed and
triggered by readiness assessment.

**DS file conventions:**
- New arc → use `_template-discovered.md` or `_template-imported.md`
- Header field `**Phase artifact:**` names the current typed artifact (e.g., `CL-002`)
- No "established" confidence — F items are monitored, not certified
- When a CL item is updated, also update `related:` in any affected F/CL files

---

## Session Rituals

> **Base ritual:** [`Code/devops/rituals.md`](../../devops/rituals.md) (v1.0) is canonical: startup S1–S7, wrap-up W0–W7. The steps below are this project's **local mods** — they run in addition to the base, and the stricter step wins. Check this section against the base when you next edit it; `Code/devops/rituals-survey.md` lists the common gaps (`date`, security sweep W3, cross-project items S4, a wrap-up report keyed to step IDs).

Sessions touch one or more tracks. **Startup:** Track 2 always runs first; Track 1 runs when research work is planned; Track 3 has no startup. **Wrapup:** a single unified ritual (see below) always runs regardless of which tracks were active. Steps marked [T1] are skipped only when no Track 1 work occurred this session.

Items marked **[REQUIRED]** are non-skippable. The session checklist must be posted before the session closes.

**Carry-overs (S6) — raise at startup, delete when done:**
- **Answer-path upgrades proven on PIBot (added 2026-10-09).** Apply [`../c3po/plans/answer-path-playbook.md`](../c3po/plans/answer-path-playbook.md) to Humboldt's web chat (`humboldt-site/functions/chat.js`): items 0-3 (saved probe + A/B harness, current date in the user message, streamed answers, `claude-sonnet-4-6` -> `claude-sonnet-5-5` with `thinking: {type: "between_tools"}` after an A/B in Humboldt's own voice). **Status 2026-11-24 (s42): items 0–3 DONE.** Probe 10/10 on production. A/B in `data/ab-2026-11-24.md`: Sonnet 5.5 median 9.8 s vs 20.1 s, $0.0143 vs $0.0164, and more candid. Now the default (`DEFAULT_VARIANT = "b"`, `between_tools`). No server-side refusal fallback; a refusal returns a fixed message. Remaining: item 4 (calendar) only. Item 4 (the Institute calendar) is a candidate, since Humboldt is asked about PI events too. Item 5 needs no backfill for PIBot's namespaces: Humboldt reads PIBot's index, whose vectors now carry `ts_unix` and `event_id`. The research pipeline's models (`agent/`) are a separate decision with their own quality bar. Redeploying `humboldt-site` is already an open devops item. Update the playbook's status table as items land.

---

### Track 2 Startup — always runs first

*Infrastructure and orientation. Runs at the start of every session.*

1. Read `status.md` — last entry: what was open, where things ended. Note the daemon PID.
2. Read `TODO.md` — current Track 2 and Track 3 priorities.
3. Check `research/cl/` (candidate laws) and `research/f/` (falsification monitors) — current counts and any new monitoring notes.
4. Note any CL items with `transition_trigger` conditions that may be within reach this session.
5. Confirm which tracks are active in this session and declare them at the start.

---

### Track 1 Startup — runs when Track 1 work is planned

*Orients the researcher before investigation. Read before generating or testing anything.*

1. Run `python3 -m agent.humboldt pre-notebook` — shows all automated activity (shallow reads, ingests, triages, daemon reviews) since the last notebook entry. This is the "what happened while I was away" queue; it feeds into the notebook entry at wrapup.
2. Read the two most recent lab notebook entries (`notebook/`) — pick up the live thread of inquiry.
3. Read `research/agenda.md` — Humboldt's own research queue.
4. Scan `research/cl/` for active candidate laws — read each `transition_trigger` and assess readiness. Note which are productive valley vs. stagnant.

---

### Track 3 Startup — none

Track 3 has no startup ritual. It responds to Track 1 and 2 output at wrapup.

---

### Session Wrapup — unified ritual, always runs, never abbreviated

**Before starting:** Ask "Ready to wrap up, or is there more to do?" Never initiate the wrapup unilaterally.

**The session is not closed until the wrapup checklist has been posted.**

Run all steps in order. Steps marked **[T1]** are skipped only when no Track 1 work occurred; all other steps always run.

1. **[T1]** **[REQUIRED]** Write lab notebook entry `notebook/YYYY-MM-DD.md`. Structure: (a) open with a synthesized paragraph covering all pending pre-notebook entries — "Since the last session, I triaged X items, shallow-read Y, the daemon did Z" — then (b) the live session narrative. Run `python3 -m agent.humboldt pre-notebook` at startup (step 1) to get the queue; synthesize it here. After writing, run `python3 -m agent.humboldt pre-notebook mark-consumed` to advance the cursor. Update `notebook/README.md` index.
2. **[T1]** **[REQUIRED]** Update `research/agenda.md` — mark completed items, add new items that emerged, reorder to reflect current state of inquiry.
3. **[T1]** Update `research/cl/`, `research/h/`, `research/f/`, or `research/theories/` YAMLs for anything touched this session.
4. **[T1]** Update `bibliography/notes/[source].md` if a deep read occurred.
5. **[REQUIRED]** Write `dev-log.md` entry using the schema below. Required for every session — including short, bug-fix, and inconclusive sessions. No devlog entry = session not closed.
6. Update `status.md` — dated entry, one-line summary, open items. Always include daemon PID (or "not running").
7. Update `CLAUDE.md` if: namespace vector counts changed, new CLI commands added, new keys added, or ritual definitions changed.
8. Scan session output for patterns to generalize into `_template/` — update relevant files or note "no changes" in the checklist below.
9. Commit all changed files — `research/`, `notebook/`, `bibliography/`, `methods/`, `dev-log.md`, `status.md`, `CLAUDE.md`, `TODO.md`, `_template/`, any other modified docs. **Do not commit before step 5** — the devlog entry must be in the same commit as the work it covers.
10. Push to `origin main`.
11. Update Claude memory at `/Users/Venkat/.claude/projects/-Users-Venkat-Dropbox-Code-protocol-institute-humboldt/memory/` — anything non-obvious not already in CLAUDE.md.
12. **[REQUIRED]** Post the wrapup checklist.

---

### Dev-log entry schema

Required fields — every entry, every session:

```
## YYYY-MM-DD (session N) — Short descriptive title

**Tracks active:** T1 / T2 / T3
**Daemon PID:** [PID] (or "not running")

[Body: what changed and why. Explain reasoning behind decisions, not just what files changed.
Name the current state of affected subsystems after the session ends. Note anything that
closes off alternatives or locks in a direction. A three-sentence entry is fine for a short
session. Zero sentences is never acceptable.]

**Open (next session):**
- [item]
```

---

### Wrapup checklist (post at end of every session)

```
SESSION WRAPUP — [YYYY-MM-DD] — session [N]
══════════════════════════════════════════════════
Tracks active: [T1 / T2 / T3]
Daemon PID: [PID or "not running"]

 1. [T1] Notebook entry written ........... [✓ | — no T1]
 2. [T1] research/agenda.md updated ........ [✓ | — no T1]
 3. [T1] Laws/hypotheses YAMLs updated ..... [✓ | n/a | — no T1]
 4. [T1] Reading notes updated ............. [✓ | n/a | — no T1]
 5.      dev-log.md entry written ........... [✓ | ✗ EXPLAIN]
 6.      status.md updated .................. [✓ | ✗ EXPLAIN]
 7.      CLAUDE.md updated .................. [✓ | n/a]
 8.      Template scan ...................... [✓ no changes | ✓ updated: ___ | n/a]
 9.      Committed .......................... [✓ | ✗ EXPLAIN]
10.      Pushed ............................. [✓ | ✗ EXPLAIN]
11.      Claude memory updated .............. [✓ | n/a]
══════════════════════════════════════════════════
```

---

### Keys/env (any track, if changed)

New env vars: update `.env.template`; add to `../.env.keys`; add row to `../admin/keys.md`.

## Anthropic API key (changed 2026-10-07)

humboldt now has its own key: `ANTHROPIC_KEY_HUMBOLDT` in `protocol-institute/.env.keys` — service account `humboldt`, Developer role, scoped to the PI workspace. `humboldt/.env` already carries it as `ANTHROPIC_API_KEY`. The launchd daemon was restarted 2026-10-07 and now runs on it. The `humboldt-site` Pages secret was updated the same day, **but Pages secrets only reach new deployments — the live site keeps the old key until `humboldt-site` is redeployed.** `humboldt.exe.xyz` currently holds no code or key. Plan: `Code/anthropic-key-plan.md`. Do not copy the old shared key into new files.

**Follow-ups: resolved 2026-11-23 (s42).** (1) The redeploy was already done: the daemon runs `publish-site` from THIS working tree after each notebook entry, so it had deployed to production a dozen times since 10-07. Uncommitted site edits go live on the daemon's next publish, so commit or deploy deliberately. (2) `daemon/costs.py` prices fixed. (3) Presence caching dropped: measured at ~$1/month for the whole daemon, with calls days apart, so the cache would only ever be written. Original text, for the record: (1) **redeploy `humboldt-site`** with the normal deploy flow (`wrangler pages deploy dist`) — Pages secrets only reach new deployments and direct-upload deployments cannot be retried, so the live site still uses the old shared key until then; (2) `daemon/costs.py` prices Haiku 4.5 at $0.80/$4.00 per MTok; the current rate is $1/$5 (c3po's table has it right), so logged spend is understated; (3) `agent/synthesizer.py` already supports `cache_system=True`; `daemon/presence.py` (7 call sites, ~3.5k input tokens, Sonnet 4.6) is the best uncached candidate — see `Code/anthropic-key-plan.md` §4.
