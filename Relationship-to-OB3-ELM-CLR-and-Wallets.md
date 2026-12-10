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
| **ELM / EDC** | European data model for learning, and the sealed credential based on it | Same content in a richer structure | eduCredentials, step 3: [draft mapping](eduCredentials-Metadata-Model-ELM) |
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

### How well do the 17 extensions fit?

The full mapping, value lists and an example credential are on [eduCredentials Metadata Model ELM](eduCredentials-Metadata-Model-ELM). In short:

- **Fits directly:** institution name and identifiers, grading table, ECTS and learning outcomes.
- **Needs conversion or a choice:** for example language, EQF level, programme code, participation form, assessment type, supervision and grade.
- **No full equivalent:** whether a microcredential is standalone or stackable.

An EDC also needs information that the metadata model does not contain, such as the learner's name and an electronic seal.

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

1. **Programme code in OB3.** v2 says the CROHO or CREBO code identifies the programme the badge *belongs to*. The OB3 profile puts it in `achievement.otherIdentifier`, which identifies the achievement itself. Should this move, for example to an `alignment`?
2. **Learner identity.** Which personal data may be included in an ELM or wallet credential, and from which source?

Questions about ELM are on [eduCredentials Metadata Model ELM](eduCredentials-Metadata-Model-ELM#open-questions-for-the-metadata-steering-group).

## Sources

- Edubadges and eduCredentials: [technical description v2](3-‐-Technical-description-of-the-Edubadges-Metadata-Model), [OB3 profile](eduCredentials-Metadata-Model-OB3), [roadmap](Roadmap-and-Maintenance)
- 1EdTech: [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/), [CLR 2.0](https://www.imsglobal.org/spec/clr/v2p0/)
- European Commission: [ELM Browser](https://europa.eu/europass/elm-browser/index.html), [ELM v3 shapes and samples (archived)](https://github.com/european-commission-empl/European-Learning-Model), [Europass mapping for micro-credentials](https://europass.europa.eu/system/files/2026-05/MC-Mapping.pdf), [how to issue EDCs](https://europass.europa.eu/en/how-issue-european-digital-credentials-learning)
- EUDI Wallet: [Architecture and Reference Framework](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework) (section 5.4; requirements ARB_01 and ARB_01a), [rulebook catalogue](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog)
