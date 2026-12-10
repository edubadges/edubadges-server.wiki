> **Status: draft, planned for step 3 of the [roadmap](Roadmap-and-Maintenance#roadmap).** eduCredentials starts with [Open Badges 3.0](eduCredentials-Metadata-Model-OB3), followed by wallets and then ELM. Do not use this page for production credentials yet.

This page describes how the 17 metadata extensions can be expressed in the **European Learning Model (ELM)**, so that the same content can be issued as a **European Digital Credential for Learning (EDC)**. For the role of ELM next to the other standards, see [Relationship to OB3, ELM, CLR and Wallets](Relationship-to-OB3-ELM-CLR-and-Wallets#elm-and-european-digital-credentials).

## Mapping of the 17 extensions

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
9 | EQF | `spec.eqfLevel` | ◐ | Only available if `spec` is a `Qualification`. See [open question 1](#open-questions-for-the-metadata-steering-group).
10 | LearningOutcome | `spec.learningOutcome[].title` | ● | ELM can also link each outcome to ESCO skills; v2 has no field for that.
11 | EducationProgramIdentifier | `spec.isPartOf.identifier` | ◐ | The code identifies the programme the badge belongs to, not the badge. ELM also requires the programme's title.
12 | ParticipationForm | `spec.influencedBy.mode[]` | ◐ | See value lists.
13 | AssessmentType | `claim.provenBy.specifiedBy.dcType` | ◐ | One type per assessment. See value lists.
14 | SupervisionType | `claim.provenBy.idVerification` | ◐ | See value lists.
15 | QualityAssurance | `evidence.accreditation` | ◐ | Europass also uses this for self-attested quality information. ELM requires an accrediting agent, which v2 does not record.
16 | IntegrationOptions | `spec.isPartOf` | ○ | `stacksInto` fits if the title of the larger credential is known. `Standalone` and `Stackable` have no equivalent.
17 | GradeAchieved | `claim.provenBy.grade` | ◐ | Optional in v2, but required in ELM as soon as a `LearningAssessment` is included.

## Value lists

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

## What ELM needs that v2 does not provide

| Needed | Why | Possible source |
|---|---|---|
| Learner's name and other identifying data | v2 identifies the recipient by a (hashed) e-mail address; Europass identifies the learner as a person | eduID or the institution, at the time of issue |
| eIDAS identifier of the issuer | Required for the issuer in the EDC profile | The electronic seal |
| Electronic seal | Required to issue an EDC | Trust service provider, or a party that seals on the institution's behalf |
| Titles for the assessment, programme and target credential | Required by each ELM class | Student information system, or fixed texts |

## Example

This is the badge from the [OB3 page](eduCredentials-Metadata-Model-OB3#complete-example) in ELM. The first version shows the main structure. Labels, concept schemes and repeated organisation details are left out.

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

<details>
<summary><strong>Show the complete credential</strong></summary>

```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1", "http://data.europa.eu/snb/model/context/edc-ap"],
  "id": "urn:credential:a1b2c3d4",
  "type": ["VerifiableCredential", "EuropeanDigitalCredential"],
  "credentialProfiles": {
    "id": "http://data.europa.eu/snb/credential/e34929035b",
    "type": "Concept",
    "inScheme": {"id": "http://data.europa.eu/snb/credential/25831c2", "type": "ConceptScheme"},
    "prefLabel": {"en": "Generic"}
  },
  "credentialSchema": {"id": "http://data.europa.eu/snb/model/ap/edc-generic-full", "type": "ShaclValidator2017"},
  "issued": "2026-06-30T10:00:00Z",
  "issuanceDate": "2026-06-30T10:00:00Z",
  "validFrom": "2026-06-30T10:00:00Z",
  "issuer": {
    "id": "https://ror.org/057w15z03",
    "type": "Organisation",
    "legalName": {"nl": "Erasmus Universiteit Rotterdam", "en": "Erasmus University Rotterdam"},
    "identifier": [
      {"id": "urn:epass:identifier:1", "type": "Identifier", "schemeName": "BRIN", "notation": "21PE"},
      {"id": "urn:epass:identifier:2", "type": "Identifier", "schemeName": "SCHAC", "notation": "eur.nl"}
    ],
    "location": {
      "id": "urn:epass:location:1",
      "type": "Location",
      "address": {
        "id": "urn:epass:address:1",
        "type": "Address",
        "countryCode": {
          "id": "http://publications.europa.eu/resource/authority/country/NLD",
          "type": "Concept",
          "inScheme": {"id": "http://publications.europa.eu/resource/authority/country", "type": "ConceptScheme"},
          "prefLabel": {"en": "Netherlands"}
        }
      }
    }
  },
  "displayParameter": {
    "id": "urn:epass:displayParameter:1",
    "type": "DisplayParameter",
    "title": {"en": "Introduction to Data Science"},
    "primaryLanguage": {
      "id": "http://publications.europa.eu/resource/authority/language/ENG",
      "type": "Concept",
      "inScheme": {"id": "http://publications.europa.eu/resource/authority/language", "type": "ConceptScheme"},
      "prefLabel": {"en": "English"}
    },
    "language": {
      "id": "http://publications.europa.eu/resource/authority/language/ENG",
      "type": "Concept",
      "inScheme": {"id": "http://publications.europa.eu/resource/authority/language", "type": "ConceptScheme"},
      "prefLabel": {"en": "English"}
    },
    "individualDisplay": {
      "id": "urn:epass:individualDisplay:1",
      "type": "IndividualDisplay",
      "language": {
        "id": "http://publications.europa.eu/resource/authority/language/ENG",
        "type": "Concept",
        "inScheme": {"id": "http://publications.europa.eu/resource/authority/language", "type": "ConceptScheme"},
        "prefLabel": {"en": "English"}
      },
      "displayDetail": {
        "id": "urn:epass:displayDetail:1",
        "type": "DisplayDetail",
        "page": 1,
        "image": {
          "id": "urn:epass:mediaObject:1",
          "type": "MediaObject",
          "content": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
          "contentEncoding": {
            "id": "http://data.europa.eu/snb/encoding/6146cde7dd",
            "type": "Concept",
            "inScheme": {"id": "http://data.europa.eu/snb/encoding/25831c2", "type": "ConceptScheme"},
            "prefLabel": {"en": "base64"}
          },
          "contentType": {
            "id": "http://publications.europa.eu/resource/authority/file-type/PNG",
            "type": "Concept",
            "inScheme": {"id": "http://publications.europa.eu/resource/authority/file-type", "type": "ConceptScheme"},
            "prefLabel": {"en": "PNG"}
          }
        }
      }
    }
  },
  "evidence": {
    "id": "urn:epass:evidence:1",
    "type": "Evidence",
    "dcType": {
      "id": "http://data.europa.eu/snb/evidence-type/c_18016257",
      "type": "Concept",
      "inScheme": {"id": "http://data.europa.eu/snb/evidence-type/25831c2", "type": "ConceptScheme"},
      "prefLabel": {"en": "accreditation"}
    },
    "accreditation": {
      "id": "urn:epass:accreditation:1",
      "type": "Accreditation",
      "dcType": {
        "id": "http://data.europa.eu/snb/accreditation/820101cba6",
        "type": "Concept",
        "inScheme": {"id": "http://data.europa.eu/snb/accreditation/25831c2", "type": "ConceptScheme"},
        "prefLabel": {"en": "Program Quality Assurance"}
      },
      "title": {"nl": "Kwaliteitskader Microcredentials voor Professionals HBO en WO"},
      "homepage": {
        "id": "urn:epass:webResource:1",
        "type": "WebResource",
        "contentURL": "https://npuls.nl/doorbouwen-aan-microcredentials"
      },
      "accreditingAgent": {
        "id": "https://ror.org/057w15z03",
        "type": "Organisation",
        "legalName": {"nl": "Erasmus Universiteit Rotterdam", "en": "Erasmus University Rotterdam"},
        "location": {
          "id": "urn:epass:location:1",
          "type": "Location",
          "address": {
            "id": "urn:epass:address:1",
            "type": "Address",
            "countryCode": {
              "id": "http://publications.europa.eu/resource/authority/country/NLD",
              "type": "Concept",
              "inScheme": {"id": "http://publications.europa.eu/resource/authority/country", "type": "ConceptScheme"},
              "prefLabel": {"en": "Netherlands"}
            }
          }
        }
      }
    }
  },
  "credentialSubject": {
    "id": "urn:epass:person:1",
    "type": "Person",
    "givenName": {"en": "Jan"},
    "familyName": {"en": "Jansen"},
    "fullName": {"en": "Jan Jansen"},
    "hasClaim": {
      "id": "urn:epass:learningAchievement:1",
      "type": "LearningAchievement",
      "title": {"en": "Introduction to Data Science"},
      "awardedBy": {
        "id": "urn:epass:awardingProcess:1",
        "type": "AwardingProcess",
        "awardingBody": {
          "id": "https://ror.org/057w15z03",
          "type": "Organisation",
          "legalName": {"nl": "Erasmus Universiteit Rotterdam", "en": "Erasmus University Rotterdam"},
          "location": {
            "id": "urn:epass:location:1",
            "type": "Location",
            "address": {
              "id": "urn:epass:address:1",
              "type": "Address",
              "countryCode": {
                "id": "http://publications.europa.eu/resource/authority/country/NLD",
                "type": "Concept",
                "inScheme": {"id": "http://publications.europa.eu/resource/authority/country", "type": "ConceptScheme"},
                "prefLabel": {"en": "Netherlands"}
              }
            }
          }
        },
        "awardingDate": "2026-06-30T10:00:00Z"
      },
      "provenBy": {
        "id": "urn:epass:learningAssessment:1",
        "type": "LearningAssessment",
        "title": {"en": "Final assessment"},
        "awardedBy": {
          "id": "urn:epass:awardingProcess:1",
          "type": "AwardingProcess",
          "awardingBody": {
            "id": "https://ror.org/057w15z03",
            "type": "Organisation",
            "legalName": {"nl": "Erasmus Universiteit Rotterdam", "en": "Erasmus University Rotterdam"},
            "location": {
              "id": "urn:epass:location:1",
              "type": "Location",
              "address": {
                "id": "urn:epass:address:1",
                "type": "Address",
                "countryCode": {
                  "id": "http://publications.europa.eu/resource/authority/country/NLD",
                  "type": "Concept",
                  "inScheme": {"id": "http://publications.europa.eu/resource/authority/country", "type": "ConceptScheme"},
                  "prefLabel": {"en": "Netherlands"}
                }
              }
            }
          },
          "awardingDate": "2026-06-30T10:00:00Z"
        },
        "grade": {"id": "urn:epass:note:1", "type": "Note", "noteLiteral": {"en": "8"}},
        "specifiedBy": {
          "id": "urn:epass:learningAssessmentSpec:1",
          "type": "LearningAssessmentSpecification",
          "title": {"en": "Final assessment"},
          "dcType": {
            "id": "http://data.europa.eu/snb/assessment/6e6cb2cc78",
            "type": "Concept",
            "inScheme": {"id": "http://data.europa.eu/snb/assessment/25831c2", "type": "ConceptScheme"},
            "prefLabel": {"en": "written examination"}
          },
          "mode": {
            "id": "http://data.europa.eu/snb/learning-assessment/9191af2ed9",
            "type": "Concept",
            "inScheme": {"id": "http://data.europa.eu/snb/learning-assessment/25831c2", "type": "ConceptScheme"},
            "prefLabel": {"en": "Presential"}
          },
          "gradingScheme": {
            "id": "urn:epass:gradingScheme:1",
            "type": "GradingScheme",
            "title": {"en": "Grading table"},
            "supplementaryDocument": {
              "id": "urn:epass:webResource:2",
              "type": "WebResource",
              "contentURL": "https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table"
            }
          }
        }
      },
      "specifiedBy": {
        "id": "https://api.educredentials.nl/public/badges/data-science-intro",
        "type": "Qualification",
        "title": {"en": "Introduction to Data Science"},
        "eqfLevel": {
          "id": "http://data.europa.eu/snb/eqf/7",
          "type": "Concept",
          "inScheme": {"id": "http://data.europa.eu/snb/eqf/25831c2", "type": "ConceptScheme"},
          "prefLabel": {"en": "Level 7"}
        },
        "isPartialQualification": true,
        "creditPoint": {
          "id": "urn:epass:creditPoint:1",
          "type": "CreditPoint",
          "framework": {
            "id": "http://data.europa.eu/snb/education-credit/6fcec5c5af",
            "type": "Concept",
            "inScheme": {"id": "http://data.europa.eu/snb/education-credit/25831c2", "type": "ConceptScheme"},
            "prefLabel": {"en": "European Credit Transfer System"}
          },
          "point": "2.5"
        },
        "learningOutcome": [
          {
            "id": "urn:epass:learningOutcome:1",
            "type": "LearningOutcome",
            "title": {"en": "Explain core data science concepts"}
          },
          {
            "id": "urn:epass:learningOutcome:2",
            "type": "LearningOutcome",
            "title": {"en": "Apply basic statistical methods to a dataset"}
          }
        ],
        "influencedBy": {
          "id": "urn:epass:learningActivitySpec:1",
          "type": "LearningActivitySpecification",
          "title": {"en": "Introduction to Data Science"},
          "language": {
            "id": "http://publications.europa.eu/resource/authority/language/ENG",
            "type": "Concept",
            "inScheme": {"id": "http://publications.europa.eu/resource/authority/language", "type": "ConceptScheme"},
            "prefLabel": {"en": "English"}
          },
          "mode": [
            {
              "id": "http://data.europa.eu/snb/learning-assessment/920fbb3cbe",
              "type": "Concept",
              "inScheme": {"id": "http://data.europa.eu/snb/learning-assessment/25831c2", "type": "ConceptScheme"},
              "prefLabel": {"en": "Online"}
            },
            {
              "id": "http://data.europa.eu/snb/learning-assessment/9191af2ed9",
              "type": "Concept",
              "inScheme": {"id": "http://data.europa.eu/snb/learning-assessment/25831c2", "type": "ConceptScheme"},
              "prefLabel": {"en": "Presential"}
            }
          ]
        },
        "isPartOf": [
          {
            "id": "urn:epass:qualification:56823",
            "type": "Qualification",
            "title": {"nl": "Algemene Cultuurwetenschappen"},
            "identifier": {"id": "urn:epass:identifier:3", "type": "Identifier", "schemeName": "CROHO", "notation": "56823"}
          },
          {
            "id": "https://www.example.org/programmes/data-science-certificate",
            "type": "Qualification",
            "title": {"en": "Data Science Certificate"}
          }
        ]
      }
    }
  }
}
```

</details>

## Validation

The complete example leaves out supervision, because that value list is not yet confirmed. It is not sealed. Validation results:

- **SHACL:** tested against the Commission's *EDC generic* shapes as published on GitHub. One requirement is not met: the issuer's eIDAS identifier. The Commission's own unsealed sample lacks it too; its sealed sample has it.
- **JSON Schema:** valid against the EBSI schema for ELM 3.2, after adding the extra `VerifiableAttestation` type that EBSI requires.
- **Still to do:** test against the current ELM release. The GitHub repository is archived, and the ELM Browser now publishes version 3.3.1.

## Open questions for the Metadata Steering Group

1. **Qualification or not?** ELM only offers `eqfLevel` on a `Qualification`. Is it acceptable to describe a course or microcredential as a (partial) qualification, when it may not be formally classified in the NLQF?
2. **Grade.** If no grade was recorded, may an ELM credential state "Passed", or should the assessment only be described in the specification?
3. **Quality assurance.** Who is the accrediting agent for the sector quality frameworks: the institution, the sector association or another body?
4. **ESCO.** Should the model get an optional field to link learning outcomes to ESCO skills?
5. **Learner identity.** Which personal data may be included in an ELM or wallet credential, and from which source?

## Sources

- [ELM Browser](https://europa.eu/europass/elm-browser/index.html)
- [ELM v3 shapes and samples (archived)](https://github.com/european-commission-empl/European-Learning-Model)
- [Europass mapping for micro-credentials](https://europass.europa.eu/system/files/2026-05/MC-Mapping.pdf)
- [How to issue European Digital Credentials](https://europass.europa.eu/en/how-issue-european-digital-credentials-learning)
