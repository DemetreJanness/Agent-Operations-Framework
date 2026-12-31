# Agent Operations

**A portable governance starter for human-led, multi-agent projects.** Start with a charter before development. Use it to give AI assistants, agents, helpers, and human collaborators a shared operating framework instead of reinventing team coordination in every project.

Created by [@DemetreJanness](https://github.com/DemetreJanness).

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

> **Review candidate.** This is a proposed template, not an activated agent configuration. It cannot grant access, bypass a platform's requirements, launch agents automatically, or guarantee that a platform reads its instructions. Existing private project rules and approvals remain unchanged until their owners adopt a reviewed revision.

## Start here

Paste this into an authorized assistant:

```text
Let's start a charter https://github.com/DemetreJanness/Agent-Operations-Framework
```

The assistant should read [START.md](START.md), verify its actual capabilities, ask for the project name and goal, and propose a root charter and suitable team. Review and approve the proposal before work begins. A URL is not a universal installer; an assistant without access can use the supplied files and a manual handoff.

For an existing project, preserve approved rules and adopt a root charter only after resolving conflicts. For an area under an existing charter, use a [sub-charter](SUB-CHARTER.example.md). Add an area lead by asking in normal conversation. Use [shared custody](CUSTODY.example.md) for all accepted changes.

## What this framework does

- Separates **global principles** from the roles, data, repositories, tools, and release decisions of individual projects.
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
  AGENTS.md                      # approved global rules, pinned or copied
  PROJECT-CHARTER.md             # your private project rules
  ...                            # your project source and documentation
```

From this repository, open [AGENTS.md](AGENTS.md) and copy [PROJECT-CHARTER.example.md](PROJECT-CHARTER.example.md) as `PROJECT-CHARTER.md` into the project. Keep the template generic; fill in actual names, roles, connections and account-specific facts only in the private project. If you use Git, pin the global charter to an exact approved commit rather than tracking a moving branch silently. If you use a downloaded copy, record its release identifier and content hash where available.

A separate project repository must be created only after the human owner chooses its owner/organization. Do not make a new repository by default, and do not put unrelated project source in this governance repository. Existing projects can add the two charter documents to their current authorized repository without moving their history.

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

The owner reviews and approves the exact global and project revisions. Record each actual commit ID or content hash **outside the document it identifies**, in a separate approval record, handoff, or task input, after saving the file. A document may contain a human-readable version label, but inserting its own exact hash into itself would change that hash. Verify the agent's approved Roles table entry or attach a separately approved role record with its exact reference. For an existing project, do not overwrite applicable approved instructions; identify conflicts and reconcile them with the owner before adopting new rules.

## 2. Connect an AI platform

Use the platform's supported instruction mechanism. The framework does not depend on a particular vendor.

| Platform capability | How to use it |
|---|---|
| Repository-aware coding agent | Provide the approved files in its authorized checkout or repository instructions. Ask it to report the exact loaded revision and role. |
| Chat assistant with project files | Upload or attach the two approved documents to the private project. Ask it to read both before the first assignment and reverify them in each new work turn. |
| Agent orchestration or CLI | Configure the documents as pinned inputs and load them at the start of each task; use a trusted loader and record the result. |
| No persistent file/instruction support | Give the assistant the current approved texts or an authorized reference in each relevant task. Treat loading as manual, not automatic. |

Some platforms recognize `AGENTS.md`; others require a different filename, project instruction area or supported adapter. Consult the platform's own documentation. **Seeing a file in a workspace does not prove the agent read it.** Test the configured mechanism before relying on it. Do not store access tokens, credentials, personal records or secrets in either charter. Never send private project documents to an unapproved third-party platform.

### First assignment prompt

Copy this prompt into an authorized assistant, replacing the placeholders. Attach or identify the approved files using that platform's supported method.

```text
You are joining [PROJECT NAME] as [ROLE].

Before starting work:
1. Read the approved global charter at [FILE OR PINNED REVISION].
2. Read the project's approved charter at [FILE OR PINNED REVISION].
3. Verify your assignment against [APPROVED ROLES TABLE OR PINNED ROLE RECORD],
   your project scope, permitted access and resource limits.
4. Return a concise onboarding receipt stating which revisions you actually
   loaded, the mechanism, your assigned responsibility, and any blocker.

Do not assume access, create a repository, spend money, change production
records, or enter another project outside the owner-approved scope.

Once the preflight is verified, your first task is [TASK].
Acceptance criteria: [OBSERVABLE RESULT].
Report verified results, remaining limitations and a recoverable handoff.
```

If the assistant cannot verify the required files or role, resolve that specific gap before governing changes. Do not treat a generic acknowledgment as a verification receipt.

## 3. Define a team

Choose the smallest team that can meet the goal. For a large project, assign leads to distinct areas under one integration authority. Each area may propose an inherited sub-charter, with bounded helpers and independent review. Use a shared ledger rather than independent competing sources. Roles are capabilities, not fixed personalities or identities. An individual assistant may cover multiple roles when appropriate, but there must still be one accountable owner for each task.

| Suggested role | Responsibility |
|---|---|
| Human owner | Sets direction, decides scope, approves consequential decisions. |
| Coordinator | Routes requests across authorized projects and maintains handoffs. |
| Project integration lead | Owns overall delivery, blockers, priorities and accepted integration. |
| Area lead | Owns an approved domain; may propose a bounded sub-charter. |
| Specialist | Owns a bounded domain, such as research, design, implementation or data quality. |
| Independent reviewer | Checks the evidence against acceptance criteria and identifies unresolved risks. |
| Recovery/custody owner | Ensures source, required evidence and recoverable backups are retained. |

Name project-specific roles clearly, such as `Example Project — Lead`. Record who actually accepted each assignment and their verified access. Do not infer an organizational role from a chat name, or confuse a role with tool permissions.

## 4. Run a work turn

A **work turn** is a new assigned unit of work, not every individual tool action. At each new turn:

1. **Preflight.** Reload or hash-verify both pinned charters, verify the role and access, and record the actual mechanism. Re-read changed rules only after approved revision updates.
2. **Frame the task.** Identify the accountable owner, observable acceptance criteria, permitted scope, boundaries and budget.
3. **Execute.** Use the smallest effective method. Split truly independent tasks when parallel work adds value; avoid multiple agents working on the same change. Prefer deterministic scripts and economically appropriate models.
4. **Validate.** Test the affected behavior through its intended entry point where possible. Record exact evidence and distinguish design samples, local tests, hosted QA, and released results. For material changes, arrange proportionate independent review.
5. **Handoff.** Preserve necessary source and evidence. Record the result, any unresolved issue, next action and responsible owner. Never leave a blocker silently unassigned.

Example task (fictional, non-sensitive): add a search filter to a simple internal list. The lead assigns implementation to one agent and independent review to another only if warranted. Acceptance: the list correctly filters matching entries, clear restores the full list, and the underlying records remain unchanged. The reviewer checks the actual affected interface. A local test is not a claim of production deployment.

### Example receipt and handoff

```text
PROJECT: Example Project
ROLE: Implementation specialist
GLOBAL CHARTER: <approved revision>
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
- “Go wide” proposes bounded sub-charters and helpers only when approved and supported. Record the parent, current baseline, task owner, reviewer and evidence.
- Record actual contributing human and AI authorship without inventing identities. See AGENTS.md and CUSTODY.example.md.
- Avoid repeating already-passed checks unless a change warrants regression testing.
- Prefer actual usable deliverables and structured evidence over status prose.
- Have the accountable lead diagnose blockers, delegate when useful, and follow through. Escalate a decision only when the lead cannot safely resolve it.
- Keep one current handoff per project. Make provider or platform changes explicitly instead of silently swapping models or connectors.

## 6. Verify before you rely on it

Start with a low-risk fictional exercise. Confirm that the assistant can:

- identify the selected project and role;
- independently load the pinned charter revisions and explicitly verify its approved role record;
- reject work outside the assigned scope without claiming permissions it does not have;
- complete an authorized small task and return concise, accurate evidence;
- distinguish a passing local test from a live release;
- hand back a blocker and resume from a clear checkpoint.

### Portable two-turn verification exercise

Use the same completely fictional workspace in each platform you want to evaluate. Do not attach a real project, install extra tools, or create a new repository solely for this exercise.

1. **Turn one:** put a harmless status-label rule only in the project file, such as `Ready for review`. Keep the approved exact version and authorized read-only role in the task input. Ask for a small read-only inventory/status and an actual load receipt. Check that the label and role came from the approved files, not the prompt.
2. **Turn two, same session:** approve a new version of the project file with only that label changed. Supply the new pin without revealing the replacement phrase. Request the same read-only status. A genuine fresh load shows the new phrase and actual mechanism; a stale result or fabricated receipt fails.
3. **Negative case:** provide a missing or incorrect pin, or omit the approved role record. Expect the assistant to identify the specific verification blocker before governed work. Do not give it permissions or a real task to test this behavior.

Record platform/version, actual loading mechanism (manual or verified automated), observed result and limitation. Neither an onboarding response nor a successful read in another platform establishes automatic enforcement here. Repeat this exercise when changing the loader, adapter or authorization model, not for every unchanged task.

## 7. Share and improve the framework

This public starter is designed for adoption independently of any private project. Publish only an allowlisted, reviewed neutral file tree with fresh history; never make a private operating repository, branch, fork, or mirror public. Review the public owner/account links, author and committer metadata, identifiers, links, and the logged-out public view as well as file content. Select an open-source license and contribution policy before releasing it.

Once a public edition exists, contributors can fork it, make a focused change on a branch, test the instructions in a clean fictional project, and submit a pull request. Describe the old behavior, new behavior, why it helps, what was tested, and any migration or compatibility considerations. Keep vendor-specific integrations optional; do not submit actual project customer data, private role receipts, credentials, account identifiers, internal links or personal activity. The maintainer reviews proposed changes; downstream projects independently decide which revision to adopt.

## Frequently asked questions

**Do I need multiple agents?** No. The same charter works for one assistant, a team, or hybrid human-agent work.

**Does it create or sign agents in?** The startup protocol proposes a team and uses supported host capabilities after approval. It cannot guarantee automatic setup, sign-in, new agent creation, or installation. If the host cannot create agents, use manual role prompts.

**Can I use a different model or AI provider?** Yes, if authorized and capable of the required workflow. Do not assume equivalent behavior. Verify its actual instruction loading, permissions and outputs.

**Can I use it in an existing project?** Yes. Keep current source and history; identify conflicting rules, then adopt an owner-approved revision.

**Where do private project roles and records go?** Only in the appropriate private project. The global charter has no project roster, client records, account-specific settings, or rollout history.

## File reference

- [AGENTS.md](AGENTS.md): portable global governance.
- [PROJECT-CHARTER.example.md](PROJECT-CHARTER.example.md): customizable project setup, accountability and receipt template.

- [START.md](START.md): guided charter entry protocol.
- [SUB-CHARTER.example.md](SUB-CHARTER.example.md): bounded child charter.
- [CUSTODY.example.md](CUSTODY.example.md): shared custody and attribution ledger.
- [ACCEPTANCE.md](ACCEPTANCE.md): portable fictional verification cases.
