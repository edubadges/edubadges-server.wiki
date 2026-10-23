In the Open Badges standard OB2.x, an extension is described technically using, amongst other things, a JSON-LD context and a JSON Schema. This defines what the additional concept means, what it is called, what data type it has, and how it can be validated. 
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
.  | 12: ParticipationFormExtension | .
.  | 13: AssessmentTypeExtension | .
.  | 14: SupervisionTypeExtension | .
.  | 15: QualityAssuranceExtension | .
.  | 16: IntegrationOptionsExtension | .

## Metadata Extensions for the Issuer
### 1: InstitutionCountryExtension

> Description: Country/Region of the issuer. Under the EU proposal, every microcredential must contain the issuer's country code. This is described as "Country(ies)/Region(s) of the issuer" and is a mandatory field, but is not otherwise specified or explained. It is proposed that the 2-letter country code in accordance with ISO 3166-1 be used for this purpose.
>> Example: NL

example.json

```
{
  "type": "Issuer",
  "id": "https://api.edubadges.nl/public/issuers/12345",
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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "CountryCode": "extensions:InstitutionCountryExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionCountryExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionCountryExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Institution Country Extension",
  "description": "An extension that allows an issuer to specify the country or region of the institution.",
  "type": "object",
  "properties": {
    "CountryCode": {
      "type": "string",
      "pattern": "^[A-Z]{2}$",
      "description": "2-letter ISO 3166-1 country code."
    }
  },
  "required": [
    "CountryCode"
  ],
  "additionalProperties": false
}
```

### 2: InstitutionNameExtension

> Description: Name of the educational institution to which the issuer belongs. As we do not regard an issuer as a separate entity but place it under an educational institution (Institution), we also need metadata elements to identify these institutions. The metadata field 'InstitutionNameExtension' is used to record the institution's name.
>> Example: Erasmus University Rotterdam

example.json
```
{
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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "InstitutionName": "extensions:InstitutionNameExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionNameExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionNameExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Institution Name Extension",
  "description": "An extension that allows you to add a single string InstitutionName to an issuer object.",
  "type": "object",
  "properties": {
    "InstitutionName": {
      "type": "string",
      "description": "Name of the educational institution."
    }
  },
  "required": [
    "InstitutionName"
  ],
  "additionalProperties": false
}
```

### 3: InstitutionIdentifierExtension

> Description: Unique identifier for the institution; in Edubadges, this is the BRIN number. A unique ID that identifies the institution. In Edubadges, we use the BRIN number for this purpose. The Basic Register of Institutions (BRIN) is a register maintained by the Dutch Ministry of Education, Culture and Science (OCW) / DUO, which lists all schools and related institutions.
>> Example: Institution code for Rotterdam University of Applied Sciences (BRIN): 22OJ

