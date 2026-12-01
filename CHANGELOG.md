# Changelog

Notable changes to the Ed-Fi SDK for AI Assistants. Versions follow the Ed-Fi
[software versioning](https://docs.ed-fi.org/community/sdlc/code-contribution-guidelines/software-versioning)
guidelines (`x.y.z`).

## Unreleased

### Added

- **`ed-fi-api-spec` skill: Data Standard 6.1**, next to 5.2. The skill tells the assistant to read the host's
  version from `dataModels` in the Discovery API (or ask the developer) and open that version's index. 6.1 has
  192 resources (5.2 has 153); student and staff demographics, contact information and identification codes
  move to their own resources, and TPDM moves into the `ed-fi` namespace. The generator takes
  `--data-standard` for synonyms that differ by version, such as "address".
- **`ed-fi-api-spec` skill: upgrade guides for 5.2 to 6.0 and 6.0 to 6.1** (`whats-new-v60.md`,
  `whats-new-v61.md`), each with a migration checklist. Built from the Ed-Fi "What's New", "API Changes" and
  migration guide pages and checked against the 5.2 and 6.1 specifications, which add changes those pages
  leave out (education organization identification codes, student `visas` and `identificationDocuments`,
  EPDM rating renames) and correct some field names.
- **`ed-fi-extension-builder` skill:** guidance for extending the Data Standard on Ed-Fi API 8.1 and newer:
  deciding whether an extension is needed, modeling it in MetaEd (new entities, associations, descriptors,
  additions to core resources and common types), running the MetaEd build from the command line, fixing build
  errors, and reviewing extension source against shared modeling rules adapted from `review-model-pr`. Worked
  through the Alternative Education Program and Student Transcript examples, both built with MetaEd 4.9.0. On
  an extension with 13 planted defects, the review found 13 with the skill and 8 without it. Deploying to
  the local Ed-Fi API (staging, claims fragments, reset and start) and verifying with API calls, tested with
  both examples on Ed-Fi API 8.1. The Student Transcript example fails to start as written (its
  `ClassRanking` common extension); the skill explains the cause and how to deploy without it. On 12 test
  prompts, 10 passed with the skill and 3 without it in Claude Code, and 10 and 2 in GitHub Copilot; after
  fixes to the skill, 11 passed in each, and the twelfth passed with `ed-fi-api-spec` installed too
  ([results](docs/skills/extension-builder-test-results.md)). Installation and usage are in
  [Installing and using the Ed-Fi SDK for AI](docs/skills/using-the-skills.md).
- **`ed-fi-extension-review` skill:** the review of extension source, moved out of `ed-fi-extension-builder`
  into a skill of its own, as `review-model-pr` is for the core model. Both skills carry the same rules and
  build files, and a check in the pull request workflow (`npm run check:shared`) fails when the copies
  differ.
- **Extension deployment to a host:** `ed-fi-extension-builder` now also covers a host's own environment (a
  server, containers or a cloud deployment): the schema manifest, provisioning a new database with
  `api-schema-tools`, and the Configuration Service claims settings. Provisioning was tested; the rest follows
  the Ed-Fi API 8.1 documentation.
- **Spec lookup comparison results** ([`docs/spec-lookup-results.md`](docs/spec-lookup-results.md)) and the
  scripts to repeat it (`eng/spec-lookup-comparison/`). On 29 lookup tasks in Claude Code, the spec skill scored
  100%, tied with keyword search and ahead of no spec help (97%), with five times fewer invented names. GitHub
  Copilot gives the same result (100%, 100% and 88%). ADR 0001 is accepted with option B.
- **`ed-fi-api-client` skill:** field names that assistants often get wrong: Data Standard 4 names (`parents`,
  `periodSequence`) and data model names (`studentUSI`) instead of the Data Standard 5 API names. New test
  prompt T11 passes 3/3 in Claude Code with the skill and 0/3 without it.
- **`ed-fi-oneroster-client` skill:** guidance for writing and debugging clients of the Ed-Fi OneRoster API
  (OneRoster 1.2 Rostering served from an Ed-Fi ODS): tokens from the ODS/API, OneRoster scopes, Discovery,
  paging and rate limits, the `imsx` error format, the scheduled data refresh, and how OneRoster records map
  back to the ODS/API. Includes test prompts.

### Changed

- **`ed-fi-api-spec` skill:** the 5.2 index moved from `references/` to `references/ds-5.2/`. Regenerate any
  local copy that includes host extensions into the folder of the host's version.

## 1.0.0 (2026-10-29)

First release of the SDK as [Agent Skills](https://agentskills.io), replacing the earlier MCP server (kept in
the `original-sdk-as-mcp-server` release).

### Added

- **`ed-fi-api-client` skill:** guidance for writing, reviewing and debugging Ed-Fi API clients, for ODS/API 7.x
  and Ed-Fi API 8.1 and newer:
  - authentication and token handling, the Discovery API, and URL structure;
  - push integrations: dependency order, POST as upsert, PUT and DELETE by `id`, descriptors, references, dates,
    ETags, and cascading key updates;
  - pull integrations: offset and cursor paging, partitions, change queries, deletes and key changes, and an
    incremental sync algorithm;
  - error diagnosis for `400`–`5xx` responses, with retry and logging guidance;
  - 21 shared rules (discovery, authentication, push, pull, errors) used both to build code and to review it.
- **`ed-fi-api-spec` skill:** a Markdown index of the Ed-Fi Resources and Descriptors specifications (Data Standard
  5.2), so assistants can look up resources without loading the full OpenAPI specification. Each resource file
  lists the natural key (from the GET query parameters marked `x-Ed-Fi-isIdentity`), the required fields, the
  fields to supply in each reference, the fields of nested collections, the endpoints, and whether `PUT` can
  change the resource's identifying values.
- **Spec knowledge graph generator** (`eng/spec-knowledge-graph/`): regenerates the `ed-fi-api-spec` content
  from an Ed-Fi host's metadata, including that host's extensions, with a fixture-based test.
- **Install and usage guide** (`docs/skills/using-the-skills.md`) for Claude Code and GitHub Copilot, with the
  GitHub CLI (`gh skill`), the `skills` CLI or a manual copy.
- Skill authoring guide, test prompts and test results for each skill.

### Verification

- `ed-fi-api-client`: 10/10 test prompts pass in Claude Code (5/10 without the skill) and 10/10 in GitHub
  Copilot (4/10 without the skill). The four prompts that depend on authentication pass again in both
  assistants after the Ed-Fi API 8.1 changes. Code that Claude Code wrote with the skill ran unchanged against
  the Ed-Fi API 8.1 pilot test kit (8.1 pre-release).
- `ed-fi-api-spec`: 12/12 test prompts pass in Claude Code (10/12 without the skill) and 10/12 in GitHub
  Copilot.

### Removed

- The MCP server under `sdk-as-mcp/`, superseded by the skills. The `original-sdk-as-mcp-server` release keeps
  its code.
