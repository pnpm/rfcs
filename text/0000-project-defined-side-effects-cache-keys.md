# Project-defined side-effects cache keys

## Summary

A project can tell pnpm what its dependency builds are built for:

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key: <digest of the build inputs>
  host:
    node: false
```

pnpm hashes `key` and appends it to the side-effects cache key. `host.node: false` leaves the Node.js major out of the key's host part, `<platform>;<arch>;node<major>`, for a project whose builds target another runtime. pnpm doesn't interpret `key`. Builds made for different targets then get their own cache entries and global virtual store slots in one store. A project whose builds target something other than the Node.js that runs pnpm can then keep the cache on. So can a project whose toolchain is pinned outside pnpm, as a Nix shell pins it. With neither field set, no key changes. Both fields are pnpm v12 only.

The requirements follow the maintainer's reply in [discussion 16039](https://github.com/orgs/pnpm/discussions/16039#discussioncomment-19592074). That reply proposed an `engine` string that replaces the whole host part. [An `engine` string](#an-engine-string) says why this RFC has `host.node` in its place.

## Motivation

### The key names the host

pnpm stores a dependency's build under this key:

```text
<platform>;<arch>;node<major>;format=2[;deps=<hash>][;patch=<hash>]
```

The host part describes the machine and the Node.js that run the install. A build script can target something else, and then two different builds get the same key. [RFC 0007](./0007-shared-side-effects-cache.md#the-build-input-problem) describes the general case: the key isn't a function of everything a build depends on. For a project that knows its targets, the gap has a concrete cost.

VS Code has three install roots whose native modules are built for different runtimes. The root workspace targets Electron, `remote` targets the server's Node.js, and `build` targets the Node.js that runs the install. The `updateConfig` hook of each root passes the target to install scripts through `extraEnv` (`npm_config_runtime`, `npm_config_target`, `npm_config_disturl`, `npm_config_arch`), which is how node-gyp and prebuild-install learn what to build for. All three roots compute the same key. With pnpm 12.16.0, one store and the cache on, `remote` ran no install scripts and got the root's Electron build of `node-pty` byte for byte, under `darwin;arm64;node24;format=2;deps=<hash>`. Its `config.gypi` says `runtime: electron`.

So all three roots set `sideEffectsCache: false`, and every fresh checkout compiles the same native modules again. Any project that sets `npm_config_runtime=electron`, as [Electron's documentation](https://www.electronjs.org/docs/latest/tutorial/using-native-node-modules#using-npm) suggests for npm-style installs, has the same problem.

### What the cache would save

As a workaround, each root's `updateConfig` hook returned a store directory per target, for example `<store dir>/electron-43.8.6-arm64`, with the cache on. On macOS arm64, the median install in a fresh worktree went from about 46 seconds to about 9 seconds once that target's store had been warmed by one install.

The workaround doesn't hold up:

- The hook has to seed each new store (link `files`, copy `index.db` without the side-effects rows), or pnpm downloads every package again.
- `pnpm store prune` doesn't run the hook and only prunes the default store.
- A new Electron or Node.js version leaves the old store behind.
- `--store-dir` on the command line wins over the hook's `storeDir` but not over its `sideEffectsCache`, so the hook has to detect that case and turn itself off.

### Only the project knows its build inputs

The runtime is not the only input. VS Code's Linux CI sets `CC`, `CXX`, `CFLAGS`, `CXXFLAGS` and `LDFLAGS` per target: sysroot compilers, libc++ and LTO flags for the Electron root, and other sysroot compilers for the server root. Other projects use toolchains pnpm can't anticipate. The values hold absolute paths of the workspace and the sysroot, so one toolchain gives different values on two machines. A new compiler or sysroot at the same path changes the build without changing any variable.

pnpm can't pick these inputs or normalize them. The project can, at install time, from whatever its builds depend on.

### A toolchain pinned by Nix

A Nix development shell pins the compiler and the C library a project builds with. A commit that moves the shell to another nixpkgs revision can change both. A native module built in the shell records the store paths of those libraries in its run path. Nix users asked for builds made against the pinned libraries in [pnpm/pnpm#13639](https://github.com/pnpm/pnpm/pull/13639#issuecomment-7257119824).

The key sees none of this. Two projects in two shells shared one store with the cache on, under pnpm 12.24.0. Both shells set `npm_config_build_from_source=true`, so `better-sqlite3` 11.8.1 compiles:

| Shell | Toolchain | `pnpm install` |
|---|---|---|
| First | GCC 16.2.0, glibc 2.44, Node.js 22.23.3 | Ran the build, in 31 seconds. |
| Second | GCC 14.2.1, glibc 2.40, Node.js 22.11.0 | Ran no install script, in 60 ms. Its `better_sqlite3.node` is the first shell's file, byte for byte. |

Both installs compute `linux;x64;node22;format=2;deps=<hash>`. In the second project:

- The file's run path names the first shell's glibc 2.44 and GCC 16.2.0 libraries, so the project doesn't run what its shell pins.
- Node.js fails to load it: ``version `GLIBC_2.44' not found``, raised against the second shell's glibc 2.40.
- Nix doesn't know that pnpm's store refers to those libraries. A garbage collection run from the second shell deleted both.

