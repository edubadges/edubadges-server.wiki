> This page describes **version 2** of the Edubadges Metadata Model, used by the current Edubadges service (Open Badges 2.1). Status and history: [Versions and Changelog](Versions-and-Changelog).
>
> Do not use these contexts and schemas for eduCredentials. The Open Badges 3.0 version is on [eduCredentials Metadata Model OB3](eduCredentials-Metadata-Model-OB3).

In Open Badges 2.x (OB2), an extension is described technically by, amongst other things, a JSON-LD context and a JSON Schema. Together these define what the additional concept means, what it is called, which data type it has and how it is validated.
This page contains **version 2** of the technical descriptions of the 17 metadata extensions of the Edubadges Metadata Model. Version 1 remains published, unchanged, at its original URLs; badges issued with v1 stay valid against v1.

**Extensions for the Issuer** | **Extensions for the BadgeClass** | **Extensions for the Assertion**
-- | -- | --
1: InstitutionCountryExtension | 5: LanguageExtension | 17: GradeAchievedExtension
2: InstitutionNameExtension | 6: ECTSExtension |  
3: InstitutionIdentifierExtension | 7: StudyLoadExtension |  
4: GradingTableExtension | 8: TimeInvestmentExtension |  
.  | 9: EQFExtension |  
.  | 10: LearningOutcomeExtension |  
.  | 11: EducationProgramIdentifierExtension |  
.  | 12: ParticipationFormExtension |  
.  | 13: AssessmentTypeExtension |  
.  | 14: SupervisionTypeExtension |  
.  | 15: QualityAssuranceExtension |  
.  | 16: IntegrationOptionsExtension |  

## What changed in v2

- **Naming.** Properties use camelCase (`countryCode`, `ectsCredits`); types and enumeration values use PascalCase (`InstitutionCountryExtension`, `SupervisedOnsiteWithIdentityVerification`).
- **Namespace.** Field and enumeration IRIs are minted in the Edubadges namespace `https://w3id.org/edubadges/terms#` (prefix `eb`) instead of the shared Open Badges extensions namespace. The extension *types* keep their `extensions:<Name>Extension` IRI, as the OB2 extension mechanism requires.
- **Versioned, immutable URLs.** `https://api.edubadges.nl/extensions/<Name>Extension/v2/context.json` and `…/v2/schema.json`. Published versions are never edited; changes produce a new version.
- **JSON Schema draft-07** instead of draft 2020-12, for compatibility with existing Open Badges validators. No 2020-12 features were used.
- **Numbers.** Non-integer numeric fields no longer carry `xsd:decimal` coercion, which produced ill-typed RDF literals such as `"2.5E0"^^xsd:decimal`.
- **Multilingual text.** Names, learning outcomes and quality framework texts are JSON-LD language maps.
- **Scheme-qualified identifiers.** Institution and programme identifiers state their scheme (BRIN, SCHAC, ROR, ErasmusCode, PIC; CROHO, CREBO).
- **Content changes.** Multiple countries and languages; Online/Onsite split for supervised assessment with identity verification; multiple quality frameworks with optional description; `stacksInto`; `gradingSchemeUrl`; GradingTableExtension also allowed on the BadgeClass.

## Conventions

All extensions on this page follow the same rules:

- **Extension object.** Each extension is added to the Issuer, BadgeClass or Assertion as a property `extensions:<Name>Extension`, whose value is an object with `@context`, `type` (`["Extension", "extensions:<Name>Extension"]`) and the extension's own field(s).
- **Naming.** Properties are camelCase. Types and enumeration values are PascalCase.
- **Context.** The context (`context.json`) defines the prefixes `obi`, `extensions`, `eb` (`https://w3id.org/edubadges/terms#`) and `xsd`, and maps each field to `eb:<fieldName>` in expanded form with `@id`. Datatypes: `xsd:string` for text, `xsd:language` for language tags, `xsd:integer` for whole numbers, `@id` for URLs and `@vocab` for enumerations (each enumeration value is mapped to `eb:<Value>`). Non-integer numbers have no `@type`, so they become `xsd:double` (or `xsd:integer` for whole values) in RDF. Multilingual text uses `"@container": "@language"`; other multi-valued fields use `"@container": "@set"`.
- **Schema.** The schema (`schema.json`, JSON Schema draft-07) validates the complete extension object. `@context`, `type` and the extension-specific fields listed in `required` are mandatory. `@context` must equal the exact v2 context URL. `type` must be an array of unique strings containing both `Extension` and the specific `extensions:<Name>Extension` value; their order is not significant. Additional type values are permitted, but additional object properties are not allowed.
- **Validation discovery.** Each context document includes an `obi:validation` entry typed as `obi:TypeValidation`, linking `obi:validatesType` to the corresponding v2 `obi:validationSchema`. This metadata is outside `@context`: loading a remote context with a generic JSON-LD processor does not execute JSON Schema validation. The Open Badges validator must discover these entries, resolve their prefixed names using the context, match the extension type and validate the extension object with a draft-07-capable validator. Enable URI format checking for fields that use `format: "uri"`.
- **Language maps.** Keys are BCP 47 language tags (practical subset: language, optional script, optional region); values are non-empty strings, or non-empty arrays of strings for learning outcomes.
- **Identifiers** are objects `{"identifier": …, "identifierScheme": …}`; the schema checks the identifier format per scheme.
- **Multiple values** are always expressed as a JSON array, also when only one value is given.
- **Workload.** Use at most one of ECTSExtension, StudyLoadExtension and TimeInvestmentExtension on a BadgeClass. (This cross-extension rule cannot be expressed in the per-extension schemas.)
- **Examples.** The examples show extension objects inside abbreviated Issuer, BadgeClass or Assertion objects. They are not complete, independently valid Open Badges 2.x credentials.
- **URLs.** `https://api.edubadges.nl/extensions/<Name>Extension/v2/context.json` and `.../v2/schema.json`. Published versions are immutable.


