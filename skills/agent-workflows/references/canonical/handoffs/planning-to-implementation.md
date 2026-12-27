# Planning → Implementation

## Governing sources

- [Architectural Reasoning (AR)](../GOVERNING-SOURCES.md#architectural-reasoning), §§4–13.
- [Operational Execution Contract (OEC)](../GOVERNING-SOURCES.md#operational-execution-contract), §§2, 4–17.
- [Shared Asset Provenance (SAP)](../GOVERNING-SOURCES.md#shared-asset-provenance), §§5–11, 15.1.

These references trace source-derived guidance and the origins of local mechanics;
they do not adopt standards for the consumer. Source-derived guidance applies only
where actually applicable governing authority gives it force, at its original
strength and scope. A project may explicitly incorporate a rule or adopt a source;
merely having a local authorizer does not adopt the linked standards. Selecting the workflow selects its documented local
mechanics, not organizational normative adoption or permission to act. Neither
category overrides governing requirements; proportionality cannot remove required
content or effect. The local instructions below support use without Standards
Templates adoption or access to the [README](../README.md#authority-and-source-status).

## Source-derived guidance

For actually governed OEC work, its actual scope (§2) controls: material operational
consequences require the §4–5 contract, including objective, scope, completion,
validation and materially necessary protections. Complexity alone does not trigger
it and simple consequential work cannot bypass it. OEC §16 permits only its bounded
emergency exception; this workflow grants no emergency authority.

OEC §5 recommends, where relevant, non-goals, acceptance criteria, material risks,
recovery expectations, prerequisites, evidence, sequencing, and dependencies on
other authorized actions. These remain recommendations except where a separate
requirement applies: §13 requires recovery expectations for material state that
is difficult to reverse, destructive, externally consequential, or operationally
risky. If no practical rollback exists, state that fact; compensating recovery or
containment is recommended. Concise expectations can suffice for simple rollback;
fictional rollback is not required. Proportionality cannot remove required content
or effect, and genuinely irrelevant concepts need no empty sections.

Use settled authority and responsibility boundaries to distinguish constraints
from implementation expectations (AR §§4–8). Govern shared-source identity and
required inputs under SAP §§5–8, 15.1. Stop affected execution before material
scope expansion or reliance on a superseded model (OEC §8).

For a materially architectural result, the responsible Planning or architectural
authority must reassess a target called into question by changed assumptions or
evidence against current requirements (AR §9). Implementation stops affected execution
relying on a superseded model and returns to that authority for contract re-evaluation
before resuming (OEC §8). Identify material assumptions and examine known contrary
evidence, credible competing explanations and foreseeable failures; before treating
the conclusion as settled, limitations must qualify the conclusion or leave an
acceptable design or practicable response if realized (AR §12). Reasoning
depth and additional disconfirming evidence should be proportionate; no new artifact
or experiment is prescribed. Completion requires this support and material finding
dispositions, distinct from implementation verification (AR §13).

For consequential work introducing or materially changing an interaction material
to its objective, validation must cover relevant agreed interface expectations
(OEC §§2, 11). Actual representative producer-consumer exchange and adverse-response
checks are recommended where feasible and proportionate. Unavailable evidence must
remain explicit; unresolved exchange that could defeat required acceptance or safety
prevents completion. This supplies no additional access authority.

## Workflow-local operational guidance

Record governing standards, versions, and scope, or `Standards Templates: not
adopted`, separately from the actual local authorizer and contract. For alternative
standards, record accept/adapt/reject for affected mechanics, the reason, controlling
authority, decision owner, and record location. Resolve material conflicts before
dependent work; another policy does not automatically replace or add to every step.

Before this workflow's work may materially affect protected systems, data,
externally relied-upon artifacts, publication state, access, or similarly
consequential interests, require a reviewed, explicitly authorized contract with
objective, scope, completion boundary, validation, and materially necessary
protected boundaries. This local threshold is informed by [OEC §§4–5](../GOVERNING-SOURCES.md#operational-execution-contract).
`Not adopted` does not remove it. Complexity alone is not a trigger; low-consequence
work may use a lighter instruction. Assess actually applicable OEC scope as well:
this shorthand cannot narrow it, and any additional workflow coverage remains local.
Stop before actions lacking authority, including publication or live activation
(putting a change into operational use). Legitimate local authority may adapt or
replace the workflow with recorded responsibility and appropriate protections;
silently dropping safeguards is not unchanged use.

Stop affected execution before unauthorized scope expansion, reliance on a materially
superseded contract or model, or bypassing or weakening a defective protective
control. Re-evaluate the contract through actual authority before resuming; preserve
required protection while defects remain. A failed attempt or available credential
alone never justifies a more privileged or exceptional path. Consider established
paths and affirmative evidence of their insufficiency within the contract.
Handle separately discovered defects under their own responsibility and authority;
pause affected work if a defect prevents safe execution, while unrelated safe,
authorized work may continue. These selected local safeguards are informed by
[OEC §§8–10](../GOVERNING-SOURCES.md#operational-execution-contract).

When work could create difficult-to-reverse, destructive, externally consequential,
or operationally risky state, record recovery expectations before the affected
action. If reversal is impractical, say so and consider containment or compensating
recovery; do not invent rollback. This is a workflow-local safeguard informed by
[OEC §13](../GOVERNING-SOURCES.md#operational-execution-contract), not authority
to perform recovery outside the contract.

For a governed upstream asset, immutable input, exact copy, or required target,
identify the legitimate source and exact revision or object-appropriate immutable
identity; verify correspondence of the actual consumed content, accounting for
declared transformations or adaptations. A branch, path, or label alone is not proof.
Resolve required targets in the intended consumer context, including dependencies
of those targets to the extent relied upon; verify their identities and correspondence. A producer's valid reference alone is
insufficient: missing or inconsistent required targets leave dependent work
incomplete. Preserve adaptations; do not claim changed bytes are exact copies.
These workflow checks are informed by [SAP §§5–11, 15.1](../GOVERNING-SOURCES.md#shared-asset-provenance).
Informative links need not become required targets. Retain evidence in the project
record; provenance does not grant authority.

Act as the [implementation role](../roles/implementation.md). Complete the
bounded objective below, using the referenced authority and current evidence.
Choose mechanics within controlling constraints; a forecast is not an exact-change
restriction unless deliberately identified as one. Do not proceed into an
unauthorized merge, publication, deployment, or adjacent project.

Before mutation, verify supplied exact/approved inputs against the declared
authoritative state, including claimed corrections, using the local provenance
checks above (and SAP where actually governing). A label such as `Candidate 3` is insufficient. Resolve correspondence
gaps before dependent work; retain the evidence in the project record.

Use relevant fields proportionately. A table row does not turn recommended
context into a mandatory condition. Preserve required controls and explain material
inapplicability; an empty placeholder supplies neither authority nor evidence.

Use **Objective and accepted architectural result** for the materially necessary
parts of the intended durable state. Use **Required source inputs and
delivered-asset targets** for the authoritative inputs and dependencies that the
contract relies on. In **Validation and acceptance evidence**, identify how
delivery and affected instructions will be checked where material to completion.

| Input | Project-local value |
| --- | --- |
| Target and source of truth | `<repository>`, `<issue>`, `<canonical-records>` |
| Objective and accepted architectural result | `<outcome-and-settled-design-with-material-assumptions-and-accounted-for-limitations>` |
| Authority and scope | `<authorizer-and-reviewed-contract>`; `<permitted-actions-and-consequences>` |
| Governing sources and applicability | `<governing-standards-versions-and-scope-or-Standards-Templates-not-adopted>`; `<existing-alternative-policy-dispositions-or-record-reference-if-applicable>`; `<workflow-consequence-and-adopted-scope-assessments>` |
| Protected interests | `<protected-boundaries-and-effects>` |
| Completion boundary | `<condition-at-which-to-stop>` |
| Validation and acceptance evidence | `<required-checks-and-evidence-including-material-interface-expectations-authorized-exchanges-and-unavailable-evidence-where-applicable>` |
| Recovery, risks, prerequisites, dependencies | `<applicable-expectations-or-explained-inapplicability>` |
| Required source inputs and delivered-asset targets | `<source-inputs-and-delivered-assets-required-targets-with-identities-and-correspondence-evidence>` |
| Controlling implementation constraints | `<justified-boundaries-including-any-deliberate-exact-change-restriction>` |
| Planning expectations | `<nonbinding-file-or-technique-forecast-if-useful>` |
| Return destination | `<decision-owner-and-project-record>` |

Resolve missing material authority or contract content before dependent execution.
Deliver actual resulting state, candidate identity, evidence, deviations and their
consequences, and remaining conditions using
[implementation → review](implementation-to-review.md) when review is the next
boundary, or [return of control](return-of-control.md) otherwise.
