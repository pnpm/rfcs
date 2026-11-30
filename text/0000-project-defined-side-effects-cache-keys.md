# Project-defined side-effects cache keys

## Summary

A project can tell pnpm what its dependency builds depend on:

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key:
    env:
      - npm_config_runtime
      - npm_config_target
      - npm_config_arch
      - npm_config_disturl
    excludeNodeVersion: true
```

`key.env` lists environment variables. pnpm hashes their names and values and appends the hash to the side-effects cache key. `key.excludeNodeVersion: true` leaves the Node.js major out of the key's host part, `<platform>;<arch>;node<major>`, for a project whose builds target another runtime. Builds made for different targets then get their own cache entries and global virtual store slots in one store. A project whose builds target something other than the Node.js that runs pnpm can then keep the cache on. So can a project whose toolchain is pinned outside pnpm, as a Nix shell pins it. With neither field set, no key changes. Both fields are pnpm v12 only.

The requirements follow the maintainer's reply in [discussion 16039](https://github.com/orgs/pnpm/discussions/16039#discussioncomment-19592074). That reply proposed two strings, `engine` and `key`. In this RFC `key` is a map, not that string. [An `engine` string](#an-engine-string) and [An opaque `key` string](#an-opaque-key-string) say why this RFC has `key.excludeNodeVersion` and `key.env` in their place.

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

The build inputs are easy to name here. The shell sets `NIX_CC` to the store path of its compiler wrapper, `/nix/store/<hash>-gcc-wrapper-16.2.0` in the first shell. One toolchain has the same store path on every machine, and a changed toolchain has another one. [A Nix shell](#a-nix-shell) shows the configuration.

## Detailed Explanation

### The settings

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key:
    env:                       # appended as ;env=<hash>
      - npm_config_runtime
      - npm_config_target
      - npm_config_arch
      - npm_config_disturl
    excludeNodeVersion: true   # leaves node<major> out of the key
```

| Field | Effect on the key | Cost of a wrong value |
|---|---|---|
| `key.env` | Appends `;env=<hash>`, a hash of the listed names and their values. | Never merges builds that today's keys keep apart. A list that misses a build input keeps builds that differ in it under one entry, as today, so pnpm can restore the wrong one. A variable the build doesn't use costs extra builds. |
| `key.excludeNodeVersion` | `true` leaves `node<major>` out of the host part. The default is `false`. | Can merge builds made for two Node.js majors. It can't merge builds for two platforms or architectures, which pnpm keeps detecting. |