## Metadata Extensions for the Issuer
### 1: InstitutionCountryExtension

> Country/countries of the institution. The EU Council Recommendation on micro-credentials lists "Country(ies)/Region(s) of the issuer" as a mandatory element. Edubadges uses the 2-letter country code according to ISO 3166-1 alpha-2. `countryCode` is always an array, also for a single country.

>> Example: NL

**Changes from v1:** `CountryCode` (string) → `countryCode` (array), to allow more than one country as in the EU element.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus Universiteit Rotterdam",
  "extensions:InstitutionCountryExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionCountryExtension"
    ],
    "countryCode": [
      "NL"
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "countryCode": {
      "@id": "eb:countryCode",
      "@type": "xsd:string",
      "@container": "@set"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionCountryExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/v2/schema.json",
  "title": "Institution Country Extension",
  "description": "Specifies the country or countries of the institution the issuer belongs to.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:InstitutionCountryExtension"
          }
        }
      ]
    },
    "countryCode": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "pattern": "^[A-Z]{2}$"
      },
      "description": "One or more ISO 3166-1 alpha-2 country codes."
    }
  },
  "required": [
    "@context",
    "type",
    "countryCode"
  ],
  "additionalProperties": false
}
```

### 2: InstitutionNameExtension

> Name of the educational institution to which the issuer belongs. In Edubadges an issuer is not a separate entity but is placed under an educational institution (Institution). This extension records the name of that institution.
>
> `institutionName` is a language map: each key is a BCP 47 language tag, each value the name in that language.

>> Example: Erasmus Universiteit Rotterdam (nl), Erasmus University Rotterdam (en)

**Changes from v1:** `InstitutionName` (string) → `institutionName` (language map).

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus School of History, Culture and Communication",
  "extensions:InstitutionNameExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionNameExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionNameExtension"
    ],
    "institutionName": {
      "nl": "Erasmus Universiteit Rotterdam",
      "en": "Erasmus University Rotterdam"
    }
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "institutionName": {
      "@id": "eb:institutionName",
      "@container": "@language"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionNameExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionNameExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/InstitutionNameExtension/v2/schema.json",
  "title": "Institution Name Extension",
  "description": "Specifies the name of the institution the issuer belongs to, in one or more languages.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionNameExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:InstitutionNameExtension"
          }
        }
      ]
    },
    "institutionName": {
      "type": "object",
      "minProperties": 1,
      "propertyNames": {
        "pattern": "^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$"
      },
      "additionalProperties": {
        "type": "string",
        "minLength": 1
      },
      "description": "Name of the institution per language (BCP 47 keys)."
    }
  },
  "required": [
    "@context",
    "type",
    "institutionName"
  ],
  "additionalProperties": false
}
```

### 3: InstitutionIdentifierExtension

> Identifier(s) of the institution. Each identifier names its scheme, so national codes can be combined with internationally resolvable ones.
>
> Allowed schemes: `BRIN` (institution code from the Basisregistratie Instellingen, maintained by DUO: two digits followed by two letters or digits), `SCHAC` (schacHomeOrganization domain as used in SURFconext/eduGAIN), `ROR` (Research Organization Registry URL), `ErasmusCode` and `PIC` (EU Participant Identification Code, 9 digits).

>> Example: BRIN code of Rotterdam University of Applied Sciences (Hogeschool Rotterdam): 22OJ

