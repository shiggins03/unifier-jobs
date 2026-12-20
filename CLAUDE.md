# unifier-jobs

Aggregates job postings mentioning Oracle Primavera **Unifier**. A posting must
say "Unifier" — nothing else qualifies. The old tier-2 keywords (P6/OPC/PIF/OIC)
were removed 2026-08-07 by owner decision: "I don't want it if it doesn't
specifically call out unifier." Do not re-add them without asking; see the note
in `config/keywords.yaml` for how, and why it was dropped.
Runs daily at 11:00 UTC via GitHub Actions; publishes a static dashboard to GitHub Pages
(https://shiggins03.github.io/unifier-jobs/). Owner: shiggins03 (solo project).

## Hard rules — never break these

1. **Never guess any displayed field.** Salary/comp, posted date, location, remote status,
   description: shown verbatim from the source or "Not listed". No estimates, no paraphrasing,
   no inferred dates. Sorting may classify stated data (e.g. Brooklyn → NYC bucket), but the
   displayed value stays verbatim.
2. **Free tier only.** Never add a paid API or service, even as an optional fallback,
   without the owner's explicit consent in that conversation.
3. **No LinkedIn/Indeed in the automated loop** — anti-bot walls and account-ban risk.
   Their content arrives indirectly via aggregator APIs.
4. **Direct listings are the product.** Aggregator APIs (JSearch/Adzuna/Jooble) are
   discovery only: resolve each hit to the employer's own ATS posting, add that employer to
   the roster, discard the board copy. Bulk staffing-firm spam goes to quarantine, not the
   dashboard. Scope: US + remote-US only.
5. **Triage agent output is config-only, via PR** — it proposes roster/config changes for
   review; it never writes job data directly.

## Layout

- `scraper/` — deterministic fetch/parse/dedup/publish (Python, stdlib+requests+yaml only)
- `config/companies.yaml` — monitor roster; per-source quirks are commented inline there
- `data/jobs.jsonl` — job store; `needs_triage.json` — agent queue (entries are never
  deleted; set status handled/ignored); `health.json` — per-source run counts
- `docs/index.html` — generated dashboard (do not hand-edit; edit `scraper/site_gen.py`)

## The artifact (live mobile/claude.ai view)

- URL (stable, redeploys in place): https://claude.ai/code/artifact/608cd631-fd87-4549-a241-6558b72d13c3
- Source of truth: `artifact/unifier-job-watch.html` in THIS repo. Edit it here,
  then publish with the Artifact tool passing `url:` = the URL above (any session
  from the owner's account can do this; without `url:` you'd mint a new address —
  never do that). Favicon stays 📡.
- Data contract: the page reads ONLY `data/feed.json` (keep it under ~100KB;
  descriptions live in `data/descs/{id}.txt`, lazy-loaded per card) through the
  user's claude.ai GitHub connector (`server: "GitHub"`, tool
  `get_file_contents`, args `{owner, repo, path}`).
- HARD-WON WIRE FORMAT (do not regress): in the artifact runtime,
  get_file_contents returns content blocks
  `[{type:"text", text:"successfully downloaded ... (SHA: ...)"}, {type:"resource", resource:{uri, mimeType, text:<FILE CONTENT>}}]`
  and `payload` is just the useless message string. The page's `fileStrings()`
  reads resource blocks + strips the SHA prefix — keep that parser, and keep the
  raw-event debug dump (20s timeout box) that diagnosed it.
- Keep the page's sort/badges in sync with `scraper/site_gen.py` when either changes.
  That includes the "new" window: the page reads `feed.new_window_days` and
  measures from `feed.updated`, never the viewer's clock.
- Role filtering: `ui.roles` is show-only, `ui.hideroles` is exclude. **`hideroles`
  defaults to `["field"]`** — the owner is a systems person and asked for
  welding/superintendent postings to be weeded out; the chip toggles it, "Clear
  filters" releases it, and the count line always says how many are hidden, so
  nothing is dropped silently. Turning on a role's show-only chip releases its
  hide chip (and vice versa) so the two can't render an empty list. The static
  dashboard has no chips, so `site_gen.py` gives field roles their own collapsed
  section instead — keep the two surfaces equivalent.
