# Upstream-first release — November 13, 2026

Base: `05199007ecad513b714b244e46b0ab2a9a06279f` (BB 0.49.0). The current eight capability groups and exact affected surfaces are documented in [CAPABILITIES.md](CAPABILITIES.md).

The prior 75-patch queue is preserved under [__archived/01aff-overlay/](__archived/01aff-overlay/). Its chronological descriptions are historical, not an active release definition.

## Retirements

- Artifact format 2 and its compatibility copies: use the native upstream plugin artifact format and rebuild plugins with the matched CLI/SDK.
- Runtime prompt rendering/replacement and Prompt Rules: authored guide wording changes live in their own source patch; interpolated user bodies are not rewritten.
- Old Context Magnet native trace APIs: the Workbench-backed panel remains the supported presentation.
- The custom native admission runtime: upstream's sender hook supplies accept/reject semantics. Message Rules is retired; there is no consumer port or compatibility obligation.
- Obsolete sidebar/timeline cache backports and outdated fixtures: accept the native upstream implementation first.

## Retained database history

The identity and environment bridge SQL bytes and historical receipt timestamps remain unchanged. Unknown migration ledger timestamps now fail before writes instead of receiving branch-specific recognition or replay. The supported identity/context bridges remain. Retired tables/columns are retained and unused; unsupported receipts require an explicitly reviewed offline copy conversion. See [the retirement record](MESSAGE-RULES-RETIREMENT.md).

## Qualification and deployment

The selected source passed 64 typecheck tasks, 63 build tasks on both Mac and Linux, 93 migration tests, 19 authorship tests, two plugin identity-boundary tests and 40 native sender-hook cases. These are source checks; live prompts, plugins, matched daemon protocol and inference still require deployment verification.

# Upstream refresh — November 19, 2026

Base: `df9619d8e8aac4aff00c0c3ff9b8ef4e2823e4f2` (BB 0.50.1 plus 38 main commits; 150 commits after `05199007ec`). The nine-patch queue, including the realtime compression, missed queue wake and optimistic authorship fixes merged after the November 13 release, replays exactly to tree `a126efa48b58ca6b86ef17e226a9da201defbc1b`. Draft PR #29 (`da3e60b81d`) was the process reference; this candidate supersedes it as a base and carries its two CI prerequisites.

## Decisions

