> This page describes **version 2** of the Edubadges Metadata Model, used by the current Edubadges service (Open Badges 2.1). Status and history: [Versions and Changelog](Versions-and-Changelog).
>
> eduCredentials, the next version of Edubadges, keeps the meaning of these 17 elements but expresses them in Open Badges 3.0. See [eduCredentials Metadata Model OB3](eduCredentials-Metadata-Model-OB3).

The Edubadges Metadata Model specification is a practical implementation of the metadata schema for the <a href="https://www.surf.nl/diensten/edubadges">SURF Edubadges service</a>. The mapping document describes which data (metadata) are used and recorded by the Edubadges service, and sets out the data format, semantics and syntax of the concepts ‘Issuer’, ‘BadgeClass’ and ‘Assertion’.</p><h1>Edubadges terms</h1><p>Within the <strong>Open Badges standard</strong> and the SURF <strong>Edubadges</strong> service, <strong>Issuer</strong> → <strong>Badge Class</strong> → <strong>Assertion</strong> are the three key building blocks.</p>

**Term** | **Brief explanation** | **Example**
-- | -- | --
Issuer | The issuer of an edubadge. Within Edubadges, this is usually a department within an educational institution that is responsible for defining a badge class and issuing edubadges.In practice, only Dutch higher education institutions (including vocational, higher professional and university-level institutions) use the Edubadges service. | Faculty of Engineering at University of Applied Sciences X
Badge Class | The template or type of badge defined by the Issuer. It describes what a person must have achieved: name, description, criteria, learning outcomes, image, level, study load/ECTS, etc. A single Badge Class can be awarded to multiple people. | Badge Class: “Basic Python Skills”
Assertion | The edubadge actually issued to one specific recipient. The Assertion therefore links a Badge Class to a person and contains information about, for example, the recipient, the date of issue and any supporting evidence. Within edubadges, this is unique and can be validated via an Assertion URL. | “Basic Python Skills”, awarded on 15 June 2026 to student Jan Jansen
 
You can therefore very simply view the relationship as:

Issuer

→ who issues the edubadge?

↓

Badge Class

→ what achievement/qualification is described?

↓

Assertion

→ to whom has this edubadge actually been awarded?    


Or, to put it in technical terms:

    Issuer = issuer
    Badge Class = definition/template of the badge
    Assertion = individual award of that badge

An important distinction is therefore that 100 students who earn the same edubadge do not result in 100 Badge Classes. For example, there is one Badge Class called ‘Basic Python Skills’ and 100 Assertions of that Badge Class are issued, one per recipient. This is directly in line with the Open Badges definition, under which multiple Assertions can belong to the same Badge Class.

# Open Badges Metadata Extensions

Extensions are a key part of how SURF has adapted the generic Open Badges standard to the Dutch and European educational context.
How do extensions work in Open Badges?

The Open Badges standard defines a fixed set of metadata for objects such as Issuer, BadgeClass and Assertion. Examples include name, description, criteria, issuer, recipient and issuedOn.

At the same time, Open Badges provides a mechanism for adding additional metadata without altering the core standard. Such an addition is called an ‘Extension’. An organisation can, for example, state:

> Open Badges does not, by default, include a field for ECTS, but we do need this for European higher education. That is why we are adding an ECTSExtension.

In the Open Badges OB2.x standard, such an extension is technically described using, amongst other things, a JSON-LD context and a JSON Schema. This defines what the additional concept means, what it is called, what data type it has and how it can be validated. 
See also: [3) Technical implementation of the Edubadges metadata model](https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/347308166/3+Technical+implementation+of+the+Edubadges+metadata+model)

Conceptually, a BadgeClass could then contain, for example:

```
{
  "name": "Introduction to Economics",
  "description": "...",

  "extensions:ECTSExtension": {
    "type": [
      "Extension",
      "extensions:ECTSExtension"
    ],
    "ECTS": 5
  }
}
```

A system that recognises the Edubadges extension understands that ECTS = 5. The advantage of the extension mechanism is that the basis of the object remains simply Open Badges.

# The additional Edubadges extensions

SURF has designed the Edubadges metadata model as a superset of Open Badges 2.1. In the original version, these 10 extensions were added.