- Applied-tracking lives ONLY in the artifact (localStorage key
  `ujw-applied-v1`, job id -> ISO tick date). Job ids hash
  company|title|location, so a tick survives daily re-fetches. It is
  per-browser, NOT synced across devices and NOT in the repo. Ticking updates
  the card in place rather than re-rendering, so an open description stays
  open — keep that if you touch the handler.

## US-only scope filter (`filters.is_non_us`)

Three layers: `NON_US` (unambiguous countries/metros — always foreign),
`AMBIGUOUS_CITY` (names shared with US towns — foreign ONLY when no US marker
is present), `US_MARKER` (states, abbreviations, "remote"). Both failure modes
are costly: a missed metro puts out-of-scope jobs on the board, an over-broad
pattern silently deletes real US jobs. **Never add a city to `NON_US` without
checking for a US namesake** — Greece NY (pop 96k), Panama City FL, Vienna VA,
Athens GA, Warsaw IN, Aberdeen SD all exist; those belong in `AMBIGUOUS_CITY`.
`\b` boundaries matter: `india` must not match "Indiana".
`python -m scraper.test_filters` asserts both directions — add a case for every
pattern you add. Scope is re-applied to the whole store each run, so tightening
the filter retroactively purges stored postings.

## Role classifier (`config/roles.yaml`)

The owner is a Unifier SYSTEMS person (admin/config/integration/development),
NOT a construction engineer or scheduler — but Bechtel's welding field
engineers and Turner & Townsend's schedulers match because Unifier/P6 appears
in their boilerplate. `classify_role()` tags each posting systems / controls /
field / unclear, surfaced as artifact filter chips and a muted card badge.
- DERIVED, not stated: it is a filter tag in the same category as the metro
  sort bucket. Hard rule #1 still holds — title/comp/location/description
  render verbatim, and both surfaces say so in the footer.
- Title hits outweigh body hits (title_weight), because boilerplate mentions
  are the exact false signal this defeats. Ambiguous => "unclear", never
  guessed into a bucket, so a hide-filter can't silently drop a real job.
- Highest-precision signal is `unifier` in the TITLE => systems. Without it
  Oracle's "Senior Principal Consultant-Oracle Primavera Unifier" and NYP's
  "Facilities Systems (Oracle Unifier)" both fell through to unclear.
- REVERSED 2026-09-11 — bare sibling-platform names (Kahua, EcoSys, Procore,
  e-Builder, Aconex) are NO LONGER a systems signal, and must not be re-added.
  The old rule assumed a competitor list marks platform work. True for an
  implementation consultancy; FALSE for owner's-rep / CM firms, where those
  tools are simply the software site staff USE. Luster's Office Engineer,
  Change Manager and Resident Engineer each named three of them, hit the
  min_score of 3 on tool names alone, and landed in "systems" — construction
  jobs tagged as the owner's target work, which is exactly what the tag
  exists to prevent. The Deloitte role the names were added for is unharmed:
  it scores 7 on real implementation language (pmis + project management
  information system + configuration and implementation + system
  implementation). Two OTHER Deloitte reqs correctly fell to "unclear" —
  they name Procore/Kahua only in a passing tool list.
- A title naming the PRODUCT (`unifier`, `primavera`) is the strongest signal
  and beats body accumulation. Safe against "Primavera P6 Scheduler": it hits
  systems AND controls, and a tie resolves to "unclear", never a wrong bucket.
- Construction-execution titles are enumerated in `field` (resident engineer,
  construction inspector, quality manager, utilities coordinator, work
  control, permit writer, loto, subcontract technical representative) and
  contract/doc work in `controls` (office engineer, change manager), so a
  title hit decides the bucket outright instead of leaving them to body noise.
- Tune the term lists in roles.yaml; no code change needed. ALWAYS diff the
  whole store old-config-vs-new before committing a term-list change — a
  broad term can silently migrate whole employers between kinds.

## Hand-copied comp (`config/comp_overrides.yaml`)

Meta renders its pay range client-side: it is in neither the job_details HTML
nor the schema.org JSON-LD (which has no `baseSalary`), so no server fetch can
ever see it. An override supplies that string, COPIED VERBATIM from the live
posting, keyed by URL substring. It fills an empty comp only — it can never
replace or contradict what a feed reported — and the card is badged "comp
copied by hand" on both surfaces so provenance is never ambiguous. Hard rule #1
is intact: the exception is to how the string is obtained, not to what may be
shown. Delete entries when postings close. Does not scale to every Meta job by
hand; the scalable fix would be rendering their pages with a headless browser,
which nobody has asked for yet.