- **Migration journal:** native `0157_thread_run_state`, `0158_resume_threads_general_setting` and `0159_machine_teardown_recovery` keep their positions. The downstream `0145_identity_context_bridge` and `0146_environment_secret_classification` entries follow at idx 160/161 with unchanged tags, `when` values and hashes, so installed receipts stay valid; native migrations are newer than both and apply on upgrade. The latest Drizzle snapshot is `0161_snapshot.json`, a three-way merge of the native 0159 snapshot with the downstream schema delta.
- **Persisted thread lifecycle (#7561):** attributed dispatch and provisioning adopt the native lifecycle transaction and `messageSequence`. Native `server.restarted` recovery is not idempotent, so it now runs once before ingress is admitted; the remaining startup recovery stays detached after transactional listener binding and skips the lifecycle step.
- **Provider CLI environment builder (#7722):** the downstream Codex app-server allow-list (`appServerLaunchEnv`/`buildAppServerEnv`) is retired in favor of `buildProviderCliEnv`. Bridge workers start without inherited `BB_*` names and the required Account Pool contribution blanks the central URL/token, so the central credential still cannot reach the app-server. The required-route launch guard and `env_key` selection remain; required-mode usage suppression now reads the probe env.
- **Plugin SDK transport:** the native per-plugin RPC-caller SDK is wrapped once, using the caller SDK that already applies producer message rendering to sends.
- **Removed connect-next (#7809):** downstream shutdown no longer closes the retired tunnel ingress; `@bb/frp-client` is no longer a server dependency.
- **Generated SDK API indexes (#7552):** the handwritten index edits and docs-test changes are retired; upstream generates both.
- **Lint configuration:** the oxlint change is reduced to its single semantic override; the former whole-file reformatting is dropped.
- **SDK version:** `0.6.164+phosphor.df9619d8.upgrade1`. Publishing the matching fork SDK release and repinning plugins are separate delivery steps.

## Qualification

- Exact replay: `scripts/verify` passes; the catalog check reports exact net source coverage for 8 capabilities and 9 patches.
- Install (`--frozen-lockfile`), typecheck plus lint (179/179 tasks), SDK build (4/4) and production build (63/63) pass. The regenerated lockfile only carries the queue's existing Electron 44.11.1 and `@bb/client-core` dependency changes.
- Installed state: a consistent read-only backup of the live `svc:bb` database (126 threads, 23,951 events, upstream through 0156 plus both downstream receipts) migrated through the candidate `initDb` in 103 ms. Native 0157–0159 were applied, history validation passed, `quick_check` was ok, and there were 0 foreign-key violations. A second start was a no-op. The current `main` build also opened the migrated copy, so binary rollback is mechanically possible; it does not maintain native lifecycle rows while running.
- Isolated fresh state (no inherited `BB_*` environment, ports 41886/41887): health was 200 within 2 s, 40 plugins loaded (30 running, 10 disabled built-in defaults), the local host connected, and no error-level logs were written.
- Broad suite: the 15 packages that fail on the current `main` materialization were rerun on both trees without the inherited service environment. The candidate had 52 failed and 17,316 passed tests; the baseline had 56 failed and 16,213 passed. After the refresh fixes, every candidate failure either reproduces on the baseline (identical test names: migration bridge/classification fixtures, contract allowlist, provider parity, CLI index, queue/clear races, fault barriers and others) or passes on both trees in isolation (load-sensitive app, daemon and timeline cases). No candidate-only deterministic failure remains.
- Not established: full CI success (the test jobs were already red on `main`), live behavior of every installed direct plugin, publication of the matching fork SDK artifact, and an observed live activation.


# Upstream refresh — November 30, 2026

Frozen base: `9fc30ffb5112f00391a135bcede4328c57596c76`, 186 commits beyond
`df9619d8e8`. Package `0.50.1` is unchanged upstream, so commit/tree and artifact
hashes identify this release. Host protocol advances 271→285; native SDK advances
0.6.164→0.6.207. The fork SDK is
`0.6.207+phosphor.9fc30ffb.upgrade1`.

Every existing capability was reviewed against the frozen source. The current
catalog is authoritative; the following explains this refresh's decisions.

- Retained state: native migrations0000–0172 and their SQL remain intact.
  Downstream tags0145_identity_context_bridge and0146_environment_secret_classification
  retain exact SQL, timestamps and receipt hashes at journal positions173/174.
  Positions160/161 from the old queue are not installed receipt identities.
  Native0161 snapshot remains unchanged; merged0174 adds the existing downstream
  schema delta to native0172. No applied history is renamed or rewritten.
  Removal path: retire bridge handling only after all supported retained states
  no longer need it; retained historical receipts remain data.
- Trusted authorship: retain durable authors, editors, operation receipts,
  participants and request correlation. Native queue batching, execution-source
  tracking and compact-after-waits own dispatch mechanics. Downstream authors
  follow those paths, including manual compaction. Retry attribution and mention
  targets preserve the earliest matching original request, including absent
  legacy fields; repeated request IDs cannot borrow later actors or targets.
  An explicit DB-owned query preserves this behavior separately from native
  acceptance-bounded timeline lookups. Removal path: upstream must
  supply equivalent verified attribution and immutable operation semantics.
- Shared plugin contracts: retain identity boundaries, facets, execution
  projections, sidebar publication and contribution correlation. Adopt native
  required list limits, Info/rail/outline APIs and skill reconfiguration without
  parallel versions. Native public UI slots do not implement these attribution
  or projection contracts. Removal path: equivalent public native contracts and
  verified consumer adoption.
- Inference: retain required external relay, server-held credential boundary,
  explicit secret classification and provider evidence. Native running-turn
  approval preservation, skill reconfiguration, per-thread sandbox grants and
  Codex command-environment inheritance remain authoritative. Old attach/setup
  fixtures are retired because native environment hooks own setup. Removal
  path: equivalent native relay enforcement, credential provenance and evidence.
- Team navigation: retain participants, viewer identity, composer/queue author
  presentation, native diagnostic detail and Pkl highlighting. New native slots
  are adopted without claiming they replace shared actor/facet state. Removal
  path: verified equivalent native behavior for each retained presentation seam.
- Lifecycle/transport: native #8200 already detaches machine-provider recovery;
  retain only the additional once-before-ingress thread-lifecycle barrier and
  listener-bound detached recovery. Native plugin failure containment and new
  server-access routing coexist with dedicated Tailnet identity ingress.
  Retain `serverNoContextTakeover`: upstream remote compression lacks the
  small-frame threshold semantics covered by the downstream regression.
  Removal path: native equivalent lifecycle ordering, ingress identity and
  threshold behavior with retained consumer tests.
- Integration: retain required package/export, environment, Modal networking,
  browser sandbox and regression integration. Keep native fixtures where the
  owning implementation changed; remove obsolete attach/setup fixture edits.
  The removed runtime-global write-roots option is not restored; native grants
  are per thread. Removal path: reevaluate each residual on the next refresh.
- Prompt wording: preserve the focused authored-source patch under
  PROMPT-POLICY.md “Follow the agreed return route” and “Match the audience”.
  New native guide content remains intact. Removal path: equivalent native guide
  configuration; interpolated message content is never rewritten.

## Current qualification

Source replay/catalog and build/test results are recorded with the exact tree
and artifact receipts during this delivery. Historical checks above describe
older cohorts and do not establish this refresh's runtime acceptance.
Retained-state qualification, direct-plugin consumption and coordinated daemon
protocol285 activation remain separate delivery gates. Native cold-storage
export/import has not been qualified for downstream sidecars; this refresh does
not select a new cold-storage policy.

Frozen source tree: `703cbf858532a046c86ac11675e644b1d06f7194`.
Current qualification establishes exact nine-patch replay and catalog coverage,
122/122 typecheck tasks, 65/65 production build tasks, 61/61 lint tasks, 101
migration tests, seven classification tests, 22 journal/snapshot/schema checks,
80 provider parity tests, 19 compaction tests including the failing-before/passing-after
batch author witness, 85 queue/context/fork/catalog/fault-barrier tests and the
focused sidebar/reconnect/approval checks. The retry repair adds three migrated-
SQLite regressions (two failed before, all pass after) and passes the events query-
cost harness with explicit inherited history growth. The final full-suite receipt is
recorded separately; these counts are source evidence, never live activation.

Known current exceptions: the unmodified new native SQL ownership guard finds
107 retained server/P6R SQL sites, versus 336 on the exact old selected tree
under the byte-identical instrument; its normalized target path/method footprint
adds none. The guard remains red, with no allowlist or weakened expectation.
The native Electron SQLite validation fails because the required prebuild for
its hard-coded Electron44.10.2 fixture is unavailable on this host; an exact
unpatched-target run reproduces it with the same installed external native
package bytes. Three command-discovery fixtures also fail on exact unpatched
target source because the host exposes repository/skill markers under `/tmp`;
those markers are preserved. These are classified limits, not full-green claims.

The SDK archive is `get-bb-plugin-sdk-0.6.207+phosphor.9fc30ffb.upgrade1.tgz`,
SHA256 `6e8967320da1bb07227e78c4059fac3ef41c7b9960d555caa1c3e077cf4ffb0e`.
Native compatibility stays0.6.207; SemVer build metadata identifies the fork.
Publication and direct-plugin adoption are separate receipts.


The final repaired-tree full suite ran `turbo run test --continue --concurrency=1`
with normal warm cache access and a child environment stripped of runtime BB
configuration and real provider credentials: 121/124 tasks passed (113 cached),
with five assertions failing across three packages. The remaining failures are
one native Electron prebuild fixture, three native command-discovery fixtures,
and the retained SQL ownership guard described above. Exact native baselines
reproduce the Electron/discovery failures; the identical SQL guard observes
336 occurrences on the old selected overlay and107 on this target. All107
remaining query/import expressions match the old source by path, token content
and multiplicity, ignoring only trivia and optional trailing commas. The full
per-occurrence capability/source-binding proof is retained in the delivery's
`sql-owner-capability-proof.json`; the unchanged guard SHA256 is
`600133bc6f3f1634bde2c4189f9206399cb07775c8acdc16556b9ac279b7fa20`.

The retained P6R sidecar schema, migration runner and store remain server-owned
on the BB SQLite connection, including `__p6r_migrations`, contributions,
attempt/input lineage, operation receipts, queued dispatch and participant
watermarks. Native DB data-module cost/plan enforcement does not cover that
server subsystem. No ownership exception or guard relaxation is installed.
The new earliest-original-request lookup is DB-owned and its present/missing
query-cost cases pass. An earlier restricted broad run exposed cache-write
errors and timing failures; no source changed between it and the final run.
The affected integration files pass25/25 in isolation on both this target and
unpatched9fc30ffb, with the same one-worker command. Classification7/7 and
workflow4/4 also pass independently. These observations do not establish a
specific cause for the earlier timing failures.

Required external-pool routing currently covers Claude/Codex only. Unsupported
native ACP providers, including new `acp-antigravity` and `acp-fx`, can use their
own accounts when installed/enabled. A selected deployment claiming all admitted
company inference uses the pool must apply native provider-disable settings
and verify its cohort. This refresh adds no arbitrary provider-ID core guard or
new relay feature; live routing acceptance remains a deployment obligation.

The operative retained-state route preserves a coherent raw main/WAL/SHM archive
and qualifies one restored clone through the separately reviewed single-copy
instrument. The optional compressed-standalone converter extension was omitted
from selected source; its developed diff/refusal proof is retained in delivery
evidence. The original offline operator converter remains byte-identical to the
previous fork source. No checkpoint assumption, runtime bridge or live converter
use is introduced.

Historical source notes preserve introduction-era names:
`docs/environment-diagnostic-classification.md` describes protocol240;
`docs/p6r-required-inference-upstreaming.md` names the former patch0058.
For this frozen cohort the actual selected protocol is285 and that residual
belongs to `0004-inference-relay-and-provider-evidence.patch`, as recorded in
the current catalog. These historical labels are not current wire/queue IDs.
The admission catalog likewise distinguishes protocol240 introduction from its
continued selection under285. These reading clarifications do not change the
locked runtime tree or artifacts.

# Upstream refresh — December 11, 2026

Base: upstream release 0.52.0, `d7a3c5d715` (465 commits beyond `9fc30ffb51`).
Native SDK 0.6.255; fork SDK version `0.6.255+phosphor.d7a3c5d7.upgrade1`; host
protocol 297. Result tree `9cc979cdb9a2092379368288279b0e798282b230`.

## Decisions
- Retired: the Electron 44.11.1 security pin (upstream ships 45.6.1), Modal
  sandbox Tailnet networking (no deployment uses Modal), the downstream rule
  rejecting empty queued content (upstream #9031 allows it).
- Migrations: native 0173-0180 are intact; the two downstream bridge entries
  move to journal positions 181/182 with unchanged tags, timestamps and hashes.
  Downstream threads columns are staged and restored across native rebuilds
  (0180 drops them otherwise). Receipt hashes are checked before writes. The
  whole-database foreign key check runs only on transition starts.
- Environment diagnostics: Cole kept the visible-values policy. Upstream's
  `recordValue` carries it; the provider-env-values pruner is disabled; legacy
  conversion drops only masked markers.
- Authorship: upstream users (`createdByUserId`, `senderUserId`) coexist with
  P6r authors; external contributions act for the owner user.
- Fixes found during the merge: resume lost the prompted flag (stale config
  write-back), Account Pool entries were rejected by a required
  `experimental_secret`, receipts/compaction used unfiltered row positions,
  and the participant lookup compiled new SQL per page size.

## Qualification and deployment
Two read-only perspectives reviews (`thr_mab7pkh6n2`, `thr_b2s5pfqsjs`) shaped
the migration hardening and cutover. Typecheck 127/127, build 78/78 with Node
26.14, server suite 5,013 passed plus package suites; known exceptions are
recorded in the catalog. bb-next was cut over on 2026-12-11 by an independent
executor (`~/.bb/handoffs/upgrade-052-20261211T205546Z`): first start 290 s
(native migrations 20 s, downstream bridge and checks the rest), 182 -> 190
receipts, retained counts unchanged, all remote daemons reconnected at 297.
The deployed tree predates the transition-only foreign key check, which takes
effect at the next restart.