**Object** | **Extension** | **Description**
-- | -- | --
Issuer | InstitutionNameExtension | Name of the educational institution to which the issuer belongs
.  | InstitutionIdentifierExtension | Unique identifier of the institution; for Edubadges, this is the BRIN number
.  | GradingTableExtension | URL to the institution’s grading table
BadgeClass | LanguageExtension | Language in which the course is taught
.  | ECTSExtension | Volume in ECTS credits
.  | StudyLoadExtension | Study load in hours (SBU)
.  | TimeInvestmentExtension | Time investment required in hours
.  | EQFExtension | Level according to the European Qualifications Framework
.  | LearningOutcomeExtension | Description of the learning outcomes achieved
.  | EducationProgramIdentifierExtension | Identification of the educational programme

These extensions were added primarily because Open Badges is, by its very nature, a generic standard and did not originally include key concepts from the European educational context. In particular, ECTS, EQF, learning outcomes and the identification of educational institutions are essential for Edubadges. This relates to alignment with European educational agreements, including the Bologna Process.

### Later: extensions for Microcredentials

SURF subsequently expanded this model further to better align with the EU Council Recommendation on Microcredentials. These seven additional metadata elements were added later:

**Object** | **New Extension** | **Description**
-- | -- | --
Issuer | InstitutionCountryExtension | Country/region of the issuing institution
BadgeClass | ParticipationFormExtension | Form of participation: online, on-site, blended, etc.
. | AssessmentTypeExtension | Type of assessment
. | SupervisionTypeExtension | Supervision and identity verification during assessment
. | QualityAssuranceExtension | Quality assurance applied
. | IntegrationOptionsExtension | Whether the microcredential is standalone or stackable
Assertion | GradeAchievedExtension | Result/mark achieved for this specific award

This also clearly illustrates the level at which an extension belongs. ECTS belongs to the BadgeClass, as all recipients of that edubadge have completed the same programme, for example worth 5 ECTS. GradeAchieved, on the other hand, belongs to the Assertion, as Rob may have achieved an 8 for the same BadgeClass whilst another recipient achieved a 7.

## Why this is important for Edubadges

You can therefore view the Edubadges metadata model, in simplified terms, as:

> Open Badges 2.1
> + SURF educational metadata
> + European microcredential metadata
> = Edubadges metadata model

This means that an edubadge remains based on Open Badges, but SURF can record much richer educational information than the basic standard prescribes.


# Explanation of the additional metadata fields with examples

### Metadata extensions for the Issuer

**1) InstitutionCountryExtension** – Country/Region of the issuer

> Under the EU proposal, every Microcredential must contain a country code for the issuer. This is described as “Country(ies)/Region(s) of the > issuer” and is a mandatory field, but is not otherwise specified or explained. 
> It is proposed to use the two-letter country code in accordance with ISO 3166-1 for this purpose.
>> Example: NL

**2) InstitutionNameExtension** – Name of the educational institution to which the issuer belongs

> As we do not regard an issuer as a separate entity but place it under an educational institution, we also require metadata elements to identify these institutions. 
> The InstitutionNameExtension metadata field is used to record the institution’s name. 
>> Example: Erasmus University Rotterdam

**3) InstitutionIdentifierExtension** – Unique identifier for the institution; in Edubadges, this is the BRIN number

> A unique ID that identifies the institution.
> In Edubadges, we use the BRIN number for this purpose. 
> The Basic Register of Institutions (BRIN) is a register maintained by the Dutch Ministry of Education, Culture and Science (OCW) / DUO, which lists all schools and related institutions.
>> Example of the institution code for Rotterdam University of Applied Sciences (BRIN): 22OJ

**4) GradingTableExtension** – URL to the institution’s grading table

> Link (URL) to the institution’s grading table.
> Grading tables: higher education institutions explain the national grading system to ensure greater transparency and understanding. The explanation consists of grading tables that provide insight into different grading cultures across cohorts, programmes and faculties within an institution, as well as grading cultures between institutions and countries.
> See also: https://www.nuffic.nl/bologna-expertgroep
>> Example: https://www.eur.nl/onderwijs/praktische-zaken/afstuderen/ects-grading-table

### Metadata extensions for the ‘badge’ class 

**5) LanguageExtension** – Language in which the course is delivered

> This metadata field specifies the language in which the course is delivered.
> The notation follows the ISO 3166-1 standard
>> Example: Language: "nl_NL"

**6) ECTSExtension** – Volume in ECTS/study points

> ECTS stands for ‘European Credit Transfer and Accumulation System’. In the Netherlands, ECTS are expressed in study points. Study points indicate how much time you spend on a module or programme. 1 ECTS represents 28 hours of study.
> The concept of ECTS stems from an agreement reached by European ministers of education who wished to make higher education systems across different countries more comparable. In this way, they promote student mobility. These agreements, dating from 1998, are known as the Bologna Process.
> Minimum value: 0.5 ECTS. Maximum value: 240 ECTS
>> Example: 2.5 ECTS