## Adding a job from a direct link (`config/seed_jobs.yaml`)

The escape hatch for employers whose sites refuse automated clients (MTA,
Port Authority, NYPA, Burns & McDonnell, MARTA...). Paste the job URL plus
whatever fields can be copied VERBATIM from the posting; it renders as a
normal direct listing badged "manual". Hard rule #1 is unchanged — copy, never
paraphrase or reconstruct a title from the URL slug; omit what you can't copy
and it shows "Not listed". Give `tier:` explicitly when no description was
copied, since the keyword filter would otherwise see only the title. Seeds are
"seen" every run, so they never age out — delete the entry when it closes.

## JSearch free tier does NOT include search (verified 2026-07-30)

A live key on RapidAPI's free plan (X-RateLimit-Requests-Limit: 200) reaches
JSearch fine — /job-details, /estimated-salary, /company-job-salary all
return 200 — but /search and /search-filters answer 404 "Endpoint does not
exist". 27 path variants plus POST were swept: it is plan gating, not a
rename. The working endpoints are useless here (/estimated-salary would
violate hard rule #1 anyway). fetch_jsearch now treats that 404 as
"unavailable" instead of a failure so it stops raising daily health warnings.
NEXT CANDIDATE: Adzuna — direct API, not a marketplace with per-endpoint
gating, and its search endpoint is the core of the free developer tier.

## Key-free aggregators: searched, none viable (2026-07-30)

Hunted a zero-key, zero-human route for the Cloudflare-walled employers
(MTA et al). All dead — do not re-run without a new candidate:
- The Muse public API: `q` is not real full-text; "unifier" returns LPN /
  PCB Technician / Retail Merchandiser.
- governmentjobs.com/jobs?keyword=: stems to "unif" — hits are Unified
  Sports Coach / Reunification / Unified Family Court. No MTA (not NEOGOV).
- jobs.apta.com: reachable, but "unifier" occurrences == query-echo count,
  i.e. no real Unifier postings; also has an all-jobs fallback on no match.
- Careerjet (403 without affiliate id), careersingovernment (0),
  transitjobs (404), statejobs.ny.gov (404).
The coded JSearch/Adzuna/Jooble adapters remain the only automated route,
and each needs one free API key in repo secrets.

## TheirStack as a discovery source (evaluated 2026-09-10)

theirstack.com/en/technology/oracle-primavera-unifier lists companies whose
job postings mention Unifier. Legitimate vendor, but: their data SOURCE is
"career sites, ATSs and job boards" — the same postings this pipeline already
reads — so paying them buys a rebadged view of our own input, plus company
names. Free page shows 10 of 128 North America names; the rest needs an
account and credits ($109 one-time / $49 mo). Not worth it, and account
creation is the owner's to do, not Claude's. Re-read the free page
periodically for NEW NAMES only — that is the part we cannot generate.

Names checked from that page (2026-09-10): OnIndus and Luster National were
already on the roster; LA Metro already a dead end; PharmEng is Canada.
Peloton Consulting Group ADDED. Failed, with reason — Gaea Global and WVU
(careers pages reachable but no ATS of any kind), CWA (careers URLs 404),
Brio Solutions (403/522, 3 employees), Metropolitan Airports Commission
(NEOGOV, see below).

## NEOGOV / governmentjobs.com is closed to scripts (FINAL 2026-09-10)

Confirmed on the MAC agency: identical HTML for any keyword including a
nonsense string, zero job links in source, no embedded JSON, `/jobs.json`
404, `api.neogov.com` 401. This independently reproduces the LA Metro
verdict. Do not spend probe time on NEOGOV agencies; use `seed_jobs.yaml`
for a specific posting instead.

## Candidate sweep from an LLM-generated list (2026-09-10)

The owner supplied a Gemini list of ~54 claimed Unifier users. Treat such a
list as CANDIDATE NAMES ONLY — the "uses Unifier" claim is unverified and
several entries were wrong or duplicates (Broadpin IS Project Partners
rebranded). It does not matter: the keyword filter is the arbiter, so the only
question per name is "is there a scriptable endpoint".

22 were already on the roster. Of the 32 new names, probed and resolved:
- ADDED: NewYork-Presbyterian (phenom), AT&T (workday att/ATTGeneral),
  Cleveland Clinic (workday ccf/ClevelandClinicCareers).
- SKIPPED, Mayo Clinic (oracle_orc fa-euwp CX_1, inventory 1415): its
  "unifier" keyword returns 23 unrelated clinician roles (ophthalmologist,
  optometrist, surgeon) — pure ORC fuzz costing 23 detail fetches a day for a
  speculative claim. If revisited, use `search_query: primavera` (returns 0
  today, so no noise). Note CX_1003/CX_1001 return total=0; CX_1 is correct.
- NOT SCRIPTABLE / no ATS markers: AECOM, Skanska USA, Kiewit, KPMG,
  Cognizant, Capgemini, Chevron, Shell US, Qualcomm, LoadSpring.
  Jacobs 202, HCA 403, LAWA + Stellar Services 404, Ten Six SSL error,
  Hitachi Vantara + Southern Company connection errors.
- ATS found but NO ADAPTER (future work, in rough value order): Fluor and
  ExxonMobil (successfactors — deliberately skipped, the EY note above
  explains why that adapter floods triage until it gets a description
  selector), Kaiser Permanente (avature/taleo), Chicago Transit Authority
  (taleo), Gilbane (icims — note MARTA's icims returned 405 "Human
  Verification", so expect the same), Balfour Beatty US (dayforcehcm).

## Diagnosing endpoints (the probe workflow)

Claude-session sandboxes usually can't reach career sites (proxy policy), but
GitHub Actions can. `scraper/probe.py` + `.github/workflows/probe.yml`
(workflow_dispatch only): write probes into `main()`, push, dispatch, read the
Actions log, iterate. `run_adapter()` exercises a real adapter end-to-end
before trusting it in the daily run. Keep `main()` empty between
investigations.

## Current state (update this section when you change it) — as of 2026-12-20

- **Blind-spot audit: a monitor can be healthy and still miss jobs.** Two real
  gaps, both silent (inventory fine, no warning), hid 15 live US postings:
  - **Meta's search is not full-text.** "unifier" returned 2 of 10 live
    postings naming it. `fetch_meta_graphql` now also sweeps
    `META_WIDE_TERMS` (100 per term) and lets the keyword filter read each
    description; non-matches go in the same 7-day cache as Workday
    (`data/workday_checked.json`), so ~220 detail reads cold, ~10 warm.
    Wide-net hits with unreadable text are NOT triaged (only exact-term hits
    are). Stored postings that slip out of the ranking are re-checked on their
    own page: a closed Meta posting serves no JSON-LD.
  - **ORC postings have three text fields.** The adapter read only
    `ExternalDescriptionStr`; Unifier is often under
    `ExternalResponsibilitiesStr` / `ExternalQualificationsStr`. `_orc_text()`
    joins all three (not the corporate boilerplate). Recovered 5 Oracle + 2
    Hill postings.
- Method, if repeated: run each adapter with broad terms (project controls,
  construction, capital projects, PMIS, primavera), keyword-filter the text,
  diff against the "unifier" search. An audit that reuses the adapter shares
  its parsing bugs — that is how ORC first looked clean. Also compare raw fields.
- Result for every other search-based monitor: no US posting missed. Workday
  reads only the first 20 hits; paging past it for NVIDIA, Intel, Booz Allen,
  AtkinsRéalis (all) and Accenture (first 400 of 1,106) found nothing in the US.
- Google: 443 construction/project-controls postings read, none name Unifier.
  Its "unifier" search stems to "unify/unified". The monitor still only checks
  the "primavera" results page, so a posting naming Unifier but not Primavera
  would be missed; the page embeds full job JSON (`ds:1`) if an adapter is
  ever wanted.
- Data-center firms checked 2026-12-17, zero Unifier postings, NOT added: QTS,
  Vantage, STACK, Aligned, CyrusOne, Equinix, Flexential, T5, Rowan, Stream,
  HITT, Fortis, Southland, Primoris, Faith Technologies. Lambda (Ashby, no
  adapter here) had two cost roles naming Unifier; not added, owner not asked
  for it yet.

## Previous state — as of 2026-11-19

- **Workday is rate-limited on the GitHub runner — HTTP 429 from Cloudflare.**
  From ~2026-11-16, 15 of 17 Workday monitors hit `fetch failing (3 runs)`.
  Probe round 2026-11-19: every tenant answers 200 JSON from a residential
  IP with either UA, but the runner gets Cloudflare 429s — intermittently (AT&T
  went 200 then 429 on consecutive requests; "healthy" Micron got 429 too), so
  it is rate-limiting of shared datacenter IPs, not a block and not headers.
  Fix is to be a smaller, politer client — never evasive (no proxies, no UA
  spoofing):
  - `_wd_request`: 1.5s pause before every Workday request, one retry on 429
    honouring Retry-After (capped 30s).
  - `sources.KNOWN`: postings already stored reuse their description AND
    stored location (the id hashes location; search gives "2 Locations" where
    the detail page gives a city, so swapping them mints duplicates).
  - `sources.CHECKED` / `data/workday_checked.json`: postings read in the last
    7 days that were foreign or didn't mention the keyword are skipped. Only
    recorded when the description actually loaded — a 429'd detail fetch also
    yields no tier, and caching that would hide a real job for a week.
    FOREIGN postings were the bulk of the waste (Israel/China/India/
    Philippines…), dropped by the US filter before any cache saw them.
  - Measured: 162 → 36 Workday requests per run (warm cache); 0 qualifying US
    postings cached as negatives. Cold first run is still ~162, paced.
  - IP-level throttling, CORROBORATED externally 2026-11-19: other GitHub
    Actions scrapers logged the same Workday 429s Nov 15-18, 2026 (e.g.
    Emjumaev/FAANG-2027-Internships-Tracker-Europe#22, morriswong/
    jtbf-scrape-runner issues), and a dev.to write-up ("The public job APIs
    behind 10,000 career sites…", Nov 16) states Workday rate-limits each
    client IP across ALL its hosts — ~1/4 of sites 429 from a cloud IP vs
    almost none from home. No official Workday/Cloudflare statement found.
  - Our probe: Pfizer and Intel stayed 429 across 0/15/45/105s with no
    Retry-After. After pacing, the first run got 6/17 tenants (was 2/17).
  - NOT proven unfixable. An earlier note here said "backoff cannot fix this;
    do not keep tuning it" — that overstated a 2-tenant, 105s probe. The same
    dev.to author cut Workday failures 796 -> 14 with one limiter shared
    across all Workday hosts plus escalating retries (1.5/3/6/12s), and
    naveenmorla1901/job-tracker#7 reports zero-429 runs after capping
    concurrency with longer backoff.
  - 2026-11-23 SHIPPED that next step (owner asked to "fix the lottery"):
    `_wd_request` now retries 429s at 1.5/3/6/12s (honouring Retry-After),
    with a shared adaptive pause (1.5s, grows x1.5 on 429 to 3s max, eases
    x0.9 on success) and a run-wide 480s retry budget so a fully blocked run
    can't blow the workflow timeout (raised 30 -> 45 min). Each run logs a
    `workday: N requests, N throttled, N recovered, N gave up` line — read it
    before tuning further. Baseline before the change: 6/17 then 3/17 tenants
    succeeded (2026-11-19/20). If it still doesn't hold, the remaining free
    option is a self-hosted runner (see the public-repo caveat above).
  - RESULT 2026-11-23 (run 45288793813): FAILED. `workday: 143 requests, 137
    throttled (429), 3 recovered by retry, 46 gave up` -> 3/17 tenants, no
    better than the old code (6, 3, 5 of 17). 96% throttled = that runner IP
    was effectively blocked; retries cannot outlast that. The dev.to fix
    worked for a CONCURRENCY problem; ours is IP reputation (we were already
    sequential). Run time 10 -> 17 min. Do not tune backoff further. The only
    real fix is a different IP: self-hosted runner on the owner's PC (open
    owner decision), or accept partial Workday coverage.
  - Data integrity holds regardless: a failed search returns ok=False, so
    expiry skips the source (no false "gone"); stored postings are served from
    KNOWN without a detail fetch, so a throttled detail can't blank them.
  - Free, non-evasive ways to restore full Workday coverage: (1) self-hosted
    Actions runner on the owner's PC (residential IP answers 200) — but the
    repo is PUBLIC, and GitHub warns self-hosted runners on public repos let
    fork PRs run code on the machine; workflows must stay schedule/dispatch
    only. (2) Accept partial coverage; the Adzuna discovery net backstops
    Workday employers. Owner decision pending as of 2026-11-19.

## Previous state — as of 2026-11-11

- **Edited postings no longer leave a phantom duplicate** (`_edited_postings`
  in main.py). Ids hash company|title|location, so a retitled or relocated
  posting arrives under a new id while the old record lingers 2-7 runs. The
  URL is the real identity, trusted only under a strict rule: drop an active
  record that is UNSEEN this run when a DIFFERENT record from the SAME source
  with the SAME url WAS seen. Safe against generic shared careers URLs (both
  seen → untouched) and failed sources (nothing seen → nothing dropped).
  Trigger: Digital Links retitled Adzuna ad 5956289258 from "Unifier Tester"
  to "Unifier Functional Consultant" and the board showed both.
- Digital Links Inc (Chantilly/South Riding VA) is a small third-party
  staffing firm; its Unifier postings never name the end client and are
  1099/C2C. Currently visible; whether to blocklist them is an OPEN owner
  decision (raised 2026-11-11, not yet answered). Their "C2C" sits in the
  description, which the blocklist deliberately does not scan (scanning
  descriptions would quarantine legitimate contract work).

## Previous state — as of 2026-10-28

- **"New" now means first FOUND within 7 days** (`site_gen.NEW_WINDOW_DAYS`,
  `found_recently()`), not "arrived this run". The old one-run flag vanished
  the next morning, so anything that landed between the owner's visits was
  never marked. Both surfaces: green "new · Oct 27" badge + green card border;
  Pages gets a compact "New this week" list at the top (field roles excluded,
  mirroring the artifact's default Hide-field); the artifact gets a "New this
  week" chip, a tappable "N new this week" count in the header, and a "Newest
  found" sort. Under the chip, board finds render unfolded. `first_seen` and
  `new_window_days` are now in feed.json. first_seen is TRACKER metadata, so
  it is always labelled "found", never presented as a posting date.
  `first_seen` survives gone→active reactivation and board→direct promotion,
  so a job that blips doesn't come back as "new".
- **Reposts aren't "new"** (`main._mark_reposts`, flag `reposted`, muted
  badge on both surfaces). Same company + title + a shared location segment
  as a listing found earlier and live within 30 days. Prompted by Luster on
  10-27 closing its per-city reqs and re-posting them as multi-city listings
  (new ids) — 10 of that week's 25 "new" were reposts. The shared-location
  requirement keeps the same title in a NEW city counted as new. 38 Luster
  per-city reqs closing on 10-28 is that consolidation, not a monitor fault.
- **Project Partners was blind 10-22 → 10-28.** ClearCompany retired HRM
  Direct boards; projectp.hrmdirect.com 301s to a JS shell, the adapter parsed
  0 rows, and both live reqs were falsely marked gone 10-23. New
  `clearcompany` adapter (public careers-api JSON). Job ids were kept stable
  on purpose (office + "United States" location string) so the reqs
  reactivated with their August first_seen instead of reappearing as "new".
  `_merge` now moves a direct job's `source` to the monitor that re-saw it —
  otherwise expiry (keyed on source) could never retire it again.
- **Roster `aliases:`** — matched by `roster_match`, site_gen prestige, and
  the artifact's tier badge. Broadpin → Project Partners (its Adzuna copy was
  posing as an "unknown employer"), Metropolitan Transportation Authority →
  MTA (still disabled/Cloudflare, so its Adzuna finds stay as board finds but
  now carry the tier B badge), SNC-Lavalin → AtkinsRéalis.
- **Added AtkinsRéalis** (Workday slihrms/Careers — see note; scope filter
  gained `WD_COUNTRY_PREFIX` for raw "CA.QC.Montréal" ids, CA = Canada there)
  and **PMA Consultants** (new `lever` adapter). Both found via Adzuna triage.
- Checked and NOT added: Consumers Energy (SF CSB works via the existing
  adapter, zero Unifier postings — the 7-firm "Energy Supply Software
  Configuration Analyst, Jackson MI" swarm names no client, so treating it as
  Consumers would be a guess); Crystal Management (site times out; its
  Unifier Consultant stays a board find); TheirStack free page (only new
  names are non-US).

## Previous state — as of 2026-09-23

- Added Booz Allen Hamilton (workday bah/BAH_Jobs) — found by the discovery
  net, 3 Norfolk roles with stated comp. NewYork-Presbyterian, AT&T, Cleveland
  Clinic added 09-10; Peloton's $140-220k req closed 09-20 (owner applied, was
  rejected — the closure is expected, not a monitor fault).
