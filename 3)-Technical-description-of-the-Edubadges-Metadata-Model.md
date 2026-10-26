In Open Badges 2.x (OB2), an extension is described technically by, amongst other things, a JSON-LD context and a JSON Schema. Together these define what the additional concept means, what it is called, which data type it has and how it is validated.
This page contains the technical descriptions of the 17 metadata extensions of the Edubadges Metadata Model.

**Extensions for the Issuer** | **Extensions for the BadgeClass** | **Extensions for the Assertion**
-- | -- | --
1: InstitutionCountryExtension | 5: LanguageExtension | 17: GradeAchievedExtension
2: InstitutionNameExtension | 6: ECTSExtension | .
3: InstitutionIdentifierExtension | 7: StudyLoadExtension | .
4: GradingTableExtension | 8: TimeInvestmentExtension | .
.  | 9: EQFExtension | .
.  | 10: LearningOutcomeExtension | .
.  | 11: EducationProgramIdentifierExtension | .
.  | 12: ParticipationFormExtension | .
.  | 13: AssessmentTypeExtension | .
.  | 14: SupervisionTypeExtension | .
.  | 15: QualityAssuranceExtension | .
.  | 16: IntegrationOptionsExtension | .

## Conventions

All extensions on this page follow the same rules:

- **Extension object.** Each extension is added to the Issuer, BadgeClass or Assertion as a property `extensions:<Name>Extension`, whose value is an object with `@context`, `type` (`["Extension", "extensions:<Name>Extension"]`) and the extension's own field(s).
- **Context.** The context (`context.json`) maps each field to its own IRI in the namespace `https://w3id.org/openbadges/extensions#` (e.g. `CountryCode` → `extensions:CountryCode`), always in the expanded form with `@id` and an explicit `@type`: `xsd:string` for text and enumeration values, `xsd:decimal` or `xsd:integer` for numbers, `@id` for URLs. Fields that can hold several values also have `"@container": "@set"`. The extension *type* has the IRI `extensions:<Name>Extension`; a field never reuses the type IRI.
- **Schema.** The schema (`schema.json`, JSON Schema draft 2020-12) validates the complete extension object. `@context`, `type` and the extension-specific fields listed in `required` are mandatory. `@context` must equal the exact context URL specified by the schema. `type` must be an array of unique strings containing both `Extension` and the specific `extensions:<Name>Extension` value; their order is not significant. Additional type values are permitted, but additional object properties are not allowed.
- **Validation discovery.** Each context document includes an `obi:validation` entry explicitly typed as `obi:TypeValidation`, linking `obi:validatesType` to the corresponding `obi:validationSchema`. This metadata is outside `@context`: loading a remote context with a generic JSON-LD processor does not execute JSON Schema validation. The Open Badges validator must explicitly discover these entries, resolve their prefixed names using the context, match the extension type and validate the extension object using a draft 2020-12-capable validator. Enable URI format checking for fields that use `format: "uri"`.
- **Examples.** The examples show extension objects inside abbreviated Issuer, BadgeClass or Assertion objects. They are not complete, independently valid Open Badges 2.x credentials. Validate the extension object against its extension schema; validate a complete enclosing object separately against the applicable Open Badges requirements.
- **Enumerations** use PascalCase values (e.g. `Online`, `SupervisedWithIdentityVerification`).
- **Multiple values** are always expressed as a JSON array, also when only one value is given.
- **URLs.** Contexts and schemas are published at `https://api.edubadges.nl/extensions/<Name>Extension/context.json` and `.../schema.json`.


## Metadata Extensions for the Issuer
### 1: InstitutionCountryExtension

> Country/region of the institution. The EU Council Recommendation on micro-credentials lists "Country(ies)/Region(s) of the issuer" as a mandatory element, without further specification. Edubadges uses the 2-letter country code according to ISO 3166-1 alpha-2.

