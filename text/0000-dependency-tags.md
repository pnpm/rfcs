# Dependency tags

## Summary

Let a project label its direct dependencies with tags in `dependenciesMeta`, and let `pnpm install --filter` select dependencies by tag:

```json
{
  "devDependencies": {
    "eslint": "^9.0.0",
    "sass": "^1.95.1",
    "vite": "^8.4.6"
  },
  "dependenciesMeta": {
    "sass": { "tags": ["build"] },
    "vite": { "tags": ["build", "test"] }
  }
}
```

```sh
pnpm install --filter '.>:prod' --filter '.>#build'
```

Tags only affect selection. An install without a tag selector behaves as if they were not there.

## Motivation

Since v12.29.0, `pnpm install` can [install only some direct dependencies](https://github.com/pnpm/pnpm/blob/main/pnpm/docs/filtering.md#dependency-selectors) of a project. A CI job can skip everything it does not use. The job has to name each dependency it needs, though, unless `:prod`, `:dev`, `:optional`, or a name glob happens to describe the set.

[pnpm/pnpm.io#1012](https://github.com/pnpm/pnpm.io/pull/1012) shows the result. Its test workflow runs:

```sh
pnpm install --filter '.>:prod' \
  --filter '.>vite' --filter '.>@vitejs/plugin-react' --filter '.>sass' \
  --filter '.>path-to-regexp' --filter '.>semver'
```

The deploy workflow repeats the same list without `semver`. This has two problems:

- **The list is duplicated.** Adding a build plugin means updating every workflow that builds the site.
- **The list is far from the dependencies.** Nothing in `package.json` tells the person adding the plugin that those workflows exist.

With tags, the workflows name a purpose, and `package.json` says which dependencies serve it:

```sh
pnpm install --filter '.>:prod' --filter '.>#build' --filter '.>#test'
```

The need predates dependency selectors. The [`buildDependencies` proposal](https://github.com/orgs/pnpm/discussions/15791) asks for a way to install what a build needs without linters and formatters. Tags cover that case, and any other grouping, without a new dependency field.

In a workspace, one selector can cover projects that use different tools for the same purpose:

```sh
pnpm install --filter 'app...>:prod' --filter 'app...>#build'
```

This installs the production and build dependencies of `app` and of the workspace projects it depends on.

## Detailed Explanation

### Declaring tags

`dependenciesMeta.<name>.tags` is an array of strings. It applies to the direct dependencies of the project that declares it, in `dependencies`, `devDependencies`, or `optionalDependencies`.

- A dependency can have any number of tags.
- A tag name consists of ASCII letters, digits, `-`, and `_`, and is case-sensitive.
- A value that is not an array of valid tag names is an error that names the project and the dependency.
- pnpm gives no tag a built-in meaning.
- Tags combine with the other `dependenciesMeta` fields, such as `tool`.

`pnpm remove` already deletes the `dependenciesMeta` entry of a dependency it removes, so its tags go with it.

### Selecting by tag

The dependency part of a selector gains an optional `#<tag>`, after the name and before the group:

```text
<project>>[<name or glob>][#<tag>][:prod|:dev|:optional]
```

| Selector | Selects |
| --- | --- |
| `.>#build` | dependencies tagged `build` |
| `.>@vitejs/*#build` | dependencies tagged `build` whose name matches `@vitejs/*` |
| `.>#build:dev` | `devDependencies` tagged `build` |
| `*>#build` | dependencies tagged `build` in every project |

The parts of one selector narrow each other. Several selectors add up, as they do today.

The rules of dependency selectors otherwise stay the same:

- A selector has to match at least one direct dependency among the projects it selects. A misspelled tag therefore fails with `ERR_PNPM_NO_MATCHING_DEPENDENCY`. A project without the tag is not an error if another selected project has it.
- Tags select direct dependencies. Each one is installed with all of its own dependencies.
- Only `pnpm install` accepts the selector.

`#` cannot appear in a valid npm package name, so the syntax does not change the meaning of a selector that works today.

### Lockfile

Tags do not influence resolution, so changing one should not make a lockfile outdated. What that takes depends on the format:

- **The next lockfile format** records only the `injected`, `optional`, and `tool` flags. Tags are left out without further work.
- **Lockfile v9** copies `dependenciesMeta` verbatim, and a frozen install compares it with `package.json`. Today, adding a tag makes `pnpm install --frozen-lockfile` fail with `ERR_PNPM_OUTDATED_LOCKFILE`.

For v9, pnpm should ignore `tags` in that comparison but keep writing them. Leaving them out of the file would make a frozen install fail on released versions of pnpm, which compare the whole object. With this rule, a team that uses several versions of pnpm needs to refresh the lockfile after changing a tag, and a team that uses only versions with tag support does not.

pnpm reads tags from `package.json`, never from the lockfile, because the copy in a v9 lockfile can be out of date.

### `verifyDepsBeforeRun`

pnpm records the selectors of a filtered install, and `verifyDepsBeforeRun` checks the installed dependencies against them. With a tag selector, the same text can select different dependencies after `package.json` changes. The check has to evaluate the recorded selectors against the current tags, so that tagging another dependency `build` counts as a missing dependency after an install of `.>#build`.

## Rationale and Alternatives

### Tags in `pnpm-workspace.yaml`

```yaml
dependencyTags:
  build: [vite, sass, '@vitejs/*']
  test: [semver]
```

This is the strongest alternative:

- It is shorter, and it supports globs.
- A dependency that many projects share is tagged once.
- It does not touch `package.json`, so the v9 lockfile needs no special handling.

Its drawbacks are that the same dependency cannot have different tags in different projects without more syntax, and that the list is separate from the dependencies, so an entry can outlive the dependency it names.

This RFC prefers `dependenciesMeta` because it is where pnpm already keeps per-dependency settings, and `pnpm remove` keeps it accurate. Both forms could share the selector syntax.

### A map of groups in `package.json`

`"dependencyGroups": { "build": ["vite", "sass"] }` is also more compact. It adds a top-level field, and it has the same problem of entries that outlive their dependencies. The name is also taken: pnpm's documentation calls `dependencies`, `devDependencies`, and `optionalDependencies` dependency groups.

### New dependency fields

A `buildDependencies` field would need support from every tool that reads `package.json`. A dependency would also have to live in exactly one field, while `vite` can serve both the build and the tests.

### No new feature

A script can hold the selectors:

```json
{
  "scripts": {
    "install:build": "pnpm install --filter '.>:prod' --filter '.>vite' --filter '.>sass'"
  }
}
```

This removes the duplication between workflows and is enough for many single-project repositories. It fits workspaces less well, because one script has to list the tools of every project.

### `:build` instead of `#build`

Reusing the `:` of `:prod` and `:dev` would put user-defined names and built-in keywords in one namespace. Any keyword pnpm adds later could then collide with an existing tag.

## Implementation

The change is in the `pnpm/pnpm` repository:

- **Selector parsing** (`cli_args/dependency_selector.rs`): parse `#<tag>` into `DependencySelector`, and validate it.
- **Matching** (`direct_dependency_filter.rs`): `DirectDependencyRule` currently matches a group and an alias from the lockfile importer. It also needs the tags from the manifest of that project.
- **Manifest** (`package-manifest`): read and validate `dependenciesMeta.*.tags`.
- **Lockfile freshness** (`lockfile/src/freshness`): ignore `tags` when comparing `dependenciesMeta`.
- **`verifyDepsBeforeRun`**: evaluate recorded tag selectors against the current manifests.
- **Documentation**: the filtering and `package.json` pages.

Projects that do not use tags are unaffected. Released versions of pnpm accept the field in `package.json` and ignore it, apart from the v9 lockfile comparison described above.

## Prior Art

- **Python dependency groups** ([PEP 735](https://peps.python.org/pep-0735/)) are named lists of requirements in `pyproject.toml`. A group can include other groups. They declare the dependencies themselves, while tags label dependencies that are declared elsewhere.
- **Bundler groups** (`group :test do … end`) also attach names to dependencies, and one gem can belong to several groups. Bundler installs all groups by default, and a setting excludes some. A group can also be marked optional, which this RFC avoids: whether a plain `pnpm install` installs a dependency should not depend on its tags.

## Unresolved Questions and Bikeshedding

- Should tags live in `dependenciesMeta`, in `pnpm-workspace.yaml`, or in both?
- Is there enough demand beyond what a script covers?
- Is `#` the right separator? It has to be quoted in some positions in a shell, but the `>` of these selectors already requires quotes.
- Should `pnpm add` get a flag that sets tags? `--tag` already means a dist-tag in other commands.
- Should other commands, such as `pnpm update` and `pnpm outdated`, accept tags? This RFC leaves them out until they support dependency selectors.
- Should a selector be able to exclude a tag, as in "everything except `lint`"? Dependency selectors do not support exclusion today.