- **Hard rule #4 now applies to the STORE, not just incoming records.** Active
  board-sourced jobs are purged at store load once their employer becomes an
  enabled monitor. Previously the check only rejected new arrivals, so copies
  captured before an employer joined lingered ~7 runs — Booz Allen showed 6
  entries for 3 jobs because Adzuna titles them "...with Security Clearance"
  and locates them "Norfolk, Norfolk City" vs Workday's "Norfolk, VA", so the
  company|title|location id never matched. CLOSED board copies are kept
  deliberately: they are capped in the "no longer listed" section and serve as
  evidence — NYP earned its monitor off exactly such a record.
- **The "zero results for 3+ runs" warning now requires `inventory is None`.**
  A source reporting healthy inventory with zero keyword matches is just a
  listing being filled; it fired for Peloton while the endpoint served 42
  reqs. Warning on the normal life cycle trains the owner to ignore the
  banner. `inventory == 0` and `fail_streak >= 3` still warn, and
  inventory-less sources (generic_page and friends) still warn because there
  "quiet" and "broken" are genuinely indistinguishable.

## Previous state — as of 2026-08-12

- 32 of 48 enabled. Added Con Edison (oracle_orc ejcu/CX_1033 — NYC utility,
  top metro), Duke Energy (workday dukeenergy/search, inventory 61, 0 matches
  today), Moss, Argano.
