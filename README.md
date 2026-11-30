# clients

Client engagement lifecycle for Claude (Cowork + Claude Code): start, status, QA.

The plugin covering the full arc of a client engagement — from kickoff through
weekly status updates to shipping a reviewed deliverable. Renamed from
`project-setup`, 2026-09-15 — absorbs the retired `client-status` plugin and
ops's `/review-deliverable`.

## What it does

- **`/project-setup`** — a contract comes back signed, you run this. Starts from
  the executed contract (verifies it's actually signed, not a draft), extracts
  terms, and asks only about what the contract doesn't answer. Then executes one
  confirmed plan: it creates and files the Drive folder structure itself,
  writes the phased project plan and immediate next step into the cortex client
  node — the public, portable project record, not a Claude Project — initializes a
  memory node (if `cortex` is installed), and hands off to companion plugins and
  connected apps. If `admin` has a billing register, adding the project to it —
  with one to-bill line per contract line — is a required step of the plan, and
  an amendment updates those same rows. Respects **access zones** throughout — financial data never
  lands in the contractor-visible project folder. No executed contract yet →
  **prep mode**: builds the full plan, writes nothing. Supports `--dry-run`.
- **`/client-status`** — drafts a weekly client-facing status update from
  recent activity.
- **`/review-deliverable`** — a structured QA pass on a client deliverable
  (deck, doc, spreadsheet, one-pager) against your brand guide and the
  original brief. Returns location-tagged findings ranked by severity, plus a
  ship/no-ship verdict. For SOWs, also checks against your derived SOW format
  template.
- **`/sow`** — turns a proposal into a finished Statement of Work in your
  house format. No format is hardcoded — `/setup-projects` derives it from a
  sample SOW you've already sent a client (fonts, colors, table styling,
  section order, boilerplate vs. engagement-specific clauses). Supports
  `--client`, `--phase`, and `--amendment` (for addenda to an existing
  SOW/MSA).

**Independent check (0.9.0+).** `/sow` and `/client-status` have the cortex `verifier` agent check the draft against its sources before you see it as ready: figures and dates against the proposal for a SOW, each statement against the week's evidence for a status update. Failures are shown with the evidence and are never fixed silently. Without cortex the draft is labeled "Not independently checked".

The SOW scripts declare `python-docx` through PEP 723. Run them with `uv run`
for an isolated dependency environment; `scripts/requirements-sow.txt` is the
fallback for hosts without `uv`. ChatGPT and Codex use their document-artifact
renderer when available and must visually review every rendered page before
delivery.

## Install

Recommended: via the [BrightWayAI marketplace](https://github.com/BrightWayAI/nucleus).

```
/plugin marketplace add BrightWayAI/nucleus
/plugin install clients@nucleus
```

## First-time setup

Run `/setup-projects`. Captures:

- **Identity** — you, your company, what you do
- **Offerings** — your service offerings, with names, durations, and which template applies to each
- **Drive layout** — where Active Clients lives, folder structure preferences
- **Access zones** (required) — which Drive locations are `finance` (restricted),
  `pipeline` (restricted), and `project` (open/contractor-visible); financial data
  can never be written into `project`
- **Naming conventions** (required) — client folder name, engagement folder
  pattern, executed-contract and superseded-draft file patterns, Scope Brief file
  name, date format — can be inferred from your existing Drive and confirmed
- **Memory** — whether cortex is installed (drives whether memory init runs)
- **Communication defaults** — your default cadence for client comms
- **Sample SOW** — a .docx (preferred), Drive link, or PDF of an SOW you've
  already sent a client, used to derive `/sow`'s house format. Skippable;
  `/sow` falls back to generic default styling until you provide one. Run
  `/setup-projects --add-sample` later to merge in a second sample, or
  re-run the section to replace it.

Run `/setup-status` to configure `/client-status`.

`/review-deliverable` reads brand/CRM config from `ops.user-context.md`
cross-plugin (same pattern `growth` uses) — no separate setup step.

Saved to `<config-root>/plugins/clients.user-context.md`,
`<config-root>/plugins/clients-status.user-context.md`, and (if a sample SOW
was captured) `<config-root>/plugins/clients.sow-template.md`.

## Customizing templates

The plugin ships with **starter templates** in `references/templates/`:

- `drive-structure.md` — the evergreen client/engagement folder layout
- `project-plans.md` — phased delivery plans per offering
- `status-template.md` — weekly status update structure

Copy any template you want to customize into
`<config-root>/plugins/clients/templates/`. Bundled references remain immutable.

## Companion plugins

- **cortex** — for memory node initialization. If not installed, `/project-setup` skips that output.
- **growth** — provides `pipeline-analyst` for reviewing recently-signed deals; if growth isn't installed, note "Growth not installed; pipeline analysis skipped."
- **ops** — brand/CRM config that `/review-deliverable` reads.

Works without them.

## What's inside

```
.claude-plugin/plugin.json
commands/
  project-setup.md           New-engagement interview + generation workflow
  setup-projects.md          Plugin configuration interview (+ SOW sample capture)
  client-status.md           Weekly client status draft
  setup-status.md            Client-status configuration interview
  review-deliverable.md      Deliverable QA pass
  sow.md                     Proposal → Statement of Work in your house format
skills/
  project-setup/SKILL.md     Auto-fires on new-engagement phrases
  setup-projects/SKILL.md    Auto-fires on setup phrases
  client-status/SKILL.md     Auto-fires on status-update phrases
  setup-status/SKILL.md      Auto-fires on client-status setup phrases
  review-deliverable/SKILL.md Auto-fires on QA/review phrases
  sow/SKILL.md                Auto-fires on "draft an SOW" phrases
scripts/
  sow_extract.py              docx → FORMAT SPEC + SECTION SKELETON (python-docx)
  sow_build.py                Renders structured JSON to .docx from the derived spec
  requirements-sow.txt        Dependency fallback for hosts without uv
references/
  user-context.template.md              Project-setup config structure (committed)
  client-status-user-context.template.md Client-status config structure (committed)
  sow-format-default.md                 Generic SOW styling, used only absent a sample
  sow-content-schema.md                 Deterministic JSON input contract for the builder
  templates/
    drive-structure.md       Evergreen client/engagement folder layout (committed; user-editable)
    project-plans.md         Phased plans per offering
    status-template.md       Weekly status update structure
```

## Testing the SOW runtime

```bash
uv run --with python-docx==1.1.2 python -m unittest discover -s tests -v
```

For release QA, also build a DOCX, render every page through the host's
document renderer, and visually inspect the table, signature block, and
footer/page-number field.

<!-- OPENAI-SUPPORT:START -->
## ChatGPT and Codex

Clients ships as a native OpenAI plugin as well as a Claude plugin. In
ChatGPT desktop Local Work, enable **Clients** and ask naturally or mention
`@Clients`. In Codex, use natural language or the namespaced skills exposed
by the plugin. Claude slash-command names in this README remain workflow aliases.

All hosts resolve the same `<config-root>` used by Cortex, so Claude, ChatGPT desktop,
and Codex can share identity, voice, memory, and per-plugin settings without copying
them. The installed plugin directory is read-only at runtime. See
[`references/openai-portability.md`](references/openai-portability.md) for capability
mapping, connector checks, permissions, and honest degraded behavior.

Import the full catalog from
[`BrightWayAI/nucleus`](https://github.com/BrightWayAI/nucleus); Nucleus is the master
marketplace, while each plugin remains independently installable.
<!-- OPENAI-SUPPORT:END -->


## License

MIT.
