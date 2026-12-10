# Versions and Changelog of the Metadata Model

This page covers the metadata model of Edubadges (v1 and v2) and of its next version, eduCredentials (v3). It states which version is current, which versions are still supported, how versions are numbered and what changed between them.

## Current status

| Version | Service | Based on | Status | Use for new credentials? | Verifiable? | Specification |
|---|---|---|---|---|---|---|
| **v1** | Edubadges | Open Badges 2.1 | Frozen | No | Yes |  |
| **v2** | Edubadges | Open Badges 2.1 | **Current** | **Yes** | Yes | [3 – Technical description](3-‐-Technical-description-of-the-Edubadges-Metadata-Model) |
| **v3** (OB3 profile) | eduCredentials | Open Badges 3.0 / VC 2.0 | Draft | Not yet | — | [eduCredentials Metadata Model OB3](eduCredentials-Metadata-Model-OB3) |

ELM and CLR are not versions of the metadata model. They are other ways to express or bundle the same content. See [Relationship to OB3, ELM, CLR and Wallets](Relationship-to-OB3-ELM-CLR-and-Wallets).

> **Edubadges server support.** v2 metadata is issued by Edubadges server from release [7.0.0] - 2024-08-14. Before that release the server issues v1. Check the server [CHANGELOG](https://github.com/edubadges/edubadges-server/blob/develop/CHANGELOG.md) for the exact version.

## How versions work

The model has two levels of versioning:

- **Model version** (v1, v2, …): the complete set of 17 extensions as published together. Pages 2 and 3 of this wiki always describe the current model version.
- **Extension version**: each extension has its own context and schema at an immutable URL:
  `https://api.edubadges.nl/extensions/<Name>Extension/v<N>/context.json` and `…/v<N>/schema.json`.
  The OB3 profile has one context and one schema: `https://api.educredentials.nl/extensions/ob3/v<N>/context.json` and `…/v<N>/schema.json`. This number is separate from the model version: model v3 starts with extension v1.
  A credential always records the exact URL it was issued with, so it can be validated against that version forever.

### Rules

1. **Published files never change.** A context or schema at a versioned URL is not edited after publication, not even for a typo. Any change produces a new version.
2. **What counts as a new version:** any change to field names, datatypes, cardinality, required fields, allowed values, validation patterns or IRIs. Each of these can break either issuers or verifiers, so a new version number is used for all of them; there are no minor versions of a context or schema.
3. **What does not:** clarifications in the wiki text, new examples and fixed links. These are listed in the changelog below as *editorial*.
4. **Model versions move together.** When one extension gets a new version, the model version is raised and all extensions are republished under the new version number, so implementers only ever deal with one consistent set. Unchanged extensions keep identical content.
5. **Old versions stay online.** Contexts and schemas of every published version remain resolvable for as long as badges using them may exist.

## Deprecation policy

- A new model version is announced at least 6 months before the previous version stops being used for new edubadges.
- During that period both versions are accepted for issuing by the service concerned; after it, only the new one.
- The move from v2 to v3 is also a move from Edubadges to eduCredentials. How the 6-month rule applies to this move is [TBD].
- Edubadges already issued are **never** reissued or invalidated because of a model version change. Learners can choose to convert an edubadge to an eduCredential. See [Existing edubadges](Roadmap-and-Maintenance#existing-edubadges).
- Migration guidance is published with each new version (see [Migrating v1 data to v2](3-‐-Technical-description-of-the-Edubadges-Metadata-Model#migrating-v1-data-to-v2)).

## Changelog

Format: newest first. Types: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**, **Editorial**.

### v3 - Unreleased (eduCredentials)
- **Added:** profile for Open Badges 3.0: native fields for 9 of the 17 extensions and one extension for the other 8 (*draft*). New type `EducredentialsAchievement`; context and schema under `https://api.educredentials.nl/extensions/ob3/`. See [eduCredentials Metadata Model OB3](eduCredentials-Metadata-Model-OB3).
- **Changed:** the model is called *eduCredentials Metadata Model* from v3. The names of v1 and v2 do not change.

### v2
- **Changed:** property names to camelCase, types and values to PascalCase.
- **Changed:** field and enumeration IRIs moved to the Edubadges namespace `https://w3id.org/edubadges/terms#` (`eb`).
- **Changed:** versioned, immutable URLs (`…/v2/context.json`, `…/v2/schema.json`).
- **Changed:** JSON Schema draft-07 for compatibility with Open Badges validators.
- **Fixed:** `xsd:decimal` coercion removed from non-integer numbers.
- **Changed:** multilingual text (institution name, learning outcomes, quality framework) as JSON-LD language maps.
- **Changed:** scheme-qualified identifiers (BRIN, SCHAC, ROR, ErasmusCode, PIC; CROHO, CREBO).
- **Added:** multiple countries and languages; `stacksInto`; `gradingSchemeUrl`; multiple quality frameworks; GradingTableExtension allowed on BadgeClass.
- **Changed:** `SupervisedWithIdentityVerification` split into Online and Onsite variants.
- Full field-by-field list: [What changed in v2](3-‐-Technical-description-of-the-Edubadges-Metadata-Model#what-changed-in-v2).

### v1.1
- **Added:** seven extensions for the EU Council Recommendation on micro-credentials (2022): ParticipationForm, AssessmentType, SupervisionType, QualityAssurance, IntegrationOptions.

### v1.0
- **Added:** the original ten extensions.

> If v1 and its later additions were never formally split into v1.0 and v1.1, list them under v1 and state the dates on which extensions were added.