example.json
```
{
  "type": "Issuer",
  "name": "Erasmus School of History, Culture and Communication",

  "extensions:InstitutionIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/context.json",
    "type": [
      "Extension",
      "extensions:InstitutionIdentifierExtension"
    ],
    "InstitutionIdentifier": "220J"
  }
}
```
context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "InstitutionIdentifier": "extensions:InstitutionIdentifierExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:InstitutionIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/InstitutionIdentifierExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Institution Identifier Extension",
  "description": "An extension that allows you to add a single string InstitutionIdentifier to an issuer object.",
  "type": "object",
  "properties": {
    "InstitutionIdentifier": {
      "type": "string",
      "description": "Unique identifier for the institution (e.g. BRIN number)."
    }
  },
  "required": [
    "InstitutionIdentifier"
  ],
  "additionalProperties": false
}
```

### 4: GradingTableExtension

> Description: URL to the institution's grading table. Link (URL) to the institution's grading table. Grading tables: higher education institutions explain the national grading system to ensure greater transparency and understanding. The explanation consists of grading tables that provide insight into different grading cultures across cohorts, programmes and faculties within an institution, as well as into grading cultures between institutions and countries.

> See also: [https://www.nuffic.nl/onderwerpen/netwerk/bologna-expertgroep](https://www.nuffic.nl/onderwerpen/netwerk/bologna-expertgroep)
>> Example: https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table

example.json
```
{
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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "GradingTableURL": "extensions:GradingTableExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradingTableExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradingTableExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Grading Table Extension",
  "description": "An extension that allows you to add a single URL to a webpage providing the institution grading table.",
  "type": "object",
  "properties": {
    "GradingTableURL": {
      "type": "string",
      "format": "uri",
      "description": "URL to the institution's grading table webpage."
    }
  },
  "required": [
    "GradingTableURL"
  ],
  "additionalProperties": false
}
```

## Metadata Extensions for the BadgeClass
### 5: LanguageExtension

> Description: Language in which the course is taught. This metadata field indicates the language in which the course was taught. The notation follows the BCP 47 / RFC 5646 standard.

>> Example: Language: "nl_NL"

example.json
```
{
  "type": "BadgeClass",
  "name": "Introduction to Data Science",

  "extensions:LanguageExtension": {
    "@context": "https://api.edubadges.nl/extensions/LanguageExtension/context.json",
    "type": [
      "Extension",
      "extensions:LanguageExtension"
    ],
    "Language": "nl_NL"
  }
}
```
context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "Language": "extensions:LanguageExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LanguageExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LanguageExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Language Extension",
  "description": "An extension that allows you to add a single string Language to a BadgeClass object that represents the language of instruction.",
  "type": "object",
  "properties": {
    "Language": {
      "type": "string",
      "description": "Language code following BCP 47 / RFC 5646 (e.g. 'nl_NL')."
    }
  },
  "required": [
    "Language"
  ],
  "additionalProperties": false
}
```

### 6: ECTSExtension

> Description: Volume in ECTS credits/study points. ECTS stands for 'European Credit Transfer and Accumulation System'. In the Netherlands, ECTS credits are expressed as study credits. Study credits indicate how much time you spend on a module or degree programme. 1 ECTS credit represents 28 hours of study. The concept of ECTS stems from an agreement reached by European ministers of education who wished to make higher education systems across different countries more comparable. In this way, they promote student mobility. These agreements, dating from 1998, are known as the Bologna Process.
> Minimum value: 0.5 ECTS. Maximum value: 240 ECTS

>> Example: ECTS: 2.5