**Changes from v1:** `InstitutionIdentifier` (BRIN string) → `institutionIdentifier` (array of `{identifier, identifierScheme}`); schemes BRIN, SCHAC, ROR, ErasmusCode, PIC.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Hogeschool Rotterdam",
  "extensions:InstitutionIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionIdentifierExtension"
    ],
    "institutionIdentifier": [
      {
        "identifier": "22OJ",
        "identifierScheme": "BRIN"
      },
      {
        "identifier": "hr.nl",
        "identifierScheme": "SCHAC"
      }
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "institutionIdentifier": {
      "@id": "eb:institutionIdentifier",
      "@container": "@set"
    },
    "identifier": {
      "@id": "eb:identifier",
      "@type": "xsd:string"
    },
    "identifierScheme": {
      "@id": "eb:identifierScheme",
      "@type": "@vocab"
    },
    "BRIN": "eb:BRIN",
    "SCHAC": "eb:SCHAC",
    "ROR": "eb:ROR",
    "ErasmusCode": "eb:ErasmusCode",
    "PIC": "eb:PIC"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/v2/schema.json",
  "title": "Institution Identifier Extension",
  "description": "Specifies one or more scheme-qualified identifiers of the institution the issuer belongs to.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:InstitutionIdentifierExtension"
          }
        }
      ]
    },
    "institutionIdentifier": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "object",
        "properties": {
          "identifier": {
            "type": "string",
            "minLength": 1
          },
          "identifierScheme": {
            "type": "string",
            "enum": [
              "BRIN",
              "SCHAC",
              "ROR",
              "ErasmusCode",
              "PIC"
            ]
          }
        },
        "required": [
          "identifier",
          "identifierScheme"
        ],
        "additionalProperties": false,
        "allOf": [
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "BRIN"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^[0-9]{2}[A-Z0-9]{2}$"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "SCHAC"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^([a-z0-9]([a-z0-9-]*[a-z0-9])?\\.)+[a-z]{2,}$"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "ROR"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^https://ror\\.org/0[0-9a-hjkmnp-tv-z]{6}[0-9]{2}$"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "ErasmusCode"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^[A-Z]{1,3} +[A-Z0-9-]{2,12}$"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "PIC"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^[0-9]{9}$"
                }
              }
            }
          }
        ],
        "description": "Scheme-qualified institution identifier."
      },
      "description": "One or more scheme-qualified identifiers of the institution."
    }
  },
  "required": [
    "@context",
    "type",
    "institutionIdentifier"
  ],
  "additionalProperties": false
}
```

### 4: GradingTableExtension

> Link (URL) to the grading table. Higher education institutions explain the national grading system in grading tables, which give insight into grading cultures across cohorts, programmes and faculties within an institution, and between institutions and countries.
>
> Because grading tables are often specific to a programme or faculty, this extension may be placed on the Issuer or on the BadgeClass. A BadgeClass-level grading table takes precedence over the Issuer-level one.
>
> See also: [Nuffic – Bologna expert group](https://www.nuffic.nl/onderwerpen/netwerk/bologna-expertgroep)

>> Example: https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table

**Changes from v1:** `GradingTableURL` → `gradingTableUrl`. May now also be placed on the BadgeClass.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus Universiteit Rotterdam",
  "extensions:GradingTableExtension": {
    "@context": "https://api.edubadges.nl/extensions/GradingTableExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:GradingTableExtension"
    ],
    "gradingTableUrl": "https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "gradingTableUrl": {
      "@id": "eb:gradingTableUrl",
      "@type": "@id"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradingTableExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradingTableExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/GradingTableExtension/v2/schema.json",
  "title": "Grading Table Extension",
  "description": "Specifies the URL of the grading table that applies to the issuer or BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/GradingTableExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:GradingTableExtension"
          }
        }
      ]
    },
    "gradingTableUrl": {
      "type": "string",
      "format": "uri",
      "description": "URL of the grading table."
    }
  },
  "required": [
    "@context",
    "type",
    "gradingTableUrl"
  ],
  "additionalProperties": false
}
```


## Metadata Extensions for the BadgeClass
### 5: LanguageExtension

> Language(s) of instruction of the course. Each value is a BCP 47 (RFC 5646) language tag: a language subtag, optionally followed by a script subtag and a region subtag, e.g. `nl`, `en`, `nl-NL`, `en-GB`, `zh-Hant-TW`, `es-419`. The schema accepts this practical subset of BCP 47, not every valid tag. Note: `nl_NL` (with an underscore) is a Java locale, not a BCP 47 tag.

>> Example: nl, en

**Changes from v1:** `Language` (string) → `language` (array), for courses taught in more than one language. Datatype `xsd:language`; pattern also accepts script subtags and numeric regions.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:LanguageExtension": {
    "@context": "https://api.edubadges.nl/extensions/LanguageExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:LanguageExtension"
    ],
    "language": [
      "nl",
      "en"
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "language": {
      "@id": "eb:language",
      "@type": "xsd:language",
      "@container": "@set"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LanguageExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LanguageExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/LanguageExtension/v2/schema.json",
  "title": "Language Extension",
  "description": "Specifies the language(s) of instruction of the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/LanguageExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:LanguageExtension"
          }
        }
      ]
    },
    "language": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "pattern": "^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$"
      },
      "description": "One or more BCP 47 language tags."
    }
  },
  "required": [
    "@context",
    "type",
    "language"
  ],
  "additionalProperties": false
}
```

### 6: ECTSExtension

> Volume in ECTS credits. ECTS stands for European Credit Transfer and Accumulation System and stems from the Bologna Process (1999), in which European ministers of education agreed to make higher education systems more comparable and to promote student mobility. In the Netherlands one ECTS credit (studiepunt) represents 28 hours of study.
>
> Minimum value: 0.5 ECTS. Maximum value: 240 ECTS. Increments of 0.5. Use only one of ECTSExtension, StudyLoadExtension and TimeInvestmentExtension on a BadgeClass.

>> Example: 2.5

**Changes from v1:** `ECTS` → `ectsCredits`. No `xsd:decimal` coercion: native JSON numbers map to `xsd:double`/`xsd:integer` in RDF.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:ECTSExtension": {
    "@context": "https://api.edubadges.nl/extensions/ECTSExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:ECTSExtension"
    ],
    "ectsCredits": 2.5
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "ectsCredits": {
      "@id": "eb:ectsCredits"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:ECTSExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ECTSExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/ECTSExtension/v2/schema.json",
  "title": "ECTS Extension",
  "description": "Specifies the notional workload of the BadgeClass in ECTS credits.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/ECTSExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:ECTSExtension"
          }
        }
      ]
    },
    "ectsCredits": {
      "type": "number",
      "minimum": 0.5,
      "maximum": 240,
      "multipleOf": 0.5,
      "description": "Workload in ECTS credits (0.5–240, increments of 0.5)."
    }
  },
  "required": [
    "@context",
    "type",
    "ectsCredits"
  ],
  "additionalProperties": false
}
```

