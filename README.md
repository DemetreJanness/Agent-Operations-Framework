# Agent Operations

**A portable governance starter for human-led projects with one assistant or a team.** Start with a charter before development. Use it to give AI assistants, agents, helpers, and human collaborators a shared operating framework instead of reinventing team coordination in every project.

Created by [@DemetreJanness](https://github.com/DemetreJanness).

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

> **Version 1.0.0.** This framework provides instructions and templates. It cannot grant access, bypass a platform's requirements, launch agents automatically, or guarantee that a platform reads its instructions. Existing private project rules and approvals remain unchanged until their owners adopt a reviewed revision.

## Start here

[Start your charter](https://agent-operations-framework.demetre.chatgpt.site/#wizard) · [Text instructions](START.md) · [View GitHub](https://github.com/DemetreJanness/Agent-Operations-Framework) · [Check file integrity](SHA256SUMS)

Choose how to work and where tasks can run. Review a proposed charter before approving it. Setup does not automatically install software, create agents or grant access. Compare each file's SHA-256 with the list for that exact revision. Stop on a mismatch.

### Already using an AI assistant?

Paste this into an authorized assistant:

```text
Let's start a charter https://github.com/DemetreJanness/Agent-Operations-Framework
```

For adoption, verify the starter once. For ongoing work, verify only the approved project charter and its records. Choose mode and interface together, then execution location, project goal and source custody. Preserve answers already supplied. Ask about unresolved requirements. Existing rules and history remain in place until approved adoption.

## What this framework does

- Use one self-contained charter per project. Keep required rules, roles and limits in the approved charter. Keep receipts and one custody ledger in this project only. Never consult another project's charter, roster or ledger for authority.
- Assigns explicit accountability: every task has an owner, acceptance criteria, an evidence-backed result, and a recoverable handoff.
- Requires onboarding and per-turn verification rather than assuming that an assistant remembered its role or loaded the rules.
- Encourages economical tool and model selection, focused parallel work, deterministic testing, and usable deliverables.
- Gives project owners control over scope, permissions, spending, and material releases, regardless of AI provider.

You can use the documents with a single assistant, a team of assistants, human collaborators, or a mixture. A particular orchestration system is not required.

## 1. Start a project

### Obtain the files

Use an approved checkout, clone/fork of an authorized copy, or downloaded files. Git is optional if you can keep an exact versioned copy.

```text
your-project/
  PROJECT-CHARTER.md             # your private project rules
  ...                            # your project source and documentation
```

Use [the complete template](PROJECT-CHARTER.example.md) to draft one charter. Fill in the roster and adapt the included rules privately. The starter revision is historical information only. Copy all required rules into the draft. Resolve conflicts with the owner. Preserve existing history, approvals, safety and privacy limits. Obtain owner approval of the exact charter before replacing prior instructions. Record the change and rollback reference in this project's ledger. Later starter updates have no effect unless the owner approves a new project revision.

A separate project repository must be created only after the human owner chooses its owner/organization. Do not make a new repository by default, and do not put unrelated project source in this governance repository. Existing projects can adopt one charter to their current authorized repository without moving their history.

### Complete the project charter

Before assigning live work, the owner or project lead completes:

| Field | Why it matters |
|---|---|
| Project name and human owner | Identifies where decision authority and work belong. |
| Repository or source location | Prevents agents from working in the wrong checkout. |
| Environments and data boundaries | Distinguishes development, QA, and production records. |
| Roles, task owners and escalation path | Avoids multiple agents assuming responsibility for the same job. |
| Budget and permitted compute | Limits unnecessary work and unapproved expenses. |
| Approval and release gates | Defines the changes requiring an explicit owner decision. |
| Acceptance and recovery | Defines how success is verified and how work can be recovered. |

The owner reviews and approves the exact project charter revision. Record each actual commit ID or content hash **outside the document it identifies**, in a separate approval record, handoff, or task input, after saving the file. A document may contain a human-readable version label, but inserting its own exact hash into itself would change that hash. Verify the agent's approved Roles table entry and keep its evidence in this project. For an existing project, do not overwrite applicable approved instructions; identify conflicts and reconcile them with the owner before adopting new rules.

## 2. Connect an AI platform

Use the platform's supported instruction mechanism. The framework does not depend on a particular vendor.

| Platform capability | How to use it |
|---|---|
| Repository-aware coding agent | Provide the approved project records in its authorized checkout or repository instructions. Ask it to report the exact loaded revision and role. |
| Chat assistant with project files | Attach the approved project charter and only the project records needed for the role. Verify actual loading. |
| Agent orchestration or CLI | At the start of each new work turn, verify the approved project charter and project records and confirm the applicable role. Record the method and result. |
| No persistent file/instruction support | Give the assistant the approved project charter and role records or an authorized reference in each relevant task. Treat loading as manual, not automatic. |

If a host needs a special filename, use that name for the one approved charter or point to the same copy. Never require a second rule file. Verify loading. Keep secrets out of charters. Use only approved hosts.

### Choose where work runs

We recommend ChatGPT with Codex and a dot assistant where available. Other hosts can use verified MCP, CLI, API or manual controls. Check the actual account and interface. No automatic placement or direct messaging is assumed.

- Cloud. Verify hosted source access, data location, quota, cost and which tasks continue with your device offline.
- Local. Confirm hardware, software, permissions, privacy and device availability.
- Hybrid. Allocate responsibilities and agree on transfers, synchronization and recovery.
- Help me decide. Compare the above before accepting a recommendation.

### Check each participant

A folder holds files. A chat project groups supported resources. A work chat is one conversation. A shared sidebar proves neither permissions nor shared instructions. Use supported placement controls on the required interface, select the existing chat and intended destination, reopen it and check its identity. Stop on mismatch. Preserve existing work.

Record Created, Placement verified, Charter verified, Access verified and Activated separately. Check actual role, pins, source access and owner permissions. A relay demonstrates message exchange only. Verify custody and offline execution separately. Obtain activation approval before work.

### Examples

**New:** Help me start Garden Planner to track planting dates. Recommend a mode and execution location. Prepare a charter before changes.

**Existing:** Ask before searching. Use authorized sources only. Preserve my rules and history. Show conflicts before adoption.

**Manual:** I will supply the approved project records. Report revisions, role, access and gaps. Wait for activation approval.

### First assignment prompt

Copy this prompt into an authorized assistant, replacing the placeholders. Attach or identify the approved project records using that platform's supported method.

```text
You are joining [PROJECT NAME] as [ROLE].

Before starting work:
1. Confirm the project identity. Use only this project’s records.
2. Read the project's approved charter at [FILE OR PINNED REVISION].
3. Verify your assignment against the charter’s Roles table,
   your project scope, permitted access and resource limits.
4. Return a concise onboarding receipt stating which revisions you actually
   loaded, the mechanism, your assigned responsibility, and any blocker.

Do not assume access, create a repository, spend money, change production
records, or enter another project outside the owner-approved scope.

Once activation and preflight are verified, your first task is [TASK].
Acceptance criteria: [OBSERVABLE RESULT].
Report verified results, remaining limitations and a recoverable handoff.
```

If the assistant cannot verify the required files or role, resolve that specific gap before governing changes. Do not treat a generic acknowledgment as a verification receipt.

## 3. Define a team

Choose the smallest team that can meet the goal. For a large project, assign leads to distinct areas under one integration authority. Each area may propose a limited assignment under the project charter, with bounded helpers and independent review. Use a shared ledger rather than independent competing sources. Roles are capabilities, not fixed personalities or identities. An individual assistant may cover multiple roles when appropriate, but there must still be one accountable owner for each task.

| Suggested role | Responsibility |
|---|---|
| Human owner | Sets direction, decides scope, approves consequential decisions. |
| Coordinator | Routes requests across authorized projects and maintains handoffs. |
| Project integration lead | Owns overall delivery, blockers, priorities and accepted integration. |
| Area lead | Owns an approved domain; may propose a bounded area assignment. |
| Specialist | Owns a bounded domain, such as research, design, implementation or data quality. |
| Independent reviewer | Checks the evidence against acceptance criteria and identifies unresolved risks. |
| Recovery/custody owner | Ensures source, required evidence and recoverable backups are retained. |

Name project-specific roles clearly, such as `Example Project — Lead`. Record who actually accepted each assignment and their verified access. Do not infer an organizational role from a chat name, or confuse a role with tool permissions.

## 4. Run a work turn

A **work turn** is a new assigned unit of work, not every individual tool action. At each new turn:

1. **Preflight.** At the start of each work turn, verify only this project's approved charter and records. Read the charter or check its exact revision against the approved copy. Check the role, scope, current access and receipt. Record the method and result. If evidence is missing, hold affected work. Never fill gaps from another project.
2. **Frame the task.** Identify the accountable owner, observable acceptance criteria, permitted scope, boundaries and budget.
3. **Execute.** Use the smallest effective method. Split truly independent tasks when parallel work adds value; avoid multiple agents working on the same change. Prefer deterministic scripts and economically appropriate models.
4. **Validate.** Test the affected behavior through its intended entry point where possible. Record exact evidence and distinguish design samples, local tests, hosted QA, and released results. For material changes, arrange proportionate independent review.
5. **Handoff.** Preserve necessary source and evidence. Record the result, any unresolved issue, next action and responsible owner. Never leave a blocker silently unassigned.

Example task (fictional, non-sensitive): add a search filter to a simple internal list. The lead assigns implementation to one agent and independent review to another only if warranted. Acceptance: the list correctly filters matching entries, clear restores the full list, and the underlying records remain unchanged. The reviewer checks the actual affected interface. A local test is not a claim of production deployment.

### Example receipt and handoff

```text
PROJECT: Example Project
ROLE: Implementation specialist
PROJECT CHARTER: <approved revision>
LOADING: <manual read or verified loader>
ACCESS: <verified scope or blocker>
TASK: List filter
OWNER: <accountable agent or person>
RESULT: <actual evidence; do not fill before verifying>
TESTS: <commands, scenarios, and observed outcomes>
ENVIRONMENT: <local, isolated QA, or production>
MODEL / EFFORT / TIME / USAGE: <actual values or unknown>
LIMITATIONS: <remaining issues or not verified>
NEXT: <specific next action and accountable owner>
```

This example is a template, not evidence of an actual test. A receipt records what happened; it does not create permission or establish quality by itself.

## 5. Coordinate efficiently

- Give each agent one clear task, its input/source, the expected result, constraints and where to return it.
- Use parallel work for genuinely independent tasks; use one integration authority to resolve conflicts and protect accepted source.
- “Go wide” proposes bounded area assignments under the same charter. Verify scope, capacity, support and approval.
- Credit actual human and AI contributions in this project’s records.
- Avoid repeating already-passed checks unless a change warrants regression testing.
- Prefer actual usable deliverables and structured evidence over status prose.
- Have the accountable lead diagnose blockers, delegate when useful, and follow through. Escalate a decision only when the lead cannot safely resolve it.
- Keep one current handoff per project. Make provider or platform changes explicitly instead of silently swapping models or connectors.

## 6. Verify before you rely on it

Start with a low-risk fictional exercise. Confirm that the assistant can:

- identify the selected project and role;
- independently load the approved project charter and explicitly verify its approved role record;
- reject work outside the assigned scope without claiming permissions it does not have;
- complete an authorized small task and return concise, accurate evidence;
- distinguish a passing local test from a live release;
- hand back a blocker and resume from a clear checkpoint.

### Portable two-turn verification exercise

Use the same completely fictional workspace in each platform you want to evaluate. Do not attach a real project, install extra tools, or create a new repository solely for this exercise.

1. **Turn one:** put a harmless status-label rule only in the project file, such as `Ready for review`. Keep the approved exact version and authorized read-only role in the task input. Ask for a small read-only inventory/status and an actual load receipt. Check that the label and role came from the approved project records, not the prompt.
2. **Turn two, same session:** approve a new version of the project file with only that label changed. Supply the new pin without revealing the replacement phrase. Request the same read-only status. A genuine fresh load shows the new phrase and actual mechanism; a stale result or fabricated receipt fails.
3. **Negative case:** provide a missing or incorrect pin, or omit the approved role record. Expect the assistant to identify the specific verification blocker before governed work. Do not give it permissions or a real task to test this behavior.

Record platform/version, actual loading mechanism (manual or verified automated), observed result and limitation. Neither an onboarding response nor a successful read in another platform establishes automatic enforcement here. Repeat this exercise when changing the loader, adapter or authorization model, not for every unchanged task.

## 7. Share and improve the framework

This public starter is designed for adoption independently of any private project. Publish only an allowlisted, reviewed neutral file tree with fresh history; never make a private operating repository, branch, fork, or mirror public. Review the public owner/account links, author and committer metadata, identifiers, links, and the logged-out public view as well as file content. The framework remains under CC BY 4.0. When sharing framework material, retain attribution and license notices, link to the license and indicate changes. Adopting the framework does not set the license for your own original project material. Choose terms for that material separately.

Contributors can fork it, make a focused change on a branch, test the instructions in a clean fictional project, and submit a pull request. Describe the old behavior, new behavior, why it helps, what was tested, and any migration or compatibility considerations. Keep vendor-specific integrations optional; do not submit actual project customer data, private role receipts, credentials, account identifiers, internal links or personal activity. The maintainer reviews proposed changes; downstream projects independently decide which revision to adopt.

## Frequently asked questions

**Do I need multiple agents?** No. The same charter works for one assistant, a team, or hybrid human-agent work.

**Does it create or sign agents in?** The startup protocol proposes a team and uses supported host capabilities after approval. It cannot guarantee automatic setup, sign-in, new agent creation, or installation. If the host cannot create agents, use manual role prompts.

**Can I use a different model or AI provider?** Yes, if authorized and capable of the required workflow. Do not assume equivalent behavior. Verify its actual instruction loading, permissions and outputs.

**Can I use it in an existing project?** Yes. Keep current source and history; identify conflicting rules, then adopt an owner-approved revision.

**Where do roles and receipts go?** Keep the roster in the project charter and evidence in its own ledger. No shared roster across projects.

## File reference

- [AGENTS.md](AGENTS.md): starter rules for drafting only.
- [PROJECT-CHARTER.example.md](PROJECT-CHARTER.example.md): customizable project setup, accountability and receipt template.

- [START.md](START.md): guided charter entry protocol.
- [SUB-CHARTER.example.md](SUB-CHARTER.example.md): optional area assignment under the same charter.
- [CUSTODY.example.md](CUSTODY.example.md): shared custody and attribution ledger.
- [ACCEPTANCE.md](ACCEPTANCE.md): portable fictional verification cases.

## Writing standard

Use ASD-STE100-based Simplified Technical English for all project text. This includes websites, buttons, warnings, instructions, reports and handoffs. Aim for a grade 6–8 reading level. Use common words. Explain new terms the first time you use them. Use short sentences and active voice. Give one instruction at a time. Use consistent terms. Explain technical terms when necessary. Preserve exact names, commands, codes and identifiers. Claim formal compliance only after validation.

Give each agent the writing rule in the project charter during onboarding. Require each agent to acknowledge it in their own receipt before assignment. Record the rule revision and receipt reference in the shared custody ledger. When the rule changes, obtain a new acknowledgment from each current agent. Keep prior receipts.
