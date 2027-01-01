# Dependency tags

## Summary

Let `pnpm install --filter` select direct dependencies by tag, so that a command can say what the dependencies are for without listing their names:

```sh
pnpm install --filter '.>:prod' --filter '.>#build'
```

A dependency gets its tags from two places:

- **The `dependencyTags` setting** in `pnpm-workspace.yaml` maps a tag to dependency names and globs.
- **Named catalogs.** A dependency declared as `catalog:build` has the tag `build`.

```yaml
# pnpm-workspace.yaml
dependencyTags:
  build: [vite, sass, '@vitejs/*']

catalogs:
  test:
    vitest: ^4.0.0
```

Tags only affect selection. An install without a tag selector behaves as if they were not there.

## Motivation

Since v12.29.0, `pnpm install` can [install only some direct dependencies](https://github.com/pnpm/pnpm/blob/main/pnpm/docs/filtering.md#dependency-selectors) of a project. A CI job can skip everything it does not use. The job has to name each dependency it needs, though, unless `:prod`, `:dev`, `:optional`, or a name glob happens to describe the set.

[pnpm/pnpm.io#1012](https://github.com/pnpm/pnpm.io/pull/1012) applies this to three jobs:

| Job | Installs |
| --- | --- |
| Deploy | `:prod`, `vite`, `@vitejs/plugin-react`, `sass`, `path-to-regexp` |
| CI | the same, and `semver` |
| Translation upload | `@crowdin/cli`, `@pnpm/website.sections.install-guide`, `@pnpm/website.docs.docs-builder`, `@pnpm/website.pnpm-website` |

This has two problems:

- **The list is duplicated.** Adding a build plugin means updating every workflow that builds the site.
- **The list is far from the dependencies.** Nothing in the project's own configuration tells the person adding the plugin that those workflows exist.

With tags, the project declares the groups once:

```yaml
dependencyTags:
  build: [vite, '@vitejs/*', sass, path-to-regexp]
  test: [semver]
  translations:
    - '@crowdin/cli'
    - '@pnpm/website.docs.docs-builder'
    - '@pnpm/website.pnpm-website'
    - '@pnpm/website.sections.install-guide'
```

```sh
# Deploy
pnpm install --filter '.>:prod' --filter '.>#build'
# CI
pnpm install --filter '.>:prod' --filter '.>#build' --filter '.>#test'
# Translation upload
pnpm install --filter '.>#translations'
```

The need predates dependency selectors. The [`buildDependencies` proposal](https://github.com/orgs/pnpm/discussions/15791) asks for a way to install what a build needs without linters and formatters.

### Why named catalogs create tags

Some workspaces already group dependencies by purpose with named catalogs, as [Categorize Your Dependencies](https://antfu.me/posts/categorize-deps) describes. They should not have to repeat those groups in a second setting.

Catalogs are not enough on their own. They exist to share versions between projects, so a single-package project would have to move its versions out of `package.json` only to give them a group. The setting covers those projects.

## Detailed Explanation

### The `dependencyTags` setting

`dependencyTags` maps each tag to an array of patterns, in the syntax `--filter` uses for dependency names.

- A pattern is matched against the name a dependency has in `package.json`. An aliased dependency is matched by its alias.
- The setting applies to the direct dependencies of every project in the workspace.
- A dependency can have any number of tags.
- A pattern that matches no dependency is not an error.

### Tags from named catalogs

A direct dependency whose specifier is `catalog:<name>` has the tag `<name>`.

- **The reference creates the tag, not the catalog entry.** A dependency declared as `8.4.6` does not get the tag `build`, even if the `build` catalog has an entry for it. Projects that take the same package from different catalogs therefore get different tags for it.
- **The default catalog creates no tag.** In a workspace that uses it for most dependencies, the tag would select nearly everything.
- **Both sources add up.** If a `build` tag and a `build` catalog exist, `#build` selects the dependencies of both. A dependency on `catalog:react18` can also be listed under `build`.

### Tag names

A tag name is case-sensitive, is not empty, and contains no whitespace and none of `#`, `:`, `>`, `*`, `?`, and `!`. pnpm gives no tag a built-in meaning.

An invalid name in `dependencyTags` is an error. A named catalog whose name is not a valid tag name keeps working as a catalog and creates no tag.

### Selecting by tag

The dependency part of a selector gains an optional `#<tag>`, after the name and before the dependency type:

```text
<project>>[<name or glob>][#<tag>][:prod|:dev|:optional]
```

| Selector | Selects |
| --- | --- |
| `.>#build` | dependencies tagged `build` |
| `.>@vitejs/*#build` | dependencies tagged `build` whose name matches `@vitejs/*` |
| `.>#build:dev` | `devDependencies` tagged `build` |
| `app...>#build` | dependencies tagged `build` in `app` and the workspace projects it depends on |

The parts of one selector narrow each other. Several selectors add up, so a dependency does not need every tag that uses it: a test job that also needs the build tools selects both tags.

The existing rules of dependency selectors apply:

- Only direct dependencies are selected. Each one is installed with all of its own dependencies.
- A selector that matches no direct dependency of the projects it selects fails with `ERR_PNPM_NO_MATCHING_DEPENDENCY`. If neither `dependencyTags` nor a named catalog defines the tag, the error says so.
- Only `pnpm install` accepts the selector.

`#` cannot appear in a valid npm package name, so no working selector changes meaning.

### Lockfile

The lockfile format does not change:

- `dependencyTags` does not influence resolution and is not recorded. Editing it does not make the lockfile outdated.
- The lockfile already records the `catalog:<name>` specifier of each direct dependency.

Moving a dependency to another catalog still changes the lockfile, as it does today.

### `verifyDepsBeforeRun`

pnpm records the selectors of a filtered install, and `verifyDepsBeforeRun` checks the installed dependencies against them. The check has to use the current tags. After an install of `.>#build`, adding a dependency to `build` in `dependencyTags` has to count as a missing dependency, although neither `package.json` nor the lockfile changed.

### Drawbacks

- **Tags from catalogs are implicit.** Someone who adds a `test` catalog only to manage versions also adds its dependencies to `#test`. The usual cost is that a filtered install contains more than it needs.
- **The names in `dependencyTags` are separate from the dependencies.** Someone who adds a build plugin has to know about the setting, and an entry can outlive the dependency it names.
- **`dependencyTags` cannot give a package different tags in different projects.** The project part of the selector limits which projects are considered, and catalog references can differ between projects.

## Rationale and Alternatives

### Comparison

| | This proposal | Only catalogs | `dependenciesMeta` |
| --- | --- | --- | --- |
| New configuration | a setting, optional with catalogs | none | a field |
| Tags per dependency | many | one | many |
| Can differ between projects | through catalogs | yes, but the version is then declared twice | yes |
| Shared dependency | tagged once | one catalog entry, one reference per project | tagged in every project |
| Globs in the declaration | yes | no | no |
| Dependencies that can be tagged | all | those that use a catalog | all |
| Lockfile after changing a tag | no change through the setting | changes | v9 changes, v13 does not |

### Only catalogs

A `.>catalog:build` selector could match the dependencies that reference the `build` catalog, without a new setting. It was not chosen for these reasons:

- Single-package projects would need catalogs only for grouping.
- Grouping by purpose would compete with grouping by version. A dependency on `catalog:react18` could not also be in `build`.
- `.>catalog:prod`, `.>catalog:dev`, and `.>catalog:optional` already select a package named `catalog` of that dependency type. They would have to change meaning, because `prod` and `dev` are likely catalog names.

### Tags in `dependenciesMeta`

```json
{
  "dependenciesMeta": {
    "sass": { "tags": ["build"] },
    "vite": { "tags": ["build"] }
  }
}
```

This keeps the tags next to the dependencies, and `pnpm remove` deletes them with the dependency. It was not chosen for these reasons:

- It is verbose, and a dependency that many projects share is tagged in each of them.
- Lockfile v9 copies `dependenciesMeta` verbatim, and a frozen install compares it with `package.json`. With pnpm 12.30.1, adding a tag makes `pnpm install --frozen-lockfile` fail with `ERR_PNPM_OUTDATED_LOCKFILE`. pnpm could ignore tags in that comparison, but released versions would still fail.

It can be added later as another source of tags if projects need to tag the same package differently.

### Only the setting

Leaving catalogs out would make every tag explicit. Workspaces that already group catalogs by purpose would then declare each group twice. Adding catalogs as a source later could also change what an existing selector installs, so this RFC specifies both sources together.

### Other alternatives

- **No new feature.** A script such as `"install:build": "pnpm install --filter '.>:prod' --filter '.>vite'"` removes the duplication between workflows. It is enough for many single-package projects. In a workspace, one script would have to list the tools of every project.
- **New dependency fields.** A `buildDependencies` field would need support from every tool that reads `package.json`, and a dependency would have only one group.
- **`dependencyGroups` instead of `dependencyTags`.** "Group" is the familiar word from Python and Bundler, and "tag" can be mistaken for a dist-tag. But pnpm already has a [`python.groups`](https://github.com/pnpm/pnpm/blob/main/pnpm/docs/python.md#pythongroups) setting, which chooses what a plain install includes. Tags never affect a plain install. Parts of pnpm's documentation also call `dependencies`, `devDependencies`, and `optionalDependencies` dependency groups.
- **`:build` instead of `#build`.** User-defined tags and the built-in `:prod` and `:dev` would share a namespace, so a keyword that pnpm adds later could collide with a tag.

## Implementation

The change is in the `pnpm/pnpm` repository:

- **Setting:** read and validate `dependencyTags`.
- **Selector parsing** (`cli_args/dependency_selector.rs`): parse `#<tag>`.
- **Matching** (`direct_dependency_filter.rs`): the rule currently sees the type and the name of each direct dependency in the lockfile importer. It also needs the patterns of the selected tag and the recorded specifier, to recognize `catalog:<name>`.
- **`verifyDepsBeforeRun`:** detect that a change of `dependencyTags` affects a recorded selector.
- **Documentation:** the filtering, catalogs, and settings pages.

Projects that do not use tag selectors are unaffected.

## Prior Art

- **Python dependency groups** ([PEP 735](https://peps.python.org/pep-0735/)) are named lists of requirements in `pyproject.toml`, and a group can include other groups. They declare the version together with the group, as named catalogs do.
- **Bundler groups** (`group :test do … end`) attach names to dependencies, and one gem can belong to several groups. Bundler installs all groups by default, and a setting excludes some. A group can also be marked optional, which this RFC avoids: whether a plain `pnpm install` installs a dependency should not depend on its tags.

## Unresolved Questions and Bikeshedding

- Is it surprising that a catalog used only for versions creates a tag?
- Is there enough demand beyond what a script covers?
- Is the overlap with dist-tags confusing enough to prefer another name, such as `dependencyLabels`?
- Is `#` the right separator?
- Should `pnpm update` accept these selectors? [Allow filtering for catalogs](https://github.com/orgs/pnpm/discussions/15950) asks to leave a catalog out of an update. That needs dependency selectors in `pnpm update`, and a way to exclude with them. This RFC covers neither.