### 7: StudyLoadExtension

> Nominal study load in hours (studiebelastingsuren, SBU). Instead of ECTS, MBO institutions express the time a student spends on a subject or course in study load hours.

>> Example: 140

**Changes from v1:** `StudyLoad` → `studyLoadHours`. No `xsd:decimal` coercion.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Basis Veiligheid (VCA)",
  "extensions:StudyLoadExtension": {
    "@context": "https://api.edubadges.nl/extensions/StudyLoadExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:StudyLoadExtension"
    ],
    "studyLoadHours": 140
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "studyLoadHours": {
      "@id": "eb:studyLoadHours"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:StudyLoadExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/StudyLoadExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/StudyLoadExtension/v2/schema.json",
  "title": "Study Load Extension",
  "description": "Specifies the nominal study load of the BadgeClass in hours.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/StudyLoadExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:StudyLoadExtension"
          }
        }
      ]
    },
    "studyLoadHours": {
      "type": "number",
      "exclusiveMinimum": 0,
      "description": "Nominal study load in hours (SBU). Must be greater than 0."
    }
  },
  "required": [
    "@context",
    "type",
    "studyLoadHours"
  ],
  "additionalProperties": false
}
```

### 8: TimeInvestmentExtension

> Required time investment in hours. Whereas the ECTSExtension and StudyLoadExtension are used for Edubadges issued as part of a formal curriculum, the TimeInvestmentExtension can be added to badge classes for extracurricular education, to indicate the number of hours the learner must invest to obtain the Edubadge.

>> Example: 36

**Changes from v1:** `TimeInvestment` → `timeInvestmentHours`. No `xsd:decimal` coercion.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Community Leadership",
  "extensions:TimeInvestmentExtension": {
    "@context": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:TimeInvestmentExtension"
    ],
    "timeInvestmentHours": 36
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "timeInvestmentHours": {
      "@id": "eb:timeInvestmentHours"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:TimeInvestmentExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/v2/schema.json",
  "title": "Time Investment Extension",
  "description": "Specifies the estimated time investment required to earn the badge, in hours.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:TimeInvestmentExtension"
          }
        }
      ]
    },
    "timeInvestmentHours": {
      "type": "number",
      "exclusiveMinimum": 0,
      "description": "Estimated time investment in hours. Must be greater than 0."
    }
  },
  "required": [
    "@context",
    "type",
    "timeInvestmentHours"
  ],
  "additionalProperties": false
}
```

### 9: EQFExtension

