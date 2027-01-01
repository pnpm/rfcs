# Selecting dependencies by purpose

> **Status: undecided.** This RFC compares three designs for the same feature. One has to be chosen before ratification. The author leans towards [option A](#option-a-named-catalogs).

## Summary

Let `pnpm install --filter` select direct dependencies by what they are for, such as building or testing, without listing their names. The options differ in where the grouping is declared:

- **A. Named catalogs:** `--filter '.>catalog:build'` selects the dependencies that reference the `build` catalog.
- **B. Tags in `package.json`:** `--filter '.>#build'` selects the dependencies that `dependenciesMeta` tags with `build`.
- **C. Tags in `pnpm-workspace.yaml`:** the same selector as B, with the tags in a `dependencyTags` setting.

None of them changes what an install without such a selector does.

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

The need predates dependency selectors. The [`buildDependencies` proposal](https://github.com/orgs/pnpm/discussions/15791) asks for a way to install what a build needs without linters and formatters.

## Detailed Explanation

### Rules shared by all options

The new selectors are another form of the dependency part of a `--filter` selector, so the existing rules apply:

- The project part works as before. `'app...>…'` selects from `app` and the workspace projects it depends on.
- Several selectors add up. A dependency has to match only one of them.
- A selector that matches no direct dependency of the projects it selects fails with `ERR_PNPM_NO_MATCHING_DEPENDENCY`, so a misspelled group is reported.
- Only direct dependencies are selected. Each one is installed with all of its own dependencies.
- Only `pnpm install` accepts the selector.

Because selectors add up, a dependency does not need to be in every group that uses it. A test job that also needs the build tools selects both groups.

### Option A: named catalogs

The catalog a dependency references is its group:

```yaml
# pnpm-workspace.yaml
catalogs:
  build:
    '@vitejs/plugin-react': 6.4.0
    path-to-regexp: 6.3.0
    sass: ^1.95.1
    vite: 8.4.6
  test:
    semver: 7.8.6
  translations:
    '@crowdin/cli': 4.14.2
    '@pnpm/website.docs.docs-builder': 0.8.0
    '@pnpm/website.pnpm-website': 1.16.0
    '@pnpm/website.sections.install-guide': 0.7.0
```

```json
{
  "devDependencies": {
    "sass": "catalog:build",
    "semver": "catalog:test",
    "vite": "catalog:build"
  }
}
```

```sh
# Deploy
pnpm install --filter '.>:prod' --filter '.>catalog:build'
# CI
pnpm install --filter '.>:prod' --filter '.>catalog:build' --filter '.>catalog:test'
# Translation upload
pnpm install --filter '.>catalog:translations'
```

`docs-builder` is a production dependency that the translation job also needs. Being in the `translations` catalog does not stop `:prod` from selecting it.

**Selector.** `catalog:<name>` matches a direct dependency whose specifier is `catalog:<name>`. `catalog:` and `catalog:default` both match the default catalog. A group can follow the name, as in `catalog:build:dev`. The selector compares references, not versions: a dependency declared as `8.4.6` does not match, even if the `build` catalog has the same entry.

**Syntax conflict.** Most `catalog:<name>` selectors are rejected today with `ERR_PNPM_INVALID_DEPENDENCY_SELECTOR`. `catalog:prod`, `catalog:dev`, and `catalog:optional` are not: they select a package named `catalog` in that group. They would have to change meaning, because `prod` and `dev` are likely catalog names. That package can still be selected with `.>catalog`.

**Lockfile.** No change. Lockfiles already record the `catalog:<name>` specifier of each direct dependency, which is all the selector needs.

**Advantages**

- It needs no new setting or field.
- The group is visible in `package.json`, next to the dependency.
- Named catalogs are already used this way. [Categorize Your Dependencies](https://antfu.me/posts/categorize-deps) recommends grouping dependencies by purpose with catalogs, for easier reviews and upgrades. The selector would make those groups usable in installs.

**Limits**

- A dependency has one group per project, because it has one specifier.
- Grouping by purpose competes with grouping by version. A dependency on `catalog:react18` cannot also be in `build`.
- If two projects need the same package for different purposes, its version is declared in two catalogs and can drift.
- A dependency has to use a catalog to be grouped.
- Regrouping a dependency changes its specifier. It edits `package.json`, `pnpm-workspace.yaml`, and the lockfile even if the version stays the same, and a frozen install fails until the lockfile is updated.

### Option B: tags in `package.json`

`dependenciesMeta.<name>.tags` lists the groups of a dependency:

```json
{
  "devDependencies": {
    "@crowdin/cli": "4.14.2",
    "sass": "^1.95.1",
    "semver": "7.8.6",
    "vite": "8.4.6"
  },
  "dependenciesMeta": {
    "@crowdin/cli": { "tool": true, "tags": ["translations"] },
    "sass": { "tags": ["build"] },
    "semver": { "tags": ["test"] },
    "vite": { "tags": ["build"] }
  }
}
```

```sh
# Deploy
pnpm install --filter '.>:prod' --filter '.>#build'
# CI
pnpm install --filter '.>:prod' --filter '.>#build' --filter '.>#test'
# Translation upload
pnpm install --filter '.>#translations'
```

**Declaration.** `tags` is an array of strings. A tag name consists of ASCII letters, digits, `-`, and `_`, and is case-sensitive. Any other value is an error that names the project and the dependency. pnpm gives no tag a built-in meaning.

**Selector.** `#<tag>` goes after the name and before the group:

```text
<project>>[<name or glob>][#<tag>][:prod|:dev|:optional]
```

The parts narrow each other, so `.>@vitejs/*#build` selects dependencies that match the glob and have the tag. `#` cannot appear in a valid npm package name, so no working selector changes meaning. `:build` would be shorter, but any keyword pnpm adds next to `:prod` and `:dev` could then collide with a tag.

**Lockfile.** Tags do not influence resolution, so changing one should not make a lockfile outdated:

- Lockfile v13 records only the `injected`, `optional`, and `tool` flags, so it needs no change.
- Lockfile v9 copies `dependenciesMeta` verbatim, and a frozen install compares it with `package.json`. With pnpm 12.30.1, adding a tag makes `pnpm install --frozen-lockfile` fail with `ERR_PNPM_OUTDATED_LOCKFILE`.

For v9, pnpm should ignore `tags` in that comparison but keep writing them. Leaving them out would make a frozen install fail on released versions of pnpm, which compare the whole object. pnpm has to read tags from `package.json`, because the copy in the lockfile can be out of date.

**Advantages**

- A dependency can have any number of tags, and different tags in different projects.
- Tags do not affect how versions are declared, so every dependency can have one.
- `pnpm remove` already deletes the `dependenciesMeta` entry of a dependency, and the tags with it.

**Limits**

- It is verbose, with an entry for each tagged dependency.
- A dependency that many projects share is tagged in each of them.
- It needs the lockfile v9 exception above. Until every user of a repository has a version with that exception, changing a tag still requires a lockfile update.

### Option C: tags in `pnpm-workspace.yaml`

A `dependencyTags` setting maps each tag to names and globs:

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

The commands, the selector syntax, and the tag names are the same as in option B.

**Declaration.** Each value is an array of patterns in the syntax `--filter` uses for dependency names. A pattern is matched against the name a dependency has in `package.json`, so an aliased dependency is matched by its alias. The setting applies to the direct dependencies of every project in the workspace. There is no per-project override: the project part of the selector limits which projects are considered.

**Unused entries.** A pattern that matches no dependency is not an error, because the dependency may have been removed from the last project that used it. A selector whose tag matches nothing still fails. An undefined tag is reported as undefined rather than as unmatched.

**Lockfile.** No change. The setting does not influence resolution and is not recorded.

**Advantages**

- It is the shortest form, and a glob can cover a family of packages.
- A dependency that many projects share is tagged once.
- A dependency can have any number of tags, and every dependency can have one.
- Changing a tag edits one file and does not affect the lockfile.

**Limits**

- It is a new setting to learn.
- A package cannot have different tags in different projects.
- The names are listed apart from the dependencies. Someone who adds a build plugin has to know about the setting, and entries can outlive the dependencies they name.

### Comparison

| | A. Catalogs | B. `dependenciesMeta` | C. `dependencyTags` |
| --- | --- | --- | --- |
| New configuration | none | a field | a setting |
| Groups per dependency | one | many | many |
| Can differ between projects | yes, but the version is then declared twice | yes | no |
| Shared dependency | one catalog entry, one reference per project | tagged in every project | tagged once |
| Globs in the declaration | no | no | yes |
| Dependencies that can be grouped | those that use a catalog | all | all |
| Independent of version grouping | no | yes | yes |
| Group visible in `package.json` | yes | yes | no |
| Lockfile after regrouping | changes | v9 changes, v13 does not | does not change |
| Main cost for pnpm | the `catalog:prod` syntax conflict | the v9 comparison | the setting |

## Rationale and Alternatives

Option A is the smallest addition, and it builds on a way people already organize catalogs. Its main limit, one group per dependency, matters less than it seems, because selectors add up: all three pnpm.io jobs work with one group each. It also does not rule out adding tags later if that limit turns out to matter.

Option C is the better choice if grouping by version and grouping by purpose have to coexist, which is likely in large workspaces. Option B is the better choice if the same package needs different tags in different projects.

Other alternatives:

- **No new feature.** A script such as `"install:build": "pnpm install --filter '.>:prod' --filter '.>vite'"` removes the duplication between workflows. It is enough for many single-project repositories. In a workspace, one script would have to list the tools of every project.
- **New dependency fields.** A `buildDependencies` field would need support from every tool that reads `package.json`, and a dependency would still have only one group.
- **A map of groups in `package.json`.** This is option C for each project separately. It adds a top-level field, and its entries can also outlive the dependencies they name.

## Implementation

The change is in the `pnpm/pnpm` repository. All options extend the selector parser (`cli_args/dependency_selector.rs`), the matching rule (`direct_dependency_filter.rs`), and the documentation of `--filter`. Beyond that:

- **Option A** passes the specifier recorded in the lockfile importer to the rule, which currently sees only the group and the name.
- **Option B** reads and validates the tags in `package-manifest`, passes them to the rule, and ignores `tags` in the `dependenciesMeta` comparison in `lockfile/src/freshness`.
- **Option C** adds the setting and passes the patterns of the selected tag to the rule.

pnpm records the selectors of a filtered install, and `verifyDepsBeforeRun` checks the installed dependencies against them. In all options, the same selector can match different dependencies after a configuration change, so the check has to use the current groups. This matters most for option C, where neither `package.json` nor the lockfile changes.

## Prior Art

- **Python dependency groups** ([PEP 735](https://peps.python.org/pep-0735/)) are named lists of requirements in `pyproject.toml`, and a group can include other groups. Like option A, they declare the version together with the group.
- **Bundler groups** (`group :test do … end`) attach names to dependencies, and one gem can belong to several groups. Bundler installs all groups by default, and a setting excludes some.

## Unresolved Questions and Bikeshedding

- **Which option?** It helps to know how named catalogs are used today: by purpose, by version, or both in the same workspace.
- Is there enough demand beyond what a script covers?
- For option A, is it acceptable to change the meaning of `catalog:prod`, `catalog:dev`, and `catalog:optional` in a minor release?
- For options B and C, is `#` the right separator?
- Should `pnpm update` accept these selectors? [Allow filtering for catalogs](https://github.com/orgs/pnpm/discussions/15950) asks to leave a catalog out of an update. That needs dependency selectors in `pnpm update`, and a way to exclude with them. This RFC covers neither.
