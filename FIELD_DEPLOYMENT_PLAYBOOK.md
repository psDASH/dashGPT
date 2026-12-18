# Field deployment playbook

A reusable workflow for taking a customer problem from discovery through a validated deployment. This file is a generic template; tailor it with the customer and delivery team before use.

## 1. Discover the outcome

Start with the user's workflow and business result. Capture what happens today, where the friction is, who is affected, and how the customer will recognize improvement. Separate confirmed facts from assumptions and unresolved questions.

**Discovery brief**

- Customer outcome:
- Users and workflow:
- Current pain point and baseline:
- Success measure and how it will be observed:
- Constraints (systems, data, security, compliance, timeline):
- Stakeholders and decision owners:
- Confirmed facts:
- Assumptions to validate:
- Questions for the next customer session:

**Ask DashGPT:** “Using the discovery notes, summarize the desired outcome, user workflow, constraints, success measures, confirmed facts, assumptions, and open questions. Cite the source for each fact and do not fill gaps with guesses.”

## 2. Map the environment and integration

Use approved architecture diagrams, API references, runbooks, and data dictionaries. Map system boundaries and ownership before proposing changes.

| Area | Record |
| --- | --- |
| Systems and owners | Source, target, system of record, support contact |
| Interfaces | API, event, file, database, protocol, version |
| Data | Fields, direction, classification, volume, quality rules |
| Access | Identity, authentication, authorization, network path |
| Operations | Availability, retries, timeouts, monitoring, support |
| Dependencies | Environments, certificates, vendors, upstream/downstream teams |
| Unknowns | Missing details and the person who can confirm them |

**Ask DashGPT:** “Build an integration map from these documents. For each flow, list source, destination, interface, data exchanged, owner, failure behavior, and evidence. Mark undocumented items as unknown.”

## 3. Define quality and acceptance

Translate the customer outcome into testable acceptance criteria. Include success and failure paths, data validation, access control, accessibility where relevant, and operational behavior. Connect each criterion to evidence the customer can review.

| ID | Scenario | Expected result | Evidence | Owner / status |
| --- | --- | --- | --- | --- |
| AC-01 | Primary user workflow |  |  |  |
| AC-02 | Invalid or incomplete input |  |  |  |
| AC-03 | Integration timeout or dependency failure |  |  |  |
| AC-04 | Data integrity and reconciliation |  |  |  |
| AC-05 | Access, privacy, and audit expectations |  |  |  |

**Ask DashGPT:** “Draft acceptance criteria and API, database, and negative test scenarios from the requirements. For each item, include a source, expected result, and evidence needed for sign-off. Flag any requirement that is not testable as written.”

## 4. Prepare data and migration validation

Agree on data ownership, allowed test data, masking or synthetic-data rules, migration scope, reconciliation logic, and retention before moving or generating data. Use non-production data unless customer policy explicitly permits otherwise.

- Source and target populations and time window:
- Transformation and mapping rules:
- Required totals, key fields, and referential checks:
- Exception handling and approved tolerances:
- Test data source, masking, access, and cleanup:
- Reconciliation evidence and sign-off owner:
- Cutover, freeze, and rollback dependencies:

**Ask DashGPT:** “Create a source-to-target reconciliation checklist using only documented rules. Group checks by totals, key fields, transformations, and exceptions. Cite each rule and list missing tolerances or owners as questions.”

## 5. Validate deployment readiness

Review the target environment with customer infrastructure, security, operations, and business owners. A checklist is complete only when someone has confirmed each item and the evidence is available.

- [ ] Target environment and approved network paths are ready.
- [ ] Service identities and least-privilege access are confirmed.
- [ ] Secrets and certificates use the approved customer process.
- [ ] Required integrations pass connectivity and contract checks.
- [ ] Monitoring, logs, alerts, and support ownership are agreed.
- [ ] Acceptance criteria have evidence and customer sign-off.
- [ ] Data backup, retention, and cleanup requirements are confirmed.
- [ ] Cutover sequence, communication, and decision owners are named.
- [ ] Rollback trigger, steps, and recovery verification are rehearsed.
- [ ] Known risks and customer actions are visible to stakeholders.

**Ask DashGPT:** “Turn the approved runbook into a readiness checklist. Include prerequisite, verification evidence, owner to assign, and source for each step. Identify missing rollback triggers and decisions; do not invent them.”

## 6. Close the loop after rollout

Track whether the solution achieved the agreed outcome. Capture user feedback, defects, operational friction, and changes needed in the product or reusable deployment approach.

**Outcome review**

- Agreed success measure and observed result:
- Evidence and observation window:
- User or operator feedback:
- Remaining risks or workarounds:
- Follow-up owner and checkpoint:
- Reusable product or playbook improvement:

**Ask DashGPT:** “Draft a customer-ready status summary using these notes. Separate verified outcomes, remaining risks, customer actions, and next steps. Do not invent metrics, owners, or dates.”

## Working with DashGPT

- Ingest only documents you are authorized to use, and apply the customer's security and data-handling requirements.
- Ask narrow questions tied to the current delivery decision.
- Verify generated answers against the cited passages and source owners.
- Keep assumptions, unresolved questions, and customer decisions visible.
- Treat generated plans and status updates as drafts; customer commitments belong to accountable people.

To use this playbook as query material, copy it into your local source_documents/ directory. Keep customer-specific notes and documents local; repository ignore rules exclude that directory from Git.