> Level of the course or programme according to the European Qualifications Framework (EQF): a whole number from 1 to 8. In the Netherlands qualifications are classified in the NLQF, whose levels 1–8 correspond to EQF levels 1–8 (the NLQF entry level has no EQF equivalent and cannot be used here).
>
> See also: [NLQF knowledge base](https://nlqf.nl/nlqf-kennisbank/)

>> Example: 7

**Changes from v1:** `EQF` → `eqfLevel`.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Advanced Research Methods",
  "extensions:EQFExtension": {
    "@context": "https://api.edubadges.nl/extensions/EQFExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:EQFExtension"
    ],
    "eqfLevel": 7
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "eqfLevel": {
      "@id": "eb:eqfLevel",
      "@type": "xsd:integer"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EQFExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EQFExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/EQFExtension/v2/schema.json",
  "title": "EQF Extension",
  "description": "Specifies the European Qualifications Framework level of the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/EQFExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:EQFExtension"
          }
        }
      ]
    },
    "eqfLevel": {
      "type": "integer",
      "minimum": 1,
      "maximum": 8,
      "description": "EQF level (1–8)."
    }
  },
  "required": [
    "@context",
    "type",
    "eqfLevel"
  ],
  "additionalProperties": false
}
```

### 10: LearningOutcomeExtension

> Intended learning outcomes of the BadgeClass: what a student knows, understands and is able to apply after completing the course. They are listed in the course catalogue and on the diploma supplement.
>
> `learningOutcome` is a language map: each key is a BCP 47 language tag and each value an array of learning outcomes in that language (at least one). Provide at least the language of instruction (see LanguageExtension). Links to ESCO skills or other frameworks belong in the Open Badges `alignment` property of the BadgeClass, not in this extension.

>> Example: Upon completion of the course, the student is able to explain the accounting concepts of revenue and transaction accounting.

**Changes from v1:** `LearningOutcome` (array) → `learningOutcome` (language map of arrays).

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Financial Accounting",
  "extensions:LearningOutcomeExtension": {
    "@context": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:LearningOutcomeExtension"
    ],
    "learningOutcome": {
      "en": [
        "Upon completion of the course, the student is able to explain the accounting concepts of revenue and transaction accounting.",
        "Upon completion of the course, the student is able to record transactions in the general ledger and prepare a trial balance."
      ],
      "nl": [
        "Na afronding van de cursus kan de student de boekhoudkundige begrippen opbrengst en transactieverwerking uitleggen.",
        "Na afronding van de cursus kan de student transacties in het grootboek vastleggen en een proefbalans opstellen."
      ]
    }
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "learningOutcome": {
      "@id": "eb:learningOutcome",
      "@container": "@language"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LearningOutcomeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/v2/schema.json",
  "title": "Learning Outcome Extension",
  "description": "Specifies one or more intended learning outcomes of the BadgeClass, per language.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:LearningOutcomeExtension"
          }
        }
      ]
    },
    "learningOutcome": {
      "type": "object",
      "minProperties": 1,
      "propertyNames": {
        "pattern": "^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$"
      },
      "additionalProperties": {
        "type": "array",
        "minItems": 1,
        "uniqueItems": true,
        "items": {
          "type": "string",
          "minLength": 1
        }
      },
      "description": "Learning outcomes per language (BCP 47 keys)."
    }
  },
  "required": [
    "@context",
    "type",
    "learningOutcome"
  ],
  "additionalProperties": false
}
```

### 11: EducationProgramIdentifierExtension

> Code(s) of the study programme(s) the BadgeClass belongs to. Each code names its scheme: `CROHO` for the ISAT code from the Central Register of Higher Education Programmes, `CREBO` for the MBO qualification code. Both are 5-digit numeric codes, so the scheme is needed to tell them apart.
>
> See: [DUO RIO register](https://zakelijk.duo.nl/portaal/zoeken-en-vinden) or [CREBO lists](https://duo.nl/open_onderwijsdata/middelbaar-beroepsonderwijs/erkende-opleidingen/erkende-opleidingscode-en-beroep.jsp) (in Dutch)

>> Example: Erasmus Universiteit Rotterdam, Algemene Cultuurwetenschappen, ISAT/CROHO code 56823

**Changes from v1:** `EducationProgramIdentifier` (array of strings) → `educationProgramIdentifier` (array of `{identifier, identifierScheme}`); schemes CROHO, CREBO.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Module Taal en Cultuur",
  "extensions:EducationProgramIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:EducationProgramIdentifierExtension"
    ],
    "educationProgramIdentifier": [
      {
        "identifier": "56823",
        "identifierScheme": "CROHO"
      }
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "educationProgramIdentifier": {
      "@id": "eb:educationProgramIdentifier",
      "@container": "@set"
    },
    "identifier": {
      "@id": "eb:identifier",
      "@type": "xsd:string"
    },
    "identifierScheme": {
      "@id": "eb:identifierScheme",
      "@type": "@vocab"
    },
    "CROHO": "eb:CROHO",
    "CREBO": "eb:CREBO"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EducationProgramIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/v2/schema.json",
  "title": "Education Program Identifier Extension",
  "description": "Specifies one or more scheme-qualified programme codes associated with the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:EducationProgramIdentifierExtension"
          }
        }
      ]
    },
    "educationProgramIdentifier": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "object",
        "properties": {
          "identifier": {
            "type": "string",
            "minLength": 1
          },
          "identifierScheme": {
            "type": "string",
            "enum": [
              "CROHO",
              "CREBO"
            ]
          }
        },
        "required": [
          "identifier",
          "identifierScheme"
        ],
        "additionalProperties": false,
        "allOf": [
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "CROHO"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^[0-9]{5}$"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "identifierScheme": {
                  "const": "CREBO"
                }
              },
              "required": [
                "identifierScheme"
              ]
            },
            "then": {
              "properties": {
                "identifier": {
                  "pattern": "^[0-9]{5}$"
                }
              }
            }
          }
        ],
        "description": "Scheme-qualified programme code."
      },
      "description": "One or more scheme-qualified programme codes (CROHO or CREBO)."
    }
  },
  "required": [
    "@context",
    "type",
    "educationProgramIdentifier"
  ],
  "additionalProperties": false
}
```

### 12: ParticipationFormExtension

> Form(s) of participation in the learning activity for which the Edubadge is issued. More than one value may be given.
>
> Allowed values: `Online`, `Onsite`, `Blended`, `Volunteering`, `WorkExperience`, `PersonalizedLearningActivities`, `ByChoiceOfParticipant`.

>> Example: Online, Onsite

**Changes from v1:** `FormOfParticipation` → `formOfParticipation`. Values are typed `@vocab` and map to concept IRIs in the eb namespace.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:ParticipationFormExtension": {
    "@context": "https://api.edubadges.nl/extensions/ParticipationFormExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:ParticipationFormExtension"
    ],
    "formOfParticipation": [
      "Online",
      "Onsite"
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "formOfParticipation": {
      "@id": "eb:formOfParticipation",
      "@type": "@vocab",
      "@container": "@set"
    },
    "Online": "eb:Online",
    "Onsite": "eb:Onsite",
    "Blended": "eb:Blended",
    "Volunteering": "eb:Volunteering",
    "WorkExperience": "eb:WorkExperience",
    "PersonalizedLearningActivities": "eb:PersonalizedLearningActivities",
    "ByChoiceOfParticipant": "eb:ByChoiceOfParticipant"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:ParticipationFormExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ParticipationFormExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/ParticipationFormExtension/v2/schema.json",
  "title": "Participation Form Extension",
  "description": "Specifies the form(s) of participation in the learning activity.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/ParticipationFormExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:ParticipationFormExtension"
          }
        }
      ]
    },
    "formOfParticipation": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "enum": [
          "Online",
          "Onsite",
          "Blended",
          "Volunteering",
          "WorkExperience",
          "PersonalizedLearningActivities",
          "ByChoiceOfParticipant"
        ]
      },
      "description": "One or more forms of participation."
    }
  },
  "required": [
    "@context",
    "type",
    "formOfParticipation"
  ],
  "additionalProperties": false
}
```

