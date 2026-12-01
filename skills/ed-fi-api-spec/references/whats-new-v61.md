# Changes from Data Standard 6.0 to 6.1

Scope: v6.0 -> v6.1 (released May 2026). The source states the release is non-breaking: a 6.0 client works
against 6.1 unchanged. Field names are from the 6.1 API specification (`ds-6.1`).

## Migration checklist

1. Nothing is required. Optional adoption:
2. Responsibility: populate `responsibleEducationOrganizationReference` on
   `studentEducationOrganizationResponsibilityAssociations`, and move residency off
   `studentSchoolAssociations.residencyStatusDescriptor` (deprecated).
3. Addresses: send `addresses[].characteristics[]` where a flag such as "primary" was carried in a contact
   type or an extension.
4. Special education vendors: consider the EARLY ACCESS IEP resources. SIS vendors: keep using
   `studentSpecialEducationProgramAssociations`.
5. Refresh any cached `stateAbbreviationDescriptor` values (updated to full state and territory names).

## studentEducationOrganizationResponsibilityAssociations

- Added `responsibleEducationOrganizationReference` (optional; supply `educationOrganizationId`): the
  organization that holds the responsibility named by `responsibilityDescriptor` (residency, funding,
  accountability, transportation, services). `educationOrganizationReference` stays the reporting
  organization, so a reporter can record a responsibility held by an organization that does not submit its
  own data.
- The source advises populating it whenever another organization holds the responsibility.
- Use this association for responsibility, `studentSchoolAssociations` for enrollment and
  `studentEducationOrganizationAssociations` for indicators.
- `studentSchoolAssociations.residencyStatusDescriptor` is deprecated (still accepted), removal planned for
  Data Standard 8.0.

## Address characteristics

- Added `characteristics` (optional collection; each item an `addressCharacteristicDescriptor`) inside
  `addresses[]` on `studentDirectories`, `staffDirectories`, `contacts`, `candidates`, `applicantProfiles`,
  `schools`, `localEducationAgencies`, `stateEducationAgencies`, `educationServiceCenters`,
  `postSecondaryInstitutions`, `communityOrganizations`, `communityProviders`, `educationOrganizationNetworks`
  and `organizationDepartments`. The release notes call it `addressCharacteristics`; the API name is
  `characteristics`.
- Examples: Primary, Validated, Receives Disciplinary Reports. `addressTypeDescriptor` (Mailing, Physical, …)
  stays the address type and part of the item's identity; use a characteristic for roles such as primary, of
  which an address can have several.
- New descriptor: `addressCharacteristicDescriptors`.

## Special Education Data Model (EARLY ACCESS, may change)

New resources for detailed, longitudinal IEP and IDEA tracking. `studentSpecialEducationProgramAssociations`
remains for consolidated reporting.

| Resource | Natural key |
|---|---|
| `studentIEPs` | `iepFinalizedDate`, `studentIEPIdentifier`, `educationOrganizationId`, `studentUniqueId` |
| `studentIEPGoals` | `iepGoalIdentifier` + the `studentIEPs` key |
| `studentIEPServicePrescriptions` | `servicePrescriptionDescriptor`, `servicePrescriptionDate` + the `studentIEPs` key |
| `studentIEPServiceDeliveries` | `serviceDeliveryDescriptor`, `iepServiceDeliveryIdentifier`, `serviceDeliveryDate` + the `studentIEPs` key |
| `ideaEvents` | `ideaEventTypeDescriptor`, `ideaEventIdentifier`, `educationOrganizationId`, `studentUniqueId` |

- Create the `studentIEPs` record before its goals, prescriptions and deliveries.
- New descriptors include `ideaEventTypeDescriptors`, `iepStatusDescriptors`, `iepGoalTypeDescriptors`,
  `servicePrescriptionDescriptors`, `serviceDeliveryDescriptors`, `serviceLocationTypeDescriptors`,
  `serviceProviderTypeDescriptors`, `durationIntervalDescriptors`,
  `frequencyIntervalDescriptors`, `eventComplianceDescriptors`, `eventReasonDescriptors`.
- The source recommends adoption by special education vendors first. Say that a resource is EARLY ACCESS
  whenever you use one. Feedback: Data Standard RFC 28b.

## Documentation-only changes (no API effect)

- `financialAids` and `aidTypeDescriptors` move from the Enrollment domain to Student Identification and
  Demographics in the documentation; the path stays `/ed-fi/financialAids`.
- `stateAbbreviationDescriptor` values were updated to show the full state or territory name; read the
  values from the target API rather than assuming the 6.0 text.
- Descriptor documentation and domain groupings were cleaned up; UML diagrams are now Mermaid in the Data
  Standard repository.
