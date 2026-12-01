# Changes from Data Standard 5.2 to 6.0

Scope: v5.2 -> v6.0 (released Nov. 2025, for the 2026–27 school year and later). Breaking: B. Field names
below are from the API specifications, checked against `ds-5.2` and `ds-6.1`; the 6.1 additions are in
[whats-new-v61.md](whats-new-v61.md). Natural keys of existing resources did not change.

## Migration checklist

1. Student demographics, contact details and identification codes: write to the new resources, not
   `studentEducationOrganizationAssociations` or `students` (B).
2. Staff demographics, contact details and identification codes: write to the new staff resources, not
   `staffs`; stop calling `staffEducationOrganizationContactAssociations` (B).
3. Education organization identification codes: write to `educationOrganizationIdentificationCodes`, not the
   `identificationCodes` collection of `schools`, `localEducationAgencies` and other ed-orgs (B).
4. `studentAssessmentRegistrations`: send `studentDemographicReference` instead of
   `studentEducationOrganizationAssociationReference` (B). Create the `studentDemographics` record first.
5. Assessments: `academicSubjectDescriptor` is a single value; parent objective assessments are a collection;
   `studentAssessments` requires `schoolYearTypeReference` (B).
6. `studentSpecialEducationProgramAssociations`: rename two IEP dates (B).
7. `disciplineActions`: `studentDisciplineIncidentBehaviorAssociations` is now required (B).
8. TPDM / EPDM: change `/tpdm/...` paths to `/ed-fi/...` and descriptor namespaces from
   `uri://tpdm.ed-fi.org/` to `uri://ed-fi.org/`; apply the renamed and removed fields below (B).
9. Widen local storage for the lengthened string fields.
10. Test the write path: after the first 6.0 loads, `GET` the records back and compare them with what was
    sent. Don't rely on `400` responses to find the fields you missed (see below).

## Most 5.2 payloads fail silently

The Ed-Fi API ignores properties it does not know (it allows over-posting). A removed or renamed field in a
5.2 payload is therefore dropped without an error: the `POST` returns `200` or `201` and the data is lost.
Only a missing required field or reference gets a `400`.

| A 5.2 payload sent unchanged to 6.0 | Result |
|---|---|
| Demographics, addresses, telephones, email, identification codes on `studentEducationOrganizationAssociations` or `staffs`; `citizenshipStatusDescriptor`, `identificationDocuments`, `visas` on `students` | Accepted, those fields dropped |
| `identificationCodes` on `schools` and other education organizations | Accepted, dropped |
| `lastEvaluationDate`, `iepReviewDate` on `studentSpecialEducationProgramAssociations` | Accepted, dropped |
| `parentObjectiveAssessmentReference` on `objectiveAssessments` | Accepted, dropped |
| `candidates` `genderDescriptor`, `economicDisadvantaged`; `minRating` / `maxRating` on evaluations | Accepted, dropped |
| `assessments` with `academicSubjects` only | `400`: `academicSubjectDescriptor` is required |
| `studentAssessments` without `schoolYearTypeReference` | `400` |
| `studentAssessmentRegistrations` with `studentEducationOrganizationAssociationReference` | `400`: `studentDemographicReference` is required |
| `disciplineActions` without `studentDisciplineIncidentBehaviorAssociations` | `400` |
| Rating `results[]` with `rating` instead of `numericRating`; `candidates` without `sexDescriptor` | `400` |
| `staffEducationOrganizationContactAssociations`, or any `/tpdm/` path | `404` |

A typo in an optional field name is lost the same way. Check every field name against the 6.x resource file
before sending, and verify with a `GET`.

A client that splits one 5.2 record into several 6.0 records should send the new records after the parent
(`students`, `staffs`, the education organization) exists, and treat each as its own upsert.

## Student data moved out of studentEducationOrganizationAssociations (B)

