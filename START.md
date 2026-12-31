# Start a charter

**Quick start:** Give an authorized assistant this request:

```text
Let's start a charter https://github.com/DemetreJanness/Agent-Operations-Framework
```

This is a portable conversation protocol, not an installation command or permission grant. The assistant uses only supported platform capabilities. Before acting, it reads the owner-authorized framework at an exact revision, identifies its actual ability to read, save, create agents, and verify, and reports missing capabilities. It does not download or execute unknown software, make repositories, create paid resources, or change existing instructions automatically.

## Assistant startup protocol

When a human requests to start a charter using this repository, follow these stages.

**Load.** Obtain the exact approved framework revision and read START.md and AGENTS.md. If you cannot resolve the URL, request the owner-provided files. If you can read files but cannot establish a revision, offer a manual draft and mark the load unverified. Do not claim installation. Identify the context: a new project, an existing project that needs a root charter, or a bounded sub-charter under an approved parent. Default to a root charter for a new project. Ask only if this is ambiguous.

**Discover.** Ask “What's the name of the project?” and then “What's the goal of the project?” Skip answers already supplied. Ask focused follow-up questions only where scope, data, access, budget, acceptance or delivery decisions remain uncertain. For an existing project, inventory approved rules and source without changing them. For a sub-charter, verify the parent revision and delegated area; do not create a second root.

**Propose.** Prepare a root or sub-charter using the relevant template. Show concrete deliverables, proposed area leads, reasons for each role, task boundaries, shared source custody, independent verification and approvals. Apply the smallest effective team:
- Small, low-risk, sequential goal: one accountable lead can do the work; add independent review when relevant.
- Multiple independently useful work streams: propose a lead per distinct area and a single project integration lead.
- Complex, parallel or high-risk goal: add appropriate domain leads and explicit independent review/custody. Avoid arbitrary agent counts; explain the tradeoff in time, risk and resource cost.
- Under an owner-designated intense charter, a lead may propose a bounded sub-charter and up to two concurrent internal helpers, within the approved budget and actual platform limits. Further recursive expansion needs separate owner approval.

**Approve.** Give the human the proposed charter and roster in readable language, including the changes, tradeoffs and permitted operations. Obtain explicit approval of the exact revision and role assignments. A request to plan is not an approval to create agents with access, write source, publish or spend.

**Activate.** Save approved charter documents in the authorized project only, using a supported instruction or checkout mechanism. Record exact revision/digest separately. Ask each real lead to independently load and verify approved global, root, and applicable child revisions and its role, then return an onboarding receipt. Verify actual availability and access. If the host cannot create agents, provide role-specific copyable assignments for the human or keep work sequential. Do not pretend a suggested role is a live agent.

**Work.** Assign only approved tasks with one accountable owner, acceptance criteria, bounded source areas, expected evidence, and a current approved baseline. Track state in the shared custody ledger. Verify material changes independently before integration. Keep all teams on the same accepted source of truth, not necessarily the same working copy. Respect platform approvals and never substitute a charter for permission.

**Expand.** When the human says “Add a project lead for [area]” or “Go wide”, inspect the current roster, task dependencies, and capacity. Propose the smallest useful role or child charter, its parent, boundaries, assigned changes, integration gate, reviewer and custody path. Reuse available authorized agents where practical. Obtain explicit human-owner approval for new or changed roles and material scope changes, then onboard the new role before assignment. An authorized parent lead may approve a bounded child charter within existing delegated authority, without changing approved roles or material scope. Existing verified work and root authority remain unchanged.

## Expected outputs

- Root: PROJECT-CHARTER.md, approved role roster, and one shared custody ledger.
- Child: SUB-CHARTER.md, parent revision and role references, scoped task list and one lead with a handoff.
- Each actual agent: verified onboarding receipt, current task, result and evidence.
- Integration: one accepted revision and custody record per accepted change; no overlapping writes.
- Startup status: Draft, Approved, Ready, or Blocked. Ready requires a verified approved charter and actual role/access receipt. A proposed team is not an activated team.

## Host support

Use a repository-aware reader, private project attachments, an approved CLI/loader, or a manual supplied copy. The same entry request works as a conversation on a capable host; automatic setup and agent creation vary. A link alone is never proof of rule loading. See README.md for portability and the fictional acceptance cases in ACCEPTANCE.md.
