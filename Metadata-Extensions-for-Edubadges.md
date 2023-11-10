# EduBadges Metadata Extensions

EduBadges is using an extended set of the [Open Badges Specification](https://www.imsglobal.org/sites/default/files/Badges/OBv2p0Final/index.html#Extensions) to comply with the European Educational standards as agreed upon in the [Bologna Process](https://education.ec.europa.eu/education-levels/higher-education/inclusive-and-connected-higher-education/bologna-process).

These metadata extensions have been implemented in [edubadges](http://edubadges.nl/):

## Metadata extensions for the Issuer

* [InstitutionNameExtension](./metadata/institution-name-extension) - Name of institution
* [InstitutionIdentifierExtension](./metadata/institution-identifier-extension) - An identifier that identifies the institution
* [GradingTableExtension](./metadata/grading-table-extension) - Reference (URL) to the institution's grading table

## Metadata extensions for the Badgeclass

* [LanguageExtension](./metadata/language-extension) - Language of instruction
* [ECTSExtension](./metadata/ects-extension) - Number of European Credit Transfer and Accumulation System
* [StudyLoadExtension](./metadata/study-load-extension) - Study load in hours (Studiebelastingsuren / SBU in Dutch)
* [TimeInvestmentExtension](./metadata/time-investment-extension) - Time investment in hours
* [EQFExtension](./metadata/eqfextension) - European Qualifications Framework
* [LearningOutcomeExtension](./metadata/learningoutcomeextension) - Describes the learning outcome
* [EducationProgramIdentifierExtension](./metadata/educationprogramidentifierextension) - An identifier that identifies the education program


### extensions:InstitutionNameExtension
Name of institution

_Example: Delft University of Technology_

json:
>     { 
>        "extensions:InstitutionNameExtension": 
>       { 
>           "@context":"https://w3id.org/openbadges/extensions/InstitutionNameExtension/context.json", 
>           "type": ["Extension", "extensions:InstitutionNameExtension"], 
>           "InstitutionName": "Delft University of Technology" 
>        } 
>     } 

context.json:
>      {
>        "@context": {
>          "obi": "https://w3id.org/openbadges#",
>          "extensions": "https://w3id.org/openbadges/extensions#",
>          "InstitutionName": "extensions:InstitutionNameExtension"
>        },
>        "obi:validation": [
>          {
>            "obi:validatesType": "extensions:InstitutionNameExtension",
>            "obi:validationSchema": "https://w3id.org/openbadges/extensions/InstitutionNameExtension/schema.json"
>          }
>        ]
>      }

schema.json:
>      {
>        "$schema": "http://json-schema.org/draft-04/schema#",
>        "title": "Institution Name Extension",
>        "description": "An extension that allows you to add a single string InstitutionName to an issuer object.",
>        "type": "object",
>        "properties": {
>          "InstitutionName": {
>            "type": "string"
>          }
>        },
>        "required": ["InstitutionName"]
>      }


### extensions:InstitutionIdentifierExtension
An identifier that identifies the institution.

_Example: Institution Identifier for the Hogeschool Rotterdam: 22OJ_

json:
>      { 
>         "extensions:InstitutionIdentifierExtension": {
>            "@context":"https://w3id.org/openbadges/extensions/InstitutionIdentifierExtension/context.json",
>            "type": ["Extension", "extensions:InstitutionIdentifierExtension"], 
>            "InstitutionIdentifier": "22OJ" 
>         } 
>      }

context.json:
>      {
>        "@context": {
>          "obi": "https://w3id.org/openbadges#",
>          "extensions": "https://w3id.org/openbadges/extensions#",
>          "InstitutionIdentifier": "extensions:InstitutionIdentifierExtension"
>        },
>        "obi:validation": [
>          {
>            "obi:validatesType": "extensions:InstitutionIdentifierExtension",
>            "obi:validationSchema": "https://w3id.org/openbadges/extensions/extensions:InstitutionIdentifierExtension/schema.json"
>          }
>        ]
>      }

schema.json:
>      {
>        "$schema": "http://json-schema.org/draft-04/schema#",
>        "title": "Institution Identifier Extension",
>        "description": "An extension that allows you to add a single string InstitutionIdentifier to an issuer object.",
>        "type": "object",
>        "properties": {
>          "InstitutionIdentifier": {
>            "type": "string"
>          }
>        },
>        "required": ["InstitutionIdentifier"]
>      }

