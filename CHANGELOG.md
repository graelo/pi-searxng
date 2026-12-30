# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-31

### Added
- Add `schema.json` for editor completion and validation of extension
  configuration.

### Changed
- **Breaking: configuration location** — updated `@graelo/pi-ext-config` to
  `^0.3.0`. Configuration now lives under `<repo-root>/.pi/extension-config/`
  (project) and `<agent-dir>/extension-config/` (global), with nested or flat
  JSON/JSONC filenames. Legacy `extensions/` config files are no longer read;
  move existing configuration to a new location.
- Refresh development dependencies: `@earendil-works/pi-coding-agent` and
  `@earendil-works/pi-tui` to `^1.12.0`, `@types/node` to `^24.19.5`, `tsx` to
  `^4.23.18`, and `typebox` to `^1.4.13`.

## [1.6.0] - 2026-10-15

### Added
- **Engine selection** — the `web_search` tool accepts an optional `engines` array of
  SearXNG engine **names** (not shortcuts), restricting the search to those engines.
  The list of available engines is configured via the new `engines` key in the config
  file: it is advertised in the tool schema description and used to validate requests.
  Unknown names produce a warning (searching the valid subset) or an error (when none
  are valid, no search runs) — SearXNG silently ignores unknown names and would
  otherwise search every engine while the model believes it restricted the search.
  Without the config key, requested engines are passed through unvalidated. The key
  never restricts searches by itself.

## [1.5.0] - 2026-10-07

### Fixed
- **Empty results are no longer cached** — a transient SearXNG failure (upstream
  engines rate-limited or blocked) used to be cached as fresh for the full freshness
  TTL (15 min by default), making the same query return "No results found." long
  after the engines recovered. Empty responses now always trigger a new search on
  the next call.

### Added
- **Unresponsive engines are reported** — when SearXNG returns an empty result
  list and reports unresponsive engines, the response includes a note naming
  them, so transient upstream failures are distinguishable from genuine no-matches.
- **Answers and infoboxes** — searches that produce direct answers or infoboxes
  but no web results now return those instead of a bare "No results found."

## [1.4.1] - 2026-10-07

### Changed
- **Dev dependencies target Pi 1.x** — `@earendil-works/pi-coding-agent`
  is now an explicit devDependency (`^1.0.4`) so `tsc` type-checks against the
  current Pi extension API instead of relying on npm peer auto-install resolving
  to whatever version the lockfile happened to pin; `@earendil-works/pi-tui` and
  `typebox` devDependency ranges were raised to `^1.0.4` and `^1.3.27` to match
  what Pi 1.x provides. Peer dependencies remain `"*"` as recommended by the
  Pi package docs

## [1.4.0] - 2026-10-01

### Changed
- **Peer dependencies** — `typebox` and `@earendil-works/pi-tui` are now declared
  as `peerDependencies`, making it explicit that they are provided by the Pi agent
  host rather than installed as direct dependencies

## [1.3.0] - 2026-08-11

### Removed
- **`get_search_results` tool** — the synchronous `web_search` tool already returns
  complete results, so the public cache lookup tool was redundant
- **Public search IDs** — cache keys remain internal to the extension

## [1.2.0] - 2026-08-09

### Changed
- **Trust-aware config resolution** — project-local configuration is considered only
  for trusted Pi projects (`ctx.isProjectTrusted()`); global configuration remains
  available for every session. Configuration loading is deferred until `session_start`
  so project files are never read before a session context exists.
- **Shared config dependency** — updated `@graelo/pi-ext-config` to `^0.2.0`.

### Added
- **Repo-local config tier** — `config.json` is now also read from
  `<repo-root>/.pi/extensions/pi-searxng/config.json`, where the repo root
  is found by walking up from the current directory to the nearest `.git`.
  This project-local config takes precedence over the global
  `~/.pi/agent/extensions/pi-searxng/config.json`: the first location that
  exists is the only one read, so a project-local file replaces the global
  one rather than layering over it

## [1.0.2] - 2026-05-23

### Added
- **`engines` field** — enforces Node.js >=18 at install time

### Fixed
- **Double body read in `search()`** — `res.json()` consumes the response
  stream internally; calling `res.text()` in the catch block then threw
  "Body is unusable". Fixed by reading the body once with `res.text()` and
  parsing with `JSON.parse()` manually
- **Config loaded on every search** — `loadConfig()` was called inside
  `search()` on each invocation in addition to the module-level call in
  `index.ts`. Fixed by passing the already-loaded `Config` object as a
  parameter to `search()`
- **Missing config log level** — absence of `config.json` logged as
  `console.warn`; downgraded to `console.info` since using defaults is
  the normal case

### Changed
- **`limit` included in cache key** — cache ID is now an MD5 hash of
  `query|limit` when a limit is provided, so the same query with different
  limits gets independent cache entries
- **`limit` parameter sanitized** — non-integer or sub-1 values are
  rounded up to the nearest integer; a note is included in the response
  when the value was adjusted
- **Removed 50-result hard cap** — results are now only capped by
  `maxResults` from config and SearXNG's own limits

## [1.0.1] - 2026-05-22

### Changed
- **Restructured for npm publishing** — source moved to `src/`, compiled output to `dist/`
- **Removed legacy root TypeScript files** — clean project layout

### Added
- **Deterministic cache IDs** — MD5 hash of query enables cache deduplication and `get_search_results` lookups
- **Configurable safesearch** — `"off"`, `"moderate"`, `"strict"` mapped to SearXNG's `0/1/2`
- **Cache with TTL and LRU eviction** — freshness TTL (15 min), access TTL (24h), max 200 entries
- **Configurable cache settings** — `cacheFreshnessMs`, `cacheTtlMs`, `cacheMaxSize` in config
- **Cache config fields** — all cache parameters tunable via `config.json`

### Fixed
- **Error handling** — malformed JSON and non-OK responses now produce descriptive errors with URL and body
- **Config validation** — field type checks with `console.warn` on invalid values, `console.error` on corrupt JSON
- **Config path** — robust `resolveHomeDir()` with `PI_CODING_AGENT_DIR`, `HOME`, `homedir()` fallbacks
- **URL field mapping** — fallback to `url_normalized` when `r.url` is missing
- **Consistent response shape** — `details` field present in both success and error paths for both tools
- **Cache eviction** — LRU ordering instead of FIFO for correct least-recently-used behavior
- **Publish config** — `files` restricted to `dist/`, `pi.extensions` points to compiled JS

### Removed
- **`fetch_content` tool** — out of scope for this SearXNG-only search plugin
- **GitHub repo cloning** — no longer attempts to clone repositories from search results

### Chores
- Added `package-lock.json` to `.gitignore`
- Corrected authorship and repository URL
- Normalized `repository.url` to `git+https` format

## [1.0.0] - 2026-05-20

### Added
- Initial fork of [jcha0713/pi-searxng](https://github.com/jcha0713/pi-searxng)
- `web_search` tool — search the web via SearXNG
- `get_search_results` tool — retrieve cached search results by ID
- Basic in-memory search cache