### 13: AssessmentTypeExtension

> Type(s) of assessment that took place before the Edubadge was awarded. More than one value may be given.
>
> Allowed values: `Testing`, `ApplicationOfSkill`, `Portfolio`, `RecognitionOfPriorLearning`, `PersonalizedAssessment`, `ByChoiceOfParticipant`.

>> Example: Testing

**Changes from v1:** `AssessmentType` → `assessmentType`. Values are typed `@vocab` and map to concept IRIs in the eb namespace.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:AssessmentTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:AssessmentTypeExtension"
    ],
    "assessmentType": [
      "Testing"
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "assessmentType": {
      "@id": "eb:assessmentType",
      "@type": "@vocab",
      "@container": "@set"
    },
    "Testing": "eb:Testing",
    "ApplicationOfSkill": "eb:ApplicationOfSkill",
    "Portfolio": "eb:Portfolio",
    "RecognitionOfPriorLearning": "eb:RecognitionOfPriorLearning",
    "PersonalizedAssessment": "eb:PersonalizedAssessment",
    "ByChoiceOfParticipant": "eb:ByChoiceOfParticipant"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:AssessmentTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/v2/schema.json",
  "title": "Assessment Type Extension",
  "description": "Specifies the type(s) of assessment used before the badge was awarded.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:AssessmentTypeExtension"
          }
        }
      ]
    },
    "assessmentType": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "enum": [
          "Testing",
          "ApplicationOfSkill",
          "Portfolio",
          "RecognitionOfPriorLearning",
          "PersonalizedAssessment",
          "ByChoiceOfParticipant"
        ]
      },
      "description": "One or more assessment types."
    }
  },
  "required": [
    "@context",
    "type",
    "assessmentType"
  ],
  "additionalProperties": false
}
```

### 14: SupervisionTypeExtension

> Whether the assessment was supervised and whether the learner's identity was verified. Following the EU Council Recommendation on micro-credentials, supervised assessment with identity verification distinguishes online from onsite.
>
> Allowed values: `UnsupervisedWithNoIdentityVerification`, `UnsupervisedWithIdentityVerification`, `SupervisedWithNoIdentityVerification`, `SupervisedOnlineWithIdentityVerification`, `SupervisedOnsiteWithIdentityVerification`.

>> Example: Assessment supervised onsite; identity verified → `SupervisedOnsiteWithIdentityVerification`

**Changes from v1:** `SupervisionType` → `supervisionType`. `SupervisedWithIdentityVerification` is split into `SupervisedOnlineWithIdentityVerification` and `SupervisedOnsiteWithIdentityVerification`.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:SupervisionTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:SupervisionTypeExtension"
    ],
    "supervisionType": "SupervisedOnsiteWithIdentityVerification"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "supervisionType": {
      "@id": "eb:supervisionType",
      "@type": "@vocab"
    },
    "UnsupervisedWithNoIdentityVerification": "eb:UnsupervisedWithNoIdentityVerification",
    "UnsupervisedWithIdentityVerification": "eb:UnsupervisedWithIdentityVerification",
    "SupervisedWithNoIdentityVerification": "eb:SupervisedWithNoIdentityVerification",
    "SupervisedOnlineWithIdentityVerification": "eb:SupervisedOnlineWithIdentityVerification",
    "SupervisedOnsiteWithIdentityVerification": "eb:SupervisedOnsiteWithIdentityVerification"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:SupervisionTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/v2/schema.json",
  "title": "Supervision Type Extension",
  "description": "Specifies supervision and identity verification during assessment.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:SupervisionTypeExtension"
          }
        }
      ]
    },
    "supervisionType": {
      "type": "string",
      "enum": [
        "UnsupervisedWithNoIdentityVerification",
        "UnsupervisedWithIdentityVerification",
        "SupervisedWithNoIdentityVerification",
        "SupervisedOnlineWithIdentityVerification",
        "SupervisedOnsiteWithIdentityVerification"
      ],
      "description": "Supervision and identity verification during assessment."
    }
  },
  "required": [
    "@context",
    "type",
    "supervisionType"
  ],
  "additionalProperties": false
}
```