- EPMA rewired generic_page -> new `jobvite` adapter: epmainc.com only iframes
  jobs.jobvite.com/epma, so it had been blind. Jobvite job pages carry full
  schema.org JobPosting incl. baseSalary. Now reads all 9 of their reqs.
- **The iframe class of bug has now bitten three times** (Consertus/Workday,
  Project Partners/HRM Direct, EPMA/Jobvite). When a `generic_page` monitor
  looks quiet, grep the careers page for an `<iframe>` and for ATS hostnames
  BEFORE believing it.
- Shared schema.org helpers `_ld_jobposting/_ld_text/_ld_location/_ld_salary`
  in sources.py — reuse them for any new ATS that publishes JSON-LD.
- oracle_orc inventory now comes from an UNFILTERED count. It previously
  reported the keyword hit count, so a legitimate zero-match day looked like a
  dead endpoint and would have fired a false "monitor may be blind" warning on
  all four ORC monitors.
- Known Unifier employer NOT yet monitored: State of Mississippi Dept. of
  Finance & Administration (runs Unifier 21.12.4+). Their contract roles reach
  the market through body shops (Accord, SR International, Info Origin, HCL
  Global — all blocklist candidates); governmentjobs.com/careers/mississippi
  showed 0 unifier hits, so there is no direct posting to scrape today.