>> Example: NL

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus Universiteit Rotterdam",
  "extensions:InstitutionCountryExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionCountryExtension"
    ],
    "CountryCode": "NL"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "CountryCode": {
      "@id": "extensions:CountryCode",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionCountryExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/schema.json",
  "title": "Institution Country Extension",
  "description": "Specifies the country of the institution the issuer belongs to.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/context.json"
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
    "CountryCode": {
      "type": "string",
      "pattern": "^[A-Z]{2}$",
      "description": "ISO 3166-1 alpha-2 country code."
    }
  },
  "required": [
    "@context",
    "type",
    "CountryCode"
  ],
  "additionalProperties": false
}
```

### 2: InstitutionNameExtension

> Name of the educational institution to which the issuer belongs. In Edubadges an issuer is not a separate entity but is placed under an educational institution (Institution). This extension records the name of that institution.

>> Example: Erasmus Universiteit Rotterdam

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus School of History, Culture and Communication",
  "extensions:InstitutionNameExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionNameExtension/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionNameExtension"
    ],
    "InstitutionName": "Erasmus Universiteit Rotterdam"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "InstitutionName": {
      "@id": "extensions:InstitutionName",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionNameExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionNameExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/InstitutionNameExtension/schema.json",
  "title": "Institution Name Extension",
  "description": "Specifies the name of the institution the issuer belongs to.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionNameExtension/context.json"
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
    "InstitutionName": {
      "type": "string",
      "minLength": 1,
      "description": "Name of the educational institution."
    }
  },
  "required": [
    "@context",
    "type",
    "InstitutionName"
  ],
  "additionalProperties": false
}
```

### 3: InstitutionIdentifierExtension

> Unique identifier of the institution. In Edubadges this is the BRIN code: the institution code from the Basisregistratie Instellingen, maintained by DUO on behalf of the Dutch Ministry of Education, Culture and Science (OCW). A BRIN code consists of two digits followed by two letters or digits.

>> Example: BRIN code of Rotterdam University of Applied Sciences (Hogeschool Rotterdam): 22OJ

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Hogeschool Rotterdam",
  "extensions:InstitutionIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionIdentifierExtension"
    ],
    "InstitutionIdentifier": "22OJ"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "InstitutionIdentifier": {
      "@id": "extensions:InstitutionIdentifier",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/schema.json",
  "title": "Institution Identifier Extension",
  "description": "Specifies the BRIN code of the institution the issuer belongs to.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/context.json"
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
    "InstitutionIdentifier": {
      "type": "string",
      "pattern": "^[0-9]{2}[A-Z0-9]{2}$",
      "description": "BRIN code of the institution."
    }
  },
  "required": [
    "@context",
    "type",
    "InstitutionIdentifier"
  ],
  "additionalProperties": false
}
```

### 4: GradingTableExtension

> Link (URL) to the institution's grading table. Higher education institutions explain the national grading system in grading tables, which give insight into grading cultures across cohorts, programmes and faculties within an institution, and between institutions and countries.
>
> See also: [Nuffic – Bologna expert group](https://www.nuffic.nl/onderwerpen/netwerk/bologna-expertgroep)

>> Example: https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Issuer",
  "name": "Erasmus Universiteit Rotterdam",
  "extensions:GradingTableExtension": {
    "@context": "https://api.edubadges.nl/extensions/GradingTableExtension/context.json",
    "type": [
      "Extension",
      "extensions:GradingTableExtension"
    ],
    "GradingTableURL": "https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "GradingTableURL": {
      "@id": "extensions:GradingTableURL",
      "@type": "@id"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradingTableExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradingTableExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/GradingTableExtension/schema.json",
  "title": "Grading Table Extension",
  "description": "Specifies the URL of the institution's grading table.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/GradingTableExtension/context.json"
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
    "GradingTableURL": {
      "type": "string",
      "format": "uri",
      "description": "URL of the institution's grading table."
    }
  },
  "required": [
    "@context",
    "type",
    "GradingTableURL"
  ],
  "additionalProperties": false
}
```

## Metadata Extensions for the BadgeClass
### 5: LanguageExtension

> Language of instruction of the course. The notation follows BCP 47 (RFC 5646): a language subtag, optionally followed by a hyphen and a region subtag, e.g. `nl`, `en`, `nl-NL`, `en-GB`. Note: `nl_NL` (with an underscore) is a Java locale, not a BCP 47 tag.

