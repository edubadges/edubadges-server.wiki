# Required and Optional Metadata Elements (v2)

> This page describes which metadata elements of an edubadge **BadgeClass** are **required**, **optional** or **not applicable**, depending on the type of badge class and the education sector of the institution. It also lists the validation rules and default values that the Edubadges application applies.
>
> The rules on this page are the business rules as implemented in the Edubadges application (release 7.0). They are expressed in terms of metadata model **v2**. For the definition of each extension (JSON-LD context, JSON Schema and examples), see [3 ‐ Technical description of the Edubadges Metadata Model](https://github.com/edubadges/edubadges-server/wiki/3-%E2%80%90-Technical-description-of-the-Edubadges-Metadata-Model).

## Contents

1. [Why business rules on top of the schema?](#why-business-rules-on-top-of-the-schema)
2. [Badge class types](#badge-class-types)
3. [Education sector](#education-sector)
4. [Overview: required and optional elements](#overview-required-and-optional-elements)
5. [Study load: ECTS, SBU and time investment](#study-load-ects-sbu-and-time-investment)
6. [Rules per element group](#rules-per-element-group)
7. [Award settings and defaults](#award-settings-and-defaults)
8. [Markdown support](#markdown-support)
9. [Open points](#open-points)

---

## Why business rules on top of the schema?

The v2 JSON Schemas describe what a *valid* extension looks like: the property names, data types and permitted value ranges. They do not say whether an extension must be present, because that depends on the kind of badge class. For example, the schema allows `ectsCredits` between 0.5 and 240, but a microcredential is only valid between 3 and 30 ECTS.

These dependencies are enforced by the Edubadges application when a badge class is created or edited. They are documented here so that institutions, developers and integrators know what to expect from an edubadge of each type.

In short:

| Layer | Defines | Where documented |
|---|---|---|
| Open Badges 2.0 core | Base structure of Issuer, BadgeClass, Assertion | [Open Badges 2.0 specification](https://www.imsglobal.org/sites/default/files/Badges/OBv2p0Final/index.html) |
| Edubadges extensions v2 | Structure and allowed values of each extension | Page 3 |
| **Business rules (this page)** | **Which elements are required per badge class type, stricter ranges and defaults** | **This page** |

---

## Badge class types

When creating a badge class, an institution staff member chooses one of three types.

| Type | Description |
|---|---|
| **Microcredential** | A badge class for microcredentials that fall under the quality framework for professionals in higher education (HBO/WO) or vocational education (MBO), with all metadata in line with the EU recommendation on microcredentials. Shown with the MC icon. |
| **Regular edubadge** | A badge class for knowledge and skills acquired *within* the curriculum of an accredited programme. ECTS (HO) or SBU (MBO) are attached to it. |
| **Extracurricular edubadge** | A badge class for knowledge and skills that are *not* part of the curriculum of an accredited programme. No ECTS or SBU are attached to it. |

## Education sector

Some rules depend on the sector of the institution, which follows from the logged-in staff member:

* **MBO**: secondary vocational education. Study load is expressed in **SBU** (*studiebelastingsuren*, study load hours).
* **HO**: higher education (HBO and WO). Study load is expressed in **ECTS** or, for microcredentials, alternatively as **time investment** in hours.

---

## Overview: required and optional elements

Legend: **required** · optional · — not applicable

### Basic information

| Element | v2 property | Microcredential | Regular | Extracurricular |
|---|---|---|---|---|
| Name | `name` (OB core) | **required** | **required** | **required** |
| Issuer | `issuer` (OB core) | **required** | **required** | **required** |
| Image | `image` (OB core) | **required** | **required** | **required** |
| Description | `description` (OB core) | **required** | **required** | **required** |
| Learning outcomes | `extensions:LearningOutcomeExtension` → `learningOutcome` | **required** | **required** | **required** |
| Criteria | `criteria.narrative` (OB core) | **required** | **required** | **required** |

### Programme information

| Element | v2 property | Microcredential | Regular | Extracurricular |
|---|---|---|---|---|
| Language of instruction | `extensions:LanguageExtension` → `language` | **required** | **required** | **required** |
| Study load: ECTS (HO) | `extensions:ECTSExtension` → `ectsCredits` | **required**¹ | **required** | — |
| Study load: SBU (MBO) | `extensions:StudyLoadExtension` → `studyLoadHours` | **required** | **required** | optional |
| Time investment | `extensions:TimeInvestmentExtension` → `timeInvestmentHours` | **required**¹ (HO only) | — | optional (HO) |
| EQF level | `extensions:EQFExtension` → `eqfLevel` | **required** | **required** | optional |
| Form of participation | `extensions:ParticipationFormExtension` → `formOfParticipation` | **required** | optional | optional |
| Programme identifier (CROHO / CREBO) | `extensions:EducationProgramIdentifierExtension` → `educationProgramIdentifier` | optional | **required** | optional |

¹ For an HO microcredential, the study load is required as *either* ECTS *or* time investment, not both. See [Study load](#study-load-ects-sbu-and-time-investment).

### Assessment information

| Element | v2 property | Microcredential | Regular | Extracurricular |
|---|---|---|---|---|
| Type of assessment | `extensions:AssessmentTypeExtension` → `assessmentType` | **required** | optional | optional |
| Was the assessment supervised? | `extensions:SupervisionTypeExtension` → `supervisionType`² | **required** | optional | optional |
| Was identity verified? | `extensions:SupervisionTypeExtension` → `supervisionType`² | **required** | optional | optional |

² In the application these are two yes/no questions. In v2 they are combined into a single `supervisionType` value. See [Assessment information](#assessment-information-1).

### Quality assurance

| Element | v2 property | Microcredential | Regular | Extracurricular |
|---|---|---|---|---|
| Quality assurance name | `extensions:QualityAssuranceExtension` → `frameworkName` | **required** (prefilled) | optional | optional |
| Quality assurance URL | `extensions:QualityAssuranceExtension` → `frameworkUrl` | **required** | optional | optional |
| Quality assurance description | `extensions:QualityAssuranceExtension` → `frameworkDescription` | **required** | optional | optional |

### Related educational framework

| Element | v2 property | Microcredential | Regular | Extracurricular |
|---|---|---|---|---|
| Name | `alignment[].targetName` (OB core) | optional | optional | optional |
| Framework | `alignment[].targetFramework` (OB core) | optional | optional | optional |
| URL | `alignment[].targetUrl` (OB core) | optional | optional | optional |
| Code | `alignment[].targetCode` (OB core) | optional | optional | optional |
| Description | `alignment[].targetDescription` (OB core) | optional | optional | optional |

A badge class can have more than one related educational framework.

---

## Study load: ECTS, SBU and time investment

A badge class carries **at most one** of `ECTSExtension`, `StudyLoadExtension` or `TimeInvestmentExtension`. The individual JSON Schemas cannot enforce this, so the application does. The application also applies stricter ranges than the schemas.

### MBO

| | Microcredential | Regular | Extracurricular |
|---|---|---|---|
| Unit | Hours (SBU) | Hours (SBU) | Hours (SBU) |
| v2 property | `studyLoadHours` | `studyLoadHours` | `studyLoadHours` |
| Required / optional | **required** | **required** | optional |
| Minimum | 240 | 1 | 1 |
| Maximum | none | none | none |
| Default | 240 | 24 | none |
| Rule | Whole hours only. Minimum value is 240 hours. | Whole hours only. | Optional. Whole hours only. |

### HO (HBO / WO)

| | Microcredential, option A | Microcredential, option B | Regular | Extracurricular |
|---|---|---|---|---|
| Unit | ECTS | Time investment (hours) | ECTS | Time investment (hours) |
| v2 property | `ectsCredits` | `timeInvestmentHours` | `ectsCredits` | `timeInvestmentHours` |
| Required / optional | **required** (A *or* B) | **required** (A *or* B) | **required** | optional |
| Minimum | 3 | 84 | 0.5 | 1 |
| Maximum | 30 | 840 | 240 | none |
| Default | 3 | 84 | 3 | none |
| Step | 0.5 | 1 hour | 0.5 | 1 hour |
| Rule | Whole and half points only. Valid value between 3 and 30 points. | Whole hours only. Valid value between 84 and 840 hours. | Whole and half points only. Valid value between 0.5 and 240 points. | Optional. Whole hours only. |

---

## Rules per element group

### Basic information

* **Issuer** follows from the issuer under which the badge class is created. A different issuer can only be chosen when *copying* a badge class.
* **Description**, **learning outcomes** and **criteria** support Markdown.

### Programme information

* **Language of instruction**: the default is the language set in the institution settings.
* **EQF level**: EQF 1 to EQF 8 (`eqfLevel` 1–8). Default: empty.
* **Form of participation**: default empty. The options shown in the application are:

  | HO | MBO |
  |---|---|
  | Blended | Blended |
  | On-site | Online |
  | Online | On location (*op locatie*) |
  | Work experience | Work-based (*werkend leren*) |

  See [Open points](#open-points) for the mapping to the v2 values.
* **Programme identifier**: CROHO (HO) or CREBO (MBO) code, five digits. A badge class can have more than one.

### Assessment information

* **Type of assessment**: default empty. The options shown in the application are:

  | HO | MBO |
  |---|---|
  | (Written) exam | Professional product (*beroepsproduct*) |
  | Behavioural assessment | Behavioural assessment (*gedragsassessment*) |
  | Development report / reflection report | Personalised assessment |
  | Personalised type of assessment | Development or reflection report |
  | Portfolio / portfolio assessment | Portfolio / portfolio assessment |
  | Presentation / oral exam | Presentation / oral exam |

* **Supervision and identity verification**: in the application these are two booleans. Because they are booleans they *always* have a value, even for badge class types where they are optional. The default is **No (false)**. They are only shown on the badge class when the value is **true**.

  In v2 both answers are expressed as one `supervisionType` value:

  | Supervised? | Identity verified? | `supervisionType` |
  |---|---|---|
  | No | No | `UnsupervisedWithNoIdentityVerification` |
  | No | Yes | `UnsupervisedWithIdentityVerification` |
  | Yes | No | `SupervisedWithNoIdentityVerification` |
  | Yes | Yes | `SupervisedOnlineWithIdentityVerification` or `SupervisedOnsiteWithIdentityVerification` |

### Quality assurance

* For **microcredentials**, the quality assurance fields are prefilled with the quality framework for HO or MBO microcredentials.
* For **regular** and **extracurricular** badge classes, the fields are empty by default.
* The full text of the quality framework used to be stored in the related educational framework. It has moved to these quality assurance fields.
* Within one `qualityAssurance` object, v2 requires `frameworkName` and `frameworkUrl` and leaves `frameworkDescription` optional. For microcredentials the application also requires the description.

### Related educational framework

* All fields are optional for all badge class types.
* The description supports Markdown.

---

## Award settings and defaults

Award settings determine how a badge class can be awarded. Most of them are platform settings and are **not** part of the badge metadata. Exceptions are noted in the last column.

| Setting | Microcredential | Regular | Extracurricular | Default | In badge metadata? |
|---|---|---|---|---|---|
| Direct award allowed | ✓ | ✓ | ✓ | Yes | No |
| ↳ Evidence URL required | ✓ | ✓ | ✓ | No | No (setting); evidence itself goes on the Assertion |
| ↳ Narrative required | ✓ | ✓ | ✓ | No | No (setting) |
| Self-enrollment allowed | ✓ | ✓ | ✓ | Yes | No |
| ↳ Evidence required | ✓ | ✓ | ✓ | No | No (setting) |
| ↳ Narrative required | ✓ | ✓ | ✓ | No | No (setting) |
| ↳ Award to non-validated account | — | — | ✓ | No | No. **Will be removed from release 7.1.** |
| Allowed institutions | — | — | ✓ | — | No |
| Default expiration | ✓ | ✓ | ✓ | Never | Yes: `expires` on the Assertion |
| Tags | optional | optional | optional | none | Yes: `tags` (OB core) |
| Stackable | ✓ | ✓ | ✓ | No | Yes: `extensions:IntegrationOptionsExtension` (`Stackable` / `Standalone`) |
| Grade achieved required | ✓ | ✓ | ✓ | No | Yes: `extensions:GradeAchievedExtension` on the Assertion |

After completing the form, a badge class can be **published**, saved as **draft**, or **previewed**.

---

## Markdown support

The following elements support Markdown:

* Description
* Learning outcomes
* Criteria
* Quality assurance description
* Related educational framework description

---

## Open points

These differences between the application options and the v2 value lists still need to be resolved.

1. **Form of participation.** The v2 list (`Online`, `Onsite`, `Blended`, `Volunteering`, `WorkExperience`, `PersonalizedLearningActivities`, `ByChoiceOfParticipant`) is longer than the options shown in the application. The mapping for MBO "work-based" (*werkend leren*) to `WorkExperience` should be confirmed.
2. **Type of assessment.** The application options (exam, behavioural assessment, reflection report, portfolio, presentation, professional product) do not map one-to-one to the v2 values (`Testing`, `ApplicationOfSkill`, `Portfolio`, `RecognitionOfPriorLearning`, `PersonalizedAssessment`, `ByChoiceOfParticipant`). A mapping table should be added.
3. **Supervision.** The application asks *whether* the assessment was supervised, but v2 distinguishes supervised **online** from supervised **onsite** when identity is verified. It must be decided how the application captures this.
4. **Microcredential stacking.** For microcredentials, the EU recommendation expects information on stackability. Whether `IntegrationOptionsExtension` should become required for microcredentials is still open.