## Previous state — as of 2026-08-07

- **Unifier-only board.** Tier 2 removed: `keywords.yaml` has no `tier2:` block,
  `keyword_tier()` treats it as optional, `main.run()` purges stored postings
  whose tier isn't live (keyed off the STORED tier, never re-derived — a
  tier-1 job whose description failed to fetch, or a manual seed that declared
  its tier, must survive). Dropped ~30 postings, mostly Turner & Townsend.
  Both surfaces lost their "Related keywords" section and the artifact its
  "Related (P6/OPC…)" chip; the artifact also filters the feed to `tier === 1`
  so a cached feed can't leak tier-2 into the board-finds/gone sections.
- Direct monitors still search "unifier" only. Widening them to also query
  "primavera" was tried and reverted the same day — it surfaced OPC/P6 roles
  that are now out of scope by definition.
- Added Moss (tier B, workday mosscm/Moss_Careers) — ENR top-65 GC building an
  in-house Oracle team. Note: under Unifier-only rules they currently have
  **zero** qualifying postings; kept on the roster because they are an active
  Oracle/Primavera shop likely to post one.

## Previous state — as of 2026-08-06

- Added Argano (tier B, oracle_orc CX_1 on fa-eyau-saasfaprod1) — Oracle
  consultancy that bought Oracle Primavera partner American Process Management
  in Apr 2026. Endpoint verified end-to-end 2026-08-06: their Oracle Cloud PPM
  Delivery Architect (US, posted 08-05) qualifies tier 1 (Unifier named under
  requirements as a plus); the Canadian twin is dropped by the US filter.
  Their ORC link is only exposed as the "Join our team" anchor on
  argano.com/careers — the careers page itself has no ATS markers.