Each new resource is keyed by `educationOrganizationId` + `studentUniqueId` (references
`educationOrganizationReference` and `studentReference`), the same as the association.

| 5.2 field on `studentEducationOrganizationAssociations` | 6.0 resource |
|---|---|
| `addresses`, `internationalAddresses`, `electronicMails`, `telephones` | `studentDirectories` |
| `ancestryEthnicOrigins`, `disabilities`, `genderIdentity`, `hispanicLatinoEthnicity` (deprecated, removal planned 2029), `languages`, `limitedEnglishProficiencyDescriptor`, `races`, `sexDescriptor`, `studentCharacteristics`, `supporterMilitaryConnectionDescriptor`, `tribalAffiliations` | `studentDemographics` |
| `studentIdentificationCodes` (collection) | `studentIdentificationCodes` (one record per code) |

- Also moved from `students` to `studentDemographics`: `citizenshipStatusDescriptor`, `identificationDocuments`,
  `visas`.
- New on `studentDemographics`: `economicDisadvantageDescriptor` (Yes / No / Unknown style descriptor).
- `studentIdentificationCodes` key: `studentIdentificationSystemDescriptor`, `educationOrganizationId`,
  `studentUniqueId`. `assigningOrganizationIdentificationCode` is a field, not part of the key, so one code per
  identification system per education organization.
- What stays on `studentEducationOrganizationAssociations`: `profileThumbnail`, `cohortYears`,
  `studentIndicators`, `loginId`, the primary learning device and internet access fields, `displacedStudents`.

## Staff data moved out of staffs (B)

Keyed by `educationOrganizationId` + `staffUniqueId`, so a staff member's demographics and contact details are
now per education organization.

| 5.2 field on `staffs` | 6.0 resource |
|---|---|
| `addresses`, `internationalAddresses`, `electronicMails`, `telephones` | `staffDirectories` |
| `ancestryEthnicOrigins`, `citizenshipStatusDescriptor`, `genderIdentity`, `hispanicLatinoEthnicity`, `identificationDocuments`, `languages`, `races`, `sexDescriptor`, `tribalAffiliations`, `visas` | `staffDemographics` |
| `identificationCodes` (collection) | `staffIdentificationCodes` (key: `staffIdentificationSystemDescriptor`, `educationOrganizationId`, `staffUniqueId`) |

- `staffEducationOrganizationContactAssociations` is removed, with its `/deletes`, `/keyChanges` and
  `/partitions` endpoints. Send its addresses, telephones and email to `staffDirectories`. `contactTitle` and
  `contactTypeDescriptor` have no 6.0 home; `contactTypeDescriptors` is removed.
- Added to `staffs`: `highlyQualifiedAcademicSubjects` (collection of `academicSubjectDescriptor`),
  `educatorPreparationPrograms`, `educatorResearch`, `openStaffPositionReference`.

## Other identification code resources (new, optional)

- `educationOrganizationIdentificationCodes` replaces the `identificationCodes` collection on
  `communityOrganizations`, `communityProviders`, `educationOrganizationNetworks`, `educationServiceCenters`,
  `localEducationAgencies`, `organizationDepartments`, `postSecondaryInstitutions`, `schools` and
  `stateEducationAgencies` (B). Key: `educationOrganizationIdentificationSystemDescriptor`,
  `educationOrganizationId`.
- `contactIdentificationCodes` (key: `contactIdentificationSystemDescriptor`, `contactUniqueId`,
  `educationOrganizationId`) and `candidateIdentificationCodes` (key: `candidateIdentificationSystemDescriptor`,
  `candidateIdentifier`, `educationOrganizationId`) are new.

## Assessment (B)