example.json
```
{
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
```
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
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ECTSExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ECTS Extension",
  "description": "Specifies the notional workload of a learning experience in ECTS credits.",
  "type": "object",
  "properties": {
    "ECTS": {
      "type": "number",
      "minimum": 0.5,
      "maximum": 240,
      "multipleOf": 0.5,
      "description": "Workload in ECTS credits (0.5–240, increment of 0.5)."
    }
  },
  "required": [
    "ECTS"
  ],
  "additionalProperties": false
}
```

### 7: StudyLoadExtension

> Description: Study load in hours (SBU). Study load hours. Instead of credits or ECTS, MBO institutions use the term 'study load hours' (SBU) to indicate how much time you spend on a subject or course.

>> Example: 140 study load hours

example.json
```
{
  "type": "BadgeClass",
  "name": "Introduction to Data Science",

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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "StudyLoad": "extensions:StudyLoadExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:StudyLoadExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/StudyLoadExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Study Load Extension",
  "description": "Specifies the nominal study load of the learning experience in hours.",
  "type": "object",
  "properties": {
    "StudyLoad": {
      "type": "number",
      "minimum": 0,
      "description": "Nominal study load expressed in hours (SBU)."
    }
  },
  "required": [
    "StudyLoad"
  ],
  "additionalProperties": false
}
```

### 8: TimeInvestmentExtension

> Description: Time required in hours. Whilst the ECTSExtension and StudyLoadExtension are used for Edubadges issued as part of a formal curriculum, this TimeInvestmentExtension metadata extension can be added to badge classes for extracurricular education to indicate the number of hours the learner must invest in order to obtain this Edubadge.

>> Example: TimeInvestment 36

example.json
```
{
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
```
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
      "obi:validationSchema": "https://api.edubadges.nl/extensions/TimeInvestmentExtension/schema.json"
    }
  ]
}
```
schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Time Investment Extension",
  "description": "Specifies the estimated time investment required to earn the badge, expressed in hours.",
  "type": "object",
  "properties": {
    "TimeInvestment": {
      "type": "number",
      "exclusiveMinimum": 0,
      "description": "Estimated time investment in hours. Must be greater than 0."
    }
  },
  "required": [
    "TimeInvestment"
  ],
  "additionalProperties": false
}
```

### 9: EQFExtension

> Description: EQF stands for the European Qualifications Framework. This provides information on the level of a course or programme in accordance with the International Standard Classification of Education (ISCED). In the Netherlands, this is expressed as the NLQF.

>> Example: EQF 7

example.json
```
{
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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "eqfLevel": {
      "@id": "extensions:eqfLevel",
      "@type": "http://www.w3.org/2001/XMLSchema#integer"
    }
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EQFExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EQFExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EQF Extension",
  "description": "Specifies the European Qualifications Framework level associated with the BadgeClass.",
  "type": "object",
  "properties": {
    "EQF": {
      "type": "integer",
      "minimum": 1,
      "maximum": 8,
      "description": "EQF/NLQF level (1–8)."
    }
  },
  "required": [
    "EQF"
  ],
  "additionalProperties": false
}
```

### 10: LearningOutcomeExtension

> Description: Description of the learning outcomes achieved. Describes the learning outcome. Learning outcomes describe what a student knows, understands and is able to apply upon completion of a period of study. They are listed in the course catalogue and on the diploma supplement.

>> Example: Upon completion of the course, the student should be able to explain the accounting concepts of revenue and transaction accounting.

example.json
```
{
  "extensions:LearningOutcomeExtension": {
    "@context": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/context.json",
    "type": [
      "Extension",
      "extensions:LearningOutcomeExtension"
    ],
    "LearningOutcome": "Na afronding van de cursus moet de student in staat zijn om het boekhoudkundige concept van inkomsten- en transactieboekhouding uit te leggen."
  }
}
```

context.json
```
{
  "@context": {
    "extensions": "https://w3id.org/openbadges/extensions#",
    "learningOutcomes": {
      "@id": "extensions:learningOutcome",
      "@container": "@set"
    },
    "dc": "http://purl.org/dc/terms/",
    "description": "dc:description"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:LearningOutcomeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/LearningOutcomeExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Learning Outcome Extension",
  "description": "Specifies one or more learning outcomes achieved by the learner.",
  "type": "object",
  "properties": {
    "learningOutcomes": {
      "type": "array",
      "minItems": 1,
      "description": "List of learning outcomes.",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Optional identifier for this learning outcome."
          },
          "description": {
            "type": "string",
            "minLength": 1,
            "description": "Description of what the student knows, understands, and can apply."
          }
        },
        "required": [
          "description"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "learningOutcomes"
  ],
  "additionalProperties": false
}
```

### 11: EducationProgramIdentifierExtension

> Description: Identification of the curriculum. An identification code that identifies the study programme: programme code. In the Netherlands, this is the ISAT code for a study programme. The Central Register of Higher Education Programmes (CROHO) contains information on past, current and future programmes.
> See:  [het DUO RIO register](https://zakelijk.duo.nl/portaal/zoeken-en-vinden/resultaten?zoekterm=null&pagina=1) or [de SBB CREBO lijsten](https://duo.nl/open_onderwijsdata/middelbaar-beroepsonderwijs/erkende-opleidingen/erkende-opleidingscode-en-beroep.jsp) (in Dutch only)

>> Example: Erasmus University Rotterdam
>> Subject: Cultural Studies
>> ISAT/CROHO code: 56823J


example.json
```
{
 "extensions:EducationProgramIdentifierExtension": {
    "@context": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/context.json",
    "type": [
      "Extension",
      "extensions:EducationProgramIdentifierExtension"
    ],
    "EducationProgramIdentifier": ["56823J"]
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "EducationProgramIdentifier": "extensions:EducationProgramIdentifierExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:EducationProgramIdentifierExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/EducationProgramIdentifierExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Education Program Identifier Extension",
  "description": "Specifies one or more identifiers of educational programmes associated with the BadgeClass.",
  "type": "object",
  "properties": {
    "EducationProgramIdentifier": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "description": "Programme identifier codes (e.g. ISAT/CROHO codes).",
      "items": {
        "type": "string"
      }
    }
  },
  "required": [
    "EducationProgramIdentifier"
  ],
  "additionalProperties": false
}
```

### 12: ParticipationFormExtension

> Description: Format of participation: online, on-site, blended, etc. The format of participation in the learning module for which the Edubadge was issued. There may be more than one option.

> Options are:  Online, Onsite, Blended, Volunteering, Work Experience, Personalized Learning Activities, By Choice Of Participant

>> Example: Online

example.json
```
{
  "extensions:ParticipationFormExtension": {
    "@context": "https://api.edubadges.nl/extensions/ParticipationFormExtension/context.json",
    "type": [
      "Extension",
      "extensions:ParticipationFormExtension"
    ],
    "FormOfParticipation": "Online"
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "FormOfParticipation": "extensions:ParticipationFormExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:ParticipationFormExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/ParticipationFormExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Participation Form Extension",
  "description": "Specifies the form of participation in the learning activity.",
  "type": "object",
  "properties": {
    "FormOfParticipation": {
      "type": "string",
      "enum": [
        "Online",
        "Onsite",
        "Blended",
        "Volunteering",
        "WorkExperience",
        "PersonalizedLearningActivities",
        "ByChoiceOfParticipant"
      ],
      "description": "Format of participation in the learning module."
    }
  },
  "required": [
    "FormOfParticipation"
  ],
  "additionalProperties": false
}
```

### 13: AssessmentTypeExtension

> Description: Type of assessment/examination. Indicates the type of assessment or evaluation that took place before the Edubadge was awarded.
> There may be more than one option.

> Options are: Testing, Application Of Skill, Portfolio, Recognition Of Prior Learning, Personalized Assessment, By Choice Of Participant.

>> Example: Testing

example.json
```
{
  "extensions:AssessmentTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/context.json",
    "type": [
      "Extension",
      "extensions:AssessmentTypeExtension"
    ],
    "AssessmentType": "Testing"
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "AssessmentType": "extensions:AssessmentTypeExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:AssessmentTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/AssessmentTypeExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Assessment Type Extension",
  "description": "Specifies the type of assessment used for the learning experience.",
  "type": "object",
  "properties": {
    "AssessmentType": {
      "type": "string",
      "enum": [
        "Testing",
        "ApplicationOfSkill",
        "Portfolio",
        "RecognitionOfPriorLearning",
        "PersonalizedAssessment",
        "ByChoiceOfParticipant"
      ],
      "description": "Type of assessment or evaluation before the Edubadge was awarded."
    }
  },
  "required": [
    "AssessmentType"
  ],
  "additionalProperties": false
}
```

### 14: SupervisionTypeExtension

> Description: Supervision and identity checks during examinations. Indicates whether the assessment/examination was supervised and whether the learner's identity was verified.

>> Example: Was the assessment supervised?: Yes. Was the learner’s identity verified?: Yes

example.json
```
{
  "extensions:SupervisionTypeExtension": {
    "@context": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/context.json",
    "type": [
      "Extension",
      "extensions:SupervisionTypeExtension"
    ],
    "SupervisionType": "supervisedWithIdentityVerification"
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "SupervisionType": "extensions:SupervisionTypeExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:SupervisionTypeExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/SupervisionTypeExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Supervision Type Extension",
  "description": "Specifies the type of supervision and identity verification used during assessment.",
  "type": "object",
  "properties": {
    "SupervisionType": {
      "type": "string",
      "enum": [
        "unsupervisedWithNoIdentityVerification",
        "unsupervisedWithIdentityVerification",
        "supervisedWithNoIdentityVerification",
        "supervisedWithIdentityVerification"
      ],
      "description": "Whether the assessment was supervised and whether identity was verified."
    }
  },
  "required": [
    "SupervisionType"
  ],
  "additionalProperties": false
}
```

### 15: QualityAssuranceExtension

> Description: Quality assurance in practice. Specifies the quality framework that underpins the issuance of the Edubadge/Microcredential. To ensure the quality of microcredentials, vocational education (MBO), higher professional education (HBO) and university education (WO) have committed, through their sector associations, to shared quality frameworks. Microcredentials issued within this framework are therefore nationally recognisable to institutions and employers, and mutually recognised between institutions.
> See: https://npuls.nl/doorbouwen-aan-microcredentials (in Dutch)

>> Example: Quality framework for higher vocational education (HBO) and university (WO) microcredentials

example.json
```
{
  "extensions:QualityAssuranceExtension": {
    "@context": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/context.json",

    "type": [
      "Extension",
      "extensions:QualityAssuranceExtension"
    ],

    "QualityAssuranceName": "Kwaliteitskader Microcredentials voor Professionals HBO en WO",

    "QualityAssuranceUrl": "https://example.org/kwaliteitskader-microcredentials",

    "QualityAssuranceDescription": "Het kwaliteitskader beschrijft de afspraken en uitgangspunten voor de kwaliteitsborging van microcredentials."
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "QualityAssuranceName": "extensions:QualityAssuranceName",
    "QualityAssuranceUrl": {
      "@id": "extensions:QualityAssuranceUrl",
      "@type": "@id"
    },
    "QualityAssuranceDescription": "extensions:QualityAssuranceDescription"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:QualityAssuranceExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/QualityAssuranceExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Quality Assurance Extension",
  "description": "Specifies the quality assurance framework underpinning the BadgeClass or micro-credential.",
  "type": "object",
  "properties": {
    "QualityAssuranceName": {
      "type": "string",
      "minLength": 1,
      "description": "Name of the quality framework."
    },
    "QualityAssuranceUrl": {
      "type": "string",
      "format": "uri",
      "description": "URL to the quality framework documentation."
    },
    "QualityAssuranceDescription": {
      "type": "string",
      "description": "Description of the quality framework."
    }
  },
  "required": [
    "QualityAssuranceName",
    "QualityAssuranceUrl",
    "QualityAssuranceDescription"
  ],
  "additionalProperties": false
}
```

### 16: IntegrationOptionsExtension

> Description: Whether the microcredential is standalone or stackable. The IntegrationOptionsExtension specifies, for a BadgeClass, whether the relevant Edubadge or microcredential can be combined or stacked with other Edubadges or microcredentials. There are essentially two possibilities:

>> Standalone / independent microcredential — the microcredential stands on its own and does not need to form part of a larger learning or credential pathway.
>> Integrated / stackable towards another credential — the microcredential can be stacked or combined and contribute towards another or larger credential.

example.json
```
{
  "extensions:IntegrationOptionsExtension": {
    "@context": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/context.json",
    "type": [
      "Extension",
      "extensions:IntegrationOptionsExtension"
    ],
    "IntegrationOption": "stackable"
  }
}
```

context.json
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "IntegrationOption": "extensions:IntegrationOptionsExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:IntegrationOptionsExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/IntegrationOptionsExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Integration Options Extension",
  "description": "Specifies whether a micro-credential is standalone or stackable towards another credential.",
  "type": "object",
  "properties": {
    "IntegrationOption": {
      "type": "string",
      "enum": [
        "standalone",
        "stackable"
      ],
      "description": "Whether the microcredential stands alone or stacks toward a larger credential."
    }
  },
  "required": [
    "IntegrationOption"
  ],
  "additionalProperties": false
}
```

## Metadata Extension for the Assertion
### 17: GradeAchievedExtension

> Description: Result/mark achieved at this particular award ceremony. The GradeAchievedExtension indicates the result or assessment achieved by an individual recipient for the relevant edubadge/microcredential. The main difference compared with many other edubadge extensions is that GradeAchievedExtension is associated with the Assertion, rather than the BadgeClass.

>> Example: Assertion for student A: GradeAchieved = 8

example.json
```
{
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
```
{
  "@context": {
    "obi": "https://w3id.org/openbadges#",
    "extensions": "https://w3id.org/openbadges/extensions#",
    "GradeAchieved": "extensions:GradeAchievedExtension"
  },
  "obi:validation": [
    {
      "obi:validatesType": "extensions:GradeAchievedExtension",
      "obi:validationSchema": "https://api.edubadges.nl/extensions/GradeAchievedExtension/schema.json"
    }
  ]
}
```

schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Grade Achieved Extension",
  "description": "Specifies the grade achieved by the recipient for this assertion.",
  "type": "object",
  "properties": {
    "GradeAchieved": {
      "type": "string",
      "description": "The grade or mark achieved by the recipient."
    }
  },
  "required": [
    "GradeAchieved"
  ],
  "additionalProperties": false
}
```



