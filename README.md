# Vitácora

**Build a daily habit of financial awareness.**

Vitácora is a personal finance application in the planning stage. Its vision is to help people understand and manage their finances through simple daily actions, an AI-powered conversational assistant, gamification, and friendly competition.

The project is participating in the **AWS Amplify Your Ideas Competition**, in the **Daily Life Enhancement** category.

## The problem

Keeping track of personal finances requires sustained attention. Recording transactions, understanding credit card balances, planning ahead, and managing debt can feel like separate chores, making it difficult to maintain a useful daily routine.

Vitácora aims to make that routine easier to start and maintain, connecting everyday financial activity with a clearer understanding of personal goals and progress.

## Vision and value proposition

Vitácora aims to bring financial tracking, planning, and conversational assistance into one approachable experience. Simplified transaction entry and personalized onboarding are intended to reduce friction, while streaks, progression, and friendly competition are intended to encourage continued engagement.

The guiding principle is to **reward consistency and financial awareness, not wealth or indiscriminate spending cuts**. Progress should recognize constructive habits rather than rank people by income, account balances, or how little they spend.

## Project status

**Stage: documentation consolidation and technical preparation (SDD-02B).**

The repository currently contains project setup documentation and local diagnostic artifacts. It does not yet contain application source code, dependency manifests, or automated application tests. No product functionality has been implemented in this repository.

All capabilities listed below are **planned**, not available features. The goal remains the full P0 + P1 hackathon scope, with an explicit competitive minimum as a contingency. Progressive financial guidance is a central P0 requirement. Detailed financial rules, technical choices, and proposed acceptance parameters still require review or proof-of-concept evidence.

## Planned capabilities

| Area | Intended capability | Status |
| --- | --- | --- |
| Financial tracking | Manage income, expenses, savings, and debts. | Planned |
| Credit cards | Track and manage credit cards as part of the user's finances. | Planned |
| Financial planning | Support planning and financial projections. | Planned |
| Conversational AI | Provide a conversational financial assistant. | Planned |
| Transaction entry | Simplify the recording of transactions. | Planned |
| Onboarding | Personalize the initial experience. | Planned |
| Progressive guidance | Adapt setup, dashboard and reusable missions to the user's goals, knowledge and situation, while preserving direct access to necessary tools. | Planned, P0 |
| Gamification | Encourage consistency through streaks and progression. | Planned |
| Friendly competition | Encourage constructive engagement around financial habits. | Planned |
| Web and PWA | Provide a responsive web experience and Progressive Web App capabilities. | Planned |
| Privacy and security | Protect financial data through privacy and security measures to be defined during architecture design. | Planned |

## Architecture and technology

**A provisional technology stack has been approved for evaluation.** It includes Next.js and TypeScript, AWS Amplify Gen 3, PostgreSQL, managed Better Auth, and Amazon Bedrock. The full candidate stack and validation questions are maintained in [ARCHITECTURE](docs/ARCHITECTURE.md).

The architecture is **not final or technically validated**. DEC-01 and DEC-02 remain pending proof-of-concept evidence. Compatibility, Windows development, authentication, data isolation, regional availability, permissions, and costs must be tested before finalizing the design. No proof of concept has been executed during the documentation stages.

AWS tooling preparation is part of the current project setup; it does not constitute an implemented application architecture.

### Confirmed development setup

- AWS CLI is configured for the project.
- The configured AWS region is `us-east-2`.
- AWS Agent Toolkit is installed.
- The `aws-amplify` skill, version 3, has been validated.
- AWS MCP connectivity remains pending because Windows security controls block the proxy executable.
- Codex and Antigravity are the designated development agents.

These setup details describe the confirmed environment, not prerequisites or installation instructions for a working application. Installation and run instructions will be documented once an application and its dependencies exist.

SDD-02B observed local CLI, Node.js and npm versions; Docker and Finch were not available on this session's PATH. This is a blocker for the planned local backend workflow, not proof that no runtime is installed elsewhere. The [operations document](docs/OPERATIONS.md) separates this inventory from unverified cloud permissions and costs.

## Approved product boundaries

Initial currencies are HNL and USD, with a configurable primary currency and historical original amounts/rates. Financial operations require a connection; offline transaction entry is deferred. Receipt images are private and temporary, with deletion on confirmation, cancellation or expiry. AI changes require explicit confirmation tied to a specific, immutable, versioned, single-use proposal.

The spending goal is USD 0, with a maximum budget of USD 10. This does not authorize paid plans, billable resources or inference calls. No ads, subscriptions, real charges or payments will be implemented during the hackathon. Technology, retention deadlines and financial formulas remain subject to the decisions recorded in the documentation.

## Hackathon participation

Vitácora is being developed for the **AWS Amplify Your Ideas Competition**, under **Daily Life Enhancement**. The intended contribution is to make personal financial management a sustainable daily habit through accessible tracking, AI assistance, and motivation centered on consistency and awareness.

The project is in its initial stage; a working demo, measured outcomes, and submission materials have not been established in this repository.

## Foundational documentation

The [documentation index](docs/README.md) links the product vision, requirements, hackathon checklist, provisional architecture, data model, design system, security, testing, operations, and roadmap. Internal documents are maintained in Spanish; this README remains in English.

- [Requirements and P0/P1/P2 priorities](docs/REQUIREMENTS.md).
- [Hackathon requirements and evidence checklist](docs/HACKATHON.md).
- [Roadmap and technical risks](docs/ROADMAP.md).
- [Open decisions and architecture records](docs/decisions/README.md).
- [Proof-of-concept plans](docs/specs/README.md) and [agent instructions](AGENTS.md).
- [SDD-02B consolidation report](docs/SDD02B_REPORT.md), including current decisions, preparation status and remaining authorizations.

The documentation distinguishes `CONFIRMED`, `PROVISIONAL`, `PENDING`, and `DEFERRED` decisions from implementation status, and labels pending human approval separately from pending PoC validation. Historical SDD-01/02 reports are preserved. SDD-02B prepares documentation and repository exclusions only; execution requires human approval.

## Decisions pending confirmation

- Detailed acceptance criteria and unresolved boundaries within the approved priorities.
- Validation of the provisional stack and final architecture decisions.
- Exact financial rules, currency conversion, rounding, and transaction semantics.
- Privacy, security, retention, and offline storage mechanisms.
- Detailed gamification and competition rules that uphold the project's guiding principle.
- Resolution of the Windows security block and verification of AWS MCP connectivity.
- Installation, local development, testing, and deployment procedures once the implementation is defined.

## License

Vitácora is licensed under the **GNU Affero General Public License v3.0 only** (SPDX identifier: `AGPL-3.0-only`). See [LICENSE](LICENSE) for the complete, unmodified [official GNU AGPL v3 text](https://www.gnu.org/licenses/agpl-3.0.txt).

GNU AGPL v3 is an [OSI-approved open source license](https://opensource.org/license/agpl-3.0). This choice satisfies the OSI-approved license requirement in the [AWS Amplify Your Ideas Competition rules](https://builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae/amplify-your-ideas?tab=rules).
