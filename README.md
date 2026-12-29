# dsh-capability-gateway

English | [中文](README.zh.md)

One on-demand gateway for opted-in third-party skills and MCP tools in [DeepSeek Harness](https://deepseek.com).

Large tool catalogs compete for prompt space. This plugin serves selected skills and MCP tools through a single `capability` tool. Search by intent, read the schema or instructions, and invoke the capability on demand. Catalog trimming depends on the host version and tool mode.

It is a DeepSeek Harness host + client plugin. It does not proxy remote traffic, does not add a server, and does not send anything anywhere.

## What it changes

- **Managed skills** leave the model-facing skill catalog. They stay user-invocable and are loaded through `capability`.
- **Managed MCP servers** are searchable and callable on demand through the gateway. Calls use the host's permission and guard chain. In native mode, DSH `0.2.1-rc.5` supports trimming tool declarations while DSH `0.2.2-rc.1`, `0.3.0-rc.1`, and `0.4.0-rc.1` retain them.
- **PTC mode** keeps `run_code` and the `capability` SDK binding. Where the host supports SDK trimming, the gateway omits managed MCP declarations. Search or inspect tools on demand and call them through `tools.capability`. Status and inventory show when the host retains the original SDK.
- **One tool** (`capability`) searches, inspects, and invokes managed capabilities.
- **A bounded name index** is added to the system prompt so the model knows *which* capabilities exist even when lexical search would miss them. Names only — no descriptions, no schemas.
- **A local journal** records metadata about searches and calls (never query text, arguments or results), and can be exported as a weekly report.

## Missing settings after a DSH upgrade

If DSH no longer shows Built-in plugins, update the gateway to **0.8.1** or later (**0.9.0** for DSH 0.4). Reload the plugin or restart DSH, then open **能力网关 → 配置** (Capability Gateway → Configuration) directly in the Settings sidebar. Your existing profile retains the skill directories, MCP servers and aliases.

## Install

Gateway 0.9.0 accepts DSH releases and prereleases in `>=0.2.1-rc.5 <0.5.0-0`. Regression tests used the DSH `0.4.0-rc.1` runtime. Reload the plugin or restart DSH to use the update with your existing profile.

When a remote execution host is selected, its project skills take precedence over local skills with the same name. Remote-only sessions exclude local gateway skills. In sessions that can switch hosts, loaded local skills identify the host that holds their resources.

```sh
# from your DSH profile directory
pnpm add link:/path/to/dsh-capability-gateway
# Or install from npm after publication: pnpm add dsh-capability-gateway@0.9.0
# Or install a local package: pnpm add /path/to/dsh-capability-gateway-0.9.0.tgz
```

Register the bundle in `~/.dsh/profiles/<profile>/package.json` so the plugin layer is applied:

```json
{
  "dependencies": { "dsh-capability-gateway": "link:/path/to/dsh-capability-gateway" },
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base", "@deepseek-ai/dsh-web-app", "dsh-capability-gateway"
  ] } }
}
```

After installation, open **Settings → 能力网关 → 配置**. Select MCP services and skill directories, review additions/removals, then save. The host persists and reloads the config; refresh to confirm the effective scope. Hosts without a configuration editor retain existing behavior and can use native configuration management.

Alternatively, configure the scope manually:

```yaml
# ~/.dsh/profiles/<profile>/cordis.patch.yml
- id: capability-gateway
  config:
    skillRoots:
      - '~/.agents/skills'
    mcpServers:
      - my-mcp-server
```

The package default manages nothing on purpose: what to wrap is install data, not package data. An `id` patch replaces the whole `config` object, so repeat every key you need.

Reload the plugin (or restart DSH). The settings page is at **Settings → 能力网关**.

## Configuration

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | `false` makes the plugin inert and restores native exposure. |
| `skillRoots` | `[]` | Directories whose skills are served by the gateway. |
| `mcpServers` | `[]` | MCP server names whose `mcp__<server>__*` tools are managed. |
| `wrapSkills` / `wrapMcp` | `true` | Turn either half on or off. |
| `mcpKeywords` | `{}` | `{ "server": ["alias", ...] }` for MCP entries. |
| `skillKeywords` | `{}` | `{ "skill": ["alias", ...] }`. |
| `keywordPacks` | `[]` | JSON files merged in order; aliases are additive. |
| `promptHint` | `true` | Add the "capabilities are behind `capability`" pointer. |
| `promptIndex` | `true` | Add the bounded capability name index. |
| `promptIndexChars` | `2000` | Cap for the index (200–6000). |
| `maxResults` | `5` | Search candidates returned (1–10). |
| `logDir` | `$DSH_HOME/data/capability-gateway` | Journal directory. |

### Aliases

A Chinese question rarely shares a token with an English skill description, and no lexical search can guess a vocabulary it has never seen. Aliases are how that gap gets closed, and they are always data:

```yaml
skillKeywords:
  release-notes: [发布说明, 变更记录]
```

or a shareable pack, referenced from `keywordPacks`:

```json
{ "release-notes": ["发布说明", "变更记录"] }
```

Missing or broken packs do not block startup; valid packs and entries remain usable. Status, inventory and the prompt mark alias coverage as incomplete. Settings identify each affected pack by its configuration index and list invalid entry positions. Correct the file and reload the plugin. Explicit `skillKeywords` must map names to arrays of up to 50 nonempty strings, each at most 80 Unicode characters; invalid values raise `invalid_config` before normalization. A skill can also declare its own aliases in `SKILL.md` with `keywords:`, which travels with the skill.

## Settings workflows

The panel separates inventory, configuration, usage statistics and runtime records. Configure scope and try searches in Configuration, export reports from Usage statistics, and inspect individual events in Runtime records.

- **Scope selection** starts from the inventory or Configuration. Review suggested skill directories and observable MCP services before saving. Configured entries remain visible when unavailable, and managing a directory includes skills added there later. Saving updates `skillRoots` and `mcpServers` and preserves the other settings. If a newly managed capability appears in the refreshed inventory, the Search lab opens with its name ready to try.
- **Search lab** uses the viewed session and the same managed-catalog ranking as model searches. It displays the match reason and ranking score. Search trials leave tools and usage records untouched. If a query has no direct match, you can explicitly save it as a local alias for a managed skill or an eligible MCP service, then retry it. MCP service aliases help find that service's discovery entry. Alias saves require the host configuration editor.
- **Runtime records** can be opened from a skill, MCP service or tool in the inventory. The filter includes recorded targets and search candidates. Paging, filtering and review refresh activity while retaining the loaded inventory. The panel's Refresh button also reloads the inventory.
- **Effects and diagnostics** shows expected MCP declaration counts for the current inventory and presentation mode. Skills are counted separately; no token or cost savings are inferred. Call diagnostics use all retained events in the selected history scope, independent of list filters and pagination. Direct calls are observations, not automatic defects.

Concurrent configuration edits are rejected. Refresh and reload the selection before editing again. If saving disconnects or fails, confirm the effective scope before retrying. Page-based scope saving requires the host's configuration editor for this plugin entry.

## The `capability` tool

| Action | Purpose |
|---|---|
| `search` | Find candidates by goal, short keywords or a name. |
| `load` | Return a skill's instructions and base directory. |
| `describe` | Return one MCP tool's exact JSON Schema. |
| `call` | Invoke an MCP tool; arguments are validated against that schema first. |
| `status` | Whether the gateway is active and how much it manages. |
| `inventory` | Compact counts, roots, coverage and bounded anomalies. |
| `history` / `stats` | This session's recent routing metadata and window statistics. |
| `report` | Export a weekly summary as Markdown. |

Search is deliberately conservative. Unmatched queries return `not_found` with a pointer to the native path rather than a fake match, and the gateway never calls an upstream tool on its own.

Reports follow the all-session or selected-session record scope and label it explicitly. An expired selection returns an error. Model `action=report` uses the calling session. Exact-name search remains scoped. Partial Skill/MCP discovery is marked in text and structured metadata and excluded from miss counts.

## Privacy

Recorded per event: action, target name, route, outcome, error code, duration, candidate names and ranks, plugin version. Not recorded: query text, tool arguments, results, error bodies, credentials, file paths.

Everything is local. Nothing is uploaded. A report is produced only when you export it, and it contains counts and names only. Alias packs and the local retrieval snapshot are per-install data and are not part of the published package.

## Limitations

- Search is lexical, not semantic. Cross-language retrieval depends on aliases being present.
- Retrieval quality is measured on a fixed task set (`tests/retrieval.test.js`); it is not a guarantee for every phrasing.
- The journal covers the last 7 days / 10,000 events and is a sample, not an audit.
- Capability names in the prompt are bounded; very large installs will show a truncated index.

## Development

```sh
npm run check   # syntax
npm test        # unit, component, client-boot and retrieval tests
npm pack --dry-run
```

Design notes and the behaviour contract live in [docs/DESIGN.md](docs/DESIGN.md).

## License

MIT