>> Example: nl-NL

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:LanguageExtension": {
    "@context": "https://api.edubadges.nl/extensions/LanguageExtension/context.json",
    "type": [
      "Extension",
      "extensions:LanguageExtension"
    ],
    "Language": "nl-NL"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "Language": {
      "@id": "extensions:Language",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LanguageExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LanguageExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/LanguageExtension/schema.json",
  "title": "Language Extension",
  "description": "Specifies the language of instruction of the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/LanguageExtension/context.json"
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
    "Language": {
      "type": "string",
      "pattern": "^[a-z]{2,3}(-[A-Z]{2})?$",
      "description": "BCP 47 language tag, e.g. 'nl' or 'nl-NL'."
    }
  },
  "required": [
    "@context",
    "type",
    "Language"
  ],
  "additionalProperties": false
}
```

### 6: ECTSExtension

> Volume in ECTS credits. ECTS stands for European Credit Transfer and Accumulation System and stems from the Bologna Process (1999), in which European ministers of education agreed to make higher education systems more comparable and to promote student mobility. In the Netherlands one ECTS credit (studiepunt) represents 28 hours of study.
>
> Minimum value: 0.5 ECTS. Maximum value: 240 ECTS. Increments of 0.5.

>> Example: 2.5

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:ECTSExtension": {
    "@context": "https://api.edubadges.nl/extensions/ECTSExtension/context.json",
    "type": [
      "Extension",
      "extensions:ECTSExtension"
    ],
    "ECTS": 2.5
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "ECTS": {
      "@id": "extensions:ECTS",
      "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:ECTSExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ECTSExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/ECTSExtension/schema.json",
  "title": "ECTS Extension",
  "description": "Specifies the notional workload of the BadgeClass in ECTS credits.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/ECTSExtension/context.json"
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
    "ECTS": {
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
    "ECTS"
  ],
  "additionalProperties": false
}
```

### 7: StudyLoadExtension

> Nominal study load in hours (studiebelastingsuren, SBU). Instead of ECTS, MBO institutions express the time a student spends on a subject or course in study load hours.

>> Example: 140

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Basis Veiligheid (VCA)",
  "extensions:StudyLoadExtension": {
    "@context": "https://api.edubadges.nl/extensions/StudyLoadExtension/context.json",
    "type": [
      "Extension",
      "extensions:StudyLoadExtension"
    ],
    "StudyLoad": 140
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "StudyLoad": {
      "@id": "extensions:StudyLoad",
      "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:StudyLoadExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/StudyLoadExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/StudyLoadExtension/schema.json",
  "title": "Study Load Extension",
  "description": "Specifies the nominal study load of the BadgeClass in hours.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/StudyLoadExtension/context.json"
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
    "StudyLoad": {
      "type": "number",
      "exclusiveMinimum": 0,
      "description": "Nominal study load in hours (SBU). Must be greater than 0."
    }
  },
  "required": [
    "@context",
    "type",
    "StudyLoad"
  ],
  "additionalProperties": false
}
```

### 8: TimeInvestmentExtension

> Required time investment in hours. Whereas the ECTSExtension and StudyLoadExtension are used for Edubadges issued as part of a formal curriculum, the TimeInvestmentExtension can be added to badge classes for extracurricular education, to indicate the number of hours the learner must invest to obtain the Edubadge.

>> Example: 36

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Community Leadership",
  "extensions:TimeInvestmentExtension": {
    "@context": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/context.json",
    "type": [
      "Extension",
      "extensions:TimeInvestmentExtension"
    ],
    "TimeInvestment": 36
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "TimeInvestment": {
      "@id": "extensions:TimeInvestment",
      "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:TimeInvestmentExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/schema.json",
  "title": "Time Investment Extension",
  "description": "Specifies the estimated time investment required to earn the badge, in hours.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/context.json"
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
    "TimeInvestment": {
      "type": "number",
      "exclusiveMinimum": 0,
      "description": "Estimated time investment in hours. Must be greater than 0."
    }
  },
  "required": [
    "@context",
    "type",
    "TimeInvestment"
  ],
  "additionalProperties": false
}
```

### 9: EQFExtension

