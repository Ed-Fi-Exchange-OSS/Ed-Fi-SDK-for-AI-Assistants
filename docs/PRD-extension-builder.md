# PRD: Ed-Fi Agent Skills for Data Standard Extensions

- **Status:** Draft
- **Owner:** Stephen Fuqua (Ed-Fi Alliance)
- **Repository:** Ed-Fi-Exchange-OSS/Ed-Fi-SDK-for-AI-Assistants
- **Version:** 1.0.0

## 1. Product overview

States, districts and vendors that run an Ed-Fi API extend the Data Standard when they need data the core
model does not hold. Building an extension takes several tools and steps that are easy to get wrong: modeling
in [MetaEd](https://docs.ed-fi.org/reference/metaed), building the API schema, staging it with the core
schema, adding the new resources to the claims hierarchy, and restarting with a clean database. A mistake in
any step leaves a resource that does not appear or that no client can access, and changing an installed
extension means reloading data.

This product is a set of **Agent Skills** that help an AI coding assistant guide an implementer through that
process for **Ed-Fi API 8.1 and later**, and review MetaEd extension source against Ed-Fi modeling rules. The
skills run the MetaEd build from the command line and offer to fix build errors, so the implementer gets a
model that builds before any deployment step.

The first release is based on the two official how-to guides for Ed-Fi API 8.1, which together show the two
kinds of extension: a new resource and descriptor ([Alternative Education Program
Example](https://docs.ed-fi.org/reference/ed-fi-api/8/how-to-guides/how-to-extend-the-ed-fi-ods-api-alternative-education-program-example/))
and properties added to an existing core resource ([Student Transcript
Example](https://docs.ed-fi.org/reference/ed-fi-api/8/how-to-guides/how-to-extend-the-ed-fi-ods-api-student-transcript-example/)).

### 1.1 Strategic alignment and success criteria

- The Alliance provides frameworks and proofs of concept, not production-grade or prescriptive solutions.
- Ed-Fi API 8 is the target for new implementations. Its extension workflow differs from ODS/API 7.3 (no C#
  project, no SQL claims scripts), so guidance written for 7.3 misleads assistants and implementers.
- The extension skills complement the client skills ([PRD](PRD-api-client-integrations.md)): client skills
  already explain how clients read and write extension resources and `_ext` properties.
- **Success criteria:**
  - Both how-to examples can be modeled, built, deployed and verified end to end from an assistant's output
    using the skills, in Claude Code and GitHub Copilot.
  - On the test prompts, answers with the skills meet more expected outcomes than answers without them.
  - The review skill finds the known defects planted in the review test cases.

### 1.2 Target users and personas

- **Extension author (primary).** An implementer at a state, district or vendor who models and deploys an
  extension on an Ed-Fi API 8.1 host. Knows their data; may be new to MetaEd and to the Ed-Fi API 8 tooling.
  Pain: unfamiliar modeling language, build errors, resources that deploy but are not accessible. Success: a
  working extension, verified with API calls, with fewer iterations.
- **Extension reviewer.** Reviews MetaEd extension source before it is deployed or shared. Pain: modeling
  rules that live in several places. Success: consistent findings, separated into blocking issues and
  suggestions.
- **Skill maintainer / contributor.** Ed-Fi Alliance staff and community. Success: easy to update when MetaEd
  or Ed-Fi API tooling changes, and easy to validate.

### 1.3 Jobs to be done

- When my data does not fit the core model, I want my assistant to tell me whether I need an extension at all
  or whether an existing entity or descriptor already covers it.
- When I need a new resource, I want my assistant to model it in MetaEd (association, domain entity,
  descriptor, common type) with correct identity, naming and references to core entities.
- When I need to add properties to a core resource, I want my assistant to extend that resource rather than
  copy or modify it.
- When the MetaEd build fails, I want my assistant to run the build, explain the errors and offer fixes.
- When the extension builds, I want my assistant to take me through staging the schema, writing the claims
  fragment and restarting the API, and warn me before any step that deletes data.
- When the API restarts, I want my assistant to verify that the extension appears in Discovery and that a
  client can call the new endpoints.
- When I review extension source, I want my assistant to check it against Ed-Fi modeling rules and report
  blocking issues separately from suggestions.

## 2. System context

- Skills are static files in this repository, consumed locally by AI coding harnesses. No hosted service.
- **Target platform:** Ed-Fi API 8.1 and later, with Data Standard 5.x or 6.x; Ed-Fi API 8.1 supports both.
  The first release is tested with 5.2, and 6.1 follows. ODS/API 7.3 may be added later (see section 6).
- **Modeling and build:** MetaEd 4.9+, which produces `ApiSchema-EXTENSION.json`. Later versions are expected
  to remain compatible, and the user chooses and installs the MetaEd version. The skills run the MetaEd build
  through its command-line package (`@edfi/metaed-console`), which requires Node.js and access to the Ed-Fi
  package feed.
- **Deployment:** the how-to guides use the local Ed-Fi API stack from the [Ed-Fi API
  v8.x](https://github.com/Ed-Fi-Alliance-OSS/Data-Management-Service) repository: `prepare-dms-schema.ps1`
  stages the core and extension schemas, `prepare-dms-claims.ps1` stages the claims fragment, and
  `bootstrap-local-dms.ps1` provisions a clean database and seeds the Configuration Service. A host's own
  environment loads the same inputs with its own settings: a schema directory with a manifest, a database
  provisioned with `api-schema-tools`, and the claims fragments in the Configuration Service's claims
  directory. The schema and claims load only into empty databases, so any change to an installed extension
  needs a new database and reloading the data.
- **Security:** new resources are added to the claims hierarchy through a claims fragment, with claim URIs of
  the form `http://ed-fi.org/identity/claims/{projectEndpointName}/{resourceName}`. Placement in the
  hierarchy decides which claim sets inherit access.
- **Development environment:** Ed-Fi API 8.1 with Data Standard 5.2 or 6.1, running locally as in the how-to
  guides.

> [!Tip]
> Ed-Fi API v8.1 has out of the box support for Data Standard versions 5.2 and 6.1. The skill should work just
> as well with other minor versions in the 5.x and 6.x line, but testing will be restricted to the current
> releases only.

## 3. Functional requirements

### 3.1 Extension skill foundation

- **FR-EXT-1:** The product SHALL provide an Agent Skill adhering to the [Agent Skills
  specification](https://agentskills.io/specification).
- **FR-EXT-2:** The product SHALL provide an extension skill whose entry file covers when to extend, the
  end-to-end flow (design, model, build, stage, secure, start, verify) and routing to detailed guidance.
- **FR-EXT-3:** The skill SHALL first check whether the need can be met by existing core entities,
  descriptors or descriptor values, and say so when an extension is not needed, following the [Ed-Fi Data
  Standard Extension Framework best practices](https://docs.ed-fi.org/reference/data-exchange/extensions-framework/).
- **FR-EXT-4:** The skill SHALL use progressive disclosure, loading modeling, build, deployment, security and
  verification guidance only when the task needs it.

### 3.2 Modeling

- **FR-MODEL-1:** The skill SHALL guide creation of a MetaEd extension project: folder layout and `package.json`
  (`projectName`, and `projectVersion` following SemVer). The project name SHALL start with
  an uppercase letter, have at least two letters and contain no special characters. It is the namespace
  that other projects use, and the API derives the extension's URL segment (`projectEndpointName`) from it in
  kebab case, for example `SampleStudentTranscript` becomes `sample-student-transcript`.
- **FR-MODEL-2:** The skill SHALL cover the entity kinds used in the two examples: a new association based on
  a core association, a new domain entity, new descriptors, extension of a core resource, extension of a core
  common type, and references to core entities.
- **FR-MODEL-3:** The skill SHALL cover identity (`is identity`), required and optional properties,
  collections, and documentation strings, following the Ed-Fi modeling rules in FR-REVIEW.
- **FR-MODEL-4:** The skill SHALL NOT modify core Data Standard entities, and SHALL NOT enable MetaEd Alliance
  Mode.
- **FR-MODEL-5:** The skill SHOULD point to the matching [MetaEd
  Cookbook](https://docs.ed-fi.org/reference/metaed/cookbook/) recipe for each modeling task.

### 3.3 Build

- **FR-BUILD-1:** The skill SHALL run the MetaEd build from the command line, targeting Ed-Fi API 8.1 and the
  Data Standard the host runs (5.2 or 6.1), and SHALL report whether it succeeded.
- **FR-BUILD-2:** When the build fails, the skill SHALL explain each error in terms of the `.metaed` source and
  offer a fix. It SHALL apply a fix only after the user agrees, and SHALL rebuild after each fix.
- **FR-BUILD-3:** The skill SHALL ask the user to accept the Ed-Fi license before running the build, rather
  than accepting it on the user's behalf.
- **FR-BUILD-4:** The skill SHALL cover installing the MetaEd command-line package and the Data Standard model
  package it needs, and SHALL say what to do when the package feed is not reachable.

### 3.4 Deployment

- **FR-DEPLOY-1:** The skill SHALL guide gathering the core and extension schema files in the layout the
  staging script expects.
- **FR-DEPLOY-2:** The skill SHALL guide staging the schema and starting the stack. It SHALL confirm that the
  extension was provisioned by verifying that the extension's schema file (`ApiSchema-EXTENSION.json`) was
  created in the configured schema location.
- **FR-DEPLOY-3:** The skill SHALL warn before any step that deletes databases or staged files, and SHALL
  state that changing an installed extension requires a clean database and reloading data through the API.
- **FR-DEPLOY-4:** The skill SHALL also guide deployment to a host's own environment (a server, containers
  from the published images, or a cloud deployment): the schema directory and its manifest, provisioning a new
  database with `api-schema-tools`, and the Configuration Service claims settings. It SHALL ask how the host
  is deployed before giving these steps, and SHALL say which steps were tested.

### 3.5 Security

- **FR-SEC-1:** The skill SHALL guide writing a claims fragment for every new resource and descriptor, with
  claim URIs that match the generated schema's `projectEndpointName` and resource names, and SHALL check
  before staging that the fragment has an entry for every new resource and descriptor.
- **FR-SEC-2:** The skill SHALL explain the two access patterns in the how-to guides: inheriting access by
  placing claims under existing domains, and restricting access with a new domain that names its claim sets.
- **FR-SEC-3:** The skill SHALL state that an extension resource is not accessible until it is in the claims
  hierarchy and granted to a claim set.

### 3.6 Verification

- **FR-VERIFY-1:** The skill SHALL verify the deployed extension by checking that Discovery lists the
  extension under `dataModels`, obtaining a token, and calling a new endpoint.
- **FR-VERIFY-2:** For an extension of a core resource, the skill SHALL verify that the new properties are
  accepted and returned under `_ext`.
- **FR-VERIFY-3:** The skill SHALL explain the likely cause when verification fails: the extension missing
  from Discovery, a 403 from a missing claim, or a 404 from a wrong project endpoint.

### 3.7 Review

- **FR-REVIEW-1:** The product SHALL provide a separate review skill for MetaEd extension source (`.metaed`
  files and the project `package.json`), as the `review-model-pr` skill in
  [AI-Tools-for-Ed-Fi-SDLC](https://github.com/Ed-Fi-Alliance-OSS/AI-Tools-for-Ed-Fi-SDLC) is separate for the
  core model. It SHALL NOT review the generated `ApiSchema-EXTENSION.json`.
- **FR-REVIEW-2:** The review guidance SHALL adapt the `review-model-pr` checklist to extensions: build
  validity, typos and grammar, documentation completeness, identity, naming, deprecation, shared types and
  slowly changing dimensions. Items specific to the Ed-Fi-Model repository (for example the `DATASTD-` PR
  title) SHALL be left out.
- **FR-REVIEW-3:** The review guidance SHALL add extension-specific checks: no changes to core entities,
  consistent project name and namespace, and references to core entities that exist in the target Data
  Standard. The claims fragment is checked by the security guidance (FR-SEC-1).
- **FR-REVIEW-4:** The review SHALL run the MetaEd build when possible, and SHALL report findings with file
  and line, separated into blocking issues and suggestions.
- **FR-REVIEW-5:** The extension skill and the review skill SHALL use the same modeling rules and the same
  MetaEd build guidance. Each skill is installed on its own, so each SHALL carry its own copy of these shared
  reference files, with identical content. Each rule SHALL have a stable ID and a level: Required rules give
  blocking issues in a review and Preferred rules give suggestions. A repository check SHALL compare the
  copies and fail on every pull request into `main` where they differ. Contributors SHALL edit one copy and
  copy it over the other.

### 3.8 Validation and release

- **FR-REL-1:** Each skill SHALL be verified in at least Claude Code and GitHub Copilot before it is
  considered done.
- **FR-REL-2:** Each skill SHALL have a documented set of test prompts with expected outcomes, run with and
  without the skill.
- **FR-REL-3:** Both how-to examples SHALL be built with the MetaEd command line, deployed to a local Ed-Fi
  API 8.1 and verified with API calls, following the assistant's output.
- **FR-REL-4:** The review guidance SHALL be tested against extension source with planted defects, with the
  expected findings documented. The test set is the two how-to examples and that extension; other examples,
  such as a state extension, are not needed.
- **FR-REL-5:** The repository SHOULD document how to install and use the extension skills.

## 4. Non-functional requirements

- **NFR-ACC-1:** Guidance SHALL be consistent with the Ed-Fi API 8.1 how-to guides and the MetaEd
  documentation. Where they are ambiguous or silent, the skill SHALL say so rather than guess.
- **NFR-COMP-1:** Skills SHALL target Ed-Fi API 8.1 and later with MetaEd 4.9+. Guidance SHALL NOT
  describe ODS/API 7.3 steps (C# extension project, SQL claims scripts, `initdev`) as applying to Ed-Fi API 8.
- **NFR-SAFE-1:** The skill SHALL ask before running commands that delete data, change the core model or
  accept a license.
- **NFR-SEC-1:** Skills and examples SHALL NOT contain real credentials. Verification steps SHALL use
  credentials the user creates for the local stack and SHALL NOT print secrets.
- **NFR-TOK-1:** Skills SHALL minimize context use: a concise entry file, with detail in separately loaded
  files.
- **NFR-PORT-1:** Skills SHOULD follow the Agent Skills format and work in other harnesses without
  modification. Commands SHOULD be given for both PowerShell and Bash where the underlying tools allow it.
- **NFR-MNT-1:** Content SHOULD be organized so that MetaEd, staging and claims guidance can be updated
  independently when the tooling changes.

## 5. System architecture

| Component | Description | Notes |
| --- | --- | --- |
| Extension skill entry file | When to extend, end-to-end flow, routing | Loaded first |
| Modeling guidance | MetaEd project, entity kinds, identity, naming | Shared rules with review |
| Build guidance | MetaEd command line: install, configure, run, fix errors | Runs the build |
| Deployment guidance | Gather, stage, start, reset | Local stack as in the how-to guides, and a host's own environment |
| Security guidance | Claims fragments, claim URIs, inherited and restricted access | |
| Verification guidance | Discovery, token, endpoint calls, `_ext` | |
| Review skill | Checklist for `.metaed` source, with its own entry file | Adapted from `review-model-pr`; same rules as the extension skill |
| Worked examples | Alternative Education Program, Student Transcript | From the API 8.1 how-to guides |
| Test harnesses | Claude Code, GitHub Copilot | Required validation targets |

Runtime: local files loaded by the harness, plus the MetaEd command line and the local Ed-Fi API stack on the
user's machine. Data ownership: skill content is owned by the Alliance repository; the extension source and
data belong to the user.

## 6. Out of scope and known limitations

- ODS/API 7.3 build, deployment and security. May be added in a later release.
- Review of the generated `ApiSchema-EXTENSION.json`; it is generated from the `.metaed` source.
- Data Standard governance and the community extension review process.
- Migrating data between versions of an installed extension, beyond the rule that changes need a clean
  database and a data reload.
- Indexing extension specifications in the `ed-fi-api-spec` lookup.
- Skills cannot decide what a host's data means; the implementer remains responsible for the design.

## 7. Open questions

There are no open questions.

## 8. Glossary

See the [Ed-Fi Technology Reference](https://docs.ed-fi.org/reference/) for detailed information on using
MetaEd and the Ed-Fi API.

- **Agent Skill:** A packaged set of instructions and resources an AI coding harness loads on demand.
- **Extension:** Additions to the Ed-Fi Data Standard (new entities, descriptors or properties on core
  entities) defined in a separate MetaEd project.
- **MetaEd:** The Ed-Fi modeling language and tooling that generate API artifacts from `.metaed` source.
- **ApiSchema:** The JSON schema files that Ed-Fi API 8 loads at runtime; `ApiSchema-EXTENSION.json` is the
  extension's file.
- **Claims fragment:** A JSON file that adds resources to the claims hierarchy of the Configuration Service.
- **Claim set:** A named set of permissions assigned to API clients.
- **`_ext`:** The property under which extension properties of a core resource appear in API payloads.
- **Discovery:** The API root endpoint that lists the data models the API serves.
