# Relationship to Open Badges 3, ELM, CLR and Wallets

> **Status: draft, for review by the Metadata Steering Group.** Based on metadata model **v2** and the draft [OB3 profile](eduCredentials-Metadata-Model-OB3) (v3). Sources checked on 10 December 2026.

eduCredentials is the next version of Edubadges. It starts with Open Badges 3.0 and the 17 metadata extensions. Support for the wallet ecosystem comes next, followed by ELM. Support for CLR will be investigated after that. This page explains how these standards relate to the metadata model.

The metadata model defines **which educational information** a credential carries. Open Badges 3.0 (OB3) and the European Learning Model (ELM) are two ways to express that information. The Comprehensive Learner Record (CLR) bundles several credentials. A wallet stores and presents them. These are different layers, so an institution does not have to choose between the metadata model and OB3 or ELM.

```mermaid
flowchart TD
    M["Metadata model<br/>17 elements"] --> OB2["Open Badges 2.1<br/>Edubadges, current"]
    M --> OB3["Open Badges 3.0<br/>eduCredentials, step 1"]
    M --> ELM["ELM / European Digital Credential<br/>eduCredentials, step 3"]
    OB3 -.-> CLR["CLR 2.0<br/>to be investigated"]
    OB3 --> W["Wallet<br/>eduCredentials, step 2"]
    CLR -.-> W
    ELM --> E["Europass"]
    ELM -.->|"needs a wallet format"| W
```

| | What it is | Relationship to the metadata model | Status |
|---|---|---|---|
| **Open Badges 2.1** | Badge standard with hosted or signed verification | Basis of v2: OB 2.1 plus 17 extensions | In use by Edubadges |
| **Open Badges 3.0** | One achievement as a W3C Verifiable Credential | Native fields plus one extension | eduCredentials, step 1: draft profile |
| **ELM / EDC** | European data model for learning, and the sealed credential based on it | Same content in a richer structure | eduCredentials, step 3: mapping proposed here |
| **CLR 2.0** | Verifiable Credential that contains other credentials | Container for OB3 credentials; adds no metadata | To be investigated (step 4) |
| **Wallet** | Application that holds and presents credentials | Sets requirements for format, signature and holder | eduCredentials, step 2 |

## Open Badges 3.0

The field mapping is on the [OB3 page](eduCredentials-Metadata-Model-OB3). In short:

| OB 2.1 | OB 3.0 |
|---|---|
| Issuer | `issuer` (Profile), with the institution as `parentOrg` |
| BadgeClass | `Achievement` |
| Assertion | `OpenBadgeCredential` |
| Hosted or signed verification | Cryptographic proof |

