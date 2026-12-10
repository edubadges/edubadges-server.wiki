# Roadmap and Maintenance of the Metadata Model

This page explains who maintains the metadata model of Edubadges and its next version, eduCredentials, how changes are decided and what is planned.

## Ownership and roles

| Role | Who | Responsibility |
|---|---|---|
| **Owner** | SURF, Edubadges team | Publishes the specification, contexts and schemas; keeps them online; implements the model in Edubadges and eduCredentials; chairs the steering group. |
| **Decision body** | [Metadata Steering Group = Change Advisory Board (CAB)](1-‐-Metadata-Model-Edubadges#metadata-steering-group) — representatives of MBO, HBO, WO, the HO and MBO microcredentials pilots, and SURF | Approves, rejects or defers proposed changes to the model and to related functionality. |
| **Contributors** | Anyone: institutions, suppliers, standards specialists | Propose changes, review drafts, report errors. See [Contributing](Contributing). |
| **Contact** | support@edubadges.nl | First point of contact for questions about the model. |

## Change process

```
Proposal ──► Triage ──► Change Advisory Board  ──► Draft spec ──► Review ──► Publish ──► Implement
 (issue)     (SURF)       (decision)      (wiki + JSON)   (public)  (new version) (server)
```

1. **Proposal.** Someone opens an issue with label `metadata-change` (template in [Contributing](Contributing#proposing-a-change-to-the-metadata-model)).
2. **Triage** (SURF, within 4 weeks). SURF checks completeness, alignment with OB3/ELM/EU microcredential elements, and impact. Editorial issues are fixed directly.
3. **Change Advisory Board decision.** Proposals are discussed at the next meeting. Outcome: *accepted*, *rejected* (with reasons), or *deferred*. The decision is recorded in the issue.
4. **Draft specification.** SURF drafts the change for pages 2 and 3 and the context, schema and example files, in a pull request or a draft wiki page.
5. **Public review.** The draft is open for comments for at least 4 weeks.
6. **Publish.** The change is published as a new model version following [Versions and Changelog](Versions-and-Changelog), with migration guidance.
7. **Implement.** The service concerned supports the new version in a release that is linked from the changelog: Edubadges for v2, eduCredentials for v3 and later.

**Meetings.** The Metadata Steering Group meets quarterly. Decisions are summarised on this page under *Decision log*.

## Roadmap

Items below are plans, not commitments. Dates are indicative and are reviewed by the Metadata Steering Group.

The next version of Edubadges is called **eduCredentials**. New standards are added in eduCredentials, not in Edubadges.

| Step | What | Status |
|---|---|---|
| 1 | Open Badges 3.0 with the 17 metadata extensions | In preparation |
| 2 | Wallet ecosystem | Planned |
| 3 | European Learning Model (ELM) | Planned |
| 4 | Comprehensive Learner Record (CLR) | To be investigated |

### Step 1: Open Badges 3.0

- Finalise the [OB3 profile](eduCredentials-Metadata-Model-OB3) (metadata model v3): native Open Badges 3.0 fields where they exist, plus one eduCredentials extension for the rest.
- Publish the context and schema under `https://api.educredentials.nl/extensions/ob3/`.
- Issue all new credentials in Open Badges 3.0. They are called eduCredentials.
- Move existing edubadges to the new platform. See [Existing edubadges](#existing-edubadges).

### Step 2: Wallet ecosystem

- Let learners put their eduCredentials in a wallet. Input comes from the Npuls eduWallet project, the DC4EU outcomes and the requirements of the EUDI Wallet.
- This needs an issuance profile (holder, status, signature and delivery) next to the metadata model. See [Wallets](Relationship-to-OB3-ELM-CLR-and-Wallets#wallets).

### Step 3: ELM

- Finalise the [proposed mapping](Relationship-to-OB3-ELM-CLR-and-Wallets#elm-and-european-digital-credentials) of the 17 extensions, so that the same content can also be issued as a European Digital Credential.

### Step 4: CLR

- Investigate whether and how eduCredentials can support the Comprehensive Learner Record, for example to combine several credentials in one signed overview. No decision has been made.

### Ongoing

- Further alignment with sector agreements on microcredential quality and recognition (Npuls microcredentials programme).
- Review of the OB2-based model once Edubadges no longer issues OB2 credentials.

## Existing edubadges

Edubadges that have already been issued are not lost when institutions move to eduCredentials.

1. **Migration.** Existing edubadges move along to the eduCredentials platform. Learners see them in their backpack. They are still edubadges, in Open Badges 2.1.
2. **Conversion.** Learners can convert an edubadge to an eduCredential themselves. The result is in Open Badges 3.0.
3. **Wallet.** Once wallets are supported (step 2), learners can put the converted eduCredential in a wallet. An edubadge that has not been converted cannot be put in a wallet.

How conversion works in detail is [TBD]: who signs the new credential, how the original award date is shown, what happens to the original edubadge, and how v1 and v2 metadata that does not fit the OB3 profile is handled.

## Names and identifiers

| Item | Name |
|---|---|
| Current service, with model v1 and v2 | Edubadges |
| Next version, with model v3 and later | eduCredentials |
| Credentials already issued by Edubadges | Edubadges, until the learner converts them |
| New and converted credentials | eduCredentials (one: an eduCredential) |
| Published contexts, schemas and URLs of v1 and v2 | Unchanged |
| Extra type on the Achievement in the OB3 profile | `EducredentialsAchievement` |
| URLs of the OB3 profile and of eduCredentials | `https://api.educredentials.nl/…` |
| Namespace of the metadata terms | `https://w3id.org/edubadges/terms#` (unchanged, so that v2 and v3 data share the same terms) |

## Lifecycle and maintenance commitments

- **Edubadges and OB2.** Edubadges keeps issuing Open Badges 2.1 with the v2 metadata model until eduCredentials is in production and the transition milestone has been reached [TBD: date]. After that the OB2 model is frozen: no new versions, but contexts and schemas stay online.
- **Edubadges already issued.** They stay valid as Open Badges 2.1. Learners can convert them to eduCredentials. See [Existing edubadges](#existing-edubadges).
- **Availability of contexts and schemas.** All published versions under `https://api.edubadges.nl/extensions/` and `https://api.educredentials.nl/extensions/`, and the namespace `https://w3id.org/edubadges/terms#` remain resolvable for at least the validity period of issued badges. If the host changes, the URLs are redirected.
- **Namespace.** The `w3id.org/edubadges` redirect is maintained by SURF via the [w3id.org repository](https://github.com/perma-id/w3id.org). [TBD: todo]
- **Errors** in published versions are recorded as known issues on [Versions and Changelog](Versions-and-Changelog) and fixed in the next version, because published files are immutable.

## Decision log

| Date | Issue | Decision |
|---|---|---|
| [TBD] | [TBD] | v2 of the metadata model approved |
| | | |
