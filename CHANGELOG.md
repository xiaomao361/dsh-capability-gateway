# Changelog

## 0.9.0 — 2026-12-29

- Accept DSH 0.4 releases and prereleases in the engine and optional tools peer ranges. Keep support from DSH `0.2.1-rc.5` and recheck compatibility before 0.5.
- Follow the session's execution host for skill discovery. Respect remote project overrides, omit local skills in remote-only sessions and keep remote directories out of local configuration choices.
- Point tool messages to the current Settings sidebar. Verify native and PTC calls, settings registration and configuration handling against DSH `0.4.0-rc.1`.

## 0.8.1 — 2026-12-21

- Register Capability Gateway directly in the Settings sidebar through `settings.section`. This restores access after DSH removed `settings.plugins.tab`. Existing profile settings carry over without migration.
- Cover registration, unload and reload with the retired slot absent. Verify against the DSH `0.3.0-rc.4` runtime.

## 0.8.0 — 2026-12-14

- Support DSH 0.3 releases and prereleases while retaining support for 0.2 from `0.2.1-rc.5`. Recheck compatibility before enabling DSH 0.4.
- Use the DSH 0.3 native and PTC registries for scoped discovery and calls. Preserve step admission, guards and parent call tracking. Keep native declarations and trim managed entries from the TypeScript PTC SDK.
- Resolve the host pipeline for linked development plugins and recognize the owning Cordis context when editing the gateway's configuration.

## 0.7.1 — 2026-11-27

- Preserve MCP discovery and inventory grouping for configured server names with underscores at the namespace boundary.

## 0.7.0 — 2026-11-27

- Guide first-time setup from the capability inventory to scope selection. After saving, refresh the inventory and prefill a search with a newly observed managed capability when one is available.
- Let users add a local alias from an unmatched search trial and retry the query. Skill aliases apply to the selected skill. MCP aliases apply to a managed service with a discovery tool. Saves use the host configuration editor and reject stale revisions.
- Open filtered runtime records from a skill, MCP service or MCP tool in the inventory. Add diagnostics and links back to the relevant settings. Log filtering, paging and review refresh activity without rescanning the inventory.
- Share concurrent skill scans, bound file-reading concurrency, and debounce filesystem invalidation. Reuse term matches during ranking and compiled schemas during argument validation. Aggregate journal statistics in one pass with the existing metric definitions.

## 0.6.1 — 2026-11-09

- Allow DSH 0.2 releases and prereleases starting at `0.2.1-rc.5`. Select the host API at runtime and preserve the caller's step admission and guards on scoped executors.
- Keep managed MCP declarations out of the PTC SDK when the host renderer is available. DSH `0.2.2-rc.1` retains native tool declarations in native mode. Inventory and status show the effective presentation.

## 0.6.0 — 2026-11-03

- Declare DSH `0.2.1-rc.5` as the verified host version.

- Separate capability inventory, configuration, usage statistics and runtime records. Let the host settings pane scroll the paginated lists.

- Keep MCP routing advice out of skill-only alias matches. Persist normalized, deduplicated scope values and verify the edit revision against the effective config supplied under the host lock.

- Select managed MCP services and skill directories from settings, preview additions/removals, and persist through the host configuration editor. Preserve other settings and unavailable configured entries; reject stale revisions and keep package defaults unchanged.
- Add a session-scoped search lab using the model search ranking, with exact-name, alias, lexical and routing-entry explanations. Trials never dispatch tools or journal user queries.
- Show expected MCP declaration counts separately from managed skill counts, plus actionable discovery, PTC, storage and routing diagnostics. Aggregate error categories over the full selected history window, independently of list filters.
- Extend Host/Client strict Remote codecs additively with `configure` and `probe`; retain existing tool actions, configuration keys and JSONL/report versions.

## 0.5.0

- Match exact capability names before lexical stop-word filtering; fix the retrieval gate to measure the first five results and reject a rank-six target.
- Isolate Skill and MCP discovery failures in search/status. Partial searches expose structured completeness metadata and an allowlisted journal flag, and are not counted as misses or complete routing fallbacks.
- Export the displayed report session scope, reject missing or expired selections, and label the scope in both report formats. Model reports use the calling session. Show optional native session titles in settings without journaling them.
- Build the skill name index from the calling scope's actual gateway winners at prompt assembly; mark discovery failures as incomplete while retaining the scoped MCP index.
- Reject invalid explicit skill aliases and management scope configuration before normalization. Keep valid entries from optional alias packs, and expose bounded, text-free diagnostics for missing, unreadable or invalid packs in status, inventory and settings.
- Omit managed MCP declarations from the PTC SDK prompt using the host renderer, while preserving native execution bindings, scoped permissions and guards. Unsupported presentation APIs explicitly retain the original SDK.
- Fix repeated prompt assembly accumulating stale MCP names in the shared name index when no skill cache is populated.
- Keep a coded error's own prefix instead of re-wrapping it as `execution_failed`, so an uncoded discovery failure reports `native_error` in both the message and the journal.
- Freeze the report test clock instead of relying on the date the suite happens to run.

## 0.4.0

- Add a bounded capability name index to the system prompt (`promptIndex`, `promptIndexChars`) so the model knows which managed capabilities exist without lexical search.
- Add shareable alias packs (`keywordPacks`); aliases from packs, the local pack and inline config are merged instead of replacing each other.
- Split the retrieval test suite: a generic synthetic catalog runs in CI, a real install snapshot is evaluated from `local/` when present.
- Package defaults no longer name any install-specific skill root or MCP server; the profile patch supplies them.

## 0.3.2

- Move install scope out of the package patch; `cordis.patch.yml` now ships empty `skillRoots` and `mcpServers`.
- Add distribution guards: shipped code must not name a vendor, server or private skill, and the package must not carry per-install data.

## 0.3.1

- Rework search: generic task words are no longer signal, an unknown word no longer vetoes the query, coverage is measured over indexed terms, Chinese text gets 2–4 character n-gram expansion, and plurals fall back to their stem.
- Add skill aliases via `SKILL.md` `keywords:`, `skillKeywords` config and a local alias pack.
- Retrieval quality is now measured by a fixed task set instead of ad-hoc checks.

## 0.3.0

- Stamp every journaled event with the running plugin version.
- Add `capability action=report` and “Export report / JSON” in the settings page: a weekly summary built from allowlisted metadata only.

## 0.2.9

- Call success rate now uses dispatched calls as the denominator; argument validation and availability errors no longer count as MCP failures.
- A search that returned no candidates no longer links later calls into the adoption metric.
- A query without a query string lists names instead of reporting a match.

## 0.2.8

- Paginated inventory and call records, with real Host-side pagination and stable anchors.
- Restructured both settings views: overview counts, primary/secondary metrics, per-service tool pagination, theme-aware styling.

## 0.2.7

- Reject unknown identifiers instead of letting a generic word hide them; add coverage and anchor checks.

## 0.2.6

- Limit the speculative routing fallback to short keyword queries.

## 0.2.5

- Add a routing-entry fallback for aggregated MCP servers whose downstream catalog is not visible.

## 0.2.4

- Bounded candidate summaries, word-boundary ranking, pre-dispatch schema validation, compact inventory, type filters.

## 0.2.3

- Replace the inventory table with compact expandable lists.

## 0.2.2

- Reorganise both settings views; separate metrics from the record list.

## 0.2.1

- Use strict Remote codecs for snapshot/review; fixes a web boot failure.

## 0.2.0

- Initial settings page: capability inventory and routing observations.