### 15: QualityAssuranceExtension

> Quality framework(s) underpinning the issuance of the Edubadge/microcredential. To ensure the quality of microcredentials, MBO, HBO and WO institutions have committed, through their sector associations, to shared quality frameworks. Microcredentials issued within such a framework are nationally recognisable to institutions and employers, and mutually recognised between institutions.
>
> `qualityAssurance` is an array, so a badge can refer to more than one framework. `frameworkName` and `frameworkUrl` are required; `frameworkDescription` is optional. Name and description are language maps.
>
> See: [Npuls – Doorbouwen aan microcredentials](https://npuls.nl/doorbouwen-aan-microcredentials) (in Dutch)

>> Example: Kwaliteitskader Microcredentials voor Professionals HBO en WO

**Changes from v1:** `QualityAssuranceName`/`QualityAssuranceUrl`/`QualityAssuranceDescription` → array `qualityAssurance` of `{frameworkName, frameworkUrl, frameworkDescription}`. Description is now optional; name and description are language maps.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:QualityAssuranceExtension": {
    "@context": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:QualityAssuranceExtension"
    ],
    "qualityAssurance": [
      {
        "frameworkName": {
          "nl": "Kwaliteitskader Microcredentials voor Professionals HBO en WO"
        },
        "frameworkUrl": "https://npuls.nl/doorbouwen-aan-microcredentials",
        "frameworkDescription": {
          "nl": "Het kwaliteitskader beschrijft de afspraken en uitgangspunten voor de kwaliteitsborging van microcredentials.",
          "en": "The quality framework sets out the agreements and principles for quality assurance of micro-credentials."
        }
      }
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "qualityAssurance": {
      "@id": "eb:qualityAssurance",
      "@container": "@set"
    },
    "frameworkName": {
      "@id": "eb:frameworkName",
      "@container": "@language"
    },
    "frameworkUrl": {
      "@id": "eb:frameworkUrl",
      "@type": "@id"
    },
    "frameworkDescription": {
      "@id": "eb:frameworkDescription",
      "@container": "@language"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:QualityAssuranceExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/v2/schema.json",
  "title": "Quality Assurance Extension",
  "description": "Specifies one or more quality assurance frameworks underpinning the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:QualityAssuranceExtension"
          }
        }
      ]
    },
    "qualityAssurance": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "object",
        "properties": {
          "frameworkName": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {
              "pattern": "^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$"
            },
            "additionalProperties": {
              "type": "string",
              "minLength": 1
            },
            "description": "Name of the quality framework per language."
          },
          "frameworkUrl": {
            "type": "string",
            "format": "uri",
            "description": "URL of the quality framework documentation."
          },
          "frameworkDescription": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {
              "pattern": "^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$"
            },
            "additionalProperties": {
              "type": "string",
              "minLength": 1
            },
            "description": "Description of the quality framework per language."
          }
        },
        "required": [
          "frameworkName",
          "frameworkUrl"
        ],
        "additionalProperties": false
      },
      "description": "One or more quality assurance frameworks."
    }
  },
  "required": [
    "@context",
    "type",
    "qualityAssurance"
  ],
  "additionalProperties": false
}
```

### 16: IntegrationOptionsExtension

> Whether the Edubadge/microcredential stands alone or can be stacked with other Edubadges/microcredentials.
>
> - `Standalone`: the microcredential stands on its own and does not need to form part of a larger learning or credential pathway.
> - `Stackable`: the microcredential can be combined and contribute towards another or larger credential.
>
> The optional `stacksInto` array lists URLs of the credential(s) or programme(s) a stackable microcredential contributes to.

>> Example: Stackable

**Changes from v1:** `IntegrationOption` → `integrationOption`. New optional `stacksInto`.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:IntegrationOptionsExtension": {
    "@context": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:IntegrationOptionsExtension"
    ],
    "integrationOption": "Stackable",
    "stacksInto": [
      "https://www.example.org/programmes/data-science-certificate"
    ]
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "integrationOption": {
      "@id": "eb:integrationOption",
      "@type": "@vocab"
    },
    "stacksInto": {
      "@id": "eb:stacksInto",
      "@type": "@id",
      "@container": "@set"
    },
    "Standalone": "eb:Standalone",
    "Stackable": "eb:Stackable"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:IntegrationOptionsExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/v2/schema.json",
  "title": "Integration Options Extension",
  "description": "Specifies whether the microcredential is standalone or stackable, and what it stacks into.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:IntegrationOptionsExtension"
          }
        }
      ]
    },
    "integrationOption": {
      "type": "string",
      "enum": [
        "Standalone",
        "Stackable"
      ],
      "description": "Whether the microcredential is standalone or stackable."
    },
    "stacksInto": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "format": "uri"
      },
      "description": "URLs of credentials or programmes this microcredential stacks into."
    }
  },
  "required": [
    "@context",
    "type",
    "integrationOption"
  ],
  "additionalProperties": false
}
```


