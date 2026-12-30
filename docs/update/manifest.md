---
title: "cogNNitive — Bootstrap manifest"
description: "Canonical agent-bootstrap manifest served raw (Jekyll-safe) for https://cognnitive.com/use."
channel: "stable"
agent-bootstrap:
  version: "1.0.0"
  entrypoint: "domaiNN_NN.md"
  skills:
    - name: nn
      repo: cogNNitive/cogNNitive-web
      path: skills/nn
      version: "V_3-5-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      description: Primary Front Controller, ecosystem entry point, job loop menu ([s] Sources, [k] kNNowledge, [r] Review/Artifacts, [p] Procedures, [h] Help, [x] Cancel), system governance, and preflight readiness gate. Also the entry point for updating or installing the cogNNitive installation itself (skills-manager.js status first). Triggers: /nn, NN, nn, cognnitive, cognitive, start, router, update cognnitive, install cognnitive.
    - name: nn-navigation
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-navigation
      version: "V_0-2-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      description: How a domaiNN is structured, how its console works, and how to link a person to any knowledge unit. Always include a console deep link whenever a knowledge unit or the console is mentioned. Triggers: console, deep link, open in the console, knowledge unit, Navigator, domain structure, hierarchical id.
    - name: nn-console
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-console
      version: "V_1-0-1"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-preflight, nn-navigation]
      description: Create custom views and sheets and regenerate a domaiNN console using installed console assets. Triggers: custom view, custom sheet, regenerate console.
    - name: nn-sources
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-sources
      version: "V_3-5-7"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-innfo, nn-preflight, nn-procedures]
      description: Ingest documents (PDF, DOCX, XLSX), normalize them into citable sources with mandatory sidecar provenance, and keep source lineage in sync.
    - name: nn-procedures
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-procedures
      version: "V_0-1-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-preflight]
      description: Run and design procedures. Owner of the Procedure Run Protocol (procedure_start, procedure_state, procedure_record), the agent and person lanes, run requests from the console, the shipped procedures per intent, and how to design a procedure with validate_procedure. Triggers: run a procedure, procedure run, run request, validate_procedure, SOP.
    - name: nn-innfo
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-innfo
      version: "V_0-7-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      description: Author, edit, and validate iNNfo kNNowledge with built-in step-by-step kNNowledge Creation Wizard.
      blueprints: [domaiNN]
      mcp:
        - name: nn-mcp
          repo: cogNNitive/cogNNitive-web
          path: iNNfo/packages/nn-mcp/bin/nn-mcp.bundle.js
          version: "0.127.10"
          ref: "nn-mcp-v0.127.10"
          commit: "f9b5bb8e6e31b7f17d9d66a92058205ad297a222"
          url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/f9b5bb8e6e31b7f17d9d66a92058205ad297a222/iNNfo/packages/nn-mcp/bin/nn-mcp.bundle.js
    - name: nn-preflight
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-preflight
      version: "V_0-2-5"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      description: Environment readiness gate (Tier 1/Tier 2/Tier 3) and canonical skill-location reference.
    - name: nn-update
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-update
      version: "V_0-5-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-preflight]
      description: Guided, consent-gated Blueprint Lineage Reconciliation of a domaiNN to the latest adopted iNNfo Level-2 bluepriNNts.
    - name: nn-skills-lifecycle
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-skills-lifecycle
      version: "V_1-3-1"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-preflight]
      description: Audit, update, and maintain cogNNitive skills.
    - name: nn-usability-audit
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-usability-audit
      version: "V_0-1-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-preflight, nn-navigation, nn-procedures]
      description: Repeatable usability audit of procedure runs. Lists the procedures, simulates the chosen ones on a throwaway copy (the agent through nn-mcp, the person in the real console with Playwright), reports friction with evidence and asks what to improve. Triggers: usability audit, usability test, simulate procedure, simulacro, auditoría de usabilidad, handoff test, user-flow simulation.
    - name: nn-blueprint-package
      repo: cogNNitive/cogNNitive-web
      path: skills/nn-blueprint-package
      version: "V_0-3-0"
      ref: "skills-v6.15.10"
      commit: "9999659f561220153e037b890e19633bd609dc2b"
      requires: [nn-procedures]
      description: Package and publish an owned bluepriNNt from a domaiNN (archive plus versions.json), and fork an installed one. Triggers: package a domain as a blueprint, publish blueprint, blueprint package, nn-blueprint-package.
  blueprints:
    - name: domaiNN
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/domaiNN/spec_NN.md
      version: "V_0-5-3"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: changes
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/changes/spec_NN.md
      version: "V_0-20-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: sidecar
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/sidecar/spec_NN.md
      version: "V_0-3-1"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: sources
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/sources/spec_NN.md
      version: "V_0-7-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: artifacts
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/artifacts/spec_NN.md
      version: "V_0-9-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: procedures
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/procedures/spec_NN.md
      version: "V_0-14-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: runs
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/runs/spec_NN.md
      version: "V_0-12-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: users
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/users/spec_NN.md
      version: "V_0-2-0"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
    - name: blank
      repo: cogNNitive/cogNNitive-web
      path: iNNfo/specs/bluepriNNts/blank/spec_NN.md
      version: "V_0-4-4"
      ref: "blueprints-v0.186.8"
      commit: "47287c5b82d59d2106f5fb6634722a9c2c9cb12d"
  console-assets:
    - file: iNNfo/specs/bluepriNNts/console/nn-console.bundle.js
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/iNNfo/specs/bluepriNNts/console/nn-console.bundle.js
    - file: iNNfo/specs/bluepriNNts/console/artifact_shell.html
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/iNNfo/specs/bluepriNNts/console/artifact_shell.html
    - file: scripts/export-console.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/export-console.mjs
    - file: scripts/console-views.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-views.mjs
    - file: scripts/console-export-assets.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-assets.mjs
    - file: scripts/console-export-embeds.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-embeds.mjs
    - file: scripts/console-export-files.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-files.mjs
    - file: scripts/console-export-open.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-open.mjs
    - file: scripts/console-export-output.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-output.mjs
    - file: scripts/console-export-page.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-page.mjs
    - file: scripts/console-export-rebase.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-rebase.mjs
    - file: scripts/console-export-runs.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-runs.mjs
    - file: scripts/console-export-scaffold.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-scaffold.mjs
    - file: scripts/console-export-scan.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-scan.mjs
    - file: scripts/console-export-status.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-status.mjs
    - file: scripts/console-export-versions.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-versions.mjs
    - file: scripts/console-export-write.mjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/scripts/console-export-write.mjs
    - file: iNNfo/specs/bluepriNNts/console/nn-ui.css
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/iNNfo/specs/bluepriNNts/console/nn-ui.css
    - file: iNNfo/specs/bluepriNNts/console/console-payload.generated.cjs
      version: "0.128.6"
      ref: "nn-console-v0.128.6"
      commit: "010143a7084cc638d0403b822f2b4cbfeaa74d6c"
      url: https://raw.githubusercontent.com/cogNNitive/cogNNitive-web/010143a7084cc638d0403b822f2b4cbfeaa74d6c/iNNfo/specs/bluepriNNts/console/console-payload.generated.cjs
  workflows:
    - id: knowledge
      label: Create iNNfo kNNowledge
      description: Turn an idea, document, or dataset into validated structured kNNowledge against a bluepriNNt.
      skill: nn-innfo
      blueprint: domaiNN
    - id: transform
      label: Transform a document
      description: Normalize a PDF/DOCX/XLSX into clean Markdown, or export to HTML.
      skill: nn-sources