| Resource | 5.2 | 6.0 |
|---|---|---|
| `assessments` | `academicSubjects[].academicSubjectDescriptor` (required collection) | `academicSubjectDescriptor` (required, single) |
| `objectiveAssessments` | `parentObjectiveAssessmentReference` (optional) | `parentObjectiveAssessments[].parentObjectiveAssessmentReference` (optional collection) |
| `studentAssessments` | `schoolYearTypeReference` optional | required |
| `studentAssessments` | — | `assessedGradeLevelDescriptor` (grade of the test form; `whenAssessedGradeLevelDescriptor` stays the student's grade) |
| `studentAssessments` | — | `indicators[]` (`indicatorName`, `indicator` required; `indicatorGroup`): non-score vendor flags, instead of misusing score results |
| `studentAssessmentRegistrations` | `studentEducationOrganizationAssociationReference` | `studentDemographicReference` (same fields: `educationOrganizationId`, `studentUniqueId`) |

An assessment tagged with several subjects in 5.2 needs one subject chosen, or one assessment per subject.

## studentSpecialEducationProgramAssociations

| 5.2 | 6.0 |
|---|---|
| `lastEvaluationDate` | `iepLastEvaluationDate` (B, rename) |
| `iepReviewDate` | `iepLastReviewDate` (B, rename) |
| — | `iepEvaluationDueDate` (optional) |
| — | `iepReviewDueDate` (optional) |

## Educator preparation (EPDM / TPDM) in core (B)

- Paths move from `/tpdm/` to `/ed-fi/`: `candidates`, `candidateEducatorPreparationProgramAssociations`,
  `educatorPreparationPrograms`, `evaluations`, `evaluationObjectives`, `evaluationElements`, the four
  `...Ratings`, `performanceEvaluations`, `rubricDimensions`, `financialAids`,
  `surveyResponsePersonTargetAssociations`, `surveySectionResponsePersonTargetAssociations`.
- Descriptor values: `uri://tpdm.ed-fi.org/XDescriptor#code` becomes `uri://ed-fi.org/XDescriptor#code`.
- `credentials`, `schools` and `surveyResponses` no longer have the TPDM `_ext` of 5.2; the educator
  preparation fields are core fields in 6.0 (see Added fields).
- Rating renames: `results[].rating` -> `results[].numericRating` on `performanceEvaluationRatings`,
  `evaluationRatings`, `evaluationObjectiveRatings`, `evaluationElementRatings`; `minRating` / `maxRating` ->
  `minNumericRating` / `maxNumericRating` (top level and in `ratingLevels[]`) on `evaluations`,
  `evaluationObjectives`, `evaluationElements`, and in `ratingLevels[]` on `performanceEvaluations`.
- `candidates`: `genderDescriptor` -> `genderIdentity` (string); `economicDisadvantaged` (boolean) ->
  `economicDisadvantageDescriptor`; `sexDescriptor` is now required. Added: `citizenshipStatusDescriptor`,
  `identificationDocuments`, `internationalAddresses`, `visas`, `characteristics`, `indicators`,
  `eppProgramDegrees`, `backgroundCheck`, `previousCareerDescriptor`, `tuitionCost`, `loginId`,
  `profileThumbnail`. `genderDescriptors` is removed.
- `candidateEducatorPreparationProgramAssociations`: added `applicationReference`, `candidateIndicators`;
  `degreeSpecializations[].specializationBeginDate` is required.
- Removed deprecated EPDM properties (source names): `CandidateEducatorPreparationProgramAssociation`
  `MajorSpecialization` and `MinorSpecialization`; `CandidateIndicator.Period`; `Candidate`
  `OldEthnicityDescriptor`, `CohortYear`, `Aid`, `ProgramComplete`, `DegreeSpecialization`,
  `ApplicationReference`; `EducatorPreparationProgram.EducatorPreparationProgramType`; the `ProgramGateway`
  descriptor.

## Added resources

Read each resource file under `ds-6.1/resources/` for fields and keys.

- Credential: `certifications`, `certificationExams`, `certificationExamResults`, `credentialEvents`.
- Educator Preparation Program: `candidateIdentificationCodes`, `candidateRelationshipToStaffAssociations`,
  `fieldworkExperiences`, `fieldworkExperienceSectionAssociations`,
  `staffEducatorPreparationProgramAssociations`.
- Path: `paths`, `pathPhases`, `pathMilestones`, `studentPaths`, `studentPathPhaseStatuses`,
  `studentPathMilestoneStatuses`.
- Performance Evaluation: `goals`, `quantitativeMeasures`, `quantitativeMeasureScores`,
  `surveySectionAggregateResponses`.
- Recruiting and Staffing: `applicantProfiles`, `applications`, `applicationEvents`, `recruitmentEvents`,
  `recruitmentEventAttendances`, `professionalDevelopmentEvents`, `professionalDevelopmentEventAttendances`,
  `openStaffPositionEvents`.
- Identification and demographics: `studentDemographics`, `studentDirectories`, `studentIdentificationCodes`,
  `staffDemographics`, `staffDirectories`, `staffIdentificationCodes`, `contactIdentificationCodes`,
  `educationOrganizationIdentificationCodes`.

## Added fields (non-breaking)

| Resource | Field |
|---|---|
| `credentials` | `certificationReference`, `certificationTitle`, `certificationRouteDescriptor`, `boardCertificationIndicator`, `credentialStatusDescriptor`, `credentialStatusDate`, `educatorRoleDescriptor`, `personReference`, `studentAcademicRecords[]` |
| `graduationPlans` | `requiredCertifications[]` (`certificationTitle` required, `certificationReference`, `certificationRouteDescriptor`) |
| `schools` | `federalLocaleCodeDescriptor`, `improvingSchool`, `accreditationStatusDescriptor`, `postSecondaryInstitutionReference` |
| `localEducationAgencies`, `stateEducationAgencies`, `postSecondaryInstitutions` | `federalLocaleCodeDescriptor` |
| `openStaffPositions` | `positionControlNumber`, `fullTimeEquivalency`, `minSalary`, `maxSalary`, `totalBudgeted`, `fundingSourceDescriptor`, `openStaffPositionReasonDescriptor`, `highNeedAcademicSubject`, `isActive`, `schoolYearTypeReference`, `termDescriptor` |
| `staffEducationOrganizationAssignmentAssociations` | `yearsOfExperienceAtCurrentEducationOrganization` (number) |
| `staffEducationOrganizationEmploymentAssociations` | `backgroundChecks[]`, `lengthOfContractDescriptor`, `probationCompleteDate`, `salary`, `seniorities[]`, `tenured`, `tenureTrack` |
| `studentGradebookEntries` | `dateCompleted`, `assignmentPassed` |
| `surveyResponses` | `personReference` |
| `surveySections` | `evaluationElementReference` |

## Longer strings

- `IdentificationCode`-based fields go from 60 to 120 characters, including `assessmentIdentifier`,
  `identificationCode` on assessments, objective assessments and assessment items, `courseCode`,
  `credentialIdentifier`, `calendarCode`, `sessionName`, `surveyIdentifier`, `questionCode`,
  `studentAssessmentIdentifier`, every `loginId`, and `issuerDocumentIdentificationCode`.
- Also 60 to 120: `courseTitle` (on `courses`, `courseTranscripts`, `learningStandards`),
  `courseOfferings.localCourseTitle` and `learningStandards.learningStandardItemCode`.
  `educationContents.authors[].author`: 100 to 255. (The release notes give 100 for
  `learningStandardItemCode`; the API specification has 120.)

## Descriptors

- Removed: `contactTypeDescriptors`, `genderDescriptors`.
- New, for the new resources and fields: `economicDisadvantageDescriptors`, `federalLocaleCodeDescriptors`,
  `candidateIdentificationSystemDescriptors`, `contactIdentificationSystemDescriptors`, and the EPDM sets
  (application, background check, certification, credential event, path, open staff position, recruitment
  event, quantitative measure, salary, and others). Search `ds-6.1/descriptors.md`.