- pnpm reads each variable from the environment pnpm runs in, with the config's `extraEnv` applied over it. An install script receives the same value. The exceptions are `PATH` and an unset `npm_config_node_gyp`, both described below.
- The list can't name a variable whose value in a script comes from pnpm. pnpm [sets some variables for every script](https://github.com/pnpm/pnpm/blob/main/pnpm/docs/scripts.md#environment-variables), such as `NODE` and `npm_package_name`, and removes registry credentials. Such a name fails with an error that names the variable.
  - The value in pnpm's environment is not the one the script receives. With `NODE` listed, two installs under different Node.js executables can hash the same value.
  - The value the script receives differs by package, or is a path on the machine, which would give each machine its own entries.
  - A project that needs such an input in the key sets a variable of its own, as [Variables whose values need work](#variables-whose-values-need-work) shows: the Node.js version, for example, and not the path in `NODE`.
  - `TMPDIR` is such a name: pnpm replaces it for a script unless `unsafePerm` is `true`. `npm_config_node_gyp` is not: pnpm fills it in only when the environment leaves it unset, so a project that sets it can list it. When it is unset, the hash records it as unset and the script gets the `node-gyp` bundled with pnpm. Installs that leave it unset then share entries whichever pnpm supplied the copy, as they do today.
- `PATH` can be listed. The hash covers the `PATH` of pnpm's environment with `extraEnv` applied. It doesn't cover the directories pnpm puts in front of it for a script, which differ by package.
- An unset variable hashes differently from an empty one. The order of the list doesn't change the hash.
- On Windows a name matches in any case, in the environment, in `extraEnv` and against the names pnpm rejects.
- pnpm hashes the values and never stores them, as it does for the `env` of a [`pnpm pipeline`](https://github.com/pnpm/pnpm/blob/main/pnpm/docs/cli/pipeline.md) task. Paths in them never reach the store index or a server.
- pnpm doesn't interpret the names or the values.
- A project that sets `key.excludeNodeVersion: true` lists the variables that name the runtime its builds target, as above. Without them, builds made under two Node.js majors share an entry. That is right only when every native module of the project is built against an interface that every Node.js version the project is installed under provides. Node-API is one only up to a version, and a major can gain a version partway: [Node-API 10](https://nodejs.org/docs/latest/api/n-api.html#node-api-version-matrix) needs Node.js 22.14 or 23.6, so a module built for it loads in neither Node.js 18 nor 23.0. The docs must say so.
- A source that sets one field of `key` leaves the other as it was, as with `remote`.
- `key` can later take fields for the other host values. This RFC adds none. See [Dropping the platform or the architecture](#dropping-the-platform-or-the-architecture).
- Both fields come from the same sources as `sideEffectsCache.exclude`: `pnpm-workspace.yaml`, the environment, and the result of an `updateConfig` hook.
- `key.env` is a list and `key.excludeNodeVersion` is a boolean. Each can later take a map of package patterns, the patterns `exclude` uses, in place of the one value. The first implementation accepts the one value only. A map fails with an error that says the per-package form isn't supported yet. See [What this RFC does not do](#what-this-rfc-does-not-do).

### Variables whose values need work

Some values can't go into the key as they are. VS Code's `CC` and `CFLAGS` hold absolute paths of the workspace and the sysroot, so they differ between two checkouts that use one toolchain. Some inputs have no variable at all. Examples are a compiler's `--version` output, a checksum of the sysroot, and a checksum of the headers if their download URL can serve new ones.

The project then computes one value from those inputs, puts it in a variable of its own, and lists that variable. The `updateConfig` hook that already sets `extraEnv` for the install scripts can do it:

```js title=".pnpmfile.mjs"
import { createHash } from 'node:crypto'

export const hooks = {
  updateConfig: config => {
    const env = { ...process.env, ...config.extraEnv }
    const digest = createHash('sha256')
      .update(JSON.stringify([
        withoutWorkspacePaths(env.CC),
        withoutWorkspacePaths(env.CFLAGS),
        compilerVersion(env.CC),
        sysrootChecksum(),
      ]))
      .digest('hex')
    return { ...config, extraEnv: { ...config.extraEnv, NATIVE_BUILD_INPUTS: digest } }
  },
}
```

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key:
    env:
      - npm_config_runtime
      - npm_config_target
      - npm_config_arch
      - npm_config_disturl
      - NATIVE_BUILD_INPUTS
```

- `withoutWorkspacePaths`, `compilerVersion` and `sysrootChecksum` are the project's own functions.
- The hook returns no `sideEffectsCache` object, and pnpm needs no new hook.
- A new compiler at the same path changes no variable. Unless the project covers it this way, pnpm restores the old compiler's build, as it does today.

### A Nix shell

A Nix shell needs no pnpmfile and no export:

```yaml title="pnpm-workspace.yaml"
sideEffectsCache:
  key:
    env:
      - NIX_CC
```

- `NIX_CC` covers the compiler, the C library and the linker, which the wrapper depends on. A project whose native modules link other libraries of the shell lists the variables that name them, such as `NIX_LDFLAGS`.
- The value needs no work, because a store path doesn't depend on the machine or the workspace.
- The shell doesn't set `key.excludeNodeVersion`. Its builds target the shell's Node.js, whose major stays in the key.
- Each toolchain gets its own cache entries and, under the global virtual store, its own slots. After a checkout that changes the shell, `pnpm install` restores the build made with that commit's toolchain, or builds it once.
- pnpm restores a build only in a shell with the wrapper that built it. The C library and the compiler's libraries in the build's run path are in that wrapper's closure, so they are present whenever pnpm restores it. A library the shell adds through `buildInputs` is not in that closure. With `NIX_LDFLAGS` listed, pnpm restores the build only in a shell that has the same library paths.
- An install outside the shell has no `NIX_CC`. It gets entries of its own and never restores a build made in a shell.

### The local cache key

```text
<platform>;<arch>[;node<major>];format=2[;deps=<hash>][;patch=<hash>][;env=<hash>]
```

- `;node<major>` is absent only when `key.excludeNodeVersion` is `true`. Otherwise pnpm resolves it as it does today: the root project's `node@runtime:` pin, then `nodeVersion`, then `node --version`.
- `;env=<hash>` is present only when `key.env` lists a variable.
- pnpm keeps owning the platform, the architecture, `format`, `deps` and `patch`.
- With `key.excludeNodeVersion: true`, pnpm can key a build without detecting Node.js.
- Every path that computes the host part uses this one result, including the frozen-lockfile install, the deferred host probe and the remote restore. [Implementation](#implementation) lists them.

### The global virtual store

- A package in the build-required set hashes the host part, without the Node.js major when `key.excludeNodeVersion` is `true`, and the `env` hash into its slot. The set holds every package that builds and every package that depends on one, which is the rule the host part follows today. Dependents are in it because their slot links to the built package's slot.
- Every other slot hashes as today. Packages that need no build keep sharing slots across targets.
- The layout cache that saves computed slot paths between installs includes the `env` hash in its fingerprint, as it includes the host part. Otherwise an install in a changed environment reuses the slot paths computed for the old one.

### The remote tier

- The remote input key, `dependency-side-effects:v1:deps=<hash>[;patch=<hash>]`, leaves the host part out on purpose. [RFC 0007](./0007-shared-side-effects-cache.md#compatibility-tags-are-not-the-lookup-key) matches the platform through compatibility tags instead. When `key.env` lists a variable, pnpm appends `;env=<hash>`. An artifact built under other values of the listed variables is then never restored. Two targets that differ in no listed variable still share artifacts, as they do in the local cache.
- A compatibility tag carries the Node.js major, as in `pnpm:v1:linux-x64-node22-glibc2.44`, and a consumer matches on it. With `key.excludeNodeVersion: true`, pnpm publishes and presents a form without that dimension, `pnpm:v1:linux-x64-glibc2.44`, and likewise for the macOS and Windows forms. An artifact published in one form never matches a consumer that presents the other.
- The forms without the Node.js dimension are an addition to the v1 vocabulary, which pnpm and pnpr share. pnpr needs a release that accepts them. Unresolved question 8 covers a pnpr that predates it.
- The rest of the platform check at restore time still runs against the host.
- A restored artifact goes into the local cache under the key from [The local cache key](#the-local-cache-key), configured values included. Under the host key, a root that sets neither field would find it.

### Commands

Every command that computes a cache key or a slot path sees the same `updateConfig` result as `pnpm install`, which includes the `extraEnv` a hook returns.

- `pnpm rebuild` already runs the hooks.
- `pnpm store status` doesn't, so it would look for the wrong slots. A hook-set `sideEffectsCache.exclude` has the same gap today, so the fix ships on its own, as a bug fix to a released setting.
- A command run in another environment than `pnpm install`, such as outside the Nix shell, computes other keys and slots. That is the point of the list: such a command would build for another target.
- An optimistic repeat install records `key.excludeNodeVersion` and the `env` hash, as it records `exclude`. A changed value forces a full install, which [Changing a value](#changing-a-value) describes.
- pnpm's download of itself keeps the full host part. Unresolved question 6 covers `pnpm dlx`.

### Changing a value

When `key.excludeNodeVersion` or the `env` hash differs from the value recorded for the installed `node_modules`, pnpm doesn't take the up-to-date shortcut, as with a changed `allowBuilds` decision. The old target's build must not stay linked.

- Under the global virtual store, built packages and their dependents move to new slots.
- Without the global virtual store, a package's directory doesn't depend on the key, so the new key alone changes nothing on disk. pnpm imports every package that builds again, then restores its build from the cache under the new key or runs its build script. Dependents keep their links, which point to the same directories.

### Unset fields

With neither field set, every cache key, slot path and remote input key is byte-identical to today. Existing stores keep working.

### Older pnpm versions

pnpm v11 gets bug fixes only and doesn't read either field. A v11 install of a project that sets them behaves as if they were unset, with today's host keys and today's mix-ups between targets. A project that relies on the fields should require pnpm v12, for example through `packageManager`.

### Trust

A cloned repository controls `pnpm-workspace.yaml` and its pnpmfile, so it controls both fields. They only select cache entries and grant no trust. A repository can list any variable, and a hash of the listed values becomes part of a key in the store index and, with a remote tier, on its server. The repository's pnpmfile can already read the whole environment during an install, so the list gives it nothing new. The signing material for the remote tier stays in global config, and the signature and platform checks still run on restore. Any project on the machine can already write builds under the host key, and neither field changes that.

### What this RFC does not do

- The map form. It needs each package's `key.excludeNodeVersion` and `key.env` folded into the `deps=` graph hash, which covers a dependency's id but not its values.
- Dropping the platform or the architecture from the key. See [Dropping the platform or the architecture](#dropping-the-platform-or-the-architecture).
- A package-declared field. It can later provide a per-package default for projects that configure nothing.
- Hashing node-gyp's `npm_config_*` variables by default. See [Rationale and Alternatives](#hashing-node-gyps-variables-by-default).
- The other ideas in the discussion's opening post: a message when pnpm restores a build from the cache, and a flag that forces rebuilds.

## Rationale and Alternatives

### `key.env` alone

The first proposal in the discussion only added inputs to the key. The host values aren't only incomplete, one of them can be wrong. In the VS Code setup, `node24` names the Node.js that runs the install, but the build targets Electron or the server's runtime. With additions alone, one Electron build made under two host Node.js versions lands under two keys. `key.excludeNodeVersion: true` takes that value out. The cost is that a wrong `key.excludeNodeVersion` can merge builds that today's keys keep apart, which `key.env` never does.

### An `engine` string

The maintainer's reply proposed `engine`, a string that replaces the whole host part and is used as written:

```yaml
sideEffectsCache:
  engine: darwin;arm64;electron43
```

- The value names the platform and the architecture, so one written in `pnpm-workspace.yaml` is wrong on every other kind of machine. A project needs a hook that builds the two values pnpm already detects.
- A value that leaves them out merges builds for two platforms wherever they share a store, such as a store mounted into a container.
- Naming the target is what `key.env` already does. What `engine` adds to it is removing the host's Node.js major, and `key.excludeNodeVersion: true` does only that.

With `engine`, the store index shows a readable target. With `key.excludeNodeVersion` and `key.env` it shows `env=<hash>`.

### An opaque `key` string

The maintainer's reply and the first version of this RFC had `key` as a string the project computes. pnpm hashed it and appended `;key=<hash>`. A list of variable names was set aside then, for two reasons. Values with absolute paths hash differently on two machines for one toolchain, and a toolchain change at the same path changes no variable.

Neither reason calls for a string setting. A project that has to compute a value puts it in a variable and lists that variable, as [Variables whose values need work](#variables-whose-values-need-work) shows. The list expresses everything the string does, and the string has costs the list doesn't:

- Every project needs code to set it. The setup from Electron's documentation would need a pnpmfile that hashes four variables. A Nix shell would have to export a JSON object in `PNPM_CONFIG_SIDE_EFFECTS_CACHE`.
- An object from the environment that holds only the string turns a disabled cache back on. Unresolved question 1 describes why.
- pnpm already has the list, as the `env` of a `pnpm pipeline` task.

A fixed string could also force new builds by hand. With the list, that takes a variable.

A variant had the string replace the host part. Every project would then add the platform, the architecture and the Node.js major itself, and a value it forgets restores a wrong build.

### Dropping the platform or the architecture

`key` could also take `excludeArch` or `excludePlatform`.

- A project that cross-compiles, as one that sets `npm_config_arch` does, is correct once that variable is in `key.env`. Dropping the host architecture would only let hosts of two architectures share one cross-build.
- A wrong value merges builds for two platforms, which `key.excludeNodeVersion` can't do.

No project in the discussion needs either, and `key` has room for them later.

### Hashing node-gyp's variables by default

pnpm could hash the well-known `npm_config_*` variables without any configuration. That would make Electron projects correct out of the box, but pnpm core would then name variables. The compiler variables matter as much and vary between projects, so a list in core is never complete. Adding a variable to it later would change the keys of every project that sets that variable.

### One store per target

The workaround from [What the cache would save](#what-the-cache-would-save) works with no change to pnpm. It needs every store seeded by hand, `pnpm store prune` doesn't reach it, old stores stay behind, and it has to detect `--store-dir`.

### A field declared by the package

The opening post proposed a `package.json` field in which a package names the settings that change its build. The project sets the variables, so it knows they change the build, whatever the packages declare. A package-declared field can follow as a default for projects that configure nothing, and can feed the per-package form.

### Compatibility tags instead of the input key

[RFC 0007](./0007-shared-side-effects-cache.md#bounding-the-problem-instead-of-closing-it) keeps the build environment out of the remote input key. It records the builder profile as provenance and matches platforms through compatibility tags. A producer's claim about where an artifact was built would fragment the cache without making it correct. The listed variables are different. They describe what the project builds for, and the producer and the consumer read the list from the same project configuration. An artifact built for another target is wrong, not just built elsewhere, so a mismatch has to be a miss. Compatibility tags can't express that: pnpm interprets them as a closed vocabulary of host properties, and these values are opaque to it. `key.excludeNodeVersion` is a host property, so it goes through the tags: it selects the forms without the Node.js dimension.

## Implementation

All changes are in the pnpm v12 CLI, under `pnpm/` in pnpm/pnpm. pnpm v11 doesn't change.

**Hashing** (`pnpm/crates/graph-hasher`). `calc_dep_state` takes the host part as today and an optional `env` hash. `calc_dep_state_input_key` takes an optional `env` hash, and so does `calc_graph_node_hash` for build-required packages. The hash is an argument of its own and not part of the host part: `GvsHasher::suffix` replaces the host part with a package's own `node@runtime:` pin, which would drop a hash folded into it. `engine_name` builds the host part without the Node.js major when `key.excludeNodeVersion` is `true`.

**The `env` hash.** One function computes it after `updateConfig` has run, from the list, the process environment and `extraEnv`. `environment_components` in `pnpm/crates/cli/src/cli_args/pipeline/cache/inputs.rs` looks up a task's `env` the same way, and the two share that lookup. It reads `extraEnv` case-sensitively today, which is wrong on Windows, where `make_env.rs` treats `Path` and `PATH` as one variable. The shared lookup matches as `make_env.rs` does, for a task's `env` too. The names pnpm sets or removes for a script are in `pnpm/crates/executor/src/make_env.rs`, and the check that rejects a listed name belongs next to them.

**Host part resolution.** One function returns the host part, and `key.excludeNodeVersion: true` short-circuits the runtime pin, the Node.js detection and the deferred probe. Several paths compute the host part today, and each one has to use that result:

- `resolve_engine_name` and `DeferredEngineName::resolve_for_build` in `pnpm/crates/deps-restorer/src/materialization_plan.rs`.
- `plan_engine_name` and `settle_engine_name` in `pnpm/crates/deps-restorer/src/install_frozen_lockfile/planning.rs`. When host detection is still pending, the frozen-lockfile install fills the host part from the host without calling `resolve_engine_name`.
- `settle_engine_name` in `pnpm/crates/package-manager/src/install_with_fresh_lockfile/on_disk.rs`.
- `plan_fresh_materialization` in `pnpm/crates/package-manager/src/install_with_fresh_lockfile/plan.rs`, and the `EngineNameSource` it gives `DirCloneCache::build` in `pnpm/crates/deps-restorer/src/dir_clone_cache.rs`.
- `virtual_store_layout_for_lockfile` in `pnpm/crates/deps-restorer/src/virtual_store_layout.rs`.
- `package_map_engine_name` in `pnpm/crates/package-manager/src/install/apply_materialization/selection.rs`.
- `DepStateHasher` in `pnpm/crates/deps-restorer/src/shared_side_effects/planning.rs`, which keys a restored remote artifact in the local cache. Its platform detection for the compatibility tags stays host-based.

**Compatibility tags** (`pnpm/crates/shared-artifact-protocol/src/compatibility.rs`). The vocabulary gains the forms without the Node.js dimension: building, parsing and ranking them, and the scope keys of `compatibility_scopes`, which become `<os>-<architecture>` for them. `artifact_platform` in `pnpm/crates/deps-restorer/src/shared_side_effects/platform.rs` skips the Node.js detection when `key.excludeNodeVersion` is `true`. pnpr reads the vocabulary from the same crate.

**Global virtual store layout.** `GvsHasher::fingerprint` in `pnpm/crates/deps-restorer/src/virtual_store_layout/graph_hash.rs` adds the `env` hash. The slot hash there prefers a snapshot's own `node@runtime:` pin over the install's Node.js, which unresolved question 2 covers. `write_snapshot_extras` writes the same pin into the fingerprint, so both follow the answer to that question.

**Configuration** (`pnpm/crates/config`). `SideEffectsCacheSettings` gains `key`, whose two fields are typed so that a map can be added later. It flows through applying, resetting, the resolved form and the environment overlay, and a second source overlays it field by field, as `RemoteCacheSettings::overlay` does for `remote`. `apply_side_effects_cache` decides what an omitted `read` or `write` means (unresolved question 1). `side_effects_cache_setting` in `pnpm/crates/config/src/workspace_yaml.rs` hands a hook the boolean shorthand when neither `remote` nor `exclude` is set. It has to keep the object form when `key` is set, or the hook can't see `key`.

**Commands.** The `store` dispatcher in `pnpm/crates/cli/src/cli_args/dispatch_query/maintenance.rs` applies `updateConfig`. The install state in `pnpm/crates/package-manager/src/install_state/settings.rs` records `key.excludeNodeVersion` and the `env` hash. Both are left out of the written state when unset, so that a state from an install without them stays on the fast path, as the contract on `first_setting_drift` in that file requires. `build_state_unchanged` in `pnpm/crates/package-manager/src/install/prepare_modules_state/up_to_date.rs` compares the recorded values with and without the global virtual store, so a changed value never takes the up-to-date shortcut. Without the global virtual store, the linker also has to import the packages that build again, because their directories don't change with the key. `warm_slot_is_current` in `pnpm/crates/deps-restorer/src/create_virtual_store/snapshot_plan.rs` skips a directory that already holds the package, and must not skip a package that builds when a recorded value changed. A full install alone leaves the old build linked.

**Tests.**

- `pnpm-graph-hasher`: unset fields give today's strings, `key.excludeNodeVersion: true` drops the Node.js segment, and an `env` hash appends one segment. The input key and a slot hash change only when a field is set, and a slot hash only for build-required packages.
- `pnpm-config`: parsing, reset, the resolved form, the environment, and the map-form error.
- `pnpm-shared-artifact-protocol`: a tag without the Node.js dimension parses and ranks, and never matches a tag that has one.
- The `env` hash: an unset variable differs from an empty one, the order of the list doesn't matter, and a value from `extraEnv` wins over the process environment.
- A variable that an `updateConfig` hook adds to `extraEnv` takes part in the hash.
- A list that names a variable pnpm sets for a script, or a registry credential, fails with an error that names it.
- An `updateConfig` hook that returns `key` reaches the config and leaves `read` and `write` as they were.
- An object in `PNPM_CONFIG_SIDE_EFFECTS_CACHE` that holds only `key.excludeNodeVersion` reaches the config and leaves the `key.env`, `exclude` and `remote` of `pnpm-workspace.yaml` as they were.
- The layout cache fingerprint changes when a listed variable changes. A reinstall in the changed environment after the layout cache is warm gets new slots.
- CLI tests with two projects sharing one store:
  - Different values of a listed variable make the second install run the build script. Equal values restore the build.
  - Under the global virtual store, only built packages and their dependents get new slots.
  - Without the global virtual store, a reinstall after a listed variable changes replaces a build that is already linked. The new build comes from the cache when one is present, and from the build script otherwise.
  - `pnpm rebuild` and `pnpm store status` agree with `pnpm install` on a hook-set value.
  - A restored remote artifact lands in the local cache under the configured key.
- Repeat-install drift for both fields.

**Docs and release.** Sections for both fields in `pnpm/docs/settings/build.md`, with an `updateConfig` example and the warning about `key.excludeNodeVersion`. The tag forms without the Node.js dimension in `pnpr/docs/shared-side-effects-cache.md`. A section on development shells in `pnpm/docs/nix.md`, with the list from [A Nix shell](#a-nix-shell). A `pacquet` changeset with a minor bump, a changeset for pnpr, and a separate patch changeset for the `pnpm store status` fix.

The implementation is done when:

1. Two install roots that share a store and differ in a listed variable each build a native package once, then restore their own build on later installs.
2. With `key.excludeNodeVersion: true` and the same listed values, builds made under two host Node.js majors share one cache entry, locally and through the remote tier. A project that doesn't set it never restores them.
3. With neither field set, no cache key, slot path or remote input key changes.
4. `pnpm install`, `pnpm rebuild` and `pnpm store status` compute the same keys and slots for a value set by `updateConfig`.
5. After a listed variable changes, `pnpm install` replaces the linked build of a native package, with or without the global virtual store, and without `pnpm rebuild`.

## Prior Art

- [prebuild-install](https://github.com/prebuild/prebuild-install) picks a prebuilt binary by target: `--runtime` (`node`, `napi` or `electron`), `--target`, `--arch`, `--platform` and `--libc`, or the matching `npm_config_*` variables. The target is an input separate from the Node.js that runs the installer, which is what `key.env` and `key.excludeNodeVersion: true` give the cache.
- [ccache](https://ccache.dev/manual/latest.html)'s `compiler_check` setting accepts `string:value`, for "another string that the build system generates to identify the compiler", or a command whose output ccache hashes. That is the role of a variable the project computes: the build system says what identifies its toolchain, and the cache hashes it without interpreting it.
- pnpm's task cache and [Turborepo](https://turborepo.com/docs/reference/configuration#env) take `env`, a list of variable names whose values go into a task's key. [rust-cache](https://github.com/Swatinem/rust-cache#readme) takes `env-vars` for its cache key, and a Bazel repository rule takes [`environ`](https://bazel.build/extending/repo).
- [Nx](https://nx.dev/docs/reference/inputs) takes `{ env: "API_KEY" }` and `{ runtime: "node --version" }` entries in a task's `inputs`. The Node.js version is in an Nx key only when the workspace adds it. pnpm's key has it by default, so this RFC needs a field that takes it out.
- [`actions/cache`](https://github.com/actions/cache#creating-a-cache-key) takes its `key` from the workflow, commonly built from the runner's OS and a hash of the lockfiles.
- [RFC 0007's prior art](./0007-shared-side-effects-cache.md#prior-art) notes that Turborepo, Nx and moon take their keys from user configuration, so a wrong key is the user's misconfiguration. This RFC makes that trade for two fields only, and `key.env` never merges builds that today's keys keep apart.

## Unresolved Questions and Bikeshedding

1. `read` and `write` in hook output. When `pnpm-workspace.yaml` sets `sideEffectsCache: false`, a hook sees `sideEffectsCache: false`, and the pattern `{ ...config.sideEffectsCache, key: { excludeNodeVersion: true } }` then returns an object without them. `apply_side_effects_cache` defaults a missing `read` and `write` to `true`, so the hook turns the cache back on. An object in `PNPM_CONFIG_SIDE_EFFECTS_CACHE` is applied by the same function. The examples in this RFC return no `sideEffectsCache` object, but a hook or a shell that sets `key` would. Proposal: in hook output and in an object from the environment, an omitted `read` or `write` keeps its current value.
2. `key.excludeNodeVersion: true` and a package's own `node@runtime:` pin. The slot hash prefers a package's own pin over the install's Node.js. Proposal: `key.excludeNodeVersion: true` leaves the major out for such a package too. The runtime dependency still changes `deps=`.
3. Which slots get the `env` hash. The maintainer's reply says "only of a built package". This RFC reads that as the build-required set, dependents included. Gating on the built package alone would let two targets share a dependent's slot whose links point at different builds.
4. A listed variable that is unset. Proposal: hash it as unset and don't fail, because a project is also installed outside the shell or the job that sets the variable. A hook that fails to set its variable then shares entries with every other install that lacks it.
5. Project-local `node_modules`. In a first implementation, a full install without the global virtual store kept the old build linked until `pnpm rebuild`. pnpm records no host part for a project-local `node_modules` today, so a Node.js major upgrade has the same effect. Proposal: import the packages that build again, as [Changing a value](#changing-a-value) describes. A project changes these values on purpose to switch targets, such as an Electron upgrade, so the old target's build must not stay linked.
6. `pnpm dlx`. It loads the project's `pnpm-workspace.yaml` without the hooks, so a value set there can reach the tool's install. Proposal: `dlx` ignores both fields, since it installs a tool for the host and not for the project's target.
7. The `--side-effects-cache` and `--no-side-effects-cache` flags. When either is on the command line, pnpm drops a hook's whole `sideEffectsCache` result, `key` included. A run with the flag then computes different global virtual store slots than a run without it. Proposal: the flags set only `read` and `write`, as they already leave a declared `remote` tier in place, and a hook's `key` still applies.
8. A pnpr that predates the tags without the Node.js dimension. It rejects them as malformed. Proposal: pnpm treats that as a miss on restore and skips publication, so the install finishes without the remote tier. It warns once for the install and not once per package, and doesn't retry the rejected request.
9. `key.excludeNodeVersion: true` without `key.env`. It is right for a project whose native modules all target a Node-API version that every Node.js version the project is installed under provides, and wrong for one that forgot to name its target. Proposal: allow it, and have the docs say when it is right.
10. The names.
    - `key` holds both fields, so that the path says what they change.
    - `key.env` matches the `env` of a `pnpm pipeline` task. Unlike `extraEnv`, it sets no variable.
    - `key.excludeNodeVersion` is named for the only value a project sets, `true`. `sideEffectsCache.exclude` is a different exclusion: it names packages that skip the cache.
11. A listed variable that pnpm sets or removes for a script. Proposal: fail, as [The settings](#the-settings) describes. The alternative is to hash what pnpm's environment holds. A project that lists `NODE` then gets no error and no separation. An `updateConfig` hook can set `NODE` and a few of the others through `extraEnv`, and the script then receives the hook's value. The proposal rejects those names too, to keep the rule to one list.