## Metadata Extension for the Assertion
### 17: GradeAchievedExtension

> Result or mark achieved by an individual recipient for this specific award. Unlike most Edubadges extensions, the GradeAchievedExtension belongs to the Assertion, not to the BadgeClass. The grade is recorded as a string, so that both numeric marks (`8`, `7.5`) and qualitative results (`Pass`, `Excellent`) are possible.
>
> The optional `gradingSchemeUrl` points to the grading scheme or grading table that explains the grade. If it is absent, the GradingTableExtension of the BadgeClass or Issuer applies.

>> Example: Assertion for student A: gradeAchieved = 8

**Changes from v1:** `GradeAchieved` → `gradeAchieved`. New optional `gradingSchemeUrl`.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Assertion",
  "extensions:GradeAchievedExtension": {
    "@context": "https://api.edubadges.nl/extensions/GradeAchievedExtension/v2/context.json",
    "type": [
      "Extension",
      "extensions:GradeAchievedExtension"
    ],
    "gradeAchieved": "8",
    "gradingSchemeUrl": "https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eb": "https://w3id.org/edubadges/terms#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "gradeAchieved": {
      "@id": "eb:gradeAchieved",
      "@type": "xsd:string"
    },
    "gradingSchemeUrl": {
      "@id": "eb:gradingSchemeUrl",
      "@type": "@id"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradeAchievedExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradeAchievedExtension/v2/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://api.edubadges.nl/extensions/GradeAchievedExtension/v2/schema.json",
  "title": "Grade Achieved Extension",
  "description": "Specifies the grade achieved by the recipient for this assertion.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/GradeAchievedExtension/v2/context.json"
    },
    "type": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "const": "Extension"
          }
        },
        {
          "contains": {
            "const": "extensions:GradeAchievedExtension"
          }
        }
      ]
    },
    "gradeAchieved": {
      "type": "string",
      "minLength": 1,
      "description": "Grade or mark achieved by the recipient."
    },
    "gradingSchemeUrl": {
      "type": "string",
      "format": "uri",
      "description": "URL of the grading scheme that explains the grade."
    }
  },
  "required": [
    "@context",
    "type",
    "gradeAchieved"
  ],
  "additionalProperties": false
}
```

## Migrating v1 data to v2

Badges already issued keep their v1 extension objects and remain valid against v1. The table below is for converting stored BadgeClass/Issuer metadata before issuing new badges with v2. Every v2 extension object also needs the new `@context` URL.

Extension | v1 | v2 | Conversion
-- | -- | -- | --
1 InstitutionCountry | `CountryCode`: `"NL"` | `countryCode`: `["NL"]` | Wrap in array.
2 InstitutionName | `InstitutionName`: `"…"` | `institutionName`: `{"nl": "…"}` | Choose the language key per record (default: institution's default language).
3 InstitutionIdentifier | `InstitutionIdentifier`: `"22OJ"` | `institutionIdentifier`: `[{"identifier": "22OJ", "identifierScheme": "BRIN"}]` | Scheme is always BRIN for v1 data; add SCHAC from the institution's SURFconext entity.
4 GradingTable | `GradingTableURL` | `gradingTableUrl` | Rename.
5 Language | `Language`: `"nl-NL"` | `language`: `["nl-NL"]` | Wrap in array; fix any `nl_NL` values to `nl-NL`.
6 ECTS | `ECTS` | `ectsCredits` | Rename.
7 StudyLoad | `StudyLoad` | `studyLoadHours` | Rename.
8 TimeInvestment | `TimeInvestment` | `timeInvestmentHours` | Rename.
9 EQF | `EQF` | `eqfLevel` | Rename.
10 LearningOutcome | `LearningOutcome`: `[…]` | `learningOutcome`: `{"<lang>": […]}` | Key = language of instruction from LanguageExtension; if absent, decide per record.
11 EducationProgramIdentifier | `EducationProgramIdentifier`: `["56823"]` | `educationProgramIdentifier`: `[{"identifier": "56823", "identifierScheme": "CROHO"}]` | Scheme from the institution type: HO → CROHO, MBO → CREBO.
12 ParticipationForm | `FormOfParticipation` | `formOfParticipation` | Rename; values unchanged.
13 AssessmentType | `AssessmentType` | `assessmentType` | Rename; values unchanged.
14 SupervisionType | `SupervisionType` | `supervisionType` | Rename; `SupervisedWithIdentityVerification` needs a per-BadgeClass choice between Online and Onsite.
15 QualityAssurance | `QualityAssuranceName` / `Url` / `Description` | `qualityAssurance`: `[{frameworkName, frameworkUrl, frameworkDescription}]` | Wrap in array; name and description into language maps.
16 IntegrationOptions | `IntegrationOption` | `integrationOption` | Rename; `stacksInto` is new and optional.
17 GradeAchieved | `GradeAchieved` | `gradeAchieved` | Rename; `gradingSchemeUrl` is new and optional.