> Level of the course or programme according to the European Qualifications Framework (EQF): a whole number from 1 to 8. In the Netherlands qualifications are classified in the NLQF, whose levels 1–8 correspond to EQF levels 1–8 (the NLQF entry level has no EQF equivalent and cannot be used here).
>
> See also: [NLQF knowledge base](https://nlqf.nl/nlqf-kennisbank/)

>> Example: 7

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Advanced Research Methods",
  "extensions:EQFExtension": {
    "@context": "https://api.edubadges.nl/extensions/EQFExtension/context.json",
    "type": [
      "Extension",
      "extensions:EQFExtension"
    ],
    "EQF": 7
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "EQF": {
      "@id": "extensions:EQF",
      "@type": "http://www.w3.org/2001/XMLSchema#integer"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EQFExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EQFExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/EQFExtension/schema.json",
  "title": "EQF Extension",
  "description": "Specifies the European Qualifications Framework level of the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/EQFExtension/context.json"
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
    "EQF": {
      "type": "integer",
      "minimum": 1,
      "maximum": 8,
      "description": "EQF level (1–8)."
    }
  },
  "required": [
    "@context",
    "type",
    "EQF"
  ],
  "additionalProperties": false
}
```

### 10: LearningOutcomeExtension

> Intended learning outcomes of the BadgeClass: what a student knows, understands and is able to apply after completing the course. They are listed in the course catalogue and on the diploma supplement.
>
> `LearningOutcome` is always an array: each learning outcome is a separate string, and at least one learning outcome is required. Use the language of instruction of the BadgeClass (see LanguageExtension).

>> Example: 
>> 1. Upon completion of the course, the student is able to explain the accounting concepts of revenue and transaction accounting.
>> 2. Upon completion of the course, the student is able to record transactions in the general ledger and prepare a trial balance.

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Financial Accounting",
  "extensions:LearningOutcomeExtension": {
    "@context": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/context.json",
    "type": [
      "Extension",
      "extensions:LearningOutcomeExtension"
    ],
    "LearningOutcome": [
      "Upon completion of the course, the student is able to explain the accounting concepts of revenue and transaction accounting.",
      "Upon completion of the course, the student is able to record transactions in the general ledger and prepare a trial balance."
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
    "LearningOutcome": {
      "@id": "extensions:LearningOutcome",
      "@container": "@set",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LearningOutcomeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/schema.json",
  "title": "Learning Outcome Extension",
  "description": "Specifies one or more intended learning outcomes of the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/context.json"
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
    "LearningOutcome": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "minLength": 1
      },
      "description": "One or more learning outcomes."
    }
  },
  "required": [
    "@context",
    "type",
    "LearningOutcome"
  ],
  "additionalProperties": false
}
```

### 11: EducationProgramIdentifierExtension

> Code(s) of the study programme(s) the BadgeClass belongs to. For higher education this is the ISAT code from the Central Register of Higher Education Programmes (CROHO); for MBO the CREBO code. Both are 5-digit numeric codes.
>
> See: [DUO RIO register](https://zakelijk.duo.nl/portaal/zoeken-en-vinden) or [CREBO lists](https://duo.nl/open_onderwijsdata/middelbaar-beroepsonderwijs/erkende-opleidingen/erkende-opleidingscode-en-beroep.jsp) (in Dutch)

>> Example: Erasmus Universiteit Rotterdam, Algemene Cultuurwetenschappen, ISAT/CROHO code 56823

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Module Taal en Cultuur",
  "extensions:EducationProgramIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/context.json",
    "type": [
      "Extension",
      "extensions:EducationProgramIdentifierExtension"
    ],
    "EducationProgramIdentifier": [
      "56823"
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
    "EducationProgramIdentifier": {
      "@id": "extensions:EducationProgramIdentifier",
      "@container": "@set",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EducationProgramIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/schema.json",
  "title": "Education Program Identifier Extension",
  "description": "Specifies one or more programme codes associated with the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/context.json"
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
    "EducationProgramIdentifier": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": {
        "type": "string",
        "pattern": "^[0-9]{5}$"
      },
      "description": "One or more programme codes (ISAT/CROHO or CREBO)."
    }
  },
  "required": [
    "@context",
    "type",
    "EducationProgramIdentifier"
  ],
  "additionalProperties": false
}
```

### 12: ParticipationFormExtension

> Form(s) of participation in the learning activity for which the Edubadge is issued. More than one value may be given.
>
> Allowed values: `Online`, `Onsite`, `Blended`, `Volunteering`, `WorkExperience`, `PersonalizedLearningActivities`, `ByChoiceOfParticipant`.

>> Example: Online, Onsite

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:ParticipationFormExtension": {
    "@context": "https://api.edubadges.nl/extensions/ParticipationFormExtension/context.json",
    "type": [
      "Extension",
      "extensions:ParticipationFormExtension"
    ],
    "FormOfParticipation": [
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
    "FormOfParticipation": {
      "@id": "extensions:FormOfParticipation",
      "@container": "@set",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:ParticipationFormExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ParticipationFormExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/ParticipationFormExtension/schema.json",
  "title": "Participation Form Extension",
  "description": "Specifies the form(s) of participation in the learning activity.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/ParticipationFormExtension/context.json"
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
    "FormOfParticipation": {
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
    "FormOfParticipation"
  ],
  "additionalProperties": false
}
```

