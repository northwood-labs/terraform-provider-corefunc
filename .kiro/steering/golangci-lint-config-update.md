---
# @config-manager:start golangci-lint-config-update-frontmatter
inclusion: auto
name: golangci-lint-config-update
description: Update and repair the golangci-lint configuration file (.golangci.yml) after a golangci-lint upgrade. Use when upgrading golangci-lint, when `golangci-lint config verify` reports errors, or when asked to refresh, migrate, or fix the golangci-lint configuration.
# @config-manager:end golangci-lint-config-update-frontmatter
---

<!-- @config-manager:start golangci-lint-config-update -->
## Updating the golangci-lint configuration

Follow this procedure to bring a `.golangci.yml` file in line with the latest `golangci-lint` release. The goal is to preserve the existing meaning of the configuration so that updating it does not trigger unexpected changes in `*.go` files.

## Rules

* Install and upgrade `golangci-lint` with Homebrew only. NEVER EVER install it with `go install`.
* Do not treat the reference configuration as a source of truth. Use the JSON Schema and the official documentation instead.
* If a linter, formatter, or option has been deprecated or removed, stop and ask the user whether to switch from the existing tool to the newer one. Do not choose a replacement on your own.
* Preserve intent. A change that enables, disables, or alters the scope of a linter is a behavior change, not a fix. Ask before making one.
* Change only what `golangci-lint config verify` or a deprecation requires.
* The one exception is adding newly available linters to `linters.enable` as comments, as described in [Adding new linters](#adding-new-linters).

## Procedure

1. Update Homebrew, then upgrade `golangci-lint`:

    ```bash
    brew update
    brew upgrade golangci-lint
    ```

2. Locate the configuration file. It is normally `.golangci.yml` in the repository root. In the `northwood-labs/.github` repository, the source template is `configs/templates/golangci.yml`, and `.golangci.yml` files in other repositories are generated from it. Edit the template, not a generated copy.

3. Verify the configuration against the installed version:

    ```bash
    golangci-lint config verify --config .golangci.yml
    ```

4. If verification reports issues, research each one using the sources below, then correct the configuration.

5. Re-run `golangci-lint config verify` until it reports no errors. That is the success condition.

6. Add any newly available linters to `linters.enable` as comments, as described below. Then run `golangci-lint config verify` once more.

## Adding new linters

Each release can add linters. Make every available linter visible in `linters.enable`, either enabled or as a commented-out entry, so that a person can decide whether to turn it on.

1. List every linter the installed version knows about, ignoring any configuration file:

    ```bash
    golangci-lint linters --no-config --json
    ```

   The output has `Enabled` and `Disabled` arrays. Combine them. Each entry has a `name` and a `deprecated` flag.

2. Compare those names against `linters.enable`. A linter counts as already listed if it appears as an active value (`- name`) or as a comment (`# - name`).

3. For each linter that is not listed and is not deprecated, add a commented entry in the form `# - name`.

4. Place each new entry in case-insensitive alphanumeric order among the existing entries, active and commented alike. Compare names only, ignoring the leading `# - `.

5. Leave every existing entry exactly where it is, including existing comments. Do not enable, disable, reorder, or reformat anything else.

6. Keep new entries inside the `@config-manager:start linters-enable` and `@config-manager:end linters-enable` markers.

7. Do not add deprecated linters. List them in your report instead, and follow the deprecation rule above if one is already in use.

8. Do not add `linters.settings` entries for new linters. A commented-out linter needs no settings.

## Sources

Use these in this order:

1. The latest JSON Schema, which is authoritative for what keys and values are valid: <https://golangci-lint.run/jsonschema/golangci.jsonschema.json>
2. The official documentation. Its sitemap lists every page, so find the relevant linter, formatter, or settings page there: <https://golangci-lint.run/sitemap.xml>
3. The reference configuration, only to understand the meaning and format of a value. It is not a source of truth and may contain values that do not apply to the installed version: <https://github.com/golangci/golangci-lint/raw/master/.golangci.reference.yml>

Cite the source you used for each change when you report back to the user.

## Reporting

When finished, report:

* The installed `golangci-lint` version.
* Each change made, with the verify message it resolved and the source consulted.
* Any deprecations you stopped on and the question you asked.
* Each linter added as a comment, and any deprecated linters you skipped.
<!-- @config-manager:end golangci-lint-config-update -->
