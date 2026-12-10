# Terminology: badges and credentials

> **Status: proposal, for review by the Metadata Steering Group.**

Terms such as *digital badge*, *microcredential* and *edubadge* are often used as if they mean the same. They do not exclude each other either: one certificate can be a microcredential, an Open Badge and an edubadge at the same time. That is because the terms answer **three different questions**.

| Question | Terms |
|---|---|
| **What** is recognised, and how large is it? | Credential, microcredential, macrocredential |
| **In which form** is it recorded? | Digital credential, digital badge, Open Badge |
| **Which service** issued it? | Edubadges, eduCredentials |

To describe a certificate properly, answer all three. For example: *a microcredential (what), recorded as an Open Badge (form), issued by Edubadges (service)*.

## How the terms relate

An arrow means "is a kind of".

```mermaid
flowchart BT
    subgraph WHAT["What is recognised?"]
        MI["Microcredential"] --> C["Credential"]
        MA["Macrocredential"] --> C
    end
    subgraph FORM["In which form?"]
        OB["Open Badge"] --> DB["Digital badge"]
        OB --> DC["Digital credential"]
    end
    subgraph SERVICE["Which service?"]
        EB["Edubadges"]
        EC["eduCredentials"]
    end
    DC --> C
    EB -->|"Open Badges 2.1"| OB
    EC -->|"Open Badges 3.0"| OB
```

There is no arrow between *microcredential* and *Open Badge*. A microcredential can be issued as an Open Badge, but it can also have another form.

## Definitions

| Term | Meaning in this wiki | Not the same as |
|---|---|---|
| **Credential** | A statement by an issuer about a person, for example that the person has achieved something. It can be on paper or digital. The broadest term. | The achievement itself. The credential is the record of it. |
| **Digital credential** | A credential in digital form. Some can be verified automatically, such as an Open Badge. Others cannot, such as a plain PDF. | A *Verifiable Credential*: a digital credential with a cryptographic proof, according to the W3C standard. |
| **Digital badge** | A digital image that stands for an achievement, skill, role or participation. It does not have to contain data that can be verified. | An Open Badge. Every Open Badge is a digital badge, but not the other way round. |
| **Open Badge** | A digital badge that follows the Open Badges standard of 1EdTech. It contains data about the issuer, the criteria and the recipient, and it can be verified. | A quality mark. The standard describes the format, not the quality or size of the education. |
| **Microcredential** | The record of learning outcomes that a learner has achieved after a **small** volume of learning, assessed against transparent criteria. In the Netherlands it is also covered by a quality framework agreed by the sector. | A technical format, or any badge for a short course. |
| **Macrocredential** | Collective name for **large** credentials, such as a degree or diploma. Mainly used as the opposite of microcredential. | A legal term in Dutch education. Use *diploma* or *degree* where possible. |
| **Edubadge** | An Open Badge (2.1) issued with **Edubadges**, the current SURF service, with the [Edubadges metadata](2-‐-Specification-Metadata-Model-Edubadges). | A microcredential. Only some edubadges are microcredentials. |
| **eduCredential** | An Open Badge (3.0) issued with **eduCredentials**, the next version of Edubadges. It is also a W3C Verifiable Credential. | Credentials in education in general. The name refers to this service only. |

## What they have in common

- They all recognise something about a person, such as knowledge, a skill or participation.
- They all have an issuer. Their value depends on who that issuer is and how the quality is assured.
- None of the **form** terms says anything about quality or size. An Open Badge can stand for a one-hour workshop or for a degree.
- None of the **what** terms says anything about technology. A microcredential on paper is still a microcredential.

## Three kinds of edubadge

SURF distinguishes three variants. Only one of them is a microcredential.

| Variant | What it stands for |
|---|---|
| **Regular** | A unit of a recognised programme that leads to a diploma |
| **Microcredential** | A unit that is covered by a national or international quality framework, endorsed by the sector associations |
| **Extra-curricular** | Education outside the regular curriculum, without study points or formal recognition |

In Dutch publications a microcredential is often described as "a type of edubadge". That is how microcredentials are issued in practice. The European definition does not prescribe a form. This wiki follows the European definition and treats *microcredential* as a statement about the content, not about the technology.

## Examples

| Example | Credential | Digital credential | Digital badge | Open Badge | Micro | Macro | Service |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Diploma on paper | ● | | | | | ● | – |
| Master's degree as a European Digital Credential | ● | ● | | | | ● | – |
| Course certificate as a plain PDF | ● | ● | | | | | – |
| Picture of a badge in an app, for example "10 days in a row" | | | ● | | | | – |
| Extra-curricular edubadge for a workshop | ● | ● | ● | ● | | | Edubadges |
| Regular edubadge for a course in a programme | ● | ● | ● | ● | | | Edubadges |
| Microcredential issued as an edubadge | ● | ● | ● | ● | ● | | Edubadges |
| Microcredential issued as an eduCredential | ● | ● | ● | ● | ● | | eduCredentials |

## How to use the terms

- Use **edubadge** and **eduCredential** only for what these services issue. Use *digital credential* for the general concept.
- Use **microcredential** only if the quality framework applies. Otherwise write *edubadge* or *eduCredential*.
- Write **Open Badge** only if the standard is followed. Otherwise write *digital badge*.
- Write *microcredential* and *macrocredential* without a hyphen. The EU writes *micro-credential*; keep the hyphen in quotations and official titles.
- In metadata, do not rely on the name alone. The OB3 profile marks a microcredential with `achievementType`: `MicroCredential`.

## Open questions for the Metadata Steering Group

1. **Macrocredentials.** Is eduCredentials also meant for complete programmes, or only for smaller units? The Open Badges standard allows both.
2. **ELM.** When ELM is added, is a credential in ELM format also called an eduCredential? Then the definition "an Open Badge (3.0)" has to become "a credential issued with eduCredentials".
3. **Variants.** How are the *regular* and *extra-curricular* variants recorded in the OB3 profile? Only the microcredential has a matching standard value.

## Sources

- W3C, [Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) (credential, verifiable credential)
- 1EdTech, [Open Badges](https://www.1edtech.org/standards/open-badges) and [FAQ](https://www.1edtech.org/clr/faq) (Open Badge, digital badge)
- Council of the EU, [Recommendation on micro-credentials, 16 June 2022](https://data.consilium.europa.eu/doc/document/ST-9790-2022-INIT/en/pdf) (micro-credential)
- UNESCO-UNEVOC, [TVETipedia: macro-credential](https://connect.unevoc.unesco.org/home/TVETipedia+Glossary/lang=e/show=term/term=macro-credential)
- SURF, [Varianten edubadges](https://www.surf.nl/files/2024-04/varianten-edubadges.pdf) (edubadge and its three variants, in Dutch)
- Npuls, [Doorbouwen aan microcredentials](https://npuls.nl/doorbouwen-aan-microcredentials) (Dutch quality frameworks, in Dutch)