## Previous state — as of 2026-07-30

- Tier meaning changed: company tier is now GENERAL-MARKET PRESTIGE/COMP
  (see companies.yaml header), and it leads the sort inside each keyword
  section — an elite employer's desc-mention outranks a boutique's
  Unifier-titled role, by owner preference.
- Tier-A expansion (probe rounds 11-13), all endpoint-verified: Amazon (new
  `amazon_jobs` adapter — public search.json, full-text, nonsense query
  returns 0 so no echo guard needed), Eli Lilly (phenom; CONFIRMED Unifier
  user, 3 US project-controls roles on first run), Johnson & Johnson
  (workday jj/JJ), Pfizer, NVIDIA, Intel, Micron, PwC. 28 of 43 enabled.
- Gotcha: Workday's fuzzy searchText makes NVIDIA/Intel/Pfizer return
  unrelated postings for "unifier" (NVIDIA matches "Unified Memory"). The
  keyword tier filter drops them — expected noise, not breakage.
- Rejected after verification (do not re-add without fixing first): EY
  (SF search works but description selector doesn't match their markup →
  would flood triage), Northwell findly mirror (echoes the query 15x for
  ANY input — blind), Turner Construction csod API (401, token required).
- ALWAYS run an echo/negative control before trusting a keyword search:
  query a nonsense string and confirm the result differs. Round 12 caught
  Northwell this way after round 11 looked like a hit.

