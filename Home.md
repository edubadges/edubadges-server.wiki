# Edubadges and eduCredentials: metadata model and APIs

This wiki documents the **Edubadges Metadata Model** and the **APIs** of [Edubadges](https://www.surf.nl/en/services/flexible-education/edubadges), SURF's service for issuing digital credentials (edubadges) in Dutch vocational and higher education (MBO, HBO and WO).

> **Edubadges becomes eduCredentials.** eduCredentials is the next version of Edubadges. It starts with Open Badges 3.0 and the same 17 metadata extensions. Support for the wallet ecosystem comes next, followed by the European Learning Model (ELM). Support for the Comprehensive Learner Record (CLR) will be investigated after that. Learners keep the edubadges they already have and can convert them to eduCredentials themselves. See the [Roadmap](Roadmap-and-Maintenance#roadmap).

| | Edubadges | eduCredentials |
|---|---|---|
| Status | Current service | Next version, in development |
| Standard | Open Badges 2.1 | Open Badges 3.0; ELM later |
| Issued credential | Edubadge | eduCredential |
| Metadata model | v1 and v2 | v3 (draft) |
| Specification | Pages 1 to 4 | [OB3 page](eduCredentials-Metadata-Model-OB3) |

In this wiki, **Edubadges** means the current service and its OB 2.1 model. **eduCredentials** means the next version. The name is also used for what is issued: the current service issues *edubadges*, the next version issues *eduCredentials*. See [Terminology](Terminology) for the difference with terms such as Open Badge, digital credential and microcredential.

The wiki is written for:

- people at institutions who design badges or microcredentials;
- developers who build systems that issue, store or verify edubadges or eduCredentials;
- standards specialists who map the metadata model to other models.

Edubadges is based on the international **Open Badges 2.1** standard of 1EdTech, which has three building blocks:

- **Issuer**: who awards the badge.
- **BadgeClass**: what the badge stands for.
- **Assertion**: the badge awarded to one person.

Open Badges is a generic, global standard and leaves out the concepts European education uses to make learning comparable, such as ECTS, EQF level and learning outcomes. Edubadges adds those through **17 metadata extensions**. Ten were part of the original model. Seven were added later to meet the EU Council Recommendation on micro-credentials (2022), for example form of participation, assessment type, supervision, quality assurance and stackability. The result is a superset of Open Badges: an edubadge is still a valid Open Badge, but it says much more about the education behind it.

The model is maintained by SURF together with a Metadata Steering Group with members from MBO, HBO and WO. eduCredentials uses the same 17 elements and expresses them in **Open Badges 3.0**, which is built on W3C Verifiable Credentials.

**Current version:** metadata model **v2** (Open Badges 2.1), used by Edubadges. **In preparation:** **v3** (Open Badges 3.0), for eduCredentials. See [Versions and Changelog](https://github.com/edubadges/edubadges-server/wiki/Versions-and-Changelog) for status and history.

## Pages

Page | What you will find | Read it if you…
-- | -- | --
[Terminology](https://github.com/edubadges/edubadges-server/wiki/Terminology) | The difference between a digital badge, Open Badge, credential, digital credential, microcredential, macrocredential, edubadge and eduCredential, with examples. | are new to the subject or write about it
[1 – Metadata Model Edubadges](https://github.com/edubadges/edubadges-server/wiki/1-%E2%80%90-Metadata-Model-Edubadges) | Background: purpose of the model, relation to Open Badges, HORA/MORA and HOVI, use in Dutch education, current developments (OB3, microcredentials, DC4EU, eduWallet, eduCredentials) and the Metadata Steering Group. | want to understand why the model exists and where it is heading
[2 – Specification Metadata Model Edubadges](https://github.com/edubadges/edubadges-server/wiki/2-%E2%80%90-Specification-Metadata-Model-Edubadges) | The Issuer → BadgeClass → Assertion model, how Open Badges extensions work, and each of the 17 extensions explained with examples. | design badges or need to know what each field means
[3 – Technical description of the Edubadges Metadata Model](https://github.com/edubadges/edubadges-server/wiki/3-%E2%80%90-Technical-description-of-the-Edubadges-Metadata-Model) | For each extension, the JSON-LD context, the JSON Schema and an example (version 2), plus conventions and how to migrate v1 data. | implement or validate the extensions in software
[4 – Required and Optional Metadata Elements](https://github.com/edubadges/edubadges-server/wiki/4-%E2%80%90-Required-and-Optional-Metadata-Elements) | Which metadata elements of a BadgeClass are required, optional or not applicable for each badge class type (microcredential, regular, extracurricular) and sector (MBO, HO), with the validation rules and defaults for study load (ECTS, SBU, time investment), the award settings, and the mapping to the v2 properties. | create badge classes or build a system that must deliver complete, valid edubadges
[eduCredentials Metadata Model OB3](https://github.com/edubadges/edubadges-server/wiki/eduCredentials-Metadata-Model-OB3) | The draft model for eduCredentials. How the 17 extensions map onto Open Badges 3.0: native OB3 fields where they exist, one eduCredentials extension for the rest, with the context, the schema and a complete example credential. | work on the move to Open Badges 3.0 / Verifiable Credentials
[eduCredentials Metadata Model ELM](https://github.com/edubadges/edubadges-server/wiki/eduCredentials-Metadata-Model-ELM) | Draft for a later step. How the 17 extensions map onto the European Learning Model: ELM locations, value lists, gaps and a complete example credential. | work on European Digital Credentials or Europass
| [Relationship to Open Badges 3, ELM, CLR and Wallets](https://github.com/edubadges/edubadges-server/wiki/Relationship-to-OB3-ELM-CLR-and-Wallets)| How the metadata model relates to Open Badges 3.0, ELM, CLR and wallets, and in which order eduCredentials will support them. | want to know how the Edubadges Metadatamodel relates to Open Badges 3, ELM, CLR, and wallets.
| [Versions and Changelog](https://github.com/edubadges/edubadges-server/wiki/Versions-and-Changelog) | Which version of the metadata model is current, which are still supported, the versioning and deprecation rules, and a changelog. | need to know which version to implement or whether existing badges stay valid |
| [Roadmap and Maintenance](https://github.com/edubadges/edubadges-server/wiki/Roadmap-and-Maintenance) | Who maintains the model, how changes are decided by the Metadata Steering Group, and what is planned for eduCredentials (OB3, wallets, ELM, CLR). | want to know where the model is heading or how decisions are made |
| [Contributing](https://github.com/edubadges/edubadges-server/wiki/Contributing) | How to contribute code, report errors or security issues, and propose changes to the metadata model. | want to contribute or propose a change |
[API](https://github.com/edubadges/edubadges-server/wiki/API) | The external API of the current Edubadges service, which student information systems (SIS) use to award edubadges directly, secured with OpenID Connect. | connect an institution's system to Edubadges
[Mobile API](https://github.com/edubadges/edubadges-server/wiki/Mobile-API) | Authentication and use of the API for the Edubadges mobile app (authorization code flow, SURFconext configuration). | build or configure the mobile app

**Suggested reading order:** start with page 1 for context, then page 2 for the meaning of the metadata. Page 4 shows which elements are required for each type of badge class. Use page 3 or the OB3 page for implementation. The two API pages are independent of the metadata pages.

## Licence

The metadata model is published by SURF under open licences, so that anyone can use it freely. There are two licences, depending on the type of material:

| Material | Licence |
|---|---|
| Documentation: the text, tables and diagrams on these wiki pages | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Machine-readable files: JSON-LD contexts, JSON Schemas and example credentials, also when they are shown on a wiki page | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

**Documentation (CC BY-SA 4.0).** You may use, share and adapt the documentation, also commercially, under these conditions:

- **Attribution.** Name SURF as the source, link to the licence and state whether you made changes.
- **ShareAlike.** If you publish an adapted version, use the same or a compatible licence.

Suggested attribution:

> Edubadges and eduCredentials Metadata Model, SURF, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Source: https://github.com/edubadges/edubadges-server/wiki

**Machine-readable files (CC0 1.0).** SURF waives its rights to these files as far as the law allows. You may copy them into your own software and change them without conditions, so they can be used under any software licence. A reference to the source is appreciated but not required.

These licences do not cover:

- the **software**: Edubadges server has its own licence, [AGPL-3.0](https://github.com/edubadges/edubadges-server/blob/develop/LICENSE);
- **names and logos**, such as those of SURF, Edubadges and eduCredentials;
- **standards and documents of others** that this wiki refers to, such as Open Badges and ELM. Their own terms apply.
