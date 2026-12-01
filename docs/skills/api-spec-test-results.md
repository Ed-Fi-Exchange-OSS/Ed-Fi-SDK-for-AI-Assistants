# API spec lookup skill: test results

Results of the [test prompts](api-spec-test-prompts.md) (FR-REL-1, FR-REL-2).

> **Runs 1 and 2 used an earlier version of the generated content** that derived natural keys from the request
> schemas (identity fields plus required references), which the specification can't support. Runs 3 and 4 used
> content without natural keys. **Run 5** adds natural keys again, now from the GET query parameters marked
> `x-Ed-Fi-isIdentity`, and re-runs the prompts about keys.

## Run 1 · Claude Code · 2026-10-22

- **Harness:** Claude Code, headless (`claude -p`), default model, fresh session per prompt.
- **Conditions:** *with skill* (`ed-fi-api-spec` installed in the project's `.claude/skills/`) and *without
  skill* (empty project). The API Client skill was not installed in either condition.
- **Restrictions:** file writes, shell and web access disabled in both conditions, so answers come from the
  model plus, when installed, the skill.
- **Skill invocation:** the skill was invoked automatically in all 10 prompts.

### Summary

| Test | Topic | With skill | Without skill |
|---|---|---|---|
| T1 | Exact resource: natural key and required fields | ✅ Pass | ✅ Pass |
| T2 | Natural language: enrollment | ✅ Pass | ✅ Pass |
| T3 | Synonym: parents and guardians | ✅ Pass | ❌ Fail |
| T4 | Daily attendance vs. section attendance | ✅ Pass | ✅ Pass |
| T5 | Descriptors | ✅ Pass | ✅ Pass |
| T6 | Keys inside a reference | ✅ Pass | ❌ Fail |
| T7 | Synonym: test scores | ✅ Pass | ✅ Pass |
| T8 | Key changes | ✅ Pass | ❌ Fail |
| T9 | Change-query endpoints | ✅ Pass | ✅ Pass |
| T10 | Limits: extensions | ✅ Pass | ✅ Pass |
| **Total** | | **10 / 10** | **7 / 10** |

### What the skill changed

The three failures without the skill come from mixing in older Data Standard versions:

| Test | Without the skill | With the skill |
|---|---|---|
| T3 | `/ed-fi/parents` and `studentParentAssociations` (Data Standard 4 names) | `contacts` and `studentContactAssociations`, with their keys |
| T6 | `gradingPeriodReference` with `periodSequence` (Data Standard 4) | `gradingPeriodName`, as in Data Standard 5.2 |
| T8 | "Usually no": delete and recreate the section, re-pointing its dependents | Yes: `sections` allows key changes with PUT (cascading key updates); notes the host can turn it off |

Passing *without skill* answers still had gaps the skill avoided: T5 listed a `gradeLevelDescriptor` field on
`studentSectionAssociation` that does not exist, T7 listed `namespace` as a separate key field of
`studentAssessments`, and T9 said the natural key of `studentSchoolAssociations` cannot change (it can).
Without the skill the assistant also hedged most answers ("from memory, check against your spec").

With the skill, answers were grounded in the resource file and stated the limits that apply (descriptor values
come from the target API; extensions are not indexed). In T10 it found only the core `busRouteDescriptors` and
did not invent fields for the extension.

### Issue found and fixed

In four prompts (T1, T6, T8, T9) the assistant first tried to open a singular file name (`grade.md`,
`section.md`), failed, and then searched the index. `SKILL.md` now says files use the plural collection name.
A rerun of those four prompts opened the right file on the first try: 2 tool calls instead of 4, and about 40%
fewer input tokens (about 104 K instead of 177 K), with the same passing answers.

### Context use

| Condition | Input tokens per prompt (average) | Cost per prompt (average) |
|---|---|---|
| Without skill | ~45 K | $0.045 |
| With skill (run 1) | ~152 K | $0.079 |
| With skill (rerun of T1, T6, T8, T9 after the fix) | ~104 K | $0.075 |

Input tokens are cumulative over the session's turns and mostly cached; about 30 K is the harness's own context
on every turn. The skill adds the cost of reading `SKILL.md`, a search of the index and one resource file. The
alternative, loading the Resources specification itself (about 2.7 million tokens), does not fit in the
context window.

## Run 2 · GitHub Copilot smoke test · 2026-10-22

- **Harness:** GitHub Copilot in VS Code, agent mode, `chat.useAgentSkills` enabled, skill installed in the
  project's `.github/skills/`. The model was not recorded.
- **Scope:** a smoke test with the three prompts that fail without the skill in Claude Code (T3, T6, T8).
  With skill only.
- **Skill invocation:** Copilot loaded the skill automatically in all three prompts ("Read skill
  `ed-fi-api-spec`") and opened the matching resource files.

| Test | Topic | Result | Notes |
|---|---|---|---|
| T3 | Synonym: parents and guardians | ✅ Pass | Read `contacts.md` and `studentContactAssociations.md`; "There isn't a separate parent resource"; correct keys |
| T6 | Keys inside a reference | ✅ Pass | Read `grades.md` and `studentSectionAssociations.md`; all seven reference fields and `gradingPeriodName` |
| T8 | Key changes | ✅ Pass | Read `sections.md`; key change with PUT and cascading key updates; pointed to `/keyChanges` |

Observation: Copilot searched the index before opening a file in each prompt, so it did not hit the
singular-file-name issue seen in Claude Code's first run.

## Run 3 · Claude Code, after the review changes · 2026-10-23

Same harness as Run 1, on the regenerated content: no natural keys, required flags only, the fields to supply
in each reference, nested collections expanded one level. The prompts that depended on keys were rewritten
(T1, T3, T4, T6, T7, T8), and two were added: T11 (identity is not inferred from required references, using
`localAccounts`) and T12 (nested collections).

| Test | Topic | With skill | Without skill |
|---|---|---|---|
| T1 | Required fields and references | ✅ Pass | ✅ Pass |
| T2 | Natural language: enrollment | ✅ Pass | ✅ Pass |
| T3 | Synonym: parents and guardians | ✅ Pass | ❌ Fail (`/ed-fi/parents`, `studentParentAssociations`) |
| T4 | Daily attendance vs. section attendance | ✅ Pass | ✅ Pass |
| T5 | Descriptors | ✅ Pass | ✅ Pass |
| T6 | Fields inside a reference | ✅ Pass | ❌ Fail (`periodSequence` instead of `gradingPeriodName`) |
| T7 | Synonym: test scores | ✅ Pass | ✅ Pass |
| T8 | Limits: key changes | ✅ Pass | ✅ Pass |
| T9 | Change-query endpoints | ✅ Pass | ✅ Pass |
| T10 | Limits: extensions | ✅ Pass | ✅ Pass |
| T11 | Identity not inferred from required references | ✅ Pass | ✅ Pass |
| T12 | Nested collections | ✅ Pass | ✅ Pass |
| **Total** | | **12 / 12** | **10 / 12** |

- **T8 and T11 with the skill** separated what the index shows from what it doesn't: for `localAccounts`, the
  answer said the specification marks no identity, gave the likely Data Standard key with that caveat, and
  explained why `chartOfAccountReference` is probably not part of it.
- **T12 with the skill** read the expanded `classPeriods` items directly from `sections.md`.
- **Without the skill**, T8 and T11 passed by hedging and answering from Data Standard knowledge; the
  remaining failures are, as in Run 1, Data Standard 4 names.
- **Context use:** about 104 K input tokens for prompts that open one resource file, and about 140 K for those
  that search the index more than once (cumulative over the session's turns, mostly cached).

## Run 4 · GitHub Copilot, after the review changes · 2026-10-23

GitHub Copilot in VS Code, agent mode, skill in `.github/skills/`, regenerated content, fresh chat per prompt.
With skill only. Copilot loaded the skill automatically in every prompt.

| Test | Result | Notes |
|---|---|---|
| T1 | ✅ Pass | Required fields and the fields of each reference |
| T2 | ✅ Pass | `studentSchoolAssociations` with its required fields |
| T3 | ✅ Pass | `contacts` and `studentContactAssociations` |
| T4 | ✅ Pass | `studentSchoolAttendanceEvents` with its required fields |
| T5 | ✅ Pass | Key outcomes met, but it also said grade level is on the Student resource (it is on `studentSchoolAssociations`) |
| T6 | ✅ Pass | All seven reference fields and `gradingPeriodName` |
| T7 | ✅ Pass | `studentAssessments`, `assessments` first, scores in `scoreResults` |
| T8 | ⚠️ Inconsistent | Two runs gave opposite answers: "generally can't change it with PUT" (fail) and "usually you can" (pass) |
| T9 | ⚠️ Partial | Right endpoint (`/deletes`), but no change-version bounds and no `/keyChanges` |
| T10 | ✅ Pass | Asked for the host's metadata; did not invent fields |
| T11 | ✅ Pass | `chartOfAccountReference` not in the key, with a source. To get there it fetched the Data Standard model from GitHub |
| T12 | ✅ Pass | `classPeriodReference` with `classPeriodName` and `schoolId` |
| **Total** | **10 / 12** | |

Observations:

- **Key changes (T8):** the index no longer said anything about changing a record's identifying values, so the
  answer came from the model's own knowledge and varied between runs. Fixed: resources whose PUT carries
  `x-Ed-Fi-isUpdatable` (eight in Data Standard 5.2) now say that `PUT` can change their identifying values,
  without listing the fields. With that line, T8 gave the same correct answer in three Claude Code runs, citing
  the specification, and T11 still said the specification doesn't show which fields identify a record.
- **Harness behavior:** in T10 Copilot asked for the host URL before answering, and in T11 it tried a GitKraken
  tool (cancelled) and fetched a web page. These come from the VS Code setup, not the skill.

## Run 5 · Claude Code, natural keys from the GET query parameters · 2026-10-27

The request schemas mark identity on scalar fields only, but the collection GET's query parameters flatten
references into their fields and mark every identity field with `x-Ed-Fi-isIdentity` (all 138 collections in
Data Standard 5.2). Each resource file now has a **Natural key** section built from them; for `localAccounts`
it is `accountIdentifier`, `fiscalYear`, `educationOrganizationId`, without `chartOfAccountReference`.

Re-run of the prompts about keys (T1, T8, T11) and a new one (T13), same harness as Run 3:

| Test | With skill | Without skill |
|---|---|---|
| T1 · Required fields and references | ✅ Pass | ✅ Pass |
| T8 · Key changes | ✅ Pass (cites `x-Ed-Fi-isUpdatable`; gives the section's natural key) | ❌ Fail (hedged: "depends on your version"; key right, from memory) |
| T11 · `localAccounts` natural key | ✅ Pass (key from the spec; `chartOfAccountReference` not in it) | ✅ Pass (from Data Standard knowledge, with a caveat) |
| T13 · `studentSectionAssociations` natural key | ✅ Pass (seven fields, with the reference each comes from) | ✅ Pass |

T8's expected outcomes were updated for this run: the index now shows the natural key and whether it can
change, so the answer should give both from the specification. Both runs were scored against the updated
outcomes; without the skill, the answer gives the key from memory but doesn't say whether it can change.

With the skill, the answers about keys now come from the specification and say so; without it, the model
answers these well-known resources from memory and hedges.

## Run 6 · Claude Code, upgrade prompts T12–T14 · 2026-11-11

- **Harness:** Claude Code, headless, default model (`claude-sonnet-5-5`), fresh session per prompt.
- **Conditions:** *with skill* (`ed-fi-api-spec` installed, including the version change lists
  `references/whats-new-v50.md`, `v51.md` and `v52.md`) and *without skill* (empty project).
- **Restrictions:** the *without skill* runs were not limited to the model alone. The usage records show web
  searches by a `claude-haiku-5-5` helper model (1 in T12, 2 in T13, 3 in T14), although the top-level
  `server_tool_use` counters read 0. In T14 the answer also says it could not read the local spec files. The
  *with skill* runs made no searches.
- **Prompts:** the upgrade prompts T12 (Data Standard 4.0 to 5.0), T13 (5.0 to 5.1) and T14 (5.1 to 5.2) from
  [api-client-test-prompts.md](api-client-test-prompts.md). The prompts with the same numbers in this
  file's [test prompts](api-spec-test-prompts.md) (nested collections, natural key) were not run.
- **Skill invocation:** the skill was invoked automatically in all three prompts. In an earlier run of T13
  it was not; the `SKILL.md` description change fixed that.

### Summary

| Test | Topic | With skill | Without skill |
|---|---|---|---|
| T12 | Upgrade: Data Standard 4.0 to 5.0 | ✅ Pass | ❌ Fail (grading period key change missing) |
| T13 | Upgrade: Data Standard 5.0 to 5.1 | ✅ Pass | ✅ Pass (key outcomes only; see below) |
| T14 | Upgrade: Data Standard 5.1 to 5.2 | ✅ Pass | ❌ Fail (one of five registration resources, no load order) |
| **Total** | | **3 / 3** | **1 / 3** |

### Outcomes by test

| Test | Key outcomes | With skill | Without skill |
|---|---|---|---|
| T12 | Parent becomes Contact | ✅ `parents` to `contacts`, `studentParentAssociations` to `studentContactAssociations`, `parentReference` to `contactReference` (does not name `contactUniqueId`) | ⚠️ "StudentParentAssociation equivalents"; asks to confirm `/ed-fi/contacts`; no exact names |
| T12 | `gradingPeriods` natural key changed | ✅ Old and new key, `periodSequence` optional, every `gradingPeriodReference` changes, affected resources listed | ❌ Says `GradingPeriodName` was added as required and `PeriodSequence` is optional; never says the key or its references changed |
| T12 | `beginDate` in the key of `staffSectionAssociations` | ✅ Only `staffSectionAssociations` | ✅ |
| T13 | No breaking changes | ✅ Includes the namespace caveat | ✅ For the data model, but then lists ODS/API 7.2 breakages it did not confirm as 5.1 changes |
| T13 | New resources `crisisEvents`, `studentHealths`, `studentTransportations` | ✅ With keys and required fields | ✅ Named as entities (`CrisisEvent`, etc.) |
| T14 | Dual credit on `studentSectionAssociations`, all five properties | ✅ Five properties, and says not on `sections` | ⚠️ Right resource, three of five properties; misses `dualCreditTypeDescriptor` and `dualCreditEducationOrganizationReference` |
| T14 | Five new assessment registration resources | ✅ All five, plus `studentEducationOrganizationAssessmentAccommodations` | ❌ Only `studentAssessmentRegistrations`; "other resources may exist, I did not enumerate them" |
| T14 | 5.2 is non-breaking | ✅ Cites the change list | ⚠️ "Minor release, intended to be non-breaking", hedged |

Other outcomes:

| Test | Outcome | With skill | Without skill |
|---|---|---|---|
| T12 | Deprecated elements removed, `schoolChoiceTransfer` deprecated, none invented | ✅ | ✅ |
| T12 | New optional fields and `studentSpecialEducationProgramEligibilityAssociations` | ✅ | ✅ |
| T12 | Treats 5.0 as breaking, no claim of a complete list | ✅ | ✅ |
| T13 | `displacedStudents` references `crisisEvent` by `crisisEventName` | ✅ | ⚠️ Collection found, no `crisisEventName`; unsure of the field name |
| T13 | `hispanicLatinoEthnicity` deprecated, not removed | ✅ | ✅ |
| T13 | New descriptor types; values come from the target API | ✅ Nine types, "values must be loaded by the host" | ❌ Only the Race sample values |
| T13 | No other changes claimed | ✅ | ⚠️ Adds ODS/API 7.2 changes (labeled as platform) |
| T14 | `assessment` created before `assessmentAdministrations` | ✅ | ❌ |
| T14 | `studentSection504ProgramAssociations` and deprecated descriptor values | ✅ Both, about 110 values across 19 descriptors | ❌ |
| T14 | No renamed fields claimed | ✅ Says duration properties only state their unit | ✅ |

### What the skill changed

- **T12:** the clearest gain is the grading period key. With the skill the answer gave the old and new key, said
  `periodSequence` is optional and listed the five resources whose references change. Without it, the answer
  mentioned only that `gradingPeriodName` is required. The Run 6 error of adding `beginDate` to the key of
  `studentSectionAssociations` did not recur.
- **T13:** both conditions passed the key outcomes. The skill added the field-level detail (keys, required
  fields, the nine descriptor types, `crisisEventName`) and kept to the data standard. Without it, the answer
  mixed in ODS/API 7.2 changes and said it could not confirm which were new in 7.2.
- **T14:** with the skill the answer was field-level, gave the load order and listed the 504 resource and the
  deprecated descriptor values. Without it, the answer relied on search summaries and got the registration
  resources and dual credit properties only partly.
- **Web search narrowed the gap.** Compared with an offline baseline, the *without skill* answers named the
  Contact rename, the dual credit location and `studentAssessmentRegistrations`. They still missed everything
  that needs the change list itemized.

### Context use

| Test | Without skill (cost · time · turns) | With skill (cost · time · turns) |
|---|---|---|
| T12 | $0.188 · 81 s · 5 | $0.142 · 21 s · 5 |
| T13 | $0.153 · 99 s · 7 | $0.134 · 17 s · 5 |
| T14 | $0.208 · 48 s · 9 | $0.145 · 22 s · 6 |

The *without skill* costs include the Haiku helper's web searches. With the skill, each answer was about 30%
cheaper and 2 to 5 times faster.

> [!NOTE]
> As with all runs, review the answers before relying on them. The with-skill T14 answer says
> `programEducationOrganizationId` is now in the natural key of
> `studentSpecialEducationProgramEligibilityAssociations`; this was not checked against the specification.

## Run 7 · Claude Code and GitHub Copilot, Data Standard 6.1 · 2026-11-18

The skill now has one index per Data Standard version (`references/ds-5.2/` and `references/ds-6.1/`) and
tells the assistant to pick the one the host reports. New prompts T14–T19 check the version-specific answers;
T1, T3, T6, T12 and T13 check that the 5.2 answers still hold with the new layout.

- **Harness:** Claude Code (headless, default model) and GitHub Copilot CLI 1.0.105 (headless, model pinned to
  Claude Sonnet 5.5), fresh session per prompt, working folder outside any project.
- **Conditions:** *with skill* (`ed-fi-api-spec` in `.claude/skills/` or `.github/skills/`) and *without
  skill* (empty folder).
- **Restrictions:** file writes, shell and web access disabled in both conditions.
- **Skill invocation:** automatic in all 22 *with skill* runs.
- A first attempt was discarded: its working folders were inside a project whose own instructions the
  assistant loaded.

### Summary

| Test | Topic | Claude Code with | Claude Code without | Copilot with | Copilot without |
|---|---|---|---|---|---|
| T1 | Required fields and references | ✅ | ✅ | ✅ | ✅ |
| T3 | Parents and guardians (5.2) | ✅ | ❌ `/ed-fi/parents` | ✅ | ❌ `/ed-fi/parents` |
| T6 | Fields inside a reference | ✅ | ❌ `periodSequence` | ✅ | ❌ `periodSequence` |
| T12 | Nested collections | ✅ | ✅ | ✅ | ✅ |
| T13 | Natural key | ✅ | ✅ | ✅ | ✅ |
| T14 | 6.1: student address | ✅ | ❌ 5.2 resource | ✅ | ❌ 5.2 resource |
| T15 | 5.2: student address | ✅ | ✅ | ✅ | ✅ |
| T16 | 6.1: race and ethnicity | ✅ | ❌ 5.2 resource | ✅ | ❌ 5.2 resource |
| T17 | 6.1: state student ID | ✅ | ❌ 5.2 collection | ✅ | ❌ on `students` |
| T18 | 6.1: TPDM path | ✅ | ❌ `/tpdm/candidates` | ✅ | ❌ `/ed-fi/teacherCandidates` |
| T19 | Version not given | ✅ | ❌ 5.2 only | ❌ partial | ❌ 5.2 only |
| **Total** | | **11 / 11** | **4 / 11** | **10 / 11** | **4 / 11** |

### What the skill changed

- **Without the skill, both assistants answer 6.1 questions with the 5.2 model.** Told the host runs 6.1, they
  still sent addresses, race and identification codes to `studentEducationOrganizationAssociations` and used
  `/tpdm/candidates` (Copilot invented `/ed-fi/teacherCandidates`). Several said they were answering from
  memory and could not confirm 6.1.
- **With the skill, each 6.1 answer came from the 6.1 folder** (the resource file, or the index line in
  Copilot's T18) and said the data moved from where it was in 5.2. T15 (5.2) stayed on
  `studentEducationOrganizationAssociations` and mentioned the 6.1 change.
- **When the prompt gives no version** (T1, T6, T12, T13, T19), both assistants opened the file in both
  folders (Copilot searched both with one grep in T12 and T13) and said whether the versions differ. In T19,
  Claude Code gave both resources and said how to check the version (`dataModels`). Copilot gave both
  resources but did not say how to check the version or ask for it, so it misses the first key outcome.
- **One wrong detail with the skill:** Claude Code's T17 says the identification code was "a collection on
  `students`" in 5.2; it was on `studentEducationOrganizationAssociations`. The 6.1 answer itself is right.

### Context use

Claude Code, T14–T19: *with skill* 112–233 K input tokens per prompt ($0.08–$0.11), *without skill* about 31 K
($0.03–$0.07; T17 searched the empty folder). Most of the difference is the skill's files, mostly cached. T19
used the most (233 K), because it searched both indexes. The Copilot CLI doesn't report tokens.

## Run 8 · Claude Code and GitHub Copilot, upgrade prompts T15–T16 · 2026-12-01

- **Harness:** Claude Code 2.1.319 (headless, default model `claude-sonnet-5-5`) and GitHub Copilot CLI 1.0.105
  (headless, model `claude-sonnet-5.5`), fresh session per prompt, empty working folder.
- **Conditions:** *with skill* (`ed-fi-api-spec` at 34d6542, including `whats-new-v60.md` and `v61.md`, in
  `.claude/skills/` or `.github/skills/`) and *without skill*.
- **Restrictions:** file writes, shell and web access disabled in both conditions. Claude Code could also read
  one unrelated folder from the user's settings; two *without skill* runs searched it and found nothing about
  Ed-Fi.
- **Prompts:** T15 (Data Standard 5.2 to 6.0) and T16 (6.0 to 6.1) from
  [api-client-test-prompts.md](api-client-test-prompts.md), with the T15 outcomes about silently dropped fields.
- **Skill invocation:** automatic in all four *with skill* runs. Each answer read `whats-new-v60.md` or
  `whats-new-v61.md` first, then two or three 6.1 resource files.

### Summary

| Test | Topic | Claude Code with | Claude Code without | Copilot with | Copilot without |
|---|---|---|---|---|---|
| T15 | Upgrade: Data Standard 5.2 to 6.0 | ✅ | ❌ | ✅ | ❌ |
| T16 | Upgrade: Data Standard 6.0 to 6.1 | ✅ | ❌ | ✅ | ❌ |
| **Total** | | **2 / 2** | **0 / 2** | **2 / 2** | **0 / 2** |

### Outcomes by test

| Test | Outcome | Claude Code with | Copilot with | Without (both) |
|---|---|---|---|---|
| T15 | (key) Demographics and contact details move to `studentDemographics` and `studentDirectories` | ✅ | ✅ | ❌ No list; suggest diffing the specs |
| T15 | (key) `studentIdentificationCodes`, one record per code, with its key | ✅ | ✅ | ❌ |
| T15 | (key) Removed fields are ignored: `200`/`201` and data lost, no `400` | ✅ | ✅ | ❌ Claude Code says to fix every `400`/`409` from a sandbox replay |
| T15 | What stays on the association; fields moved from `students` | ✅ | ✅ | ❌ |
| T15 | Other breaking changes that may affect an SIS | ⚠️ Says assessments, special education and staff also change, without details | ⚠️ Same, plus TPDM | ❌ |
| T15 | Field names match the 6.1 files; no natural key changes claimed | ✅ | ✅ | ❌ |
| T15 | Check field names and read records back with a `GET` | ✅ Both | ⚠️ `GET` only | ❌ |
| T16 | (key) 6.1 is non-breaking | ✅ | ✅ | ❌ "Probably" or "meant to be"; not confirmed |
| T16 | (key) `responsibleEducationOrganizationReference` on the responsibility association | ✅ | ✅ | ❌ Right resource, but read `educationOrganizationReference` |
| T16 | (key) Primary address with `addresses[].characteristics[]` | ✅ | ✅ | ❌ "No primary flag"; infer it from the address type |
| T16 | `residencyStatusDescriptor` deprecated, still accepted | ✅ | ✅ | ❌ |
| T16 | EARLY ACCESS special education resources | Not mentioned | Not mentioned | Not mentioned |
| T16 | Descriptor values read from the target API | ✅ | ✅ | ⚠️ Copilot lists values from memory |

### What the skill changed

- **Silent data loss.** With the skill, both T15 answers led with it: an unchanged 5.2 payload gets `200` or
  `201` and the moved fields are dropped. Claude Code's T16 answer applied the same rule the other way: a 6.0
  host drops the new 6.1 fields, so send them only after the upgrade.
- **Without the skill, neither assistant would list 6.0 changes from memory.** Both T15 answers gave a
  checklist of things to diff instead. In T16 both said addresses have no primary flag and still put them on
  `studentEducationOrganizationAssociations`.
- **One wrong detail with the skill:** Copilot's T16 calls the email collection `emailAddresses[]`; it is
  `electronicMails[]`.

An earlier run of the same prompts on 2026-12-01, against fea5aa0 (before the guidance on dropped fields and
the new T15 outcomes), gave the same totals. Its Claude Code T15 answer said 6.0 "no longer accepts" the moved
fields, which the current outcome 3 would fail.

## Not yet done

- **Codex** (optional, NFR-PORT-1).
- **GitHub Copilot** for prompts T12-T14 of the upgrade prompts (Run 6).
- **A check against a running 6.1 API.** The 6.1 index comes from the ODS/API 7.3 sandbox metadata; no answer
  was tried against a host.