## Previous state — as of 2026-07-20

- NYC-focused roster expansion (probe rounds 5-10): ADDED & VERIFIED —
  City of New York (cityjobs.nyc.gov, generic_page with a jid-href
  check_pattern because the search echoes queries), STV (Workday wd5/stv,
  found via stvinc.com link; a NYC "Project Solutions Lead" in first results),
  Hill International (Oracle ORC hcib/CX_1001 via hillintl.com links; new
  job_url_base config generalizes the ORC adapter), Amtrak (new
  successfactors adapter — CSB no-match searches fall back to ALL jobs, so
  results only count when they differ from a nonsense query; 3 NYC project
  controls jobs in first results).
- New-company dead ends documented inline in companies.yaml: Turner
  Construction (Cornerstone SPA), PANYNJ + NYPA (Workday hosts exist, site
  names undiscoverable), NJ Transit/DASNY/SCA (no scriptable endpoints found).
- MTA verdict is FINAL (see its note): Cloudflare on everything, no script
  route; aggregator discovery is the only path. Do not re-scrape.

## Previous state — as of 2026-07-18

- Broken-roster sweep done (probe rounds 1-4, see companies.yaml notes for
  per-company verdicts). Fixed: Oracle ORC (limit=25 truncated the one
  unifier-mentioning req of 27 — now 100, TotalJobsCount as inventory),
  Mass General Brigham (Workday tenant renamed partners → massgeneralbrigham,
  site MGBExternal), Turner & Townsend (new smartrecruiters adapter; their old
  careers domain now redirects to a marketing page). Accenture cxs is
  intermittently flaky, left enabled.
- Confirmed dead ends (disabled, reasons inline in companies.yaml): WSP,
  Burns & McDonnell, MTA, LA Metro, MARTA, Northwell, Petrofac (no US board),
  CDP (no careers page), Compass (no careers page). Most become reachable only
  via the discovery layer — aggregator API keys still not added (dormant).
- Open work: extract Meta + DRMcNatty postings from triage; add aggregator
  keys; Accenture custom-portal adapter if cxs flakiness worsens.
- Gotcha: `generic_page` sources check RAW html, not extracted text — job data on JS-heavy
  sites lives in embedded script JSON.
- Gotcha: Workday cxs searchText is fuzzy — JLL/MGB return ~20 unrelated
  postings for "unifier"; the tier filter drops them, expected noise.
