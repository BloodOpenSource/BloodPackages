# BloodPackages (`bpkg`)

A global package manager and package registry for [blood.lang](https://github.com/anomalyco/blood), implemented in Blood itself. `bpkg` plays the role cargo/npm/uv play for their ecosystems: it resolves dependency graphs, locks and vendors packages into Blood workspaces, publishes immutable package versions to a registry, and installs command-line packages globally with executable shims.

It ships with:

- A local, self-hosted HTTP registry server (`bpkg registry serve`) with a disk-backed package store.
- A dependency resolver with backtracking, lockfile preferences, yank handling, production/dev reachability, and registry, path, and git sources.
- A project workflow (`init`, `new`, `add`, `remove`, `install`, `update`, `outdated`, `list`, `tree`, `why`, `verify`, `publish`, `run`).
- A global install workflow (`install -g`, `update -g`, `list -g`, `uninstall -g`, `exec`) with command shims for registry and git packages.
- A BLAKE3-verified content cache and lockfile (`bloodpkg.lock`).
- JSON output for scripting (`--json`).

The implementation is a single Blood package at the repository root. It uses the official Blood packages `http`, `tls`, `zip`, and `semver`.

## Requirements

- Blood **0.0.28** (tested with this version; uses the `http`/`tls` package APIs available there).
- A C toolchain/linker supported by Blood for building `bpkg` and Blood programs.
- `git` on `PATH` when using git dependencies (`bpkg` shells out to the system `git`).
- Windows is the primary tested platform (shims are `.exe` copies of `bpkg`); POSIX paths and `chmod +x` for shims are implemented as well.

## Build and test

```sh
blood check
blood test
blood build -o dist/bpkg.exe
```

On Windows the built executable is `dist\bpkg.exe`. Add `dist` to `PATH` (or copy `bpkg.exe` somewhere on `PATH`) to invoke `bpkg` directly. The repository's own `bloodpkg.json` also defines scripts:

```sh
bpkg run check
bpkg run test
bpkg run build
```

> Note: while `bpkg registry serve` is running on Windows, the running `bpkg.exe` is locked and cannot be overwritten. Stop the server before rebuilding.

## Quick start

### 1. Start a local registry

```sh
bpkg registry serve
# BloodPackages registry listening on http://127.0.0.1:8787
#   data: ~/.bloodpkg/registry
#   admin token stored in .../admin.token
```

The server defaults to `127.0.0.1:8787` and stores data under `<home>/registry` (`~/.bloodpkg/registry` by default). Use `--data DIR`, `--host HOST` (`127.0.0.1`, `localhost`, or `0.0.0.0`), `--port PORT`, and `--token TOKEN` to configure it. The admin token is persisted in `<data>/admin.token`.

In another terminal, log in:

```sh
bpkg registry token
bpkg login --token <TOKEN>
bpkg whoami
```

`bpkg login` verifies the token against `/api/v1/users/me`, stores it in `<home>/credentials.json` for that registry, and sets the configured registry to it. The token can also be supplied with `BPKG_TOKEN` or `--token`.

### 2. Create and publish packages

```sh
bpkg new demo --lib
cd demo
bpkg publish --dry-run
bpkg publish
```

A binary package:

```sh
bpkg new greeter --bin
cd greeter
bpkg add demo
bpkg run test
bpkg publish
```

`bpkg add demo` fetches registry metadata, picks the latest non-yanked version, records `"demo": "^0.1.0"` in `bloodpkg.json`, resolves and vendors dependencies into `.bloodpkg/deps/`, rewrites `package.blood` to point at the vendored paths, creates/updates `workspace.blood`, and writes `bloodpkg.lock`.

### 3. Consume packages in a project

```sh
bpkg new app --bin
cd app
bpkg add greeter          # pulls greeter and its transitive dependency demo
bpkg verify
bpkg list
bpkg tree
bpkg why demo
blood check
blood test
```

Other project commands:

```sh
bpkg install --frozen     # exact lockfile install; fails if bloodpkg.json/lock/vendor are out of date
bpkg install --offline    # use only cache + lockfile; no network
bpkg outdated
bpkg update               # update all within bloodpkg.json constraints
bpkg update demo          # update only demo (and whatever its new version requires)
bpkg remove greeter
```

### 4. Install a command globally

```sh
bpkg install -g greeter
bpkg list -g
bpkg exec greeter          # or run the shim directly
greeter                    # after adding ~/.bloodpkg/bin to PATH
bpkg update -g
bpkg uninstall -g greeter

# Install a command directly from a git repository:
bpkg install -g git:https://github.com/owner/tool.git#main
bpkg install -g github:owner/tool@v1.0.0
```

Global installs materialize a self-contained Blood workspace under `<home>/global/packages/<name>/<version>/` (with its own `.bloodpkg/deps`, `workspace.blood`, and `bloodpkg.lock`) and copy the running `bpkg` executable to `<home>/bin/<command>.exe` (or `<command>` on POSIX). When invoked, a shim derives its home from its own executable path, loads the global state, and runs `blood run <bin-entry> -- <args...>` inside the installed package directory.

## Command reference

### Global options

These may appear before or after most commands:

| Option | Meaning |
| --- | --- |
| `--registry URL` | Registry URL (default `http://127.0.0.1:8787`) |
| `--home DIR` | Package manager home (default `~/.bloodpkg`) |
| `--token TOKEN` | Override the registry token |
| `--offline` | Do not use the network |
| `--json` | Print machine-readable JSON where supported |
| `--no-color` | Accepted for scripting/CI compatibility |
| `-h`, `--help` | Show help (`bpkg help <command>` also works) |
| `-V`, `--version` | Show the `bpkg` version |

Arguments after `exec <command>` and after `run <script>` are passed through verbatim.

### Project commands

| Command | Description |
| --- | --- |
| `init [path] [--name NAME] [--lib\|--bin]` | Create a package in the current directory or `path`. Default template is a library. |
| `new <name> [--name NAME] [--lib\|--bin]` | Create a new package directory. `<name>` must be a valid registry name (lowercase letters, digits, underscores). |
| `add [--dev] <spec>...` | Add dependencies and install. Specs: `name` (latest, recorded as `^version`), `name@range`, `path:<dir>`, a local path like `../lib`, or a git spec: `git:<url>[#ref]`, `github:owner/repo@ref`, a bare URL, or `name@git:<url>[#ref]`. Git refs may be a branch, tag, commit SHA, or omitted for remote `HEAD`. Rolls back `bloodpkg.json` if install fails. |
| `remove <name>...` | Remove dependencies from `bloodpkg.json`, reinstall, prune unused vendored packages. |
| `uninstall [-g\|--global] <name>...` | Without `-g`, alias for `remove`. With `-g`, uninstall global package(s). |
| `install [--frozen] [--offline]` | Install project dependencies from `bloodpkg.json`. `--frozen` requires `bloodpkg.lock` to match and rebuilds vendor files exactly. |
| `install -g [--force] <spec>...` | Resolve and install packages globally. Specs: registry `name[@range]`, or git specs (`git:<url>[#ref]`, `github:owner/repo@ref`, bare URL, `name@git:<url>[#ref]`). |
| `update [name]...` | Update all dependencies, or only the named locked packages, within manifest constraints. |
| `update -g [name]` | Update all (or one) globally installed packages to the latest registry version or latest git commit for branch/tag refs. |
| `outdated` | Show locked packages with newer `wanted` (resolver) or `latest` (registry) versions. |
| `list`, `ls` | List installed project dependencies; with `-g`, list globally installed packages. |
| `tree` | Print the dependency tree from `bloodpkg.json` + `bloodpkg.lock`. |
| `why <name>` | Show dependency paths from the root project to `<name>`. |
| `verify` | Verify vendor hashes, cached archive/source integrity, cached git checkout hashes, lock freshness, `package.blood`/`workspace.blood` sync, and local path drift. Exits non-zero on issues. |
| `publish [--dry-run]` | Validate, build a deterministic ZIP archive, and upload to the registry. Requires login or `--token`. |
| `run [script] [args...]` | Run a `bloodpkg.json` script in the project directory through the system shell; with no script, list scripts. |

### Registry and account commands

| Command | Description |
| --- | --- |
| `search <query> [--limit N]` | Search packages by name, description, and keywords (limit 1..100, default 20). |
| `info <name>[@version]` | Show registry metadata; uses cached metadata when `--offline`. |
| `login --token TOKEN [--registry URL]` | Verify and store a token, and set the configured registry. |
| `logout` | Remove the stored token for the current registry. |
| `whoami` | Show the authenticated user. |
| `yank <name>[@version]` | Mark a published version as yanked (defaults to current latest). |
| `unyank <name>[@version]` | Restore a yanked version. |
| `registry serve [--data DIR] [--host HOST] [--port PORT] [--token TOKEN]` | Run the local registry HTTP server. |
| `registry token [--data DIR]` | Print the admin token from `<data>/admin.token`. |
| `registry path [--data DIR]` | Print the registry data directory. |

### Utility commands

| Command | Description |
| --- | --- |
| `config [list]` | Show effective configuration, paths, and masked token. |
| `config get <key>` | Get `registry`, `offline`, `home`, or masked `token`. |
| `config set <key> <value>` | Set `registry` (validated URL) or `offline` (`true`/`false`). |
| `config path [what]` | Print `home`, `config`, `credentials`, `cache`, `global`, `bin`, or `registry` path. |
| `cache [info]` | Show cache file counts and sizes (including git mirrors/checkouts). |
| `cache list` | List cached archives with sizes. |
| `cache clean [--all\|--archives\|--src\|--meta\|--tmp\|--git]` | Clean cache directories (default: all). |
| `cache dir` | Print the cache directory. |
| `doctor` | Check config/home, registry reachability, auth, cache, global state, Blood compiler on PATH, and current project lock/vendor health. |
| `exec <command> [args...]` | Run a globally installed command. |
| `version` | Print `bpkg 1.0.0`. |
| `help [command]` | Show general or command help. |

## Configuration and environment

| Variable | Effect |
| --- | --- |
| `BPKG_HOME` | Override `<home>` (default `~/.bloodpkg`) |
| `BPKG_REGISTRY` | Override registry URL |
| `BPKG_TOKEN` | Override registry token |
| `BPKG_OFFLINE` | Truthy values enable offline mode |
| `BPKG_NO_COLOR` | Accepted; output is currently plain text |

Precedence for registry and token: CLI flags (`--registry`, `--token`) > environment > config file/credentials > defaults. Offline is enabled if any of CLI `--offline`, `BPKG_OFFLINE`, or saved `config.json` sets it.

Home layout:

```text
~/.bloodpkg/
  config.json             # schema, registry, offline
  credentials.json        # per-registry tokens
  cache/
    meta/                 # cached package metadata (hash-named JSON)
    archives/<name>/<version>/<integrity-hex>.zip
    src/<name>/<version>/<integrity-hex>/
    git/
      repos/<url-key>/              # bare mirror clone of each git URL
      checkouts/<url-key>/<commit>/ # clean source tree at a resolved commit (no .git)
    tmp/
  global/
    state.json            # installed global packages and bin ownership
    packages/<name>/<version>/   # materialized Blood workspace
  bin/<command>.exe       # global command shims
  registry/               # default local registry data dir
    admin.token
    packages/<name>/<version>/{archive.zip,metadata.json}
```

## How it works

### Dependency specs (`bloodpkg.json`)

`bloodpkg.json` is the package metadata manifest:

```json
{
  "schema": 1,
  "description": "A Blood package managed with bpkg",
  "license": "MIT",
  "dependencies": {"demo": "^0.1.0"},
  "devDependencies": {"testkit": "path:../testkit"},
  "bin": {"greeter": "greeter.main"},
  "scripts": {"test": "blood test"},
  "keywords": ["blood"],
  "files": [],
  "blood": ""
}
```

Dependency values support:

- Registry version ranges: `latest`, `*`, `1.2.3`, `^1.2.3`, `~1.2`, `>=1.0.0 <2.0.0`, hyphen ranges, `||` unions, and prerelease fallback for `latest`/`*` when no stable version exists.
- Local paths: `path:../lib` (or a local path passed to `bpkg add`).
- Git repositories: `git:<url>[#ref]` (and `git+<url>[#ref]`), `github:owner/repo@ref`, or a bare URL passed to `bpkg add` (normalized to `git:<url>[#ref]`). `#ref` can be a branch, tag, commit SHA, or omitted to use the remote `HEAD`. `bpkg add name@git:<url>#ref` lets you state the expected package name explicitly. Git packages must keep `package.blood` at the repository root, and the package name there must match the dependency name. `bpkg` clones a bare mirror into `cache/git/repos/<url-key>/`, resolves the ref to a commit SHA, and checks out a clean tree (with `.git` removed) into `cache/git/checkouts/<url-key>/<commit>/`. The lockfile records `url`, `ref`, and `commit`; normal `install` keeps the locked commit, `update` re-resolves branches/tags/`HEAD` to the newest commit, and `--offline`/`--frozen` reuse cached mirrors and checkouts. On Windows, `file:///X:/...` URLs are normalized to `file://X:/...` for Git for Windows. Path dependencies inside git packages are rejected as non-portable, and git dependencies are allowed when publishing (consumers must be able to reach the URL).

### Project integration

Blood 0.0.28 requires path dependencies to resolve to workspace members, so `bpkg` wires dependencies into the project automatically:

1. Resolved packages are copied into `<project>/.bloodpkg/deps/<name>/`.
2. The root `package.blood` is updated with managed entries `Dep { name: "x", source: .Path { path: ".bloodpkg/deps/x" } }` in `deps` (production) and `test_deps` (dev). Existing managed entries keep their raw text (including `caps`), and unmanaged native deps are preserved.
3. Each vendored package's `package.blood` is rewritten to reference its own dependencies as siblings (`../<name>`) and has `test_deps` stripped.
4. `workspace.blood` is created/updated with members `"."` and `".bloodpkg/deps/*"` (or `<project-rel>/.bloodpkg/deps/*` when inside an ancestor workspace).
5. `bloodpkg.lock` records each package's name, version, source (`registry`, `path`, or `git`), registry/path or git `url`/`ref`/`commit`, integrity, source content hash, vendor content hash, dependency names, and dev flag.

Because a package is one version per name in the graph, the resolver allows a single version per package name and backtracks across candidate versions when constraints conflict. Locked candidates are preferred during normal installs (so `install` is reproducible and keeps yanked versions that are already locked); `update` ignores preferences for the named packages (or all packages when no names are given). Yanked registry versions are skipped unless already preferred by the lock.

### Verification and integrity

- Registry archives are deterministic ZIP files built from package files, excluding `.git`, `.bloodpkg`, `.blood`, `bloodpkg.lock`, `workspace.blood`, and native binaries.
- Archive integrity is BLAKE3 (`blake3-<64 hex>`), checked on download and when reading the cache.
- `bloodpkg.lock` stores both `hash` (source tree content hash) and `vendorHash` (hash of the rewritten vendor directory).
- `bpkg verify` checks vendor hashes, cached archive/source integrity, cached git checkout hashes, lock freshness against `bloodpkg.json`, dev flags, root `package.blood` sync, workspace membership, and local path drift.
- `bpkg install --frozen` validates the lock against the manifest and rebuilds/repairs vendor directories only when they do not match the lock; it never rewrites `bloodpkg.lock`.

### Vendored dependencies: entry points and tests

Blood restricts `provide { std.sys.Host }` program mains to the root program of a workspace, and workspace members are checked together. Therefore, when a package is vendored as a project dependency, `bpkg`:

- Removes dependency test files (`*_tests.blood`, `*_spec.blood`, `tests.blood`) so dependency tests do not run in the consumer workspace and cannot reference stripped dev dependencies.
- Strips executable entry files (typically `main.blood`) and removes the `entry` field from the vendored `package.blood`, so a dependency's binary entry does not become a conflicting program in the consumer workspace.
- If stripping leaves no `.blood` source files (for example a bin-only package), writes a minimal placeholder `lib.blood` with a namespace constant so the workspace member still compiles.

Packages intended for use as libraries should keep reusable APIs in library files such as `lib.blood`, not only in `main.blood`. To install and run a package's command, install it globally (`bpkg install -g <name>`), where it is the workspace root and keeps its entry point.

### Registry API

The server exposes an HTTP/1.1 JSON API under `/api/v1`:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/v1/health` | Health check |
| `GET` | `/api/v1/packages?q=...&limit=...&offset=...` | Search |
| `GET` | `/api/v1/packages/{name}` | Package metadata (all versions, latest) |
| `GET` | `/api/v1/packages/{name}/{version}` | Version metadata |
| `GET` | `/api/v1/packages/{name}/{version}/download` | Download ZIP archive |
| `PUT` | `/api/v1/packages/{name}/{version}` | Publish version (Bearer token) |
| `POST` | `/api/v1/packages/{name}/{version}/yank` | Yank version (Bearer token) |
| `DELETE` | `/api/v1/packages/{name}/{version}/yank` | Unyank version (Bearer token) |
| `GET` | `/api/v1/users/me` | Authenticated user (Bearer token) |

Publish uploads `{"archive": "<base64 zip>"}`; the server extracts and validates the archive (package name/version match, manifest validity, no path dependencies, valid bin names, no reserved commands), derives metadata (including git dependencies), rejects duplicate versions, and stores the archive and metadata immutably. Authentication is a single admin bearer token stored in `<data>/admin.token`.

### Global installs and shims

`bpkg install -g <spec>` resolves the package graph (production dependencies only), materializes the package as a standalone workspace under `<home>/global/packages/<name>/<version>/`, records it in `<home>/global/state.json`, and writes one shim per effective bin command into `<home>/bin/`. Specs can be registry `name[@range]` or git specs (`git:<url>[#ref]`, `github:owner/repo@ref`, a bare URL, or `name@git:<url>[#ref]`); git global installs resolve transitive dependencies too and record `source`, `url`, `ref`, and `commit` in the global state. `bpkg update -g` re-resolves registry packages to the latest version and git packages to the latest commit for their branch, tag, or `HEAD` ref (pinned commit SHAs stay pinned); `--offline` uses cached git mirrors and checkouts. Bin commands must be valid Blood bin names, must not be reserved (`bpkg`, `bloodpkg`, `blood`, `bdev`), and must not conflict with another globally installed package. Reinstalling or updating removes the old version directory and obsolete shims after the new state is saved.

A shim is a copy of the `bpkg` executable. On startup, `bpkg` checks `argv[0]`: if it is not `bpkg`/`bloodpkg`, it treats the basename as a global command, derives `<home>` from the running executable's path when possible (so custom `--home` installs work), and executes the owning package's bin entry with `blood run <entry> -- <args...>`.

## Limitations and notes

- **Git dependencies** require the system `git` executable on `PATH`. The package must live at the repository root (there is no subdirectory/monorepo package selection), and `#ref` is a single branch, tag, or commit (not a complex revspec). Git mirrors and checkouts are cached under `<home>/cache/git`; use `bpkg cache clean --git` (or `--all`) to remove them. A published package with a git dependency is only installable by consumers that can reach its URL, so prefer a stable public `https://` URL for published packages; local `file://` URLs are useful for local tests. Cached git repositories are refreshed with `git remote update --prune` on online operations and are never force-cleaned automatically.
- **Bin-only packages as project dependencies** act as empty library stubs after entry stripping; install them globally to run their commands.
- **Single version per package name**: the resolver intentionally rejects graphs requiring two versions of the same package rather than duplicating packages.
- **Dev dependencies** of dependencies are not installed; only the root project's `devDependencies` are included (and marked `dev` when not production-reachable). Registry publishing rejects path dependencies in both `dependencies` and `devDependencies`; git dependencies are allowed.
- **Registry authentication** is a single admin token; there is no multi-user account system, ownership model, or revocation UI beyond rotating `--token`/`admin.token`.
- **TLS/crypto warning**: Blood's cryptography and TLS packages are pre-alpha and unaudited. The default local registry uses plain HTTP on loopback; avoid exposing an unauthenticated registry on untrusted networks.
- **No package signing**: integrity is BLAKE3 content hashing plus the registry's stored metadata; there is no separate signing/trust chain.
- **Shims**: on Windows they are `<command>.exe` copies of `bpkg`; on POSIX `chmod +x` is attempted. Add `<home>/bin` to `PATH` to invoke commands by name.
- **Scripts** run through the system shell in the project directory; `--json` does not capture script output.
- **Cache** is content-addressed by package name/version/integrity; `bpkg cache clean` removes archives/sources/metadata/temp/git mirrors and checkouts as selected.

## Repository layout

```text
core.blood             errors, string/path/name helpers, FS wrappers, BLAKE3, JSON helpers, output
versions.blood         semver constraint parsing/matching (wraps official semver package)
archive.blood          deterministic ZIP creation, safe extraction, glob matching
manifest.blood         bloodpkg.json model, dependency specs, package.blood/workspace.blood rewriting
lockfile.blood         bloodpkg.lock model, JSON serialization, comparison
registry_model.blood   registry metadata/search JSON models
registry_client.blood  HTTP client, URL helpers, metadata cache, publish/download/yank
git.blood              git CLI wrapper, mirror/checkout cache, ref and commit resolution
registry_server.blood  registry HTTP app, storage, auth, serve entry point
resolver.blood         requirement/candidate model, backtracking resolver, dev reachability
store.blood            cache download/extract, vendoring, workspace/root helpers, verification helpers
project.blood          project install/update/add/remove/verify/outdated/list/tree/why
global.blood           global state, materialization, shims, exec, shim dispatch
config.blood           config/credentials loading and saving, home layout helpers
scaffold.blood         init/new templates
commands.blood         command implementations and human/JSON output
cli.blood              CLI argument/global flag parser
help.blood             help text
main.blood             entry point, shim dispatch, service wiring, registry serve branch
*_tests.blood          unit and in-process tests (34 tests total)
```

## License

MIT. See [LICENSE](LICENSE).