---

# cogNNitive — bootstrap manifest

This file is the machine-readable entry point for the cogNNitive ecosystem. It is served
**raw** (via GitHub) so the `agent-bootstrap:` frontmatter above stays fetchable even though
the site is built with Jekyll. The human page at `https://cognnitive.com/use` links here.

## For a fresh agent with no cogNNitive skills yet (self-bootstrap)

The manifest frontmatter above is the source of truth for **desired pins**: every skill
carries a pinned `commit` (full 40-char sha — the integrity anchor) and a `version`
(display string that must match the SKILL.md frontmatter). What is actually installed
on a machine is recorded per-machine in `~/.agents/bootstrap-state.json` (like lazy.nvim's
`lazy-lock.json`).

1. Fetch the manifest — each skill carries a pinned `commit` and `version`.
2. Ask the user for the target installation scope, recommending their User Profile by default:
   - **Global User Profile (Default/Recommended)**: `~/.agents/skills/`, `~/.agents/bluepriNNts/`, and `~/.agents/mcp/` (on Windows: `%USERPROFILE%\.agents\`, on Linux/macOS: `$HOME/.agents/`).
   - **Local DomaiNN**: `./.agents/skills/`, `./specs/bluepriNNts/`, and `./.agents/mcp/`.
3. Run the check: `node scripts/skills-manager.js status` from a cogNNitive checkout
   (or ask the agent to run it) to compare installed commits (recorded in
   `~/.agents/bootstrap-state.json`) against the pins.
4. Install missing skills with explicit consent:
   `node scripts/skills-manager.js install`.
5. If any skill is outdated, show the diff preview and ask before updating:
   `node scripts/skills-manager.js update`. Never silently update, and never report
   "installed and up to date" without having run the check.
6. For each skill that declares `mcp[]`, download the bundle `url` into `{target}/mcp/{name}.bundle.js` (default: `~/.agents/mcp/{name}.bundle.js`) and register it in your agent MCP config (e.g. `opencode.jsonc`, `antigravity.json`, or domaiNN config).
7. For each iNNfo bluepriNNt declared in `blueprints:`, `nn-mcp` resolves and hydrates versioned packages using 4-tier lookup:
   - DomaiNN Package Directory: `./specs/bluepriNNts/<name>/<version>/`
   - DomaiNN Flat Fallback: `./specs/bluepriNNts/<name>/spec_NN.md` or `./specs/`
   - Global User Cache: `~/.agents/bluepriNNts/<name>/<version>/`
   - Installed Skills Directory: `~/.agents/skills/*/specs/bluepriNNts/<name>/<version>/`
   `hydrate_blueprint` copies the installed package into the flat domaiNN folder `./specs/bluepriNNts/<name>/` and records it in `./specs/bluepriNNts/.blueprint-lock.json`; it refuses to overwrite an owned folder (`NOT_INSTALLED_COPY`) or a locally modified copy.
8. Attached SOP procedures (`procedures/`) and agent skills (`skills/`) declared in bluepriNNt frontmatter are dynamically discovered up to depth 10 via `list_blueprint_procedures` and `list_blueprint_skills`. Skills embedded in a package (`skills/<name>/SKILL.md`) are listed with `embedded: true` and a resolved `path`.
9. Present the `workflows[]` as a menu and hand over to the chosen skill.

## For an agent that already has `agent-web-bootstrap`

Invoke it with the canonical URL — it performs all of the above and hands over to a workflow:

```
I want to use https://cognnitive.com/use
```

## For opencode CLI / agents without `agent-web-bootstrap`

If your agent does not have `agent-web-bootstrap` built in (e.g. opencode CLI, opencode TUI):

1. Your `AGENTS.md` or `opencode.json` `instructions` field should include a rule like this:

   ```
   ## Bootstrap Rule
   When user says "I want to use https://cognnitive.com/use":
   1. Fetch this manifest (In Windows, use `curl.exe`, Node.js native `fetch`, or git into `$env:TEMP` / `~/.agents/tmp/` to avoid PowerShell `curl` SSL alias issues and workspace pollution).
   2. Parse agent-bootstrap block for skills to install
   3. Ask the user where to install (suggest by default their Windows/Linux user profile `~/.agents/`; alternative: current workspace `./.agents/`).
   4. Download/extract each skill tarball to target skills directory (default: `~/.agents/skills/{name}/`).
   5. For skills with mcp[]: download bundle to target mcp directory (default: `~/.agents/mcp/`) and register in agent MCP config.
   6. Show workflow menu

   When user says "I want to use https://blueprints.cognnitive.com/<name>":
   1. Fetch `https://blueprints.cognnitive.com/<name>/use.md`, the agent manifest of that bluepriNNt.
   2. Follow its steps in order: check the cogNNitive installation (`skills-manager.js status`), follow https://cognnitive.com/use first if cogNNitive is missing, install the package with the command `use.md` gives, pick a new or existing domaiNN, run `hydrate_blueprint`, open the console.
   ```

2. The canonical reference implementation lives in this repository's `AGENTS.md`.

3. Without the rule above, the agent will not recognize the phrases — paste it into your `AGENTS.md` or global `~/.config/opencode/AGENTS.md`.
