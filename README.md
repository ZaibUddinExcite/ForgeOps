# ForgeOps — Engineering & Asset Intelligence

ForgeOps is a Microsoft Copilot Studio prototype for engineering asset assessment and management reporting. A parent agent coordinates three specialist agents and uses a deterministic Power Fx topic for lifecycle-cost calculations.

> **Project status:** portfolio prototype, not a production asset-management system. All asset records, supplier names, quotations and case figures in this repository are fictional demonstration data.

## Problem

Engineering teams may need to combine fault reports, maintenance history, technical quotations, and lifecycle-cost assumptions before making an equipment decision. Those inputs are often incomplete and come from different sources. ForgeOps demonstrates how an AI assistant can coordinate specialist analysis while making evidence gaps and human approval requirements explicit.

## Architecture

```mermaid
flowchart TD
    U[Engineer or manager] --> P[ForgeOps parent agent]
    P --> R[Asset Reliability]
    P --> T[Technical Procurement]
    P --> L[Lifecycle Intelligence]
    P --> C[Lifecycle Cost Analysis topic<br/>Power Fx calculations]
    R --> P
    T --> P
    L --> P
    C --> P
    P --> O[Engineering decision brief<br/>and management report]
    K1[(Asset register and governance knowledge)] --> P
    K2[(Specialist knowledge sources)] --> R
    K2 --> T
    K2 --> L
```

### Components

| Component | Responsibility |
|---|---|
| ForgeOps parent agent | Routes work to specialists, retains context, reconciles findings and prepares management reports. |
| ForgeOps Asset Reliability | Reviews reported faults, maintenance history, condition evidence and provisional priorities. |
| ForgeOps Technical Procurement | Compares quotations and checks what evidence is needed to establish technical compatibility and obsolescence status. |
| ForgeOps Lifecycle Intelligence | Interprets repair-versus-replacement assumptions, lifecycle costs and sensitivity. |
| Lifecycle Cost Analysis topic | Uses Power Fx expressions to calculate repair total, replacement total, and their difference from typed inputs. |

## Demonstration scenario

The included synthetic register contains three fictional records: an environmental test chamber (FO-001), a workstation GPU server (FO-002) and a digital oscilloscope (FO-003). The quotation examples are also fictional.

For the FO-001 illustration, the supplied three-year assumptions produce:

- Modelled repair cost: **£3,150**.
- Modelled replacement cost: **£4,790**.
- Difference (replacement minus repair): **£1,640**, meaning repair is lower in this model.

This is a comparison of the supplied assumptions, not a verified engineering recommendation or an approval to spend. The reported fault has not been independently diagnosed, and the replacement options' compatibility is not established by the demonstration records. A separate alternative quotation does not have enough information for a like-for-like lifecycle comparison.

## Evidence and safety approach

ForgeOps distinguishes recorded facts from user-reported information, estimates, assumptions and unverified claims. It is instructed not to invent fault causes, equipment compatibility, supplier availability, failure probabilities or missing costs. It does not approve expenditure, place orders, bypass safety systems or certify equipment as safe or compliant. Human review remains necessary for operational, safety-critical and financial decisions.

## Evaluation snapshot

The recorded prototype evaluation returned:

- Single-response tests: **10/12 passed**.
- Conversational tests: **3/4 passed**.

The test set exposed issues involving scope/routing, preservation of a quotation input in an integrated assessment, and citation grounding. These figures are a small scenario-based prototype evaluation, not a production benchmark or a claim of complete reliability.

## Repository layout

```text
ForgeOps/
├── agent.mcs.yml
├── settings.mcs.yml
├── agents/
│   ├── ForgeOps Asset Reliability/
│   ├── ForgeOps Technical Procurement/
│   └── ForgeOps Lifecycle Intelligence/
├── knowledge/files/
└── topics/
    └── LifecycleCostAnalysis.mcs.yml
```

The `knowledge/files/` and specialist subfolders contain the exported synthetic knowledge materials and their Copilot Studio metadata. The `topics/` folder contains the parent conversation topics and lifecycle-cost topic.


## Working with the export

These files are an exported Copilot Studio agent project, not a standalone Python application. To inspect or edit the definitions, use the Microsoft Copilot Studio extension for Visual Studio Code. Running or deploying the agent requires access to a compatible Microsoft Copilot Studio / Power Platform environment. Environment-specific component references, knowledge-source bindings, permissions, and connections may need to be re-established when moving to another environment.

### Restoring and synchronising the agent

To restore this project in Copilot Studio, install the official [Copilot Studio extension for Visual Studio Code](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview), clone this repository locally, and sign in to the target Power Platform environment in which Copilot Studio is available. Create or open the corresponding cloud agent, then use **Copilot Studio: Reattach Agent** from the VS Code Command Palette to associate the local project with it. Repeat or verify this process for the three specialist agents. Use **Apply Changes** in the extension to synchronise local definitions to Copilot Studio, then check knowledge-source bindings, agent references, and permissions before testing and publishing. To export subsequent cloud changes, clone or synchronise the latest agent definitions back into the local workspace, review the differences, and commit and push them to GitHub. The `.mcs/` folder generated during local synchronisation contains environment-specific metadata and must remain excluded from public source control. Once again, this repository is an agent source workspace, not a standalone application or a ZIP that can simply be uploaded through the Copilot Studio web interface.

Useful Microsoft documentation:

- [Copilot Studio VS Code extension](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview)
- [Clone an agent into VS Code](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-clone-agent)
- [Edit agent components](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-edit-agent-components)

## Public repository notes

- All included demonstration assets, quotation examples and suppliers are fictional.
- The local `.mcs/` connection and synchronisation metadata folder from the original export has deliberately been excluded. It contained University environment/account identifiers and local sync state and should not be published.
- Review the repository and any future changes for credentials, environment identifiers, internal URLs and non-public University material before pushing them.
- No open-source licence is included. Public visibility on GitHub does not, by itself, grant permission to reuse or redistribute the contents.

## Author

Built as an independent engineering and applied-AI prototype using Microsoft Copilot Studio.