### 13: AssessmentTypeExtension

> Type(s) of assessment that took place before the Edubadge was awarded. More than one value may be given.
>
> Allowed values: `Testing`, `ApplicationOfSkill`, `Portfolio`, `RecognitionOfPriorLearning`, `PersonalizedAssessment`, `ByChoiceOfParticipant`.

>> Example: Testing

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:AssessmentTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/context.json",
    "type": [
      "Extension",
      "extensions:AssessmentTypeExtension"
    ],
    "AssessmentType": [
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
    "AssessmentType": {
      "@id": "extensions:AssessmentType",
      "@container": "@set",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:AssessmentTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/schema.json",
  "title": "Assessment Type Extension",
  "description": "Specifies the type(s) of assessment used before the badge was awarded.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/context.json"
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
    "AssessmentType": {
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
    "AssessmentType"
  ],
  "additionalProperties": false
}
```

### 14: SupervisionTypeExtension

> Whether the assessment was supervised and whether the learner's identity was verified.
>
> Allowed values: `UnsupervisedWithNoIdentityVerification`, `UnsupervisedWithIdentityVerification`, `SupervisedWithNoIdentityVerification`, `SupervisedWithIdentityVerification`.

>> Example: Assessment supervised: yes; identity verified: yes → `SupervisedWithIdentityVerification`

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:SupervisionTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/context.json",
    "type": [
      "Extension",
      "extensions:SupervisionTypeExtension"
    ],
    "SupervisionType": "SupervisedWithIdentityVerification"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "SupervisionType": {
      "@id": "extensions:SupervisionType",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:SupervisionTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/schema.json",
  "title": "Supervision Type Extension",
  "description": "Specifies supervision and identity verification during assessment.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/context.json"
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
    "SupervisionType": {
      "type": "string",
      "enum": [
        "UnsupervisedWithNoIdentityVerification",
        "UnsupervisedWithIdentityVerification",
        "SupervisedWithNoIdentityVerification",
        "SupervisedWithIdentityVerification"
      ],
      "description": "Supervision and identity verification during assessment."
    }
  },
  "required": [
    "@context",
    "type",
    "SupervisionType"
  ],
  "additionalProperties": false
}
```

### 15: QualityAssuranceExtension

> Quality framework underpinning the issuance of the Edubadge/microcredential. To ensure the quality of microcredentials, MBO, HBO and WO institutions have committed, through their sector associations, to shared quality frameworks. Microcredentials issued within such a framework are nationally recognisable to institutions and employers, and mutually recognised between institutions.
>
> See: [Npuls – Doorbouwen aan microcredentials](https://npuls.nl/doorbouwen-aan-microcredentials) (in Dutch)

>> Example: Kwaliteitskader Microcredentials voor Professionals HBO en WO

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:QualityAssuranceExtension": {
    "@context": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/context.json",
    "type": [
      "Extension",
      "extensions:QualityAssuranceExtension"
    ],
    "QualityAssuranceName": "Kwaliteitskader Microcredentials voor Professionals HBO en WO",
    "QualityAssuranceUrl": "https://npuls.nl/doorbouwen-aan-microcredentials",
    "QualityAssuranceDescription": "Het kwaliteitskader beschrijft de afspraken en uitgangspunten voor de kwaliteitsborging van microcredentials."
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "QualityAssuranceName": {
      "@id": "extensions:QualityAssuranceName",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    },
    "QualityAssuranceUrl": {
      "@id": "extensions:QualityAssuranceUrl",
      "@type": "@id"
    },
    "QualityAssuranceDescription": {
      "@id": "extensions:QualityAssuranceDescription",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:QualityAssuranceExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/schema.json",
  "title": "Quality Assurance Extension",
  "description": "Specifies the quality assurance framework underpinning the BadgeClass.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/context.json"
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
    "QualityAssuranceName": {
      "type": "string",
      "minLength": 1,
      "description": "Name of the quality framework."
    },
    "QualityAssuranceUrl": {
      "type": "string",
      "format": "uri",
      "description": "URL of the quality framework documentation."
    },
    "QualityAssuranceDescription": {
      "type": "string",
      "minLength": 1,
      "description": "Description of the quality framework."
    }
  },
  "required": [
    "@context",
    "type",
    "QualityAssuranceName",
    "QualityAssuranceUrl",
    "QualityAssuranceDescription"
  ],
  "additionalProperties": false
}
```

### 16: IntegrationOptionsExtension

> Whether the Edubadge/microcredential stands alone or can be stacked with other Edubadges/microcredentials.
>
> - `Standalone`: the microcredential stands on its own and does not need to form part of a larger learning or credential pathway.
> - `Stackable`: the microcredential can be combined and contribute towards another or larger credential.

>> Example: Stackable

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "BadgeClass",
  "name": "Introduction to Data Science",
  "extensions:IntegrationOptionsExtension": {
    "@context": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/context.json",
    "type": [
      "Extension",
      "extensions:IntegrationOptionsExtension"
    ],
    "IntegrationOption": "Stackable"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "IntegrationOption": {
      "@id": "extensions:IntegrationOption",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:IntegrationOptionsExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/schema.json",
  "title": "Integration Options Extension",
  "description": "Specifies whether the microcredential is standalone or stackable.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/context.json"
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
    "IntegrationOption": {
      "type": "string",
      "enum": [
        "Standalone",
        "Stackable"
      ],
      "description": "Whether the microcredential is standalone or stackable."
    }
  },
  "required": [
    "@context",
    "type",
    "IntegrationOption"
  ],
  "additionalProperties": false
}
```

## Metadata Extension for the Assertion
### 17: GradeAchievedExtension

> Result or mark achieved by an individual recipient for this specific award. Unlike most Edubadges extensions, the GradeAchievedExtension belongs to the Assertion, not to the BadgeClass. The grade is recorded as a string, so that both numeric marks (`8`, `7.5`) and qualitative results (`Pass`, `Excellent`) are possible; the meaning of the grade can be found via the GradingTableExtension of the issuing institution.

>> Example: Assertion for student A: GradeAchieved = 8

example.json
```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "type": "Assertion",
  "extensions:GradeAchievedExtension": {
    "@context": "https://api.edubadges.nl/extensions/GradeAchievedExtension/context.json",
    "type": [
      "Extension",
      "extensions:GradeAchievedExtension"
    ],
    "GradeAchieved": "8"
  }
}
```

context.json
```json
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "GradeAchieved": {
      "@id": "extensions:GradeAchieved",
      "@type": "http://www.w3.org/2001/XMLSchema#string"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradeAchievedExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradeAchievedExtension/schema.json",
      "@type": "obi:TypeValidation"
    }
  ]
}
```

schema.json
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://api.edubadges.nl/extensions/GradeAchievedExtension/schema.json",
  "title": "Grade Achieved Extension",
  "description": "Specifies the grade achieved by the recipient for this assertion.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "string",
      "const": "https://api.edubadges.nl/extensions/GradeAchievedExtension/context.json"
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
    "GradeAchieved": {
      "type": "string",
      "minLength": 1,
      "description": "Grade or mark achieved by the recipient."
    }
  },
  "required": [
    "@context",
    "type",
    "GradeAchieved"
  ],
  "additionalProperties": false
}
```