**7) StudyLoadExtension** – Study load in hours (SBU)

> Study load hours (SBU) indicate the total time an average student needs to complete a particular degree programme or course. This is the official benchmark within Dutch secondary vocational education (MBO) and higher education (HBO and universities).
>> Example: Study load hours 24

**8) TimeInvestmentExtension** – Required time investment in hours

> Time investment in hours. Whilst the ECTSExtension and StudyLoadExtension are used for Edubadges issued as part of a formal curriculum, this TimeInvestmentExtension metadata extension can be added to badge classes for extracurricular education to indicate the number of hours the learner must invest in order to obtain this Edubadge.
>> Example: TimeInvestment 36

**9) EQFExtension** – Scope in ECTS/credit points

> EQF stands for European Qualifications Framework. This provides information on the level of the course or programme according to the International Standard Classification of Education (ISCED).
> In the Netherlands, this is expressed in NLQF.
> See also: https://nlqf.nl/nlqf-kennisbank/
> An EQF/NLQF consists of a (whole) number between 1 and 8
>> Example: NLQF 7 

**10) LearningOutcomeExtension** – Description of the learning outcomes achieved

> Describes the learning outcome. The learning outcomes describe what a student knows, understands and is able to apply after completing a period of study.
> They are listed in the course catalogue and on the diploma supplement.
>> Example: Upon completion of the course, the student must be able to explain the accounting concepts of revenue and transaction accounting.

**11) EducationProgramIdentifierExtension** – Identification of the study programme

> An identification code that identifies the study programme: programme code.
> In the Netherlands, this is the ISAT code for a degree programme.
> The Central Register of Higher Education Programmes (CROHO) contains information on past, present and future degree programmes.
> See: the DUO RIO register or the SBB CREBO lists
>> Example: Erasmus University Rotterdam
>> Field of study: Cultural Studies
>> ISAT/CROHO code: 56823

**12) ParticipationFormExtension** – Form of participation: online, on-site, blended, etc.

> The form of participation in the course module for which the Edubadge was issued.
> Options are: Blended, Online, On-site or Work Experience.
> There may be multiple options.
>> Example: Online, On-site

**13) AssessmentTypeExtension** – Type of assessment/evaluation

> Indicates the type of assessment or examination that took place before the Edubadge was awarded.
> Options are: Professional project, Behavioural assessment, Personalised assessment, Development report/reflection report, Portfolio/portfolio assessment, Presentation/oral examination, Report/paper, Written examination.
> Multiple options may be selected.
>> Example: Report/paper, Examination

**14) SupervisionTypeExtension** – Supervision and identity verification during assessment

> Indicates whether supervision was in place during the assessment and whether the learner’s identity was verified.
>> Example: Supervision during the assessment?: Yes. Learner’s identity verified?: Yes

**15) QualityAssuranceExtension** – Quality assurance applied

> Indicates the quality framework underpinning the issuance of the Edubadge/Microcredential. 
> To ensure the quality of microcredentials, vocational education (MBO), higher professional education (HBO) and university education (WO) have committed, via their sector associations, to shared quality frameworks. Microcredentials issued within this framework are therefore nationally recognisable to institutions and employers, and mutually recognised between institutions. See: https://npuls.nl/doorbouwen-aan-microcredentials
>> Example: Quality framework for higher vocational education (HBO) and university (WO) microcredentials

**16) IntegrationOptionsExtension** – Whether the microcredential is standalone or stackable

> The IntegrationOptionsExtension specifies, for a BadgeClass, whether the relevant Edubadge/microcredential can be combined or stacked with other Edubadges/microcredentials.
> There are essentially two possibilities:

>>     Standalone / independent microcredential — the microcredential stands on its own and does not need to be part of a larger learning or credential pathway.
>>     Integrated / stackable towards another credential — the microcredential can be stacked or combined and contribute towards another or larger credential.

### Metadata extensions for the assertion

**17) GradeAchievedExtension** – Result or mark achieved for this specific award

> The GradeAchievedExtension indicates the result or mark that an individual recipient has achieved for the relevant edubadge/microcredential.
> The main difference compared to many other edubadge extensions is that GradeAchievedExtension belongs to the Assertion, and not to the BadgeClass.
>> Example: Assertion for student A: GradeAchieved = 8.5

