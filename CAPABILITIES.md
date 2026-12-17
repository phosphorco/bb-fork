# Current downstream capabilities

<!-- Generated from capabilities.json by scripts/check-capability-catalog.mjs. Do not edit by hand. -->

This is the selected source delta: **8 capabilities / 9 patches**. It is not a deployment or live-test receipt.

- Reviewed upstream: `d7a3c5d715c00f32decdbaf309e9b74e1ae89de7`
- Reviewed result tree: `1c958e3eb4c4579440358ea40b5129f68df0d165`

The checker enforces explicit source coverage and review freshness. Each capability digest binds its primary patches and all selected patches touching the same source files, requiring shared-source dependency review. Human review establishes whether explanations and state/API identities are semantically complete. Historical notes remain in [DOWNSTREAM.md](DOWNSTREAM.md).

| Capability | Motivation | Patches |
| --- | --- | --- |
| [Retain existing state through native upstream migrations](#retained-state-and-migrations) | Existing team history must survive an upstream upgrade without discarding applied receipts or silently skipping newer native schema changes. | 1 |
| [Preserve trusted authorship through native dispatch](#trusted-authorship-and-dispatch) | Native send, queue and restart paths must preserve accepted authors and execution intent while upstream owns scheduling. | 2 |
| [Expose bounded team plugin contracts](#shared-plugin-contracts) | Team plugins need explicit identity, facets and execution contracts without reviving retired prompt rendering or admission APIs. | 1 |
| [Preserve the external inference relay and provider evidence](#inference-relay-and-provider-evidence) | Company inference must continue through the configured relay and retain exact provider response identities for attribution. | 1 |
| [Keep team navigation and useful diagnostics](#team-navigation-and-diagnostics) | Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations. | 1 |
| [Preserve native transport and diagnose startup failures](#service-lifecycle-and-transport) | Company startup policy must preserve valid native realtime traffic while avoiding premature restart loops. | 1 |
| [Integrate and verify the selected upstream cohort](#integration-and-verification) | The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy. | 1 |
| [Maintain reviewed BB Guide wording in source](#prompt-wording) | Company guide wording belongs in a focused source patch before interpolation; runtime rewriting must not touch user message bodies. | 1 |

<a id="retained-state-and-migrations"></a>
## Retain existing state through native upstream migrations

Existing team history must survive an upstream upgrade without discarding applied receipts or silently skipping newer native schema changes.

### What this delivers

- Existing team history must survive an upstream upgrade without discarding applied receipts or silently skipping newer native schema changes.
- On upstream 0.52.0 (d7a3c5d715) native entries 0000–0180 remain intact. Downstream bridge entries 0145_identity_context_bridge and 0146_environment_secret_classification sit at journal positions 181/182 with their exact tags, timestamps and SQL hashes; journal indexes are not installed receipt identities.
- Downstream threads columns (execution_revision and the retained message_acceptance_sequence/last_visible_human_* history columns) are staged by value in bb_p6r_migration_thread_columns before pending native migrations and restored afterwards, so native table rebuilds such as 0180 cannot drop them; a stage left by an interrupted start is restored on the next start.
- Installed receipt hashes are validated before any write; migration refuses to start inside a transaction and confirms foreign keys are off before rebuilds. The whole-database foreign_key_check runs only on schema-transition starts. Each startup migration phase is logged with its duration.

### Responsibility

- Native database migration owns schema transitions; the P6R sidecar owns retained team identity evidence.

### Database model

- **Creates accepted contribution, execution-attempt/input and operation-receipt tables and their eight lookup/uniqueness indexes.**
  - Why: Retain original accepted authorship, later editor/copy/replacement lineage, native request/turn correlation and operation-key/payload evidence independently of provider rendering.
  - State/API identities: `p6r_attempt_inputs`, `p6r_attempt_inputs_attempt_group_source_idx`, `p6r_attempt_inputs_contribution_idx`, `p6r_attempts`, `p6r_attempts_thread_created_idx`, `p6r_attempts_native_request_idx`, `p6r_contributions`, `p6r_contributions_thread_accepted_idx`, `p6r_contributions_native_request_idx`, `p6r_operation_receipts`, `p6r_operation_receipts_operation_hash_idx`, `p6r_operation_receipts_thread_accepted_idx`
  - Source: `apps/server/src/services/p6r/drizzle/0000_lying_energizer.sql`
- **Creates p6r_metadata, the key/value store for stable instance namespace and history revision.**
  - Why: Restart must retain the same operation namespace; consumers need a durable revision identifying changed history.
  - State/API identities: `p6r_metadata`, `p6r_metadata.key`, `p6r_metadata.value`
  - Source: `apps/server/src/services/p6r/drizzle/0001_aromatic_leopardon.sql`
- **Creates queued-dispatch reservations keyed by queued message ID, with unique operation identity, contribution identity, accepted authorship and input.**
  - Why: Queued acceptance must retain enough exact input/identity to promote or reject the existing operation after restart.
  - State/API identities: `p6r_pending_queued_dispatches`, `p6r_pending_queued_dispatches_operation_idx`, `p6r_pending_queued_dispatches.accepted_authorship`, `p6r_pending_queued_dispatches.input`
  - Source: `apps/server/src/services/p6r/drizzle/0002_pending_queued_dispatch.sql`
- **Adds participant input-watermark projection cache.**
  - Why: Skip unchanged attribution projection while binding cached output to exact source inputs and projector version.
  - State/API identities: `p6r_participant_watermarks`
  - Source: `apps/server/src/services/p6r/drizzle/0003_participant_watermarks.sql`
- **Generated state or contract artifacts accompany the owning schema/API change; repeated snapshots are not separate product capabilities.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `apps/server/src/services/p6r/drizzle/meta/0000_snapshot.json`
- **Generated state or contract artifacts accompany the owning schema/API change; repeated snapshots are not separate product capabilities.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `apps/server/src/services/p6r/drizzle/meta/0001_snapshot.json`
- **Generated state or contract artifacts accompany the owning schema/API change; repeated snapshots are not separate product capabilities.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `apps/server/src/services/p6r/drizzle/meta/0002_snapshot.json`
- **Generated state or contract artifacts accompany the owning schema/API change; repeated snapshots are not separate product capabilities.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `apps/server/src/services/p6r/drizzle/meta/0003_snapshot.json`
- **Generated state or contract artifacts accompany the owning schema/API change; repeated snapshots are not separate product capabilities.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `apps/server/src/services/p6r/drizzle/meta/_journal.json`
- **Applies sidecar SQL through a separately named migration ledger on the core DB connection.**
  - Why: Separates P6R migration identity from core Drizzle numbering without introducing another database or service.
  - State/API identities: `migrateP6rSidecars`, `__p6r_migrations`
  - Source: `apps/server/src/services/p6r/sidecar-migrate.ts`
- **Defines this capability’s six P6R tables and nine explicit indexes: contributions, attempts, attempt inputs, operation receipts, queued-dispatch reservations and metadata. They share the core SQLite connection and declare no SQL foreign keys.**
  - Why: Application transactions own accepted lineage and receipt consistency. The separately catalogued participant watermark table is a later derived-cache addition.
  - State/API identities: `p6r_attempt_inputs`, `p6r_attempts`, `p6r_contributions`, `p6r_metadata`, `p6r_operation_receipts`, `p6r_pending_queued_dispatches`, `p6r_attempt_inputs_attempt_group_source_idx`, `p6r_attempt_inputs_contribution_idx`, `p6r_attempts_thread_created_idx`, `p6r_attempts_native_request_idx`, `p6r_contributions_thread_accepted_idx`, `p6r_contributions_native_request_idx`, `p6r_operation_receipts_operation_hash_idx`, `p6r_operation_receipts_thread_accepted_idx`, `p6r_pending_queued_dispatches_operation_idx`
  - Source: `apps/server/src/services/p6r/sidecar-schema.ts`
- **Owns namespaced contribution/attempt acceptance, queued operation reservations, payload-matched operation receipts, stable instance namespace and monotonic history revision.**
  - Why: Keep accepted originals distinct from edits/attempts; reuse exact operation keys after response loss. A recorded receipt retention deadline is not proof that an automatic pruner deleted the row.
  - State/API identities: `p6r_attempt_inputs`, `p6r_attempts`, `p6r_contributions`, `p6r_metadata`, `p6r_operation_receipts`, `p6r_pending_queued_dispatches`, `instance-namespace-v1`, `history-revision-v1`, `storageOperationId`, `storageRecordId`, `p6r_operation_receipts.retention_deadline`
  - Source: `apps/server/src/services/p6r/sidecar-store.ts`
- **Canonical identity/facet and Context Magnet DDL; runtime bridge completes columns and validates exact retained shapes.**
  - Why: Replace historical migration collisions without rewriting applied receipts or losing accepted identity/evidence.
  - State/API identities: `context_magnet_contribution_trace_receipts`, `context_magnet_trace_receipt_contribution_idx`, `context_magnet_contribution_trace_snapshots`, `context_magnet_trace_snapshot_thread_idx`, `context_magnet_contribution_traces`, `context_magnet_trace_thread_sequence_idx`, `context_magnet_trace_thread_operation_idx`, `context_magnet_provider_admission_attempts`, `context_magnet_admission_attempt_contribution_idx`, `context_magnet_admission_attempt_thread_sequence_idx`, `context_magnet_provider_admission_observations`, `context_magnet_admission_observation_thread_idx`, `context_magnet_provider_admission_retention`, `context_magnet_admission_retention_thread_idx`, `context_magnet_provider_admission_sequences`, `thread_facet_cursor_keys`, `thread_facet_declarations`, `thread_facet_members`, `thread_facet_members_rank_idx`, `thread_facet_owners`, `thread_facet_principal_profiles`, `thread_facet_principal_profiles_position_idx`, `thread_facet_reconciliation_targets`, `thread_facet_reconciliation_targets_pending_idx`, `thread_facet_relations`, `thread_facet_relations_member_thread_idx`, `thread_facet_snapshots`, `thread_facet_snapshots_generation_thread_idx`
  - Source: `packages/db/drizzle/0145_identity_context_bridge.sql`
- **Adds required, no-default environment_variables.secret integer classification.**
  - Why: Mask actual credentials only, keep ordinary diagnostics visible, refuse guessed classification of populated old state.
  - State/API identities: `environment_variables`, `environment_variables.secret`
  - Source: `packages/db/drizzle/0146_environment_secret_classification.sql`
- **Snapshots0173/0174 retain an unbroken native0172 lineage, adding the unchanged identity/facet, execution-revision and queued-author schema first, then explicit environment-secret classification. All native snapshots remain untouched.**
  - Why: Existing team history must survive an upstream upgrade without discarding applied receipts or silently skipping newer native schema changes.
  - Source: `packages/db/drizzle/meta/0181_snapshot.json`, `packages/db/drizzle/meta/0182_snapshot.json`
- **Downstream tags0145_identity_context_bridge and0146_environment_secret_classification follow native0172 at journal positions173/174. Their SQL, tags, when values and SHA256 identities are unchanged from former160/161 positions. Missing later native migrations apply by timestamp; no applied receipt is renamed or replaced.**
  - Why: Keep source, generated consumers and persisted-state receipts in one coherent cohort.
  - Source: `packages/db/drizzle/meta/_journal.json`
- **Refuses client/turn/requested events from daemon append batches; native accepted request events remain server-owned. No schema or index is added here.**
  - Why: A daemon must not forge the authoritative request event used to establish native accepted authorship and participant targets.
  - State/API identities: `appendDaemonEventsInTransaction`, `client/turn/requested`
  - Source: `packages/db/src/data/events.ts`
- **Reexports the capability-owned database operations or ID constructors: CoreParticipantProfile, CoreParticipantSummary, SetThreadExecutionOverrideBatchInput, ThreadExecutionOverrideRow, ThreadExecutionProjectionRow, ThreadFacetDeclaration, ThreadFacetGeneration, ThreadFacetIdPage, ThreadFacetInvariantError, ThreadFacetInvariantErrorCode, ThreadFacetQueryPosition, activatePluginThreadFacetDeclarations, getOrCreateThreadFacetCursorSigningKey, listCoreParticipantProfilePage, listCoreParticipantProfilesByThreadIds, listCoreParticipantSummariesByThreadIds, listPriorThreadFacetSnapshotTargets, listThreadExecutionOverridesByThreadIds, listThreadExecutionProjectionRowsByIds, listThreadFacetOwnerProjections, listThreadIdsMissingCoreParticipantProjection, markThreadFacetOwnerGenerationReady, markThreadFacetOwnerGenerationUnavailable, queryThreadFacetThreadIds, recordThreadFacetCensusExhausted, replaceCoreParticipantProfiles, replaceCoreParticipantProfilesBatch, replaceCoreParticipantProfilesInTransaction, replaceThreadFacetRelationsInGeneration, setThreadExecutionOverridesBatch. This support boundary adds no independent table or migration.**
  - Why: Keep the database package entrypoint coherent with the owning state/query implementation and its consumers.
  - State/API identities: `CoreParticipantProfile`, `CoreParticipantSummary`, `SetThreadExecutionOverrideBatchInput`, `ThreadExecutionOverrideRow`, `ThreadExecutionProjectionRow`, `ThreadFacetDeclaration`, `ThreadFacetGeneration`, `ThreadFacetIdPage`, `ThreadFacetInvariantError`, `ThreadFacetInvariantErrorCode`, `ThreadFacetQueryPosition`, `activatePluginThreadFacetDeclarations`, `getOrCreateThreadFacetCursorSigningKey`, `listCoreParticipantProfilePage`, `listCoreParticipantProfilesByThreadIds`, `listCoreParticipantSummariesByThreadIds`, `listPriorThreadFacetSnapshotTargets`, `listThreadExecutionOverridesByThreadIds`, `listThreadExecutionProjectionRowsByIds`, `listThreadFacetOwnerProjections`, `listThreadIdsMissingCoreParticipantProjection`, `markThreadFacetOwnerGenerationReady`, `markThreadFacetOwnerGenerationUnavailable`, `queryThreadFacetThreadIds`, `recordThreadFacetCensusExhausted`, `replaceCoreParticipantProfiles`, `replaceCoreParticipantProfilesBatch`, `replaceCoreParticipantProfilesInTransaction`, `replaceThreadFacetRelationsInGeneration`, `setThreadExecutionOverridesBatch`
  - Source: `packages/db/src/data/index.ts`
- **Broadens reads to DbQueryConnection for shared transaction/read context; no added table, column or persisted setting.**
  - Why: Allow coherent/batched execution/admission reads without inventing another settings authority.
  - State/API identities: `getProjectExecutionDefaults`, `listProjectExecutionDefaultsByProjectIds`
  - Source: `packages/db/src/data/project-execution-defaults.ts`
- **Retains p6r_authors when creating queued input and carries the accepted-author/editor evidence through queue edits.**
  - Why: Queueing and editing must preserve the accepted attribution attached to the original input.
  - State/API identities: `queued_thread_messages.p6r_authors`, `CreateQueuedThreadMessageInput`, `createQueuedThreadMessageInTransaction`, `updateQueuedThreadMessage`
  - Source: `packages/db/src/data/queued-thread-messages.ts`
- **Owns facet declarations, bounded members, owner generations/censuses, assignments, principal profiles, snapshots and durable cursor-signing keys.**
  - Why: Stale owner generations cannot overwrite current assignments; incomplete/unavailable projections cannot be presented as complete empty results.
  - State/API identities: `thread_facet_cursor_keys`, `thread_facet_declarations`, `thread_facet_members`, `thread_facet_owners`, `thread_facet_principal_profiles`, `thread_facet_reconciliation_targets`, `thread_facet_relations`, `thread_facet_snapshots`, `THREAD_FACET_PLUGIN_REPLACEMENT_MEMBER_LIMIT`, `ThreadFacetInvariantError`, `getOrCreateThreadFacetCursorSigningKey`
  - Source: `packages/db/src/data/thread-facets.ts`
- **Adds execution projection/override batch readers and optimistic model/reasoning writes that compare expected revision and prior values, then increment execution_revision. No thread-create reservation is introduced here.**
  - Why: Concurrent execution-setting changes must be detected instead of silently overwritten.
  - State/API identities: `threads.execution_revision`, `setThreadExecutionOverridesBatch`, `setThreadExecutionOverride`, `listThreadExecutionProjectionRowsByIds`, `listThreadExecutionOverridesByThreadIds`
  - Source: `packages/db/src/data/threads.ts`
- **Adds a pre-mutation classification guard for populated environment_variables and legacy app_settings_values machineEnvironment:* records; requires explicit valid secret classification. Does not create the identity bridge/staging tables. Unsupported ledger timestamps fail before writes; schema from unknown branch receipts is never inferred or replayed.**
  - Why: An operator must classify retained values using provenance before the new diagnostic policy is applied; the migration must not guess or silently mask every ordinary value.
  - State/API identities: `assertEnvironmentSecretClassification`, `environment_variables.secret`, `app_settings_values`
  - Source: `packages/db/src/migrate.ts`
- **Adds eight thread-facet tables and their indexes, queued_thread_messages.p6r_authors and threads.execution_revision. The cursor signing secret belongs to thread_facet_cursor_keys; environment classification belongs to diagnostic-environment.**
  - Why: Persist queryable owner-scoped facets and accepted queue attribution, with revision fencing for execution changes. These are the model additions made by this capability’s patches.
  - State/API identities: `thread_facet_cursor_keys`, `thread_facet_declarations`, `thread_facet_members`, `thread_facet_owners`, `thread_facet_principal_profiles`, `thread_facet_reconciliation_targets`, `thread_facet_relations`, `thread_facet_snapshots`, `thread_facet_members_rank_idx`, `thread_facet_principal_profiles_position_idx`, `thread_facet_reconciliation_targets_pending_idx`, `thread_facet_relations_member_thread_idx`, `thread_facet_snapshots_generation_thread_idx`, `thread_facet_cursor_keys.secret`, `thread_facet_principal_profiles.identity_kind`, `threads.execution_revision`, `queued_thread_messages.p6r_authors`
  - Source: `packages/db/src/schema.ts`

### Other affected areas

- **Source generator configuration for the sidecar schema/migration directory.**
  - Why: Keep generated DDL and schema authoritative under one generator configuration.
  - Source: `apps/server/src/services/p6r/sidecar-drizzle.config.mjs`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/p6r/sidecar-built-artifact.test.ts`, `packages/db/test/downstream-thread-columns-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/sidecar-startup-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/sidecar-store.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. packages/db/src/migrate.ts owns recognized historical ledger admission and main DB transition.
  - Source: `packages/db/test/data/events.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/db/test/data/queued-thread-messages.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/db/test/data/threads.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Verify explicit environment secret classification refuses populated unclassified state and supports the reviewed offline classification path.
  - Source: `packages/db/test/environment-classification-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. packages/db/src/migrate.ts owns recognized historical ledger admission and main DB transition.
  - Source: `packages/db/test/fixtures/legacy-identity-context-magnet/0119_soft_pandemic.sql`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. packages/db/src/migrate.ts owns recognized historical ledger admission and main DB transition.
  - Source: `packages/db/test/fixtures/legacy-identity-context-magnet/0120_early_virginia_dare.sql`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. packages/db/src/migrate.ts owns recognized historical ledger admission and main DB transition.
  - Source: `packages/db/test/fixtures/legacy-identity-context-magnet/0121_sticky_king_bedlam.sql`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. packages/db/src/migrate.ts owns recognized historical ledger admission and main DB transition.
  - Source: `packages/db/test/fixtures/legacy-identity-context-magnet/0122_living_quasimodo.sql`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Remove the downstream secret-classification column when reconstructing historical migration fixtures.
  - Source: `packages/db/test/helpers/rewind.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/db/test/migrate.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/db/test/pane-focus-bindings-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/db/test/queued-message-state-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/db/test/sidebar-installation-defaults.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Reconstruct the pre-drafts schema without the downstream secret-classification column so native draft migration can replay.
  - Source: `packages/db/test/thread-drafts-migration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: The native thread-column equivalence fixture must cover threads.execution_revision so derived thread caches stay consistent with uncached builds when the execution revision changes.
  - Source: `apps/server/test/public/thread-derived-cache-equivalence-thread-columns.test.ts`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Migration tests cover fresh, supported historical and repeat-start cohorts, plus refusal of unsupported installed ledgers before writes.
- A populated pre-0.52 fixture fails without column staging and passes with it, including repeat start, interrupted-start recovery, wrong-hash refusal and transition-only foreign key checking. bb-next upgraded with 182 -> 190 receipts and unchanged retained counts (54 nonzero execution revisions, 753 acceptance sequences, 62 human originals).

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.
- bb-machine requires independently qualified removal of four exact retired receipts while preserving its installed native prefix and all retained branch identities. The selected deployment route preserves raw main/WAL/SHM together, restores one private clone and uses the separately reviewed single-copy instrument; real retained-state rehearsal is a separate delivery gate. The optional compressed-standalone converter extension is not selected.
- The retained P6R sidecar schema, __p6r_migrations runner and transactional store remain server-owned on the BB SQLite connection, covering contributions, attempts, operation receipts, queued dispatch and participant watermarks. Native SQL ownership/query-cost enforcement does not cover those retained server modules; moving that subsystem is deferred, with no guard exception.

### Retirement condition

Remove bridge logic only when no supported retained database has its exact historical receipts.

<details><summary>Selected patches (1) and source binding</summary>

- [0001-retained-state-and-migrations.patch](patches/0001-retained-state-and-migrations.patch)

Reviewed source digest: `67a83edd4b1715baa5d50afc1d09def72fe7f6db1ffa6c1123021288460f58bc`

</details>

<a id="trusted-authorship-and-dispatch"></a>
## Preserve trusted authorship through native dispatch

Native send, queue and restart paths must preserve accepted authors and execution intent while upstream owns scheduling.

### What this delivers

- Native send, queue and restart paths must preserve accepted authors and execution intent while upstream owns scheduling.
- Fresh browser sends display a connection-scoped current-actor snapshot immediately; authoritative timeline updates replace it. The display snapshot is never sent as authorship or authorization.
- Provisioning admission uses the native persisted lifecycle transaction (provisioning.started) and returns native messageSequence; preappended attributed provision requests supply that sequence when present.
- Authorship and immutable operation receipts follow native batch queue consumption and admission. Native compact-first runs after policy/core waits and carries the submitted author into compaction; execution-source tracking remains native.

### Responsibility

- P6R captures verified actors and native dispatch owns execution and cancellation.
- The native browser cache owner loads identity once per WebSocket connection, preloads its avatar, and clears/cancels the optional display cache on disconnect or teardown; native request admission remains authoritative.

### Core SDK and APIs

- **Existing send, edit, queue-create, queue-update and compact actions capture native request authorship before accepting content.**
  - Why: Freeze accepted author/editor evidence from the server request rather than reconstruct it from a later viewer.
  - Visibility: public
  - State/API identities: `registerThreadActionRoutes`
  - Source: `apps/server/src/routes/threads/actions.ts`
- **Existing create/fork actions pass native request authorship to the thread owner; their201 thread responses remain unchanged.**
  - Why: Keep initial authorship tied to the originating request through provisioning. This is an authority/capture change, not a separate new identity endpoint.
  - Visibility: public
  - State/API identities: `registerThreadBaseRoutes`
  - Source: `apps/server/src/routes/threads/base.ts`
- **Strict external contribution v1 carries external author and optional integration-asserted person attribution with exact input/operation/thread/mode envelope.**
  - Why: Retain external-person authorship on accepted/queued messages without conflating it with current authenticated native actor. Contract obligations: personAttribution evidence is integration-asserted; not provider-verified. This is a private protocol reached through externalContributions, not a new REST API. Consumers: apps/server/src/services/p6r/identity-protocol.ts.
  - Visibility: private
  - State/API identities: `p6rExternalContributionV1Schema`, `p6rExternalContributionRequestV1Schema`, `P6rExternalContributionV1`, `P6rExternalPersonSnapshotV1`, `readP6rExternalContribution`, `p6rExternalContributionEvidence`, `p6rExternalContributionAuthor`
  - Source: `apps/server/src/services/p6r/external-contribution.ts`
- **Specializes the opaque SDK identity boundary into Phosphor session/acceptance/provenance/history/directory/participant models; adds externalContributions {versions:[1],personKinds:[person],history:accepted-and-queued,rollback:requires-capable-host,acceptV1,lookupV1}.**
  - Why: Keep Phosphor product schema and host-owned effect authorization together while plugins use versioned bb-identity adapters. Contract obligations: These types are NOT exported public Plugin SDK types or REST routes, even though property methods are reachable through the fork-specific opaque capability. Acceptance has submitted/rejected/indeterminate; lookup final/pending/absent-final/unknown; history known/partial/pending/unavailable. Unknown is not empty or safe replay. No claim of compatibility with current upstream or non-fork hosts. Consumers: community-plugins/packages/bb-identity/host-runtime.ts, apps/server/src/services/plugins/plugin-api.ts, apps/server/src/services/p6r/provider-contract.ts.
  - Visibility: private
  - State/API identities: `P6rIdentityCapabilities`, `P6rReadySession`, `P6rServerSession`, `P6rSendInput`, `P6rAcceptanceReceipt`, `P6rAcceptanceOutcome`, `P6rOperationLookup`, `P6rExecutionProvenance`, `P6rContributionQuery`, `P6rAttemptQuery`, `P6rActorSnapshot`, `P6rOrigin`, `P6rContribution`, `P6rEvidencePage`, `P6rParticipantQuery`, `P6rParticipantPage`, `P6rHostInvalidation`, `P6rRawProtocol`, `P6rIdentityService`, `createP6rIdentityService`
  - Source: `apps/server/src/services/p6r/identity-protocol.ts`
- **Captures native actor snapshots around configured request boundary and serves no-store /api/v1/system/p6rIdentity ready response with actor/providerId.**
  - Why: One owner derives actor evidence for create/send/edit/queue; caller profiles never establish native authorship. Contract obligations: Machine fallback is explicit best effort; current credential metadata/read readiness is distinct from provider inference readiness. Consumers: apps/server/src/routes/threads/actions.ts, apps/server/src/routes/threads/base.ts, packages/sdk/src/areas/system.ts.
  - Visibility: private
  - State/API identities: `P6rNativeAuthorship`, `getP6rNativeAuthorship`, `installP6rNativeRequestRoutes`
  - Source: `apps/server/src/services/p6r/native-request.ts`
- **Private server actor-resolution and invocation binding. Resolves immutable author facts from request/ingress evidence and the configured identity provider; ordinary missing-person cases retain machine fallback.**
  - Why: Bind the provider resolver, ingress evidence and invocation lifetime under one server effect owner without presenting this implementation as a public or mandatory-person admission API.
  - Visibility: private
  - State/API identities: `P6rAdmissionRequestFacts`, `P6rAdmissionIngressFacts`, `P6rProviderAdmissionOptions`, `P6rProviderAdmission`, `createP6rProviderAdmission`
  - Source: `apps/server/src/services/p6r/provider-admission.ts`
- **Private version1 identity provider configuration/evidence/resolve/readiness/directory/lookup and prepare/publish/retire registry lifecycle.**
  - Why: Separate provider selection, trusted ingress evidence and generation publication from plugin caller presentation. Contract obligations: Registry publishes exactly a prepared generation and can return predecessor; authentication/directory/retired invalidations have distinct scopes. Provider evidence includes real credentials internally; it must never be copied into diagnostics/catalog. Private specialization, not public upstream provider bridge API. Consumers: apps/server/src/services/p6r/provider-registry.ts, apps/server/src/services/p6r/identity-protocol.ts, plugins/plugins/identity-boundaries/server.ts via bb-identity structural binding.
  - Visibility: private
  - State/API identities: `P6rIdentityError`, `P6rResult`, `P6rPersonReference`, `P6rProviderConfiguration`, `P6rProviderEvidence`, `P6rProviderResolution`, `P6rProviderDirectoryRecord`, `P6rProviderDirectorySource`, `P6rForkIdentityProvider`, `P6rForkProviderRegistration`, `P6rPreparedProvider`, `P6rProviderInvalidation`, `P6rProviderRegistry`
  - Source: `apps/server/src/services/p6r/provider-contract.ts`

### Other affected areas

- **Owns DB startup: migrate core, migrate sidecar, then seed personal project; closes DB on failure.**
  - Why: Neither sidecar objects nor retained schema are usable before both migration owners finish.
  - Source: `apps/server/src/db.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/p6r/invocation-registry.ts`
- **Coordinates core request event/queue writes and P6R acceptance receipts in native acceptance transactions.**
  - Why: An accepted message must not lose its original attribution or create duplicate dispatch on retry.
  - Source: `apps/server/src/services/p6r/native-acceptance.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/p6r/native-authorship.ts`
- **Projects accepted contribution authors/editors and native request participant targets into the existing core participant relation/profile/snapshot model.**
  - Why: Preserve person, machine and integration-asserted external identity kinds in participant reads; projection evidence does not establish provider readiness.
  - Source: `apps/server/src/services/p6r/participant-projection.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/p6r/provider-registry.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/p6r/receipt-outcome.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/p6r/tool-correlation-registry.ts`
- **Native child-thread notifications retain captured author evidence.**
  - Why: Carry accepted authorship through the native notification send path.
  - Source: `apps/server/src/services/threads/child-thread-notifications.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/dispatch-attempt.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/queue-waits.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/queued-messages.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-create.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-edit-message.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-events.ts`
- **Server effect and read owners. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/server/src/services/threads/thread-execution-batch.ts`
- **Server effect and read owners. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/server/src/services/threads/thread-execution-override.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-facet-query.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-fork.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-provisioning.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-queued-messages.ts`
- **Server effect and read owners. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/server/src/services/threads/thread-runtime-display.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-send-request.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-send.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/threads/thread-turn-dispatch.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB Context Magnet trace/history functions own retained evidence and bounded reads.
  - Source: `apps/server/test/services/p6r/contribution-lookup.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/external-contribution.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/identity-protocol.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/invocation-registry.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/mention-target-service-paths.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/mention-targets.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/native-acceptance.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/native-message-authorship.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/p6r/participant-watermarks.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/provider-admission.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/p6r/provider-registry.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Verify fault-barrier isolation and the child-notification and queued-request boundaries without enabling barriers in ordinary operation.
  - Source: `apps/server/test/services/threads/test-fault-barriers.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/threads/thread-execution-batch.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/threads/thread-execution-override.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/threads/thread-queued-messages.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/threads/thread-runtime-display.test.ts`
- **Shows current-connection actor metadata on fresh optimistic timeline rows without changing send requests.**
  - Why: Prevent delayed name/avatar insertion while preserving server authority and captured send-time identity across async cache work. Existing queued messages without original-author DTOs remain unattributed until server confirmation.
  - Source: `apps/app/src/hooks/cache-owners/current-message-author-owner.ts`, `apps/app/src/hooks/cache-owners/thread-runtime-cache-owner.ts`, `apps/app/src/hooks/useWebSocket.ts`
- **Exercises actor-read coalescing, cancellation, connection changes, optimistic send capture, request-body isolation, server correction, queued authorship and rollback.**
  - Why: A client display assumption must not override durable server authorship, cross connection lifetimes, or relabel someone else's queued message.
  - Source: `apps/app/src/hooks/cache-owners/current-message-author-owner.test.ts`, `apps/app/src/hooks/cache-owners/thread-runtime-cache-owner.test.ts`, `apps/app/src/hooks/mutations/thread-runtime-mutations.test.ts`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Native authorship and delayed sender rejection tests exercise cold start and queued dispatch.
- Focused app regressions and native server authorship tests include rejecting client-supplied author overrides; app typecheck/build and exact patch replay must pass.

### Known limitations

- Cold or failed identity reads omit optimistic attribution until confirmation; existing queued-message DTOs do not expose original-author snapshots. This changes presentation only, with no new access or impersonation capability.
- Original-request retry attribution preserves the earliest matching request event, including absent legacy authors/editors/targets. Matching request IDs are stored in JSON, so this retained lookup can scan request history; native timeline reads retain their acceptance-specific bound.

### Retirement condition

Retire custom authorship plumbing when upstream exposes equivalent provenance and lifetime semantics.

<details><summary>Selected patches (2) and source binding</summary>

- [0002-trusted-authorship-and-dispatch.patch](patches/0002-trusted-authorship-and-dispatch.patch)
- [0009-optimistic-message-authorship.patch](patches/0009-optimistic-message-authorship.patch)

Reviewed source digest: `9975a19656ef69ef0b187ad09e98bbc3059af364b63874b63f7d01a215c8c0fe`

</details>

<a id="shared-plugin-contracts"></a>
## Expose bounded team plugin contracts

Team plugins need explicit identity, facets and execution contracts without reviving retired prompt rendering or admission APIs.

### What this delivers

- Team plugins need explicit identity, facets and execution contracts without reviving retired prompt rendering or admission APIs.
- The fork SDK package version is 0.6.255+phosphor.d7a3c5d7.upgrade1: native 0.6.255 compatibility with build metadata naming the selected upstream cohort for the published fork SDK artifact.
- Native SDK required list pagination, public Info/rail/outline slots, provider skill reconfiguration and host protocol285 are retained alongside the downstream identity, facet and execution contracts.

### Responsibility

- Plugin runtime owns generation lifetimes; SDK exposes bounded contracts and cancellation.

### Core SDK and APIs

- **Adds execution-options-changed thread invalidation kind.**
  - Why: Invalidate execution detail/list summaries when batch override changes rather than leave cached old model/reasoning. Contract obligations: Wire enum addition coupled to invalidation consumers; not an inference-routing change. Consumers: apps/app/src/lib/thread-invalidation.ts, apps/server/src/services/threads/thread-execution-batch.ts.
  - Visibility: public
  - State/API identities: `THREAD_CHANGE_KINDS`
  - Source: `packages/domain/src/change-kinds.ts`
- **Exports the new p6r-message-author models from the shared domain barrel.**
  - Why: SDK, retained events and timeline readers share the same person/machine author and editor schema; no additional callable API is added by the barrel.
  - Visibility: public
  - State/API identities: `p6rMessageAuthorSchema`, `P6rMessageAuthor`, `p6rMessageAttributionSchema`, `p6rStoredMessageAttributionSchema`
  - Source: `packages/domain/src/index.ts`
- **Adds person/provider-verified or integration-asserted and machine actor snapshots, plus per-original nullable author/editor arrays.**
  - Why: Preserve identity evidence separately from display names across queue, edits, retries and timeline projection. Contract obligations: Max256 attributed originals. Stored schema accepts prior arrays or the author/editor record; this is retained-data parsing, not fresh caller authorship authority. Consumers: packages/domain/src/thread-events.ts, packages/server-contract/src/thread-timeline.ts, apps/server/src/services/p6r/native-authorship.ts.
  - Visibility: public
  - State/API identities: `p6rMessageAuthorSchema`, `P6rMessageAuthor`, `p6rMessageAttributionSchema`, `p6rStoredMessageAttributionSchema`, `P6rMessageAttribution`
  - Source: `packages/domain/src/p6r-message-author.ts`
- **Exports commentary|final_answer phase schema/type and adds optional nullable phase to agentMessage event items.**
  - Why: Preserve supported native Codex response phase through parser, delta assembler and persisted events without requiring it from other providers. Historical authentication-slot masking belongs to diagnostic-environment.
  - Visibility: public
  - State/API identities: `threadEventAgentMessagePhaseSchema`, `ThreadEventAgentMessagePhase`, `threadEventItemSchema`
  - Source: `packages/domain/src/provider-event.ts`
- **Inline queued payloads gain optional p6rAuthors/p6rEditors arrays of nullable actor snapshots, at most256 originals.**
  - Why: Retain authorship through queued delivery and edits without inventing an actor for unknown history.
  - Visibility: public
  - State/API identities: `queuedMessagePayloadSchema`
  - Source: `packages/domain/src/queued-message.ts`
- **turn.request gains optional p6rAuthors, p6rEditors and p6rMentionedTargets. Verified mention targets freeze identity, presentation and plugin/generation source independently of authorship.**
  - Why: Keep authors, editors and mentioned people distinct through grouped/replayed inputs. Each array is bounded256; the host resolves person selectors rather than trusting supplied profiles.
  - Visibility: public
  - State/API identities: `p6rMentionTargetSchema`, `P6rMentionTarget`, `turnRequestEventDataSchema`
  - Source: `packages/domain/src/thread-events.ts`
- **The shared facet model identifies the native core/participants facet and bounded principal-key/participant-page inputs; its complete query/mutation contract is owned by thread-views-execution.**
  - Why: Identity projections reuse native participant keys and pagination instead of declaring another independent identity query API.
  - Visibility: public
  - State/API identities: `CORE_PARTICIPANTS_FACET_TYPE_ID`, `threadFacetPrincipalKeySchema`, `threadFacetParticipantPageRequestSchema`
  - Source: `packages/domain/src/thread-facet.ts`
- **Thread list entries gain optional p6rParticipants snapshots containing principal key, display name and nullable image URL.**
  - Why: Display canonical participant presentation in native/plugin lists without treating display data as authority.
  - Visibility: public
  - State/API identities: `threadListEntrySchema.p6rParticipants`
  - Source: `packages/domain/src/thread.ts`
- **thread.start accepts up to16 contextMagnetAdmissionAttempts and returns a started/failed union with up to32 constructed/accepted/failed-settlement observations. thread.rewind.prepare retains its separate bare providerThreadId result.**
  - Why: The server needs honest provider admission receipts even when construction fails. The old bare thread.start result no longer meets this daemon schema. This admission contract was introduced with protocol240 and remains selected with protocol285; secret provenance and required external model catalog are documented under their own capabilities.
  - Visibility: internal
  - State/API identities: `threadStartCommandSchema`, `threadStartAdmissionObservationSchema`, `threadStartResultSchema`, `threadRewindPrepareResultSchema`, `hostDaemonCommandRegistry`
  - Source: `packages/host-daemon-contract/src/commands.ts`
- **Adds PluginSidebarThread.p6rParticipants and the data-only experimental_sidebarLayoutProvider slot with publish(layout|null) and subscribeChanges.**
  - Why: sidebar-defaults supplies order/visibility while BB retains sidebar rendering, navigation and interaction ownership. The first provider in deterministic slot order wins; publish(null) withdraws its layout. Composer operation identity is a separate capability.
  - Visibility: public
  - State/API identities: `PluginSidebarThread.p6rParticipants`, `P6rParticipantProfile`, `ExperimentalSidebarLayout`, `ExperimentalSidebarLayoutProviderProps`, `ExperimentalSidebarLayoutProviderRegistration`, `PluginAppSlots.experimental_sidebarLayoutProvider`
  - Source: `packages/plugin-sdk/src/app-contract.ts`
- **Adds optional experimental_p6rIdentity, host tool-call experimental_turnId/experimental_callId, and verified person mention selectors through resolve().experimental_target.**
  - Why: bb-identity feature-detects the opaque fork identity extension; identity-boundaries selects issuer/subject from its active provider and the host resolves identity/presentation. github-review, background-jobs and rosetta-slack use exact tool correlation. These are downstream additions, not upstream SDK support; no env, facet, prompt or asset contract is implied here.
  - Visibility: public
  - State/API identities: `PluginAgentToolContext.experimental_turnId`, `PluginAgentToolContext.experimental_callId`, `ExperimentalPluginMentionTargetSelector`, `PluginMentionProviderRegistration.resolve`, `BbPluginApi.experimental_p6rIdentity`
  - Source: `packages/plugin-sdk/src/backend-contract.ts`
- **New generic/opaque host-boundary types. ExperimentalP6rIdentityProtocol version 1 exposes bindInvocation, session, selfProfile, openRequest, accept, lookup, provenance, historyContributions, historyAttempts, directorySources, participants, forwardRpc, registerProvider, subscribe and optional experimental_useProducerMessageRendering.**
  - Why: Make host lifecycle, request authority, generation retirement and transactional acceptance explicit while leaving product identity/directory schemas to bb-identity and the private server specialization. Contract obligations: Invocation scope has AbortSignal/release/validate; registration/provider state is staged/active/retired. Do not present this generic exported SDK extension as an official upstream API, or P6rRawProtocol/P6rForkIdentityProvider as public SDK exports. Captured request/derived forward scope, not caller-provided identity, authorizes effects. Consumers: community-plugins/packages/bb-identity/host-runtime.ts, apps/server/src/services/p6r/identity-protocol.ts.
  - Visibility: public
  - State/API identities: `ExperimentalP6rInvocationRouteClass`, `ExperimentalP6rInvocationValidity`, `ExperimentalP6rInvocationScope`, `ExperimentalP6rInvocationContext`, `ExperimentalP6rInvocationRegistration`, `ExperimentalP6rRequestHandle`, `ExperimentalP6rForkRequestHandle`, `ExperimentalP6rResult`, `ExperimentalP6rAcceptanceSource`, `ExperimentalP6rAcceptanceRequest`, `ExperimentalP6rProviderRegistration`, `ExperimentalP6rIdentityProtocol`
  - Source: `packages/plugin-sdk/src/experimental-p6r-identity.ts`
- **Reexports the generic experimental-p6r-identity module from the fork SDK root.**
  - Why: Expose the optional structural host boundary while private P6rRawProtocol/provider product schemas stay server-owned. This is downstream SDK support, not an official upstream identity API.
  - Visibility: public
  - State/API identities: `ExperimentalP6rIdentityProtocol`
  - Source: `packages/plugin-sdk/src/index.ts`
- **normalizePluginAgentConfiguration accepts and validates experimental_contextMagnetTrace.**
  - Why: A declaration must select its receiptTool, use an unmatched/null-target operation witness and avoid provider/request-body evidence. Current body-key collection restrictions are distinct from authentication-secret masking. Provider env validation is owned by diagnostic-environment.
  - Visibility: internal
  - State/API identities: `normalizePluginAgentConfiguration`
  - Source: `packages/plugin-sdk/src/internal/host-policy.ts`
- **Expose bounded team plugin contracts: internal/plugin-app-registration-collector.ts**
  - Why: Team plugins need explicit identity, facets and execution contracts without reviving retired prompt rendering or admission APIs.
  - Visibility: internal
  - State/API identities: `plugin-app-registration-collector`
  - Source: `packages/plugin-sdk/src/internal/plugin-app-registration-collector.ts`
- **Adds unauthenticated and unavailable error-code arms.**
  - Why: Represent request identity failures at RPC boundary instead of generic internal failures. Contract obligations: HTTP maps these to 401 and 503 respectively; invalid_input remains 400. Consumers: apps/server/src/routes/plugins.ts.
  - Visibility: public
  - State/API identities: `PluginRpcErrorCode`
  - Source: `packages/plugin-sdk/src/rpc-contract.ts`
- **Forwards the newly required input.secret in project environment writes.**
  - Why: Preserve explicit credential role across SDK -> REST -> protected storage -> daemon. Contract obligations: Existing endpoint/method; input shape is changed by its shared contract, not a new settings endpoint. Consumers: packages/server-contract/src/api/machine-environment.ts.
  - Visibility: public
  - State/API identities: `ProjectsArea.setMachineEnvironmentVariable`
  - Source: `packages/sdk/src/areas/projects.ts`
- **Adds abortable p6rIdentity read for GET /api/v1/system/p6rIdentity.**
  - Why: Resolve native attribution presentation through a server-owned request boundary. Contract obligations: P6rIdentityResponse type is imported from server-contract; this method is fork-only despite living under existing SystemArea. Consumers: apps/app/src/components/settings/P6rIdentitySettingsSection.tsx:12.
  - Visibility: public
  - State/API identities: `SystemArea.p6rIdentity`
  - Source: `packages/sdk/src/areas/system.ts`
- **Adds queryFacets, facetParticipants, experimental_preflightExecutionOverrides and experimental_applyExecutionOverrides plus their argument/result types.**
  - Why: thread-manager consumes preflight/apply and bounded facet queries; inbox-sidebar-nerd, identity-boundaries and bb-identity consume shared views. Requests propagate AbortSignal and preserve server cursor/witness/token semantics. No admission journal or context-magnet read is part of these methods.
  - Visibility: public
  - State/API identities: `ThreadFacetQueryArgs`, `ThreadFacetParticipantsArgs`, `ExperimentalThreadExecutionPreflightArgs`, `ExperimentalThreadExecutionApplyArgs`, `ThreadsArea.queryFacets`, `ThreadsArea.facetParticipants`, `ThreadsArea.experimental_preflightExecutionOverrides`, `ThreadsArea.experimental_applyExecutionOverrides`
  - Source: `packages/sdk/src/areas/threads.ts`
- **Makes close() idempotent after a close request or already-closing socket.**
  - Why: Avoid repeated transport close calls during heartbeat/backpressure cleanup. Contract obligations: No new websocket message shape, subscribe semantics, method or public type. Consumers: apps/server/src/ws/client-protocol.ts.
  - Visibility: public
  - State/API identities: `createRealtimeSocketAdapter`
  - Source: `packages/sdk/src/realtime-client.ts`
- **Writes now require secret:boolean. Reads are discriminated: secret=true returns value=null, secret=false returns actual string.**
  - Why: Mask actual credentials while keeping ordinary diagnostic environment values visible. Contract obligations: Old writes without secret no longer meet the strict schema; every writer must select provenance deliberately. Authentication values remain protected; this does not change the actual provider environment. Consumers: packages/sdk/src/areas/projects.ts, packages/sdk/src/areas/system.ts, apps/server/src/routes/projects.ts, apps/server/src/routes/system.ts.
  - Visibility: public
  - State/API identities: `machineEnvironmentSetSchema`, `machineEnvironmentVariableSchema`, `MachineEnvironmentSet`, `MachineEnvironmentVariable`
  - Source: `packages/server-contract/src/api/machine-environment.ts`
- **Adds ready(actor,providerId), unconfigured, unauthenticated(message), unavailable(message) response union.**
  - Why: Let native clients display attribution facts without parsing opaque identity provider internals. Contract obligations: Current installed native-request handler returns ready with resolved actor or machine fallback; the schema alone does not establish live use of every arm. Consumers: packages/sdk/src/areas/system.ts, apps/server/src/services/p6r/native-request.ts.
  - Visibility: public
  - State/API identities: `p6rIdentityResponseSchema`, `P6rIdentityResponse`
  - Source: `packages/server-contract/src/api/system.ts`
- **Facet participant preview/full-page records expose p6rPrincipalKey, p6rIdentityKind, p6rDisplayName and nullable p6rImageUrl.**
  - Why: Share canonical participant presentation with identity-aware clients. Previews contain at most3 profiles with totalCount/nextCursor; full facet query/execution APIs are owned by thread-views-execution.
  - Visibility: public
  - State/API identities: `threadFacetParticipantSummarySchema`, `threadFacetParticipantsResponseSchema`
  - Source: `packages/server-contract/src/api/threads.ts`
- **Adds GET /api/v1/system/p6rIdentity with a typed P6rIdentityResponse and no request body.**
  - Why: Let SDK/native clients inspect server-derived attribution through one read route. Concrete provider/identity registry services are private implementations, not additional public routes.
  - Visibility: public
  - State/API identities: `publicApiRoutes.system.p6rIdentity`
  - Source: `packages/server-contract/src/public-api.ts`
- **Adds optional p6rAuthor and p6rEditor to user conversation timeline rows.**
  - Why: Render actual author/editor snapshots without treating every shared human message as the viewer. Contract obligations: Person/machine shape comes from p6rMessageAuthorSchema; older retained rows can lack attribution. Consumers: packages/thread-view/src/build-thread-timeline.ts, apps/app/src/components/message.
  - Visibility: public
  - State/API identities: `timelineUserConversationRowSchema`
  - Source: `packages/server-contract/src/thread-timeline.ts`

### Other affected areas

- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/domain/test/environment-credential-projection.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/domain/test/p6r-message-author.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/domain/test/stored-thread-event.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB Context Magnet trace/history functions own retained evidence and bounded reads.
  - Source: `packages/host-daemon-contract/test/contract.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/host-daemon-contract/test/environment-classification.test.ts`
- **Dependency and package/export metadata needed by this capability.**
  - Why: Bind consumers and native/runtime prerequisites to the selected implementation rather than an unrelated ambient version.
  - Source: `packages/plugin-sdk/package.json`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `packages/plugin-sdk/src/__tests__/frontend-exports.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/plugin-sdk/src/__tests__/public-types.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB Context Magnet trace/history functions own retained evidence and bounded reads.
  - Source: `packages/plugin-sdk/src/testing/__tests__/fake-plugin-host.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `packages/plugin-sdk/src/testing/fake-plugin-host.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/plugin-sdk/src/testing/fixtures.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/sdk/test/public-types.test.ts`
- **Expose bounded team plugin contracts: test/realtime-adapter-close.test.ts**
  - Why: Team plugins need explicit identity, facets and execution contracts without reviving retired prompt rendering or admission APIs.
  - Source: `packages/sdk/test/realtime-adapter-close.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Preserve agent message phase and causal identity through SDK thread event listing and waiting.
  - Source: `packages/sdk/test/sdk.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/server-contract/test/contract.test.ts`
- **test-helpers package integration. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `packages/test-helpers/src/domain-fixtures.ts`
- **thread-view package integration. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `packages/thread-view/src/build-thread-timeline.ts`
- **thread-view package integration. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `packages/thread-view/src/event-projection-message.ts`
- **thread-view package integration. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `packages/thread-view/src/user-message-parsing.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/thread-view/test/user-message-parsing.test.ts`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Plugin identity-boundary tests exercise registration, disposal and abort propagation.

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.
- experimental_facets has no remaining plugin caller (Thread Progress is retired); remove the plugin-facing member in a follow-up while keeping the core participant tables.

### Retirement condition

Retire individual seams as equivalent native SDK contracts become available.

<details><summary>Selected patches (1) and source binding</summary>

- [0003-shared-plugin-contracts.patch](patches/0003-shared-plugin-contracts.patch)

Reviewed source digest: `7d8d6d2392236bbe745e2c1689d22e471f3227dee9e67bc0061a1eb6254c6325`

</details>

<a id="inference-relay-and-provider-evidence"></a>
## Preserve the external inference relay and provider evidence

Company inference must continue through the configured relay and retain exact provider response identities for attribution.

### What this delivers

- Company inference must continue through the configured relay and retain exact provider response identities for attribution.
- Codex app-server, health, installation and usage probes use the native provider CLI environment builder. The downstream Codex launch allow-list is retired: bridge workers start without inherited BB_* names, and the required Account Pool contribution sets BB_ACCOUNT_POOL_EXTERNAL_REQUIRED=1 and blanks the central URL/token. Required mode still refuses a launch without the hop route and selects env_key authentication; usage probes stay suppressed in required mode.
- The native running-turn approval-preservation and skill reconfiguration implementations remain authoritative. Per-thread storage write grants remain narrowed by upstream; explicit environment credential classification and required relay routing are retained.
- On 0.52, upstream records provider.env-resolved values only with recordValue. Downstream keeps non-secret values visible: secret classification decides visibility, plugin experimental_secret is optional (an entry with neither classification is treated as secret), machine/project/Git entries set recordValue from their classification, host shell values stay recorded, the provider-env-values history pruner completes without rewriting events, and legacy conversion drops only masked markers. Secret values are omitted rather than written as a masked marker.
- Native and required Account Pooler share machine authentication for Claude and Codex. Remote Claude carries the secret x-bb-account-pool-token in ANTHROPIC_CUSTOM_HEADERS because the machine proxy replaces Authorization. CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST prevents personal login refresh. External policy still owns model discovery and strips the machine credential before forwarding. No public SDK, route, storage or migration changes.
- Required external routes share one Account Pooler HTTP/1.1 transport per plugin instance. Reuse the upstream transport to isolate requests from shared HTTP/2 stream resets. Dispose it with the plugin. Explicitly injected test transports remain caller-owned. No new retry, provider selection, credential, storage or wire behavior.

### Responsibility

- Provider launch/configuration owns the relay; provider adapters retain response evidence without changing routing.

### Database model

- **Keeps the native provider-env-values thread pruning policy registered but completes it without rewriting stored provider.env-resolved events.**
  - Why: Upstream 0.52 strips every recorded value from retained environment events; Phosphor keeps non-secret diagnostic values visible and never recorded credential values.
  - State/API identities: `provider-env-values`, `PROVIDER_ENV_VALUE_PRUNING_DISABLED`
  - Source: `packages/db/src/data/thread-pruning.ts`

### Core SDK and APIs

- **Forwards contextMagnetAdmissionAttempts on start/resume/fork provider construction.**
  - Why: Preserve host-created admission attempt/contribution references across the adapter without treating successful transport as model consumption. This is implementation forwarding of the changed bridge contract, not a new public method.
  - Visibility: internal
  - State/API identities: `createBridgeProtocolAdapter`
  - Source: `packages/agent-runtime/src/bridge-protocol-adapter.ts`
- **AdapterCommand thread/start,resume,fork variants accept optional contextMagnetAdmissionAttempts.**
  - Why: Keep trace attempt identity attached to provider construction through the existing command owner. Resume constructionDeadlineAtMs is a separate provider-budget change.
  - Visibility: internal
  - State/API identities: `AdapterCommand`
  - Source: `packages/agent-runtime/src/provider-adapter.ts`
- **StartThreadArgs gains optional contextMagnetAdmissionAttempts. AgentRuntime adds optional startThreadWithSettlement returning started/failed plus admission observations; existing startThread remains.**
  - Why: Observe provider construction/acceptance explicitly without forcing every runtime caller onto a new method. Started may include sessionRestorable; failed has no providerThreadId. Env secret provenance is a separate runtime contract.
  - Visibility: internal
  - State/API identities: `StartThreadArgs.contextMagnetAdmissionAttempts`, `StartThreadSettlementResult`, `AgentRuntime.startThreadWithSettlement`
  - Source: `packages/agent-runtime/src/types.ts`
- **Adds startup-only BB_P6R_IDENTITY_BOUNDARY JSON parser with version1 provider/credentials/ingress IDs/trusted mapping and resolver timeout.**
  - Why: Make ingress identity authority operator-selected and reproducible rather than infer it from untrusted headers. Contract obligations: Configuration change requires server restart; values here describe header/cookie fields, not captured credentials. Consumers: packages/config/src/server.ts.
  - Visibility: internal
  - State/API identities: `BB_P6R_IDENTITY_BOUNDARY_ENV`
  - Source: `packages/config/src/env-vars.ts`
- **Adds selected identity boundary to server config, with defaultTailnetIdentityBoundary fallback.**
  - Why: Carry startup-selected provider/ingress authority into server construction. Consumers: apps/server/src/start-server.ts, apps/server/src/server.ts.
  - Visibility: internal
  - State/API identities: `P6rIdentityBoundaryConfig`, `ServerConfig.BB_P6R_IDENTITY_BOUNDARY`
  - Source: `packages/config/src/server.ts`
- **When ownedHost configured, selects identity-boundaries provider, tailscale-serve ingress and known Tailscale identity headers; otherwise returns null.**
  - Why: Keep default multi-user attribution tied to an explicitly owned listener/host rather than arbitrary forwarded headers. Contract obligations: Does not authorize arbitrary proxy headers or configure Tailscale ACLs itself. Consumers: packages/config/src/server.ts, rosetta-machine managed BB owned Tailnet listener.
  - Visibility: private
  - State/API identities: `defaultTailnetIdentityBoundary`
  - Source: `packages/config/src/tailnet-default.ts`
- **Preserves agentMessage phase on both immediate close and incremental completion assembly.**
  - Why: Prevent accepted wire field disappearing before event persistence/UI. Contract obligations: No new public callable; data-loss prevention for an extended wire shape. Consumers: packages/domain/src/provider-event.ts.
  - Visibility: internal
  - State/API identities: `createDeltaAssembler`
  - Source: `packages/provider-bridge-protocol/src/assembler/delta-assembler.ts`
- **Start/resume/fork construction requests gain optional contextMagnetAdmissionAttempts; threadConstructionResultSchema accepts structured started/failed settlements plus the original bare threadIdentityResultSchema.**
  - Why: Carry up to16 attempts and32 observations without discarding failed admission facts. Constructed/accepted is not consumed. Structured started includes providerThreadId and optional sessionRestorable; failed includes observations. The bare bridge result remains supported, unlike the stricter daemon thread.start result.
  - Visibility: internal
  - State/API identities: `threadStartParamsSchema`, `threadResumeParamsSchema`, `threadForkParamsSchema`, `threadConstructionResultSchema`
  - Source: `packages/provider-bridge-protocol/src/requests.ts`
- **agentMessage delta shape adds optional nullable phase commentary|final_answer.**
  - Why: Preserve Codex native semantics without forcing phase on other providers. Contract obligations: Domain/provider delta/assembler must all preserve the same field. Consumers: plugins/provider-codex/src/schemas.ts, plugins/provider-codex/src/delta-translation.ts.
  - Visibility: internal
  - State/API identities: `deltaItemShapeSchema`
  - Source: `packages/provider-bridge-protocol/src/thread-delta.ts`
- **New generic-extension item kind provider-claude-code/response-identity with version1 payload: binding/reason/phase,nativeSessionId,messageId,providerRequestId,parentToolUseId,aborted,supersedesSdkUuids.**
  - Why: Retain bounded native Claude response IDs for exact BB turn/request correlation instead of discarding them. Contract obligations: Existing extension carrier reused; no new upstream ProviderEvent variant/SDK callback. Bound turn_scope requires current native session/message,no parentToolUseId,reasonnull; coverage gaps emit unbound reasons rather than inventing exact lineage. At most256 tracked identities,4096 bytes/payload,supersedes<=16,two emissions for bounded enrichment. Consumers: plugins/provider-claude-code/src/delta-translation.ts, Inference report plugin retained event reader outside core.
  - Visibility: private
  - State/API identities: `CLAUDE_RESPONSE_IDENTITY_KIND`, `CLAUDE_RESPONSE_IDENTITY_LIMIT`, `CLAUDE_RESPONSE_IDENTITY_BYTES`, `claudeResponseIdentityItemSchema`, `claudeResponseIdentityStateSchema`, `ClaudeResponseIdentityTracker`
  - Source: `plugins/provider-claude-code/src/response-identity.ts`
- **Accepts optional nullable commentary/final_answer phase on native Codex agent messages; unknown phase catches to undefined.**
  - Why: Preserve supported native phase without rejecting forward-compatible messages. Consumers: plugins/provider-codex/src/delta-translation.ts, packages/provider-bridge-protocol/src/thread-delta.ts.
  - Visibility: private
  - State/API identities: `codexHandledThreadItemSchema`
  - Source: `plugins/provider-codex/src/schemas.ts`
- **Legacy provider.env-resolved reads keep ordinary recorded values and drop only legacy masked markers.**
  - Why: Upstream 0.52 strips every value from legacy environment events on read; Phosphor keeps non-secret diagnostic values visible.
  - Visibility: internal
  - State/API identities: `convertLegacyStoredThreadEvent`, `provider.env-resolved`
  - Source: `packages/domain/src/legacy-thread-events.ts`

### Other affected areas

- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/app.test.ts`, `packages/db/test/data/provider-env-value-pruning.test.ts`, `packages/domain/test/legacy-thread-events.test.ts`
- **Host execution and server/daemon transport. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/host-daemon/src/app.ts`, `apps/server/src/services/threads/thread-runtime-config.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB Context Magnet trace/history functions own retained evidence and bounded reads.
  - Source: `apps/host-daemon/src/command-dispatch.test.ts`
- **Host execution and server/daemon transport. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `apps/host-daemon/src/command-dispatch.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/machine-environment.test.ts`
- **In-memory immutable environment contribution/provenance snapshot; no new on-disk store.**
  - Why: Environment synchronization and per-command diagnostics must share the exact classification/source bytes.
  - Source: `apps/host-daemon/src/machine-environment.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/operation-environment.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/plugin-host-manager.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/runtime-manager.test.ts`
- **Host execution and server/daemon transport. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/host-daemon/src/runtime-manager.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/src/terminals/terminal-manager.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/test/command/environment-hook.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/host-daemon/test/command/project-clone-private-env.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/agent-runtime/src/integration.env-isolation.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/agent-runtime/src/runtime.codex-topology.test.ts`
- **Preserve the external inference relay and provider evidence: src/runtime.command-contract.test.ts**
  - Why: Company inference must continue through the configured relay and retain exact provider response identities for attribution.
  - Source: `packages/agent-runtime/src/runtime.command-contract.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/agent-runtime/src/runtime.lifecycle.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/agent-runtime/src/runtime.recovery.test.ts`
- **agent-runtime package integration. Context Magnet retains explicit bounded host-supplied contribution declarations, trace records, immutable pagination bounds and model receipt-tool consumption evidence.**
  - Why: DB Context Magnet trace/history functions own retained evidence and bounded reads. Agent runtime/provider bridge owns construction/admission observations; server combines these without promoting evidence strength. Prompt renderer/plugin generation registry owns synchronous rendering, disposal, middleware order and observations. P6R sidecar-store owns exact contribution lookup and payload decoding.
  - Source: `packages/agent-runtime/src/runtime.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `packages/agent-runtime/src/thread-shell-environment.test.ts`
- **agent-runtime package integration. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `packages/agent-runtime/src/thread-shell-environment.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/config/test/config.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `packages/config/test/tailnet-default.test.ts`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/approval-allow/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/approval-deny/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/archived-resume/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/compaction/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/empty-rollout/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/fork/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/missing-rollout/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/plan-mode/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/resume/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/steer/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/stop-interrupt/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/subagent/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/turn-tools/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/user-question/bridge→runtime.current.ndjson`
- **provider-bridge-protocol package integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `packages/provider-bridge-protocol/recordings/codex/web-search/bridge→runtime.current.ndjson`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/provider-bridge-protocol/src/assembler/delta-assembler.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/provider-bridge-protocol/src/contract-tests/provider-bridge-grammar.v2.snapshot.json`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `packages/provider-bridge-protocol/src/testing/first-party-replay.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `packages/provider-bridge-protocol/src/testing/parity.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `packages/provider-bridge-protocol/src/testing/parity.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `packages/provider-bridge-protocol/src/thread-delta.test.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/account-pool/PLUGIN_OVERVIEW.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/account-pool/skills/account-pool/SKILL.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/account-pool/skills/account-pool/references/accounts-and-routing.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/account-pool/skills/account-pool/references/required-external-inference.md`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/account-pool/src/required-external-pool.test.ts`
- **Native account-pool plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/account-pool/src/required-external-pool.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `plugins/account-pool/src/server.test.ts`
- **Native account-pool plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/account-pool/src/server.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `plugins/provider-acp/src/native-roots/native-roots.test.ts`
- **Native provider-claude-code plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-claude-code/server.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/bridge/__tests__/bridge.calibration.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/bridge/__tests__/bridge.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/bridge/__tests__/sdk-session.test.ts`
- **Native provider-claude-code plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-claude-code/src/bridge/model-list.ts`
- **Native provider-claude-code plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-claude-code/src/bridge/provider-maintenance.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/bridge/required-external-maintenance.test.ts`
- **Native provider-claude-code plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-claude-code/src/bridge/sdk-session.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/delta-translation.test.ts`
- **Native provider-claude-code plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-claude-code/src/delta-translation.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-claude-code/src/response-identity.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-codex/src/bridge/app-server-launch.test.ts`
- **Native provider-codex plugin. Context Magnet retains explicit bounded host-supplied contribution declarations, trace records, immutable pagination bounds and model receipt-tool consumption evidence.**
  - Why: DB Context Magnet trace/history functions own retained evidence and bounded reads. Agent runtime/provider bridge owns construction/admission observations; server combines these without promoting evidence strength. Prompt renderer/plugin generation registry owns synchronous rendering, disposal, middleware order and observations. P6R sidecar-store owns exact contribution lookup and payload decoding.
  - Source: `plugins/provider-codex/src/bridge/bridge.ts`
- **Native provider-codex plugin. Context Magnet retains explicit bounded host-supplied contribution declarations, trace records, immutable pagination bounds and model receipt-tool consumption evidence.**
  - Why: DB Context Magnet trace/history functions own retained evidence and bounded reads. Agent runtime/provider bridge owns construction/admission observations; server combines these without promoting evidence strength. Prompt renderer/plugin generation registry owns synchronous rendering, disposal, middleware order and observations. P6R sidecar-store owns exact contribution lookup and payload decoding.
  - Source: `plugins/provider-codex/src/bridge/fake-codex-app-server.mjs`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-codex/src/bridge/provider-maintenance.test.ts`
- **Native provider-codex plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-codex/src/bridge/provider-maintenance.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `plugins/provider-codex/src/delta-translation.test.ts`
- **Native provider-codex plugin. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `plugins/provider-codex/src/delta-translation.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Contributed env entries carry explicit secret classification. Native installation-gate keys include classified contributed env entries.
  - Source: `apps/host-daemon/src/provider-installation-gate.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Contributed env entries carry explicit secret classification. Native host-derived provider state receives classified contributed env entries.
  - Source: `apps/server/test/system/host-derived-state.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Contributed env entries carry explicit secret classification. Native provider status probes receive classified contributed env entries.
  - Source: `apps/server/test/system/provider-states.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Contributed env entries carry explicit secret classification. Recorded scenario cells carry classified contributed env entries through the runtime.
  - Source: `packages/agent-runtime/src/integration.record-scenario-cells.test.ts`
- **One machine token reader and launch configuration shared by the native hub and external relay. Dedicated header takes precedence over the bearer token.**
  - Why: Remote workers need the pool token after machine authentication replaces Authorization. Keep the existing HubTokenStore and separate upstream credentials. Retire the extraction when upstream exposes this shared helper.
  - Source: `plugins/account-pool/src/hub-auth.ts`, `plugins/account-pool/src/hub.ts`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Provider adapter and configuration tests cover relay requirements, response identity and diagnostic provenance.
- Compare the complete provider environment in both modes, classify intentional differences and test the remote header through the Claude bridge. Recheck local and remote turns after deployment.

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.
- Required external-pool routing currently covers Claude and Codex. Native ACP providers, including newly available acp-antigravity and acp-fx, can use their own accounts when installed and enabled. A deployment claiming all admitted company inference uses the required pool must disable unsupported providers through native provider settings and verify the selected cohort; this refresh adds no arbitrary provider-ID core guard or relay implementation. Source evidence does not establish live routing acceptance.
- Historical source notes docs/environment-diagnostic-classification.md and docs/p6r-required-inference-upstreaming.md describe introduction under protocol240 and old patch0058. Current selection is protocol285 and patch0004-inference-relay-and-provider-evidence.patch; those historical labels do not identify the current wire protocol or queue.

### Retirement condition

Retire relay patches only when native provider configuration enforces the same deployment requirement.

<details><summary>Selected patches (1) and source binding</summary>

- [0004-inference-relay-and-provider-evidence.patch](patches/0004-inference-relay-and-provider-evidence.patch)

Reviewed source digest: `e33de84f1e1757979e339aa82bfc803393c3aa1bbaae2c0e7b7dc8fde2a325f2`

</details>

<a id="team-navigation-and-diagnostics"></a>
## Keep team navigation and useful diagnostics

Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations.

### What this delivers

- Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations.
- The shared runtime cache file additionally renders fresh optimistic sender metadata under trusted-authorship-and-dispatch; existing navigation and diagnostic policy remains unchanged.

### Responsibility

- Native navigation owns reads and subscriptions; the team layout seam owns presentation inputs.

### Other affected areas

- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `apps/app/src/components/dialogs/RemotePathBrowser.createFolder.test.tsx`
- **Native client presentation and cache lifecycle. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/app/src/components/settings/MachineEnvironmentImportDialog.tsx`, `apps/app/src/components/settings/SettingsPage.tsx`
- **Native client presentation and cache lifecycle. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/app/src/components/settings/MachineEnvironmentSettings.stories.tsx`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/app/src/components/settings/MachineEnvironmentSettings.test.tsx`
- **Native client presentation and cache lifecycle. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/app/src/components/settings/MachineEnvironmentSettings.tsx`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/app/src/components/settings/P6rIdentitySettingsSection.test.tsx`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/settings/P6rIdentitySettingsSection.tsx`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/settings/settings-search.ts`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/settings/settings-sections.ts`
- **Native client presentation and cache lifecycle. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/app/src/components/sidebar/SidebarNavigationModel.tsx`
- **Keep team navigation and useful diagnostics: sidebar/SidebarNavigationRail.test.tsx**
  - Why: Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations.
  - Source: `apps/app/src/components/sidebar/SidebarNavigationRail.test.tsx`
- **Native client presentation and cache lifecycle. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/app/src/components/sidebar/useSidebarNavigationArrangement.ts`
- **Keep team navigation and useful diagnostics: composer/useQueuedMessageActions.ts**
  - Why: Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations.
  - Source: `apps/app/src/components/thread/composer/useQueuedMessageActions.ts`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/thread/timeline/ConversationMessageContent.tsx`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/thread/timeline/P6rMessageAuthorLabel.tsx`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/components/thread/timeline/ThreadTimelineRows.tsx`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `apps/app/src/components/ui/markdown-code-highlight.test.ts`
- **Native client presentation and cache lifecycle. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `apps/app/src/components/ui/markdown-code-highlight.ts`
- **Native client presentation and cache lifecycle. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/app/src/hooks/cache-owners/realtime-cache-registry.ts`
- **Keep team navigation and useful diagnostics: cache-owners/thread-entity-store.ts**
  - Why: Shared-team navigation, mentions and copyable errors must survive native upstream UI changes without retaining obsolete cache implementations.
  - Source: `apps/app/src/hooks/cache-owners/thread-entity-store.ts`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/hooks/cache-owners/thread-runtime-cache-owner.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/app/src/hooks/realtime-cache-effects.test.ts`
- **Checks copied fields, non-HTTP failures, clipboard action behavior and the queue-edit toast action.**
  - Why: Keep the failure-copy capability and its queue UI integration consistent; these are instrument references rather than live-test claims.
  - Source: `apps/app/src/lib/mutation-errors.test.ts`
- **Formats bb-error-details version1 JSON and adds the existing Copy details toast action. Preserves transport errors and structured HTTP status/code/body when supplied.**
  - Why: The user can report actionable evidence without altering mutation acceptance, retry behavior or toast lifetime. This is an internal app helper and clipboard format, not a core SDK or server API.
  - Source: `apps/app/src/lib/mutation-errors.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/app/src/lib/plugin-sidebar-threads.test.ts`
- **Native client presentation and cache lifecycle. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/app/src/lib/plugin-sidebar-threads.ts`
- **Native client presentation and cache lifecycle. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/app/src/lib/plugin-slots.ts`
- **Native client presentation and cache lifecycle. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/app/src/views/SettingsView.tsx`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Verify the error toast exposes its Copy details action.
  - Source: `apps/app/src/views/thread-detail/ThreadDetailPromptArea.test.tsx`
- **Dependency and package/export metadata needed by this capability.**
  - Why: Bind consumers and native/runtime prerequisites to the selected implementation rather than an unrelated ambient version.
  - Source: `packages/shared-ui/package.json`
- **shared-ui package integration. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `packages/shared-ui/src/lib/pkl-highlight.ts`
- **Native monaco-editor plugin. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `plugins/monaco-editor/lib/languages.ts`
- **Native monaco-editor plugin. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `plugins/monaco-editor/lib/pkl-highlight.ts`
- **Native monaco-editor plugin. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `plugins/monaco-editor/lib/pkl-language.ts`
- **Native monaco-editor plugin. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `plugins/monaco-editor/monaco-bundle/editor.js`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- App and server typechecks plus focused navigation/error-action tests validate integration.

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.

### Retirement condition

Retire individual UI seams when native SDK surfaces supply the same information.

<details><summary>Selected patches (1) and source binding</summary>

- [0005-team-navigation-and-diagnostics.patch](patches/0005-team-navigation-and-diagnostics.patch)

Reviewed source digest: `b709a07e7f614265d88ed61f1ace4535d68445bd327640c46d140b36cce283a2`

</details>

<a id="service-lifecycle-and-transport"></a>
## Preserve native transport and diagnose startup failures

Company startup policy must preserve valid native realtime traffic while avoiding premature restart loops.

### What this delivers

- Company startup policy must preserve valid native realtime traffic while avoiding premature restart loops.
- Ordinary realtime negotiates server_no_context_takeover so the existing native 1024-byte threshold bypasses asynchronous compression for small updates while retaining compression for larger frames.
- For idle/pending live threads, the existing idle queue sweep reconciles persisted interaction/provisioning waits against current native state before ordinary automatic dispatch; stale wake evidence cannot strand accepted work. Manual-stop and dispatch guards remain authoritative.
- Native persisted thread-lifecycle restart recovery runs once before ingress; other startup recovery remains detached after transactional listener binding. The removed native connect-next tunnel ingress no longer participates in shutdown.
- Native #8200 already detaches machine-provider recovery. The residual preserves the once-before-ingress thread-lifecycle barrier and listener-bound detached recovery, dedicated Tailnet identity ingress, and serverNoContextTakeover small-frame threshold semantics.
- On 0.52 the launcher waits up to 600 s for server health so a long first migration on a large retained database is not killed and retried. The downstream Electron security pin is retired: upstream ships Electron 45.6.1.

### Responsibility

- Native WebSocket delivery owns compression and buffering; its options disable server context takeover to activate the existing size threshold. The launcher owns readiness deadlines. Downstream isolates failed sockets and guards heartbeat replies.

### Database model

- **Include live idle/pending interaction/provisioning waits among recovery inspection candidates, preserving failed/claimed/deleted/archived exclusions. Selection does not grant dispatch.**
  - Why: Existing native queue query and lifecycle owner jointly own reconciliation. No schema, migration, retained receipt or public response changes.
  - State/API identities: `queued_thread_messages`, `threads`, `listIdleThreadsWithQueuedMessages`
  - Source: `packages/db/src/data/queued-thread-messages.ts`

### Core SDK and APIs

- **Existing POST /api/v1/plugins/:id/rpc/:method captures a host-owned HTTP ingress/request scope. Identity failures return unauthenticated→401 or unavailable→503; invalid_input remains400.**
  - Why: Preserve identity failure semantics at the existing plugin RPC route. This capability does not own the asset-generation endpoint change; see plugin-artifacts-transport.
  - Visibility: public
  - State/API identities: `registerPluginRoutes`
  - Source: `apps/server/src/routes/plugins.ts`
- **Project environment read and all write responses use dataDir-aware provenance view.**
  - Why: Resolve plain values while continuing to suppress protected secret values. Contract obligations: No route addition; shared secret-discriminated request/read schemas changed. Consumers: packages/server-contract/src/api/machine-environment.ts.
  - Visibility: public
  - State/API identities: `registerProjectRoutes`
  - Source: `apps/server/src/routes/projects.ts`
- **Machine environment read and write responses use dataDir-aware provenance view.**
  - Why: Match system settings visibility to explicit credential classification. Contract obligations: New /system/p6rIdentity implementation is in services/p6r/native-request.ts, not this route file. Consumers: packages/server-contract/src/api/machine-environment.ts.
  - Visibility: public
  - State/API identities: `registerSystemRoutes`
  - Source: `apps/server/src/routes/system.ts`
- **Reads bounded gateway /v1/models through operator-held required relay/key; preserves gateway order and deduplicates Claude IDs across current, legacy and future families. Codex filtering and selectedOnlyModels are unchanged.**
  - Why: Native pickers and plugins cannot recover IDs discarded before worker dispatch. Retire this prefix check when upstream owns required gateway discovery. Keep model discovery on the same mandatory inference path while workers receive catalog facts, not gateway keys. Contract obligations: Opt-in BB_ACCOUNT_POOL_EXTERNAL_REQUIRED=1, HTTPS ts.net root origin and nonblank token; errors fail without native direct-provider fallback. This is an outbound gateway consumption contract, not a new public BB REST endpoint. Consumers: packages/host-daemon-contract/src/commands.ts, apps/server/src/services/providers/provider-model-catalog-store.ts.
  - Visibility: private
  - State/API identities: `readRequiredExternalModelCatalog`
  - Source: `apps/server/src/services/providers/required-external-model-catalog.ts`
- **Provider environment entries may omit experimental_secret; an entry with neither experimental_secret nor recordValue is treated as secret. Plugin RPC handlers receive the upstream experimental_user.**
  - Why: Upstream-only plugins such as Account Pooler classify through recordValue; requiring the downstream field would reject their contributions at runtime.
  - Visibility: public
  - State/API identities: `ExperimentalPluginProviderEnvEntry.experimental_secret`, `experimental_user`
  - Source: `packages/plugin-sdk/src/backend-contract.ts`

### Other affected areas

- **Desktop process and browser lifecycle. Modal sandboxes can exchange scoped workload OIDC for preauthorized ephemeral Tailnet nodes and use the userspace SOCKS/HTTP/proxychains TCP path. Operators must configure matching workload claims/tags/ACLs and reachable BB ingress.**
  - Why: Modal environment plugin owns sandbox lifecycle/network command wrapping and opt-in config. Desktop package/release launcher owns Electron pin/native validation/profile arguments. Browser automation runtime owns browser launch flags; host provisioning owns namespace prerequisites.
  - Source: `apps/desktop/scripts/packaged-app-launch.mjs`, `apps/server/src/services/plugins/thread-tool-call.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Modal environment plugin owns sandbox lifecycle/network command wrapping and opt-in config.
  - Source: `apps/desktop/test/packaged-app-launch.test.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/internal/events.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/internal/tool-calls.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/server.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/src/services/hosts/host-environment-sync.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/src/services/hosts/host-environment.test.ts`
- **Projects ordinary environment values visibly and secret values by presence without changing stored/provider bytes.**
  - Why: Classification determines diagnostic visibility; broad masking is not a substitute for provenance.
  - Source: `apps/server/src/services/machines/environment-settings.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/src/services/machines/environment-storage.test.ts`
- **Extends encrypted row envelope with explicit secret provenance; keeps existing AES-GCM encryption/key ownership.**
  - Why: Ordinary values can be shown, actual secret values masked; backup must retain existing encryption key with ciphertext. No new secret-store file is introduced.
  - Source: `apps/server/src/services/machines/environment-storage.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/src/services/machines/git-credentials.test.ts`
- **Server effect and read owners. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/server/src/services/machines/git-credentials.ts`
- **Server effect and read owners. Context Magnet retains explicit bounded host-supplied contribution declarations, trace records, immutable pagination bounds and model receipt-tool consumption evidence.**
  - Why: DB Context Magnet trace/history functions own retained evidence and bounded reads. Agent runtime/provider bridge owns construction/admission observations; server combines these without promoting evidence strength. Prompt renderer/plugin generation registry owns synchronous rendering, disposal, middleware order and observations. P6R sidecar-store owns exact contribution lookup and payload decoding.
  - Source: `apps/server/src/services/plugins/plugin-agent-contributions.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-api.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-mentions.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-p6r-dispatch.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-p6r-http.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-runtime.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-service-internal.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/services/plugins/plugin-service.ts`
- **Adds force-refresh validation to the existing model catalog and carries an explicit refresh success/failure result. No schema or external-route fingerprint is added here.**
  - Why: Execution preflight must not present a retained catalog as verified readiness when its required fresh validation failed.
  - Source: `apps/server/src/services/providers/provider-model-catalog-store.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `apps/server/src/services/skills/builtin-skills/bb-plugin-authoring/references/identity-and-native-projections.md`
- **Server effect and read owners. Thread facet declarations have owner/generation state, cardinality, member types and opaque target grants. Server queries resolve bounded filter/order/cursor requests and distinguish ready, reconciling and unavailable projections.**
  - Why: DB facet owner generations/relations and execution overrides are durable state. Server thread-facet-query owns read assembly, cursor signing and participant projection checks. Server thread-execution-batch/override owns validation and application; provider catalog owns route-scoped model facts. Native sidebar arrangement owns rendering; plugins supply layout/presentation data.
  - Source: `apps/server/src/services/system/execution-options.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress. Startup applies native thread-lifecycle restart recovery before binding listeners, then runs the remaining recovery detached after both configured listeners are ready.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/start-server.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Provide explicitly armed, token-bound fault barriers confined to private temporary state for child-output and queue transaction recovery verification.
  - Source: `apps/server/src/testing/test-fault-barriers.ts`
- **Server effect and read owners. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/server/src/types.ts`
- **Server effect and read owners. Shared sidebar dirty events coalesce within the existing flush and let an active read finish, followed by a bounded trailing catch-up. Overlapping-tail and inactive-remount races retain eventual freshness; explicit status replacement and terminal cancellation remain separate authorities.**
  - Why: realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects. NotificationHub owns realtime write bounds and client cleanup; terminal/daemon policies remain distinct. DB event lookup and server timeline-context-order own their query/cache invariants. bb-app launcher owns config/readiness deadlines; start-server owns listener admission before recovery.
  - Source: `apps/server/src/ws/client-protocol.ts`
- **Native compressed delivery and failed-socket isolation**
  - Why: Valid native realtime bursts must not be rejected by unsupported downstream thresholds. Native upstream owns buffering; tests preserve delivery and isolate failed peers.
  - Source: `apps/server/src/ws/hub.ts`
- **bb-app package integration. Shared sidebar dirty events coalesce within the existing flush and let an active read finish, followed by a bounded trailing catch-up. Overlapping-tail and inactive-remount races retain eventual freshness; explicit status replacement and terminal cancellation remain separate authorities.**
  - Why: realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects. NotificationHub owns realtime write bounds and client cleanup; terminal/daemon policies remain distinct. DB event lookup and server timeline-context-order own their query/cache invariants. bb-app launcher owns config/readiness deadlines; start-server owns listener admission before recovery.
  - Source: `packages/bb-app/src/launcher.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `packages/bb-app/test/index.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `packages/bb-app/test/server-health-identity.test.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/browser-automation/README.md`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Modal environment plugin owns sandbox lifecycle/network command wrapping and opt-in config.
  - Source: `plugins/browser-automation/runtime.test.ts`
- **Native browser-automation plugin. Modal sandboxes can exchange scoped workload OIDC for preauthorized ephemeral Tailnet nodes and use the userspace SOCKS/HTTP/proxychains TCP path. Operators must configure matching workload claims/tags/ACLs and reachable BB ingress.**
  - Why: Modal environment plugin owns sandbox lifecycle/network command wrapping and opt-in config. Desktop package/release launcher owns Electron pin/native validation/profile arguments. Browser automation runtime owns browser launch flags; host provisioning owns namespace prerequisites.
  - Source: `plugins/browser-automation/runtime.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/browser-automation/skills/browser-automation/SKILL.md`
- **Negotiate server_no_context_takeover through the existing native compression options; retain the 1024-byte threshold and best-speed compression level.**
  - Why: With context takeover enabled, ws bypasses its size threshold and queues even tiny realtime updates behind asynchronous compression. Native negotiation activates the intended threshold without a downstream queue, payload-sizing branch, eviction limit or API/routing change.
  - Source: `apps/server/src/ws/compression.ts`
- **Real negotiated WebSocket peers preserve exact ordered mixed JSON frames under bounded CPU contention; only frames at least 1024 bytes invoke the native compressor.**
  - Why: Protect small-update bypass and large-frame compression through the actual ws implementation rather than asserting option values alone. Existing 12,000-message above 1 MiB delivery and failed-peer isolation tests remain unchanged.
  - Source: `apps/server/test/app/realtime-compression-threshold-native.test.ts`
- **The existing ambient ws declaration includes the native optional serverNoContextTakeover boolean.**
  - Why: Integration tests compile server source with host-daemon declarations instead of the complete native ws types. Keep that existing compile-time boundary faithful to the real native option without casts, runtime shims or new protocol fields.
  - Source: `apps/host-daemon/src/ws.d.ts`
- **Disk-reopen missed-wake recovery and late-event exactly-once checks, with unresolved interaction, unfinished environment and manual-stop controls.**
  - Why: A passing in-memory wake handler cannot establish recovery when the event was lost before restart.
  - Source: `apps/server/test/threads/queue-missed-wake.test.ts`
- **Startup thread-lifecycle recovery (native server.restarted) is a separately callable step; the detached recovery sweep can skip it once it has run.**
  - Why: Native server.restarted is not idempotent: a second application would discard answers the new process accepted and reset stops it sent. It must run once, before daemon ingress is admitted, while the remaining recovery stays detached after listener binding.
  - Source: `apps/server/src/services/system/periodic-sweeps.ts`
- **Reconcile missed interaction/workspace wakes within the existing idle queue recovery owner. Clear only resolved interaction waits or completed startup with a ready environment, then use unchanged automatic dispatch.**
  - Why: A durable wait can outlive its one-shot event. Native queue transitions restore ordinary manual-stop semantics; plugins cannot safely replace this with Send now. No new timer, SDK/API, routing or retry policy.
  - Source: `apps/server/src/services/threads/queued-message-dispatch.ts`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Existing real negotiated-compression, failed-socket, launcher and recovery fixtures remain selected. Current exact-cohort full-suite results and limitations are recorded in DOWNSTREAM.md; historical burst/latency measurements describe earlier cohorts.

### Known limitations

- Ordinary realtime buffering follows native upstream. No downstream message-count or 1 MiB eviction threshold remains; terminal-specific native limits are unchanged.
- Disabling server compression context takeover may reduce compression reuse across large snapshots. Only fresh WebSocket handshakes receive the corrected negotiation; no live options mutation or backlog eviction is introduced.

### Retirement condition

Retire the compression option correction when upstream supplies equivalent small-frame bypass with exact ordered delivery; retire residual failure isolation and launcher adjustments when upstream supplies the same required behavior.

<details><summary>Selected patches (1) and source binding</summary>

- [0006-service-lifecycle-and-transport.patch](patches/0006-service-lifecycle-and-transport.patch)

Reviewed source digest: `715872b676edd4745fabfd2b639b06a32611bfec1105e0e0eb33e5398c25592e`

</details>

<a id="integration-and-verification"></a>
## Integrate and verify the selected upstream cohort

The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.

### What this delivers

- The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.
- Upstream owns generated SDK API indexes and the declaration-derived documentation check; downstream tests use the testing-only event reader and the native thread-status helper.
- Startup regression coverage requires an unsupported future __drizzle_migrations receipt to throw before initDb returns, preserving the complete persistent schema and rows instead of merely logging a warning.
- Modal sandbox Tailnet networking is retired: no deployment uses Modal sandboxes. Downstream fixtures follow upstream 0.52's required request context, user ids, recordValue and steer fields.

### Responsibility

- Workspace build owns artifacts and dependency locks; test fixtures follow current native contracts.

### Database model

- **getP6rOriginalClientTurnRequestRow owns the retained earliest original-request lookup for retry attribution and mention targets. Reads existing events(thread_id,type,sequence,data), using the existing events_thread_type_sequence_idx; no schema/index/receipt changes.**
  - Why: Keep SQL ownership in the DB module and preserve old earliest-match lineage when upstream changes its separate native timeline helper to latest-before-acceptance. No new migration, public SDK contract or retry policy.
  - State/API identities: `getP6rOriginalClientTurnRequestRow`, `events.thread_id`, `events.type`, `events.sequence`, `events.data`, `events_thread_type_sequence_idx`
  - Source: `packages/db/src/data/events.ts`

### Core SDK and APIs

- **PLUGIN_APP_COMPONENT_FIELDS includes the existing experimentalSidebarLayoutProviders component in native lazy registration discovery.**
  - Why: Native lazy slot ownership now requires each component-bearing registration kind to declare its component paths; otherwise the retained layout provider cannot render.
  - Visibility: internal
  - State/API identities: `PLUGIN_APP_COMPONENT_FIELDS.experimentalSidebarLayoutProviders`
  - Source: `packages/plugin-sdk/src/internal/plugin-app-component-fields.ts`

### Other affected areas

- **Build and repository integration. Markdown code fences and Monaco support Pkl tokenization, including raw/multiline strings, interpolation and nested comments. The current Monaco plugin carries a local tokenizer rather than relying on an unavailable shared-UI runtime export.**
  - Why: Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting. Provider native-root fixtures own their temporary workspace boundaries. Provider-bridge first-party replay caller owns its concurrency bound; the generic helper retains its default contract. Repository tests/lint own maintenance witnesses, not runtime policy.
  - Source: `.oxlintrc.json`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/cli/src/__tests__/command-output/machine-environment.test.ts`, `apps/server/test/threads/turn-failed-retry.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/cli/src/__tests__/command-output/thread-organization.test.ts`
- **Integrate and verify the selected upstream cohort: command-output/thread-wait.test.ts**
  - Why: The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.
  - Source: `apps/cli/src/__tests__/command-output/thread-wait.test.ts`
- **CLI operations and output. Core machine/project entries and plugin environment contributions carry explicit authentication-secret classification with the chosen value, provenance and reason. Ordinary environment values remain visible.**
  - Why: Machine environment storage/settings and host sync own explicit classification. Plugin contribution resolver and host/runtime command preparation carry winning value plus provenance. Domain diagnostic projection owns masking at shared readers; raw retained source records are not rewritten.
  - Source: `apps/cli/src/commands/machine-environment.ts`
- **CLI operations and output. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `apps/cli/src/commands/settings.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/demo-server/src/fixtures/world.ts`
- **Dependency and package/export metadata needed by this capability.**
  - Why: Bind consumers and native/runtime prerequisites to the selected implementation rather than an unrelated ambient version.
  - Source: `apps/server/package.json`
- **Server effect and read owners. Shared sidebar dirty events coalesce within the existing flush and let an active read finish, followed by a bounded trailing catch-up. Overlapping-tail and inactive-remount races retain eventual freshness; explicit status replacement and terminal cancellation remain separate authorities.**
  - Why: realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects. NotificationHub owns realtime write bounds and client cleanup; terminal/daemon policies remain distinct. DB event lookup and server timeline-context-order own their query/cache invariants. bb-app launcher owns config/readiness deadlines; start-server owns listener admission before recovery.
  - Source: `apps/server/scripts/generate-bb-official-marketplace.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `apps/server/test/app/client-protocol.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `apps/server/test/app/hub-backpressure-native.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `apps/server/test/app/hub-backpressure.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `apps/server/test/app/startup-diagnostics.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/helpers/p6r-authorship.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/helpers/test-app.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/internal/daemon-forged-mention-http.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/providers/provider-model-catalog-store.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts.
  - Source: `apps/server/test/providers/required-external-model-catalog.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/public/machine-environment.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/public/public-project-clone-sources.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/public/public-terminals.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/public/public-thread-compaction.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/public/public-thread-data.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/public/public-thread-diagnostic-events.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/public/public-thread-facets.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/public/public-thread-fork.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/public/public-thread-offline-followup.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. realtime-cache-registry owns invalidation/trailing reads; existing realtime effects owns dirty batches/reconnects.
  - Source: `apps/server/test/server-move/imported-daemon-sessions.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/services/environments/project-environment-hooks.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/plugins/heroes-phase2.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Machine environment storage/settings and host sync own explicit classification.
  - Source: `apps/server/test/services/plugins/plugin-agent-contributions.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/plugins/plugin-mention-providers.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/plugins/plugin-p6r-admission-boundary.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/plugins/plugin-presentation-context.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/services/plugins/plugin-sdk.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Plugin build artifact metadata owns emitted file list/generation.
  - Source: `apps/server/test/services/plugins/plugin-wire.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/plugins/thread-manager-native-parity.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. DB facet owner generations/relations and execution overrides are durable state.
  - Source: `apps/server/test/services/plugins/thread-progress-native-facet.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/threads/environment-providers.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/threads/thread-edit-message.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `apps/server/test/threads/thread-provisioning-recovery.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Verify reprovision retains captured authors/editors and rolls back when the acceptance commit fails.
  - Source: `apps/server/test/threads/thread-turn-dispatch.test.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `docs/api_to_audit.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `docs/configuration.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `docs/environment-diagnostic-classification.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `docs/p6r-required-inference-upstreaming.md`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Shared UI/Markdown and Monaco tokenizer owners provide Pkl highlighting.
  - Source: `packages/scripts/test/pr-approval-workflows.test.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `packages/templates/src/templates/bb-guide-customization.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `packages/templates/src/templates/bb-guide-machines.md`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Bound external scaffold pack-failure diagnostics and redact credentials from diagnostic output.
  - Source: `packages/templates/test/plugin-scaffold-external.test.ts`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-cli/SKILL.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-cli/references/command-index.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-plugin-authoring/SKILL.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-plugin-authoring/references/frontend-core-slots.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-plugin-authoring/references/identity-and-native-projections.md`
- **Guides and references describe the capability and its consumer/maintenance obligations.**
  - Why: Make the owning contract and recovery/retirement requirements discoverable without treating historical receipts as current runtime proof.
  - Source: `plugins/bb-guide/skills/bb-plugin-authoring/references/providers.md`
- **Native plugin-api-docs plugin. A configured identity provider enriches request-scoped actors; configured Serve ownership can select the Tailnet provider automatically. A dedicated loopback Tailnet ingress keeps that route distinct from local CLI ingress.**
  - Why: Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes. Native request/authorship and external-contribution capture accepted snapshots; sidecar-store retains contributions/attempts; thread events retain native author/editor arrays. Plugin runtime owns registration, activation, retirement and transport error mapping.
  - Source: `plugins/plugin-api-docs/src/surfaces.ts`
- **Dependency and package/export metadata needed by this capability.**
  - Why: Bind consumers and native/runtime prerequisites to the selected implementation rather than an unrelated ambient version.
  - Source: `pnpm-lock.yaml`
- **Build and repository integration. Required external mode routes Claude/Codex through Account Pooler with server-held upstream credentials and scoped host invocation tokens. Local credential/login maintenance is disabled in that mode; invalid route configuration fails start/resume.**
  - Why: Account Pooler required-external-pool owns relay/token/env contribution; server provider-model catalog owns authenticated facts. Host command/runtime adapters own per-attempt construction deadlines and provider process state. Native Claude/Codex bridges own translation of provider phase/IDs/rejections; durable event contracts carry resulting facts.
  - Source: `scripts/provider-literal-baseline.json`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Protect the accepted behavior and its failure cases across source refreshes. Server P6R provider-admission/provider-registry resolve actors; invocation-registry owns request/generation lifetimes.
  - Source: `tests/integration/fake/smoke/dynamic-acp-agent.test.ts`
- **Integrate and verify the selected upstream cohort: helpers/harness.ts**
  - Why: The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.
  - Source: `tests/integration/helpers/harness.ts`
- **Integrate and verify the selected upstream cohort: turbo.json**
  - Why: The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.
  - Source: `turbo.json`
- **Integrate and verify the selected upstream cohort: plugins/plugin-rpc-caller.ts**
  - Why: The selected native server, CLI, daemon and SDK must build as one cohort and retain native sandbox and dependency policy.
  - Source: `apps/server/src/services/plugins/plugin-rpc-caller.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: The native every-command failing-server guard supplies the required --plain classification for machine env set, so the downstream credential choice stays covered by the native request-failure contract.
  - Source: `apps/cli/src/__tests__/failing-server-guard.test.ts`
- **Regression/fixture coverage for the behavior above. These paths identify the relevant instruments, not a claim that every suite or live scenario has passed.**
  - Why: Native fake-provider integration expectations follow the downstream machine sender envelope on provider input.
  - Source: `tests/integration/fake/smoke/withdrawn-approvals.test.ts`
- **Injects one reconnect claim-loss error at the native send boundary, verifies persisted retry booking, then restores real native send and checks queue removal and exactly one requested event, including repeated due-retry and reconnect wakes.**
  - Why: Qualify bounded native recovery after removing the retired shim. Does not reproduce the historical race, establish general exactly-once delivery, or qualify retained live queues or cancellation.
  - Source: `apps/server/test/threads/queue-drain-failure.test.ts`
- **Startup rejects unknown future migration receipts with the explicit Unsupported migration ledger receipt error.**
  - Why: The server startup fixture seeds an isolated database, asserts initDb cannot return, and compares all persistent schema and table rows across failed startup. Connection pragmas may advance SQLite header counters; the strict production migration invariant remains unchanged.
  - Source: `apps/server/test/app/skeleton.test.ts`
- **Adopt native per-thread sandbox write roots instead of the removed runtime-global roots option.**
  - Why: Keep upstream #7994 sandbox narrowing while retaining explicit environment contribution and relay diagnostics.
  - Source: `packages/agent-runtime/src/runtime.ts`
- **Target-cohort regression fixtures cover batch compaction author selection, native full/delta timelines, exact retained migration hashes and snapshot lineage, explicit secret flags, provider evidence, native signatures, SDK compatibility metadata and machine sender envelopes.**
  - Why: Adopt native interfaces without discarding retained behavior. The Claude current lanes are regenerated by the native offline replay wrapper with temporary provider configuration; no live provider prompts are issued. Test paths identify instruments; the SQL ownership, native Electron prebuild and temporary-directory discovery limits remain disclosed.
  - Source: `apps/app/src/components/sidebar/SidebarNavigationRail.test.tsx`, `apps/app/src/hooks/mutations/thread-pin-mutations.test.tsx`, `apps/app/src/lib/plugin-navigation-hooks.test.tsx`, `apps/cli/src/__tests__/bb-cli-skill-coverage.test.ts`, `apps/server/test/environments/environment-provisioning.test.ts`, `apps/server/test/public/public-thread-context-clear-dispatch.test.ts`, `apps/server/test/services/p6r/native-acceptance.test.ts`, `apps/server/test/services/threads/test-fault-barriers.test.ts`, `packages/agent-runtime/src/runtime.codex-topology.test.ts`, `packages/agent-runtime/src/runtime.recovery.test.ts`, `packages/db/scripts/query-costs/credentials-attachments-cases.ts`, `packages/db/test/data/threads.test.ts`, `packages/db/test/diff-viewed-handoff-migration.test.ts`, `packages/db/test/environment-classification-migration.test.ts`, `packages/db/test/migrate.test.ts`, `packages/db/test/migration-journal.test.ts`, `packages/db/test/schema.test.ts`, `packages/plugin-sdk/src/__tests__/version.test.ts`, `packages/plugin-sdk/src/testing/fake-plugin-host.ts`, `packages/provider-bridge-protocol/recordings/claude-code/approval-allow/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/approval-deny/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/auth-failure/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/compaction/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/fork/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/plan-mode/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/steer/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/subagent/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/turn-tools/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/user-question/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/web-search/bridge→runtime.current.ndjson`, `packages/server-contract/test/contract.test.ts`, `plugins/account-pool/src/server.test.ts`, `tests/integration/fake/recovery/reconnect-open-work.test.ts`, `tests/integration/fake/smoke/non-user-steer-approvals.test.ts`
- **Use native shared SettingsSection and keep the retained p6rIdentity route as an internal settings section.**
  - Why: The native SDK settings-section union intentionally covers public destinations; internal Identity settings remain usable without widening that SDK contract.
  - Source: `apps/app/src/components/settings/P6rIdentitySettingsSection.tsx`, `apps/app/src/components/settings/settings-sections.ts`
- **Retain the explicit HostDaemonContributedEnvEntry import on the native shell-environment resolver interface.**
  - Why: Credential provenance stays explicit while native per-thread sandbox roots remain authoritative.
  - Source: `apps/host-daemon/src/runtime-manager.ts`
- **Retry authorship and mention-target reads use the DB-owned getP6rOriginalClientTurnRequestRow query: same thread and request ID, earliest sequence, one row.**
  - Why: The old native helper returned ascending matches and downstream chose the first. The new native helper returns the latest acceptance-bounded match; a fabricated head bound changed repeated-ID lineage. Preserve earliest authors, editors and mention targets, including legacy absence, without changing native timeline lookups.
  - Source: `apps/server/src/services/p6r/native-authorship.ts`, `apps/server/src/services/p6r/participant-projection.ts`
- **Use native getThreadLocationPath, plugin-owned logging and the current row-aware failure classifier while preserving provider-generation publication and facet revocation.**
  - Why: Adopt native plugin lifecycle/error ownership without introducing a second SDK caller or discarding identity/facet lifetimes.
  - Source: `apps/server/src/services/plugins/plugin-api.ts`, `apps/server/src/services/plugins/plugin-runtime.ts`
- **A forced validation refresh returns its captured failure result when a session replacement cancels it, even if a previous good catalogue remains cached.**
  - Why: The existing forceRefresh contract must report cancellation without accepting stale provider input; ordinary picker fallback and background refresh remain native.
  - Source: `apps/server/src/services/providers/provider-model-catalog-store.ts`
- **Adopt native batch queue consumption, attribute synthetic compact-first work to the actual requesting row, and connect the existing test-only committed-request-before-command cutpoint to native atomic admission.**
  - Why: Per-group author arrays cannot be attached unchanged to a singleton compaction command. The private testFaultBarrierQueuedMessageIds field supplies only queue IDs to the existing environment-armed test barrier; no public SDK/protocol field or ordinary runtime hold is added.
  - Source: `apps/server/src/services/threads/dispatch-attempt.ts`, `apps/server/src/services/threads/thread-send.ts`
- **Migrated-SQLite regression covers repeated request IDs, earliest legacy attribution absence, missing requests and foreign-thread isolation; present/missing query-cost cases document inherited JSON history growth.**
  - Why: An earliest request must never borrow later authors, editors or mention targets. The same fixture fails before the repair and passes after; native acceptance-bounded semantics remain unchanged.
  - Source: `apps/server/test/services/p6r/retry-attribution.p6r.test.ts`, `packages/db/scripts/query-costs/events-cases.ts`
- **Generated fixtures and baselines regenerated for the downstream wire, provider events and SDK on 0.52.**
  - Why: Keep generated outputs consistent with the retained capability changes.
  - Source: `packages/host-daemon-contract/protocol-fingerprint.json`, `packages/provider-bridge-protocol/recordings/claude-code/resume/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/claude-code/stop-interrupt/bridge→runtime.current.ndjson`, `packages/provider-bridge-protocol/recordings/row-counts.json`, `plugins/bb-harness/skills/bb-sdk/SKILL.md`, `plugins/bb-harness/skills/bb-sdk/references/full/threads.experimental_preflightExecutionOverrides.md`, `plugins/bb-harness/skills/bb-sdk/references/full/threads.queryFacets.md`, `plugins/bb-harness/skills/bb-sdk/references/full/threads.queuedMessages.create.md`, `plugins/bb-harness/skills/bb-sdk/references/full/threads.queuedMessages.update.md`, `plugins/bb-harness/skills/bb-sdk/references/full/threads.send.md`, `plugins/bb-harness/skills/bb-sdk/references/projects.md`, `plugins/bb-harness/skills/bb-sdk/references/system.md`, `plugins/bb-harness/skills/bb-sdk/references/threads.md`, `plugins/bb-harness/skills/bb-sdk/references/threads.queue.md`, `plugins/bb-harness/skills/bb-sdk/references/threads.queuedMessages.md`, `plugins/bb-harness/skills/bb-sdk/references/threads.types.md`, `plugins/bb-harness/src/generated/sdk-catalog.snapshot.json`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- 0.52 candidate: full typecheck 127/127, production build 78/78 with the service Node 26.14, fresh-data smoke start healthy with the daemon package delivered. Tests: db, domain, agent-runtime, plugin-sdk, thread-view, sdk, server-contract, account-pool, provider-claude-code and server (5,013 passed) green except known exceptions: three host-daemon command-discovery fixtures under /tmp, one plugin-install golden hash in unchanged upstream code, and the retained SQL ownership guard.

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.
- Historical qualification counts predate upstream9fc30ffb. Current exact-cohort checks are recorded in DOWNSTREAM.md and delivery evidence; clean replay alone is not behavioral or installed-state proof.
- Native SQL ownership guard remains red for 104 retained occurrences, all in retained P6R modules (the Tailnet ingress gate now uses upstream host lookups): participant-projection.ts(11), sidecar-migrate.ts(1), sidecar-schema.ts(1), sidecar-store.ts(88) and thread-facet-query.ts(3). Exact native instrument SHA256600133bc6f3f1634bde2c4189f9206399cb07775c8acdc16556b9ac279b7fa20 reports336 on old selected tree31bd31c6872bed7229844b02b14ac1da58e8ac9b. All107 target call/import/property expressions match old expressions by source path and token sequence/multiplicity, ignoring only trivia/optional trailing commas. No new outside-owner SQL query, guard exception or weakened expectation is installed; the new original-request lookup is DB-owned and query-cost-qualified.

### Retirement condition

Reevaluate every integration adjustment on the next upstream upgrade rather than porting it mechanically.

<details><summary>Selected patches (1) and source binding</summary>

- [0007-integration-and-verification.patch](patches/0007-integration-and-verification.patch)

Reviewed source digest: `78d0d256a9ceadd315e8e09d3537f297120b227f2b6a9f63233aee85793e80c8`

</details>

<a id="prompt-wording"></a>
## Maintain reviewed BB Guide wording in source

Company guide wording belongs in a focused source patch before interpolation; runtime rewriting must not touch user message bodies.

### What this delivers

- Maintain source-level delegation and return-route wording without rewriting interpolated user content.
- Omit blocking guidance from BB agent introductions and the bundled CLI skill while preserving the complete CLI guide and command help.

### Responsibility

- BB Guide owns its introduction and bundled skill; Phosphor Guide owns its separately enabled native instruction contribution. The CLI reference and execution semantics remain unchanged.

### Other affected areas

- **BB agent introduction and CLI skill guidance**
  - Why: BB agents coordinate asynchronously; full blocking-command reference belongs to deliberate CLI discovery rather than supplied agent guidance.
  - Source: `plugins/bb-guide/introduction.ts`, `plugins/bb-guide/skills/bb-cli/SKILL.md`, `plugins/bb-guide/skills/bb-cli/references/command-index.md`

### Verification references

These identify relevant checks; listing them does not assert that they passed for a deployment.

- Production instruction assembler fixture checks effective contributions, selected skill files, reload and preserved unrelated instructions. CLI guide templates and commands are unchanged.

### Known limitations

- Build and controlled tests do not substitute for deployed workflow verification.

### Retirement condition

Retire this wording patch when native guide configuration supports the same text directly.

<details><summary>Selected patches (1) and source binding</summary>

- [0008-prompt-wording.patch](patches/0008-prompt-wording.patch)

Reviewed source digest: `e75b1096a580cd0c09def93f0226e7f17dce16545e575a9280694db7f34e3ca7`

</details>