With the shells in the other order the module loads, and only the run path shows that it came from the other toolchain.

Such a project can list every native package in `sideEffectsCache.exclude`, which builds them again in every project, or turn the cache off.

The build inputs are easy to name here. The shell sets `NIX_CC` to the store path of its compiler wrapper, `/nix/store/<hash>-gcc-wrapper-16.2.0` in the first shell. One toolchain has the same store path on every machine, and a changed toolchain has another one. [Setting `key` from a Nix shell](#setting-key-from-a-nix-shell) shows the configuration.

## Detailed Explanation

### The settings

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key: <digest of the build inputs> # appended as ;key=<hash>
  host:
    node: false                     # leaves node<major> out of the key
```

| Field | Effect on the key | Cost of a wrong value |
|---|---|---|
| `key` | Appends `;key=<hash>`. pnpm hashes the value, so paths in it never reach the store index or a server. | Never merges builds that today's keys keep apart. A key that misses a build input keeps builds that differ in it under one entry, as today, so pnpm can restore the wrong one. An input the build doesn't use costs extra builds. |
| `host.node` | `false` leaves `node<major>` out of the host part. The default is `true`. | Can merge builds made for two Node.js majors. It can't merge builds for two platforms or architectures, which pnpm keeps detecting. |

- pnpm doesn't interpret `key`.
- A project that sets `host.node: false` names the runtime its builds target in `key`, as the hook below does. Without that, builds made under two Node.js majors share an entry. That is right only when every native module of the project is built against an interface that is stable across them, such as Node-API. The docs must say so.
- `host` is a map so that other host values can be added. This RFC adds none. See [Dropping the platform or the architecture](#dropping-the-platform-or-the-architecture).
- Both fields come from the same sources as `sideEffectsCache.exclude`: `pnpm-workspace.yaml`, the environment, and the result of an `updateConfig` hook.
- `key` is a string and `host.node` is a boolean. Each can later take a map of package patterns, the patterns `exclude` uses, in place of the one value. The first implementation accepts the one value only. A map fails with an error that says the per-package form isn't supported yet. See [What this RFC does not do](#what-this-rfc-does-not-do).

### Setting the values from `updateConfig`

The hook of each install root computes the values at install time. pnpm v12 reads a hook's result with the same settings reader as `pnpm-workspace.yaml`, so it applies a `sideEffectsCache` object a hook returns, and no new hook is needed. The discussion confirmed this with `exclude` on pnpm 12.16.0. No pnpm test covers it yet, and [Implementation](#implementation) adds one for `key`.

```js title=".pnpmfile.mjs"
import { createHash } from 'node:crypto'

const buildInputs = [
  'npm_config_runtime', 'npm_config_target', 'npm_config_arch', 'npm_config_disturl',
  'CC', 'CXX', 'CFLAGS', 'CXXFLAGS', 'LDFLAGS',
]

export const hooks = {
  updateConfig: config => {
    const env = { ...process.env, ...config.extraEnv }
    const key = createHash('sha256')
      .update(JSON.stringify(buildInputs.map(name => [name, env[name] ?? null])))
      .digest('hex')
    return { ...config, sideEffectsCache: { ...config.sideEffectsCache, key } }
  },
}
```

The hook of a root that targets Electron also returns `host: { node: false }`. `npm_config_runtime` and `npm_config_target` are in its `key`, so the target stays named.

A real hook removes machine-specific paths from the values first. It also has to cover the inputs no variable names. Examples are a compiler's `--version` output, a checksum of the sysroot, and a checksum of the headers if their download URL can serve new ones. A new compiler at the same path otherwise keeps the key, and pnpm restores the old compiler's build. Unresolved question 1 covers what this example does when the cache is off.

### Setting `key` from a Nix shell

A Nix shell needs no pnpmfile. `PNPM_CONFIG_SIDE_EFFECTS_CACHE` takes the object as JSON, and the shell exports it:

```nix title="flake.nix"
devShells.default = pkgs.mkShell {
  packages = [ pkgs.nodejs pkgs.pnpm ];
  shellHook = ''
    export PNPM_CONFIG_SIDE_EFFECTS_CACHE="{\"key\":\"$NIX_CC\"}"
  '';
};
```

- `NIX_CC` covers the compiler, the C library and the linker, which the wrapper depends on. A project whose native modules link other libraries of the shell adds the variables that name them, such as `NIX_LDFLAGS`.
- The value needs no normalizing, because a store path doesn't depend on the machine or the workspace.
- The shell leaves `host.node` alone. Its builds target the shell's Node.js, whose major stays in the key.
- Each toolchain gets its own cache entries and, under the global virtual store, its own slots. After a checkout that changes the shell, `pnpm install` restores the build made with that commit's toolchain, or builds it once.
- pnpm restores a build only in a shell with the wrapper that built it. The libraries in the build's run path are in that wrapper's closure, so they are present whenever pnpm restores it.
- An object from the environment is applied like a hook's result. The `exclude` and `remote` that `pnpm-workspace.yaml` declares stay, and unresolved question 1 covers `read` and `write`.

### The local cache key

```text
<platform>;<arch>[;node<major>];format=2[;deps=<hash>][;patch=<hash>][;key=<hash>]
```

- `;node<major>` is absent only when `host.node` is `false`. Otherwise pnpm resolves it as it does today: the root project's `node@runtime:` pin, then `nodeVersion`, then `node --version`.
- `;key=<hash>` is present only when `key` is set.
- pnpm keeps owning the platform, the architecture, `format`, `deps` and `patch`.
- With `host.node: false`, pnpm can key a build without detecting Node.js.
- Every path that computes the host part uses this one result, including the frozen-lockfile install, the deferred host probe and the remote restore. [Implementation](#implementation) lists them.

### The global virtual store

- A package in the build-required set hashes the host part, without the Node.js major when `host.node` is `false`, and a `key` field into its slot. The set holds every package that builds and every package that depends on one, which is the rule the host part follows today. Dependents are in it because their slot links to the built package's slot.
- Every other slot hashes as today. Packages that need no build keep sharing slots across targets.
- The layout cache that saves computed slot paths between installs includes `key` in its fingerprint, as it includes the host part. Otherwise an install with a new `key` reuses the slot paths computed for the old one.

### The remote tier

- The remote input key, `dependency-side-effects:v1:deps=<hash>[;patch=<hash>]`, leaves the host part out on purpose. [RFC 0007](./0007-shared-side-effects-cache.md#compatibility-tags-are-not-the-lookup-key) matches the platform through compatibility tags instead. When `key` is set, pnpm appends `;key=<hash>`. An artifact built for one target is then never restored for another.
- A compatibility tag carries the Node.js major, as in `pnpm:v1:linux-x64-node22-glibc2.44`, and a consumer matches on it. With `host.node: false`, pnpm publishes and presents a form without that dimension, `pnpm:v1:linux-x64-glibc2.44`, and likewise for the macOS and Windows forms. An artifact published in one form never matches a consumer that presents the other.
- The forms without the Node.js dimension are an addition to the v1 vocabulary, which pnpm and pnpr share. pnpr needs a release that accepts them. Unresolved question 8 covers a pnpr that predates it.
- The rest of the platform check at restore time still runs against the host.
- A restored artifact goes into the local cache under the key from [The local cache key](#the-local-cache-key), configured values included. Under the host key, a root that sets neither field would find it.

### Commands

Every command that computes a cache key or a slot path sees the same `updateConfig` result as `pnpm install`.

- `pnpm rebuild` already runs the hooks.
- `pnpm store status` doesn't, so it would look for the wrong slots. A hook-set `sideEffectsCache.exclude` has the same gap today, so the fix ships on its own, as a bug fix to a released setting.
- An optimistic repeat install records both fields, as it records `exclude`. A changed value forces a full install, which [Changing a value](#changing-a-value) describes.
- pnpm's download of itself keeps the full host part. Unresolved question 6 covers `pnpm dlx`.

### Changing a value

When `host.node` or `key` differs from the value recorded for the installed `node_modules`, pnpm doesn't take the up-to-date shortcut, as with a changed `allowBuilds` decision. The old target's build must not stay linked.

- Under the global virtual store, built packages and their dependents move to new slots.
- Without the global virtual store, a package's directory doesn't depend on the key, so the new key alone changes nothing on disk. pnpm imports every package that builds again, then restores its build from the cache under the new key or runs its build script. Dependents keep their links, which point to the same directories.

### Unset fields

With neither field set, every cache key, slot path and remote input key is byte-identical to today. Existing stores keep working.

### Older pnpm versions

pnpm v11 gets bug fixes only and doesn't read either field. A v11 install of a project that sets them behaves as if they were unset, with today's host keys and today's mix-ups between targets. A project that relies on the fields should require pnpm v12, for example through `packageManager`.

### Trust

A cloned repository controls `pnpm-workspace.yaml` and its pnpmfile, so it controls both values. The values only select cache entries and grant no trust. The signing material for the remote tier stays in global config, and the signature and platform checks still run on restore. Any project on the machine can already write builds under the host key, and neither field changes that.

### What this RFC does not do

- The map form. It needs each package's `host.node` and `key` folded into the `deps=` graph hash, which covers a dependency's id but not its values.
- Dropping the platform or the architecture from the key. See [Dropping the platform or the architecture](#dropping-the-platform-or-the-architecture).
- A package-declared field. It can later provide a per-package default for projects that configure nothing.
- Hashing node-gyp's `npm_config_*` variables by default. See [Rationale and Alternatives](#hashing-node-gyps-variables-by-default).
- The other ideas in the discussion's opening post: a message when pnpm restores a build from the cache, and a flag that forces rebuilds.

## Rationale and Alternatives

### `key` alone

The first proposal in the discussion had only `key`. The host values aren't only incomplete, one of them can be wrong. In the VS Code setup, `node24` names the Node.js that runs the install, but the build targets Electron or the server's runtime. With `key` alone, one Electron build made under two host Node.js versions lands under two keys. `host.node: false` takes that value out. The cost is that a wrong `host.node` can merge builds that today's keys keep apart, which `key` never does.

### An `engine` string

The maintainer's reply proposed `engine`, a string that replaces the whole host part and is used as written:

```yaml
sideEffectsCache:
  engine: darwin;arm64;electron43
```

- The value names the platform and the architecture, so one written in `pnpm-workspace.yaml` is wrong on every other kind of machine. A project needs a hook that builds the two values pnpm already detects.
- A value that leaves them out merges builds for two platforms wherever they share a store, such as a store mounted into a container.
- Naming the target is what `key` already does. What `engine` adds to `key` is removing the host's Node.js major, and `host.node: false` does only that.

With `engine`, the store index shows a readable target. With `host.node` and `key` it shows `key=<hash>`.

### `key` in place of the host part

`key` could replace the host part where this RFC adds to it. That needs one field and no `host`.

Every project that sets `key` would then add the platform, the architecture and the Node.js major itself. The export in [Setting `key` from a Nix shell](#setting-key-from-a-nix-shell) names only the compiler, so two shells with one compiler and two Node.js majors would share a build. A hook would have to repeat the order in which pnpm resolves the Node.js version. A value the project forgets restores a wrong build. A build input the project forgets in an additive `key` behaves as today.

### Dropping the platform or the architecture

`host` could also take `cpu: false` or `os: false`.

- A project that cross-compiles, as one that sets `npm_config_arch` does, is correct once the target architecture is in `key`. Dropping the host architecture would only let hosts of two architectures share one cross-build.
- A wrong value merges builds for two platforms, which `host.node` can't do.

No project in the discussion needs either. `host` is a map so that they can be added later.

### A list of environment variable names

An earlier proposal listed variables whose names and values pnpm would hash, as an install script would see them:

```yaml
sideEffectsCache:
  env:
    - npm_config_runtime
    - npm_config_target
    - npm_config_arch
    - npm_config_disturl
```

Values with absolute paths hash differently on two machines for one toolchain, and a toolchain change at the same path changes no variable. Normalizing them takes knowledge only the project has. An opaque string lets the hook do it.

Neither objection applies to a Nix shell, whose variables hold store paths. It needs no list either, since the shell exports the value itself.

### Hashing node-gyp's variables by default

pnpm could hash the well-known `npm_config_*` variables without any configuration. That would make Electron projects correct out of the box, but pnpm core would then name variables. The compiler variables matter as much and vary between projects, so a list in core is never complete. Adding a variable to it later would change the keys of every project that sets that variable.

### One store per target

The workaround from [What the cache would save](#what-the-cache-would-save) works with no change to pnpm. It needs every store seeded by hand, `pnpm store prune` doesn't reach it, old stores stay behind, and it has to detect `--store-dir`.

### A field declared by the package

The opening post proposed a `package.json` field in which a package names the settings that change its build. The project sets the variables, so it knows they change the build, whatever the packages declare. A package-declared field can follow as a default for projects that configure nothing, and can feed the per-package form.

### Compatibility tags instead of the input key

[RFC 0007](./0007-shared-side-effects-cache.md#bounding-the-problem-instead-of-closing-it) keeps the build environment out of the remote input key. It records the builder profile as provenance and matches platforms through compatibility tags. A producer's claim about where an artifact was built would fragment the cache without making it correct. `key` is different. It describes what the project builds for, and the producer and the consumer read it from the same project configuration. An artifact built for another target is wrong, not just built elsewhere, so a mismatch has to be a miss. Compatibility tags can't express that: pnpm interprets them as a closed vocabulary of host properties, and this value is opaque to it. `host.node` is a host property, so it goes through the tags: it selects the forms without the Node.js dimension.

## Implementation

All changes are in the pnpm v12 CLI, under `pnpm/` in pnpm/pnpm. pnpm v11 doesn't change.

**Hashing** (`pnpm/crates/graph-hasher`). `calc_dep_state` takes the host part as today and an optional `key`. `calc_dep_state_input_key` takes an optional `key`, and so does `calc_graph_node_hash` for build-required packages. `engine_name` builds the host part without the Node.js major when `host.node` is `false`.

**Host part resolution.** One function returns the host part, and `host.node: false` short-circuits the runtime pin, the Node.js detection and the deferred probe. Several paths compute the host part today, and each one has to use that result:

- `resolve_engine_name` and `DeferredEngineName::resolve_for_build` in `pnpm/crates/deps-restorer/src/materialization_plan.rs`.
- `plan_engine_name` and `settle_engine_name` in `pnpm/crates/deps-restorer/src/install_frozen_lockfile/planning.rs`. When host detection is still pending, the frozen-lockfile install fills the host part from the host without calling `resolve_engine_name`.
- `settle_engine_name` in `pnpm/crates/package-manager/src/install_with_fresh_lockfile/on_disk.rs`.
- `virtual_store_layout_for_lockfile` in `pnpm/crates/deps-restorer/src/virtual_store_layout.rs`.
- `package_map_engine_name` in `pnpm/crates/package-manager/src/install/apply_materialization/selection.rs`.
- `DepStateHasher` in `pnpm/crates/deps-restorer/src/shared_side_effects/planning.rs`, which keys a restored remote artifact in the local cache. Its platform detection for the compatibility tags stays host-based.

**Compatibility tags** (`pnpm/crates/shared-artifact-protocol/src/compatibility.rs`). The vocabulary gains the forms without the Node.js dimension: building, parsing and ranking them, and the scope keys of `compatibility_scopes`, which become `<os>-<architecture>` for them. `artifact_platform` in `pnpm/crates/deps-restorer/src/shared_side_effects/platform.rs` skips the Node.js detection when `host.node` is `false`. pnpr reads the vocabulary from the same crate.

**Global virtual store layout.** `GvsHasher::fingerprint` in `pnpm/crates/deps-restorer/src/virtual_store_layout/graph_hash.rs` adds `key`. The slot hash there prefers a snapshot's own `node@runtime:` pin over the install's Node.js, which unresolved question 2 covers.

**Configuration** (`pnpm/crates/config`). `SideEffectsCacheSettings` gains `host` and `key`, typed so that a map can be added later. Both flow through applying, resetting, the resolved form and the environment overlay, as `exclude` does. `apply_side_effects_cache` decides what an omitted `read` or `write` means (unresolved question 1).

**Commands.** The `store` dispatcher in `pnpm/crates/cli/src/cli_args/dispatch_query/maintenance.rs` applies `updateConfig`. The install state in `pnpm/crates/package-manager/src/install_state/settings.rs` records both fields. `build_state_unchanged` in `pnpm/crates/package-manager/src/install/prepare_modules_state/up_to_date.rs` compares the recorded values with and without the global virtual store, so a changed value never takes the up-to-date shortcut. Without the global virtual store, the linker also has to import the packages that build again, because their directories don't change with the key. A full install alone leaves the old build linked.

**Tests.**

- `pnpm-graph-hasher`: unset fields give today's strings, `host.node: false` drops the Node.js segment, and `key` appends one segment. The input key and a slot hash change only when a field is set, and a slot hash only for build-required packages.
- `pnpm-config`: parsing, reset, the resolved form, the environment, and the map-form error.
- `pnpm-shared-artifact-protocol`: a tag without the Node.js dimension parses and ranks, and never matches a tag that has one.
- An `updateConfig` hook that returns `key` reaches the config and leaves `read` and `write` as they were.
- An object in `PNPM_CONFIG_SIDE_EFFECTS_CACHE` that holds only `key` reaches the config and leaves the `exclude` and `remote` of `pnpm-workspace.yaml` as they were.
- The layout cache fingerprint changes when `key` changes. A reinstall with a new `key` after the layout cache is warm gets new slots.
- CLI tests with two projects sharing one store:
  - Different values make the second install run the build script. Equal values restore the build.
  - Under the global virtual store, only built packages and their dependents get new slots.
  - Without the global virtual store, a reinstall with a new `key` replaces a build that is already linked. The new build comes from the cache when one is present, and from the build script otherwise.
  - `pnpm rebuild` and `pnpm store status` agree with `pnpm install` on a hook-set value.
  - A restored remote artifact lands in the local cache under the configured key.
- Repeat-install drift for both fields.

**Docs and release.** Sections for both fields in `pnpm/docs/settings/build.md`, with an `updateConfig` example and the warning about `host.node`. The tag forms without the Node.js dimension in `pnpr/docs/shared-side-effects-cache.md`. A section on development shells in `pnpm/docs/nix.md`, with the export from [Setting `key` from a Nix shell](#setting-key-from-a-nix-shell). A `pacquet` changeset with a minor bump, a changeset for pnpr, and a separate patch changeset for the `pnpm store status` fix.

The implementation is done when:

1. Two install roots that share a store and set different `key` values each build a native package once, then restore their own build on later installs.
2. With `host.node: false` and the same `key`, builds made under two host Node.js majors share one cache entry, locally and through the remote tier. A project that leaves `host.node` on never restores them.
3. With neither field set, no cache key, slot path or remote input key changes.
4. `pnpm install`, `pnpm rebuild` and `pnpm store status` compute the same keys and slots for a value set by `updateConfig`.
5. After `key` changes, `pnpm install` replaces the linked build of a native package, with or without the global virtual store, and without `pnpm rebuild`.

## Prior Art

- [prebuild-install](https://github.com/prebuild/prebuild-install) picks a prebuilt binary by target: `--runtime` (`node`, `napi` or `electron`), `--target`, `--arch`, `--platform` and `--libc`, or the matching `npm_config_*` variables. The target is an input separate from the Node.js that runs the installer, which is what `key` and `host.node: false` give the cache.
- [ccache](https://ccache.dev/manual/latest.html)'s `compiler_check` setting accepts `string:value`, for "another string that the build system generates to identify the compiler", or a command whose output ccache hashes. That is the role of `key`: the build system says what identifies its toolchain, and the cache hashes it without interpreting it.
- [`actions/cache`](https://github.com/actions/cache#creating-a-cache-key) takes its `key` from the workflow, commonly built from the runner's OS and a hash of the lockfiles.
- [RFC 0007's prior art](./0007-shared-side-effects-cache.md#prior-art) notes that Turborepo, Nx and moon take their keys from user configuration, so a wrong key is the user's misconfiguration. This RFC makes that trade for two values only, and `key` never merges builds that today's keys keep apart.

## Unresolved Questions and Bikeshedding

1. `read` and `write` in hook output. When `pnpm-workspace.yaml` sets `sideEffectsCache: false`, a hook sees `sideEffectsCache: false`, and the pattern `{ ...config.sideEffectsCache, key }` then returns `{ key }`. `apply_side_effects_cache` defaults a missing `read` and `write` to `true`, so the hook turns the cache back on. An object in `PNPM_CONFIG_SIDE_EFFECTS_CACHE` is applied by the same function, so a Nix shell that exports only `key` turns the cache back on too. Proposal: in hook output and in an object from the environment, an omitted `read` or `write` keeps its current value.
2. `host.node: false` and a package's own `node@runtime:` pin. The slot hash prefers a package's own pin over the install's Node.js. Proposal: `host.node: false` leaves the major out for such a package too. The runtime dependency still changes `deps=`.
3. Which slots get `key`. The maintainer's reply says "only of a built package". This RFC reads that as the build-required set, dependents included. Gating on the built package alone would let two targets share a dependent's slot whose links point at different builds.
4. An empty `key`. Proposal: reject it, so that a hook bug can't silently fall back to shared keys.
5. Project-local `node_modules`. In a first implementation, a full install without the global virtual store kept the old build linked until `pnpm rebuild`. pnpm records no host part for a project-local `node_modules` today, so a Node.js major upgrade has the same effect. Proposal: import the packages that build again, as [Changing a value](#changing-a-value) describes. A project changes these values on purpose to switch targets, such as an Electron upgrade, so the old target's build must not stay linked.
6. `pnpm dlx`. It loads the project's `pnpm-workspace.yaml` without the hooks, so a value set there can reach the tool's install. Proposal: `dlx` ignores both fields, since it installs a tool for the host and not for the project's target.
7. The `--side-effects-cache` and `--no-side-effects-cache` flags. When either is on the command line, pnpm drops a hook's whole `sideEffectsCache` result, `host` and `key` included. A run with the flag then computes different global virtual store slots than a run without it. Proposal: the flags set only `read` and `write`, as they already leave a declared `remote` tier in place, and a hook's `host` and `key` still apply.
8. A pnpr that predates the tags without the Node.js dimension. It rejects them as malformed. Proposal: pnpm treats that as a miss on restore and skips publication with a warning, so the install finishes without the remote tier.
9. `host.node: false` without `key`. It is right for a project whose native modules all use Node-API, and wrong for one that forgot to name its target. Proposal: allow it, and have the docs say when it is right.