- **An OB2 edubadge is not an OB3 credential.** Learners will be able to convert an existing edubadge to an eduCredential in the new format. See [Existing edubadges](Roadmap-and-Maintenance#existing-edubadges).
- **Extensions stay optional for others.** OB3 does not allow an extension to be required. Other OB3 software can accept the credential and ignore the additional properties.
- **Some v2 content does not fit.** v2 allows several languages, countries and languages of instruction. The OB3 profile allows one of each.

## ELM and European Digital Credentials

ELM is the data model. A **European Digital Credential for Learning (EDC)** is a credential that uses ELM and is sealed with an advanced or qualified electronic seal under eIDAS.

OB3 puts almost everything on one `Achievement`. ELM spreads it over linked classes:

| Question | ELM class |
|---|---|
| What was achieved? | `LearningAchievement` |
| What does the achievement stand for? | `LearningAchievementSpecification` or `Qualification` |
| How did the learner learn? | `LearningActivity` and its specification |
| How was it assessed? | `LearningAssessment` and its specification |
| Who awarded it? | `AwardingProcess` with an `Organisation` |

### Mapping of the 17 extensions

Paths start at one of these points:

- **claim** = `credentialSubject.hasClaim` (a `LearningAchievement`)
- **spec** = `credentialSubject.hasClaim.specifiedBy` (the badge definition)
- **org** = `issuer` and `claim.awardedBy.awardingBody` (the institution)

Fit: ● direct, ◐ needs conversion or a choice, ○ no full equivalent.

\# | Extension | ELM location | Fit | Note
-- | -- | -- | -- | --
1 | InstitutionCountry | `org.location.address.countryCode` | ◐ | Convert the 2-letter code to the EU country list (`NL` → `…/country/NLD`).
2 | InstitutionName | `org.legalName` | ● | Multilingual in both.
3 | InstitutionIdentifier | `org.identifier[]` (`schemeName`, `notation`) | ● | Use the scheme name from v2, such as `BRIN`.
4 | GradingTable | `claim.provenBy.specifiedBy.gradingScheme.supplementaryDocument` | ● | `GradingScheme` also needs a title.
5 | Language | `spec.influencedBy.language` | ◐ | Convert the BCP 47 tag to the EU language list (`en` → `…/language/ENG`). The region is lost.
6 | ECTS | `spec.creditPoint` | ● | Framework: European Credit Transfer System.
7 | StudyLoad | `spec.volumeOfLearning` | ◐ | ISO 8601 duration: 140 hours is `PT140H`.
8 | TimeInvestment | `spec.volumeOfLearning` | ◐ | Same property as 7, so the difference between the two disappears.
9 | EQF | `spec.eqfLevel` | ◐ | Only available if `spec` is a `Qualification`. See open question 1.
10 | LearningOutcome | `spec.learningOutcome[].title` | ● | ELM can also link each outcome to ESCO skills; v2 has no field for that.
11 | EducationProgramIdentifier | `spec.isPartOf.identifier` | ◐ | The code identifies the programme the badge belongs to, not the badge. ELM also requires the programme's title.
12 | ParticipationForm | `spec.influencedBy.mode[]` | ◐ | See value lists.
13 | AssessmentType | `claim.provenBy.specifiedBy.dcType` | ◐ | One type per assessment. See value lists.
14 | SupervisionType | `claim.provenBy.idVerification` | ◐ | See value lists.
15 | QualityAssurance | `evidence.accreditation` | ◐ | Europass also uses this for self-attested quality information. ELM requires an accrediting agent, which v2 does not record.
16 | IntegrationOptions | `spec.isPartOf` | ○ | `stacksInto` fits if the title of the larger credential is known. `Standalone` and `Stackable` have no equivalent.
17 | GradeAchieved | `claim.provenBy.grade` | ◐ | Optional in v2, but required in ELM as soon as a `LearningAssessment` is included.

### Value lists

Europass lets issuers use their own terms where its lists have no suitable value. The mappings below are proposals.

**Participation form** → *Mode of learning and assessment* (`http://data.europa.eu/snb/learning-assessment/…`)

| Metadata model | ELM |
|---|---|
| `Online` | Online (`920fbb3cbe`) |
| `Onsite` | Presential (`9191af2ed9`) |
| `Blended` | Blended (`e92d221e4d`) |
| `WorkExperience` | Workbased (`729f3bed4b`) |
| `Volunteering`, `PersonalizedLearningActivities`, `ByChoiceOfParticipant` | No match; use a term of our own |

**Assessment type** → *Assessment type* (`http://data.europa.eu/snb/assessment/…`)

| Metadata model | ELM |
|---|---|
| `Portfolio` | portfolio (`4f03b91c0e`) |
| `ApplicationOfSkill` | practical assessment (`6a4db9f11d`) |
| `Testing` | Ambiguous: written examination (`6e6cb2cc78`), oral examination (`d30284d7df`) or quiz (`b1b68f6735`) |
| `RecognitionOfPriorLearning`, `PersonalizedAssessment`, `ByChoiceOfParticipant` | No match; use a term of our own |

**Supervision** → *Method of supervision and verification*

The European list has four concepts; Edubadges v2 has five values. The likely cause is that v2 splits supervised assessment with identity verification into online and on-site. The `mode` of the assessment (Online or Presential) can carry that split. The labels of three of the four concepts still have to be confirmed before this mapping is fixed.

### What ELM needs that v2 does not provide

| Needed | Why | Possible source |
|---|---|---|
| Learner's name and other identifying data | v2 identifies the recipient by a (hashed) e-mail address; Europass identifies the learner as a person | eduID or the institution, at the time of issue |
| eIDAS identifier of the issuer | Required for the issuer in the EDC profile | The electronic seal |
| Electronic seal | Required to issue an EDC | Trust service provider, or a party that seals on the institution's behalf |
| Titles for the assessment, programme and target credential | Required by each ELM class | Student information system, or fixed texts |

### Example

This is the badge from the [OB3 page](eduCredentials-Metadata-Model-OB3#complete-example) in ELM. Labels, concept schemes and repeated organisation details are left out here.

```json
{
  "type": ["VerifiableCredential", "EuropeanDigitalCredential"],
  "issuer": {
    "id": "https://ror.org/057w15z03",
    "type": "Organisation",
    "legalName": {
      "nl": "Erasmus Universiteit Rotterdam",
      "en": "Erasmus University Rotterdam"
    },
    "identifier": [
      { "type": "Identifier", "schemeName": "BRIN", "notation": "21PE" }
    ]
  },
  "credentialSubject": {
    "type": "Person",
    "fullName": { "en": "Jan Jansen" },
    "hasClaim": {
      "type": "LearningAchievement",
      "title": { "en": "Introduction to Data Science" },
      "provenBy": {
        "type": "LearningAssessment",
        "title": { "en": "Final assessment" },
        "grade": { "type": "Note", "noteLiteral": { "en": "8" } }
      },
      "specifiedBy": {
        "id": "https://api.educredentials.nl/public/badges/data-science-intro",
        "type": "Qualification",
        "title": { "en": "Introduction to Data Science" },
        "isPartialQualification": true,
        "eqfLevel": { "id": "http://data.europa.eu/snb/eqf/7", "type": "Concept" },
        "creditPoint": {
          "type": "CreditPoint",
          "framework": {
            "id": "http://data.europa.eu/snb/education-credit/6fcec5c5af",
            "type": "Concept"
          },
          "point": "2.5"
        },
        "isPartOf": [
          {
            "type": "Qualification",
            "title": { "nl": "Algemene Cultuurwetenschappen" },
            "identifier": {
              "type": "Identifier",
              "schemeName": "CROHO",
              "notation": "56823"
            }
          }
        ]
      }
    }
  }
}
```

The complete version is `ho-v2-elm-credential.json`. It leaves out supervision, because that value list is not yet confirmed. Validation results:

- **SHACL:** tested against the Commission's *EDC generic* shapes as published on GitHub. One requirement is not met: the issuer's eIDAS identifier. The Commission's own unsealed sample lacks it too; its sealed sample has it.
- **JSON Schema:** valid against the EBSI schema for ELM 3.2, after adding the extra `VerifiableAttestation` type that EBSI requires.
- **Still to do:** test against the current ELM release. The GitHub repository is archived, and the ELM Browser now publishes version 3.3.1.

### Generate OB3 and ELM from the same source

eduCredentials should generate OB3 and ELM each from its own source metadata. Converting OB3 to ELM loses information that ELM can hold:

| Element | v2 | OB3 profile | ELM |
|---|---|---|---|
| Institution name, learning outcomes, quality framework | Multilingual | One language | Multilingual |
| Country, language of instruction | Several | One | Several |

## CLR

A CLR is itself a Verifiable Credential. It contains one or more other credentials and can describe how the achievements relate. An eduCredential can be included without changes, so **no extra metadata is needed**.

| | `stacksInto` (metadata model) | `association` (CLR) |
|---|---|---|
| Says | This badge *can* count towards a larger credential | These achievements *are* related, according to the publisher |
| Recorded in | The badge definition | The learner's record |
| Moment | Before anyone earns the badge | After the achievements have been awarded |

```json
{
  "type": ["VerifiableCredential", "ClrCredential"],
  "credentialSubject": {
    "type": "ClrSubject",
    "verifiableCredential": [
      "… certificate, signed OpenBadgeCredential …",
      "… Introduction to Data Science, signed OpenBadgeCredential …"
    ],
    "association": [
      {
        "type": "Association",
        "associationType": "isParentOf",
        "sourceId": "https://www.example.org/programmes/data-science-certificate",
        "targetId": "https://api.educredentials.nl/public/badges/data-science-intro"
      }
    ]
  }
}
```

(Abbreviated and not validated; the text strings stand for complete credentials.)

**When to use it.** A CLR is useful when a learner needs one signed overview, for example a set of microcredentials that led to a certificate. ELM covers part of this with `hasPart`, but Europass does not support stacking credentials that are already sealed. A CLR keeps the original signed credentials.

**Plan.** Support for CLR will be investigated after OB3, wallets and ELM. Questions for that investigation: who needs the overview, who publishes and signs it, and does `hasPart` in ELM already cover the need? One choice matters now: keep `Achievement` identifiers stable, because CLR associations refer to them.

## Wallets

A credential that fits *a* wallet does not automatically fit the *European Digital Identity (EUDI) Wallet*. The table follows version 3.0 of its Architecture and Reference Framework (ARF).

| Attestation | Formats allowed | Meaning for eduCredentials |
|---|---|---|
| Qualified, or issued for a public authentic source | ISO/IEC 18013-5 or SD-JWT VC | OB3 and ELM credentials cannot be used as they are; the content needs a representation in one of these formats |
| Non-qualified | The two above, or W3C Verifiable Credentials 2.0 | OB3 is possible in principle, but wallets do not have to support this format |

The ARF notes that W3C Verifiable Credentials are the reference format in education, and that support *may* become required once ETSI profiles are available. Each type of attestation also needs a **rulebook**. The Commission's public rulebook catalogue currently contains only the PID and the mobile driving licence.

### From OB3 example to wallet credential

The example on the OB3 page shows the metadata. A credential issued to a wallet also needs:

| Needed | OB3 example now | To add |
|---|---|---|
| Holder | Hashed e-mail address only | `credentialSubject.id` with an identifier whose key the wallet controls |
| Status | Not present | `credentialStatus`, for example `BitstringStatusListEntry` |
| Signature | Not present | An embedded `proof`, or a signed JWT around the credential |
| Delivery | Not described | An issuance protocol such as OpenID4VCI |

```json
{
  "credentialSubject": {
    "id": "did:jwk:…",
    "type": ["AchievementSubject"]
  },
  "credentialStatus": {
    "id": "https://example.org/status/3#94567",
    "type": "BitstringStatusListEntry",
    "statusPurpose": "revocation",
    "statusListIndex": "94567",
    "statusListCredential": "https://example.org/status/3"
  }
}
```

None of this changes the 17 metadata elements. It belongs in an issuance profile next to the metadata model.

### Direction for eduCredentials

Support for the wallet ecosystem is part of the [roadmap](Roadmap-and-Maintenance#roadmap). The [ec-issuer documentation](https://github.com/educredentials/ec-issuer) describes two routes: OB3 credentials to a wallet through OpenID4VCI, and ELM credentials as a downloadable file for Europass.

## Open questions for the Metadata Steering Group

1. **Qualification or not?** ELM only offers `eqfLevel` on a `Qualification`. Is it acceptable to describe a course or microcredential as a (partial) qualification, when it may not be formally classified in the NLQF?
2. **Programme code in OB3.** v2 says the CROHO or CREBO code identifies the programme the badge *belongs to*. The OB3 profile puts it in `achievement.otherIdentifier`, which identifies the achievement itself. Should this move, for example to an `alignment`?
3. **Grade.** If no grade was recorded, may an ELM credential state "Passed", or should the assessment only be described in the specification?
4. **Quality assurance.** Who is the accrediting agent for the sector quality frameworks: the institution, the sector association or another body?
5. **ESCO.** Should the model get an optional field to link learning outcomes to ESCO skills?
6. **Learner identity.** Which personal data may be included in an ELM or wallet credential, and from which source?

## Sources

- Edubadges and eduCredentials: [technical description v2](3-‐-Technical-description-of-the-Edubadges-Metadata-Model), [OB3 profile](eduCredentials-Metadata-Model-OB3), [roadmap](Roadmap-and-Maintenance)
- 1EdTech: [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/), [CLR 2.0](https://www.imsglobal.org/spec/clr/v2p0/)
- European Commission: [ELM Browser](https://europa.eu/europass/elm-browser/index.html), [ELM v3 shapes and samples (archived)](https://github.com/european-commission-empl/European-Learning-Model), [Europass mapping for micro-credentials](https://europass.europa.eu/system/files/2026-05/MC-Mapping.pdf), [how to issue EDCs](https://europass.europa.eu/en/how-issue-european-digital-credentials-learning)
- EUDI Wallet: [Architecture and Reference Framework](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework) (section 5.4; requirements ARB_01 and ARB_01a), [rulebook catalogue](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog)
