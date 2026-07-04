# Agent Atelier

A small meta-toolkit that **authors and audits custom agents and skills** to one house standard — for both **GitHub Copilot** and **Claude Code**. It is itself made of those agents: two builders that interview you and generate files, and two reviewers that read those files and report what to fix. The two tracks share one philosophy and one house standard; they differ only in the host conventions they target.

Everything here is **static** — it works on the *definition files*, not on a running agent. That shapes both what it's good at and what it can't do (see [Scope & limits](#scope--limits)).

---

## What's in the box

The same four roles ship for each host. Pick the track that matches your tool.

**Copilot track** — under `.github/agents/` (files are `<name>.agent.md`):

| Agent | Role |
|---|---|
| `agent-builder` | Interviews you one question at a time and generates a custom agent (`.github/agents/<name>.agent.md`). |
| `agent-reviewer` | Audits an existing agent against the house standard; reports findings by severity, or applies fixes on request. |
| `skill-builder` | Generates a Copilot Agent Skill (`.github/skills/<name>/SKILL.md`) — **procedural** or **reference/spec**. |
| `skill-reviewer` | Audits an existing skill (either kind). |

**Claude Code track** — under `.claude/agents/` (files are `<name>.md`):

| Subagent | Role |
|---|---|
| `agent-builder` | Interviews you one question at a time and generates a Claude Code subagent (`.claude/agents/<name>.md`). |
| `agent-reviewer` | Audits an existing subagent against the house standard; reports findings by severity, or applies fixes on request. |
| `skill-builder` | Generates a Claude Code Agent Skill (`.claude/skills/<name>/SKILL.md`) — **procedural** or **reference/spec**. |
| `skill-reviewer` | Audits an existing skill (either kind). |

Plus an **SDLC track** (early pilot, Copilot-only for now) under `.github/skills/` and `.github/sdlc/`:
- `apply-sdlc-conventions` (build-time skill), `load-sdlc-artifacts` (input-loader skill)
- `source-map.schema.yaml` — an index of a project's SDLC **artifact documents** (requirements, specs, architecture, api, design, …) that stage agents read to locate inputs
- `lld-generator` — the pilot stage agent (generates a low-level design from upstream artifacts)

---

## Using it in your project

1. **Copy the track you want** into your repository:
   - Copilot → `.github/agents/` (and, for the SDLC track, `.github/skills/` and `.github/sdlc/`).
   - Claude Code → `.claude/agents/`.
2. **Open the repo in the matching host.** Copilot custom agents appear in the Copilot Chat agent picker; Claude Code subagents are auto-delegated from their `description` and can be called explicitly with `@agent-agent-builder` (or by asking to "use agent-builder").
3. **To create** an agent/subagent or skill — invoke `agent-builder` (or `skill-builder`) and describe, in as much or as little prose as you like, what you want. It asks the smallest number of questions needed to remove ambiguity, then writes the file. Say *"use defaults"* to skip ahead.
4. **To review** — invoke `agent-reviewer` (or `skill-reviewer`) and point it at a file (e.g. *"review `.claude/agents/deploy.md`"*). It returns a severity-grouped report. Add *"and fix the blockers"* to have it apply the minimal edits.

The builders are interactive by design (they interview). The reviewers run autonomously and just report.

---

## What the reviewers check

Both reviewers judge **conformance** *and* **whether the thing would actually work predictably** — not just structure. Concretely:

- **Structure & frontmatter** — required fields, section set and order, file purity (no stray scaffolding). `tools` and `model` are optional; an output section may be `## Output` or `## Output format`.
- **Internal consistency** — every input is consumed, every output value/enum is reachable, and the description, process, and output don't contradict each other.
- **Output definition** — output is a concrete shape, structured for its consumer (deterministic/parseable for an agent, readable for a human).
- **Flow soundness & completeness** — steps connect; error/edge/failure handling is present; loops and retries are bounded with an explicit *done* and *give-up/escalate* condition; error paths say what to do next, not just emit a code.
- **Context economy** — flags text bloat, and work that should run *isolated* (a subagent or forked skill) instead of loading heavy content into the agent's context; flags overly nested/complex logic.
- **Decomposition** — flags a step that readability or reusability would move into a skill, or a complex procedure that should become its own subagent.
- **Dependency integration & composition conflict** — a referenced skill/subagent must exist and match its contract, *and* the agent's constraints, its skills, and its subagents must not contradict one another.
- **Naming discipline** — flags generic names (`data`, `id`, `result`) and inconsistent naming across siblings.
- **Skills** — recognizes two kinds: *procedural* (Inputs → Procedure → Output) and *reference/spec* (a checklist/template/standard with no executable procedure), and judges each against its own contract.

Findings come out as **Blocker / Should-fix / Nit** with `file:line` locations and a concrete fix each — no numeric score.

## The house standard (what generated files look like)

- Frontmatter, then body: **Constraints → Inputs → Process → Output → (optional Examples)**. No title or intro that merely restates the description.
- Written as **directives** — imperative, one rule per line, reachable enums; every advertised output tied to a step that produces it.
- **Least privilege** tools; an agent that only delegates to subagents grants just the delegation tool.
- Skills are model-invoked from their `description`, so that line is written to be specific and trigger-worthy.

The standard is one philosophy expressed in each host's dialect. The two tracks differ only where the hosts do:

| | Copilot track | Claude Code track |
|---|---|---|
| Agent file | `.github/agents/<name>.agent.md` | `.claude/agents/<name>.md` |
| Skill file | `.github/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` |
| `tools` | quoted lowercase array (`["read", "search", "edit"]`) | comma-separated capitalized names (`Read, Grep, Glob, Edit`) |
| Subagent handoff | `agents:` / `handoffs` | the `Agent` tool (nested subagents) |
| Context isolation | `context: fork` skill | `context: fork` skill **or** a separate subagent via `Agent` |
| Skill invocation | Copilot auto-loads from `description` | Claude auto-loads from `description`; `Skill` tool / `/name` |

---

## Scope & limits

Worth knowing before you rely on it:

- **Static only.** It reads definition files; it never runs the agent or exercises its behavior. Failures that only surface at runtime (a tool that errors in practice, a prompt the model misreads) are outside its reach. It reasons about *predictability*, it doesn't *measure* it.
- **Two hosts, per-track.** The Copilot track targets `.github/agents/*.agent.md` and `.github/skills/`; the Claude Code track targets `.claude/agents/*.md` and `.claude/skills/`. Run a track's reviewer only against files in its own convention — pointing the Claude reviewer at a Copilot `.agent.md` (or vice versa) will produce false "violations."
- **Skill invocation is soft.** Both hosts decide when to load a skill from its `description`; nothing here can guarantee a skill fires at the right moment.
- **The reviewers are LLM-driven and advisory.** Findings cite `file:line`, but they can occasionally over- or under-flag; treat a report as a strong first pass, not a verdict. Sanity-check before mass-applying fixes.
- **Deliberately out of scope.** Persona/tone consistency; numeric scoring; behavioral/eval test harnesses; and several situational checks left out to avoid noise (output pagination/verbosity limits, prompt-injection hygiene, instruction-altitude calibration, example canonicality). These are real dimensions — they're just not here.
- **The SDLC track is a pilot, and Copilot-only.** One stage (`lld-generator`) is proven end-to-end; the rest of the lifecycle isn't built yet, and the track hasn't been ported to Claude Code. The "source map" is an artifact-document index, not a full stage/orchestration manifest.
- **Some frontmatter is host-divergent.** Optional fields differ between hosts (and, within Copilot, between the GitHub cloud agent and the VS Code surface); validate against your target.

---

## Conventions

- **Skills are actions → verb-first** (`load-sdlc-artifacts`) for procedural skills; a **noun phrase** for reference/spec skills. **Agents are roles → nouns** (`agent-reviewer`).
- Files are self-contained: a generated agent bakes its logic inline and depends on another artifact only through an explicit skill call or subagent handoff.
