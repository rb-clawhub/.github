# rb-clawhub — Contributing Conventions

Org-wide standards for all MCP repos in the rb-clawhub GitHub organization.

---

## 1. Repo documentation

Every MCP repo should have a top-level `README.md` that gives an
orchestrating agent enough to use the server effectively:

- What the MCP does and when an agent should reach for it
- The tool surface — inline, or linked from a separate `TOOLS.md` /
  `WORKFLOWS.md` / topic-specific file
- Connection info (transport, port, env vars, deploy path)
- Filesystem conventions if the MCP touches shared volumes (canvas, vault, cache)

### Philosophy

OpenClaw orchestrators are general-purpose agents with reasoning plus a
set of MCP tools they compose freely. We deliberately retired the
earlier `SKILL.md` mandate — it sat awkwardly between scripted workflow
and modular tool reference, and the intermediate layer added opacity
without adding agent leverage. The model today is just **agent + MCP
tools**: the agent reads the README and per-tool docstrings, makes
decisions, and invokes tools. Repos document their tools clearly;
agents do everything else.

### Reference pattern: presentation-engine

[presentation-engine](https://github.com/rb-clawhub/presentation-engine)
is the cleanest example of the modular shape repos should converge
toward: `README.md` as the entry point, `TOOLS.md` for the per-tool
surface, plus narrower topic files (`WORKFLOWS.md`, `LIMITATIONS.md`,
`MCP_SETUP.md`, `ARCHITECTURE.md`) as needed. No `SKILL.md`, no
scripted "skill" layer between the tools and the agent.

### Existing SKILL.md files

Several older repos still have `SKILL.md` at the root. These are
**legacy-acceptable** — no rush to migrate. When a repo's docs need
substantive updates anyway, that's the natural moment to redistribute
SKILL.md content into a README + topic-specific files following the
presentation-engine pattern.

---

## 2. Canvas Garbage Collection

### When this applies

If your MCP writes files to the shared canvas volume (`/canvas/<your-mcp-name>/`), you **must** include a `gc_manifest.json` in your repo root.

If your MCP does not write to canvas (e.g., it is a stateless API connector), skip this section.

### What is `gc_manifest.json`

A static JSON file that declares how the GC system should handle your pipeline's files. It classifies every file your pipeline produces into one of four categories:

| Category | Meaning | GC Behavior |
|----------|---------|-------------|
| `intermediate` | Consumed by later stages, regenerable | Deleted after pipeline completion |
| `final` | Primary outputs (PDF, PPTX, DOCX) | Deleted after confirmed upload to SharePoint |
| `keep` | Serves MCP query tools at runtime | Never deleted by GC |
| `never_delete_root` | Pipeline-level shared resources | Never deleted by GC |

### Schema

```json
{
  "pipeline": "<your-mcp-name>",

  "completion_check": {
    "type": "<check_type>",
    "file": "<filename>",
    "required_stage": "<stage_name>"
  },

  "files": {
    "intermediate": ["file1.json", "file2.json"],
    "final": ["output.pdf"],
    "final_patterns": ["outputs/*.pptx"],
    "keep": ["state.json", "query_data.json"],
    "never_delete_root": [".cache.db"]
  }
}
```

### Completion check types

| Type | When to Use | Behavior |
|------|-------------|----------|
| `pipeline_state_stages` | Pipeline has an explicit state file with stage tracking | GC reads `file`, checks if `required_stage` (string) — or any item in `required_stages` (list, any-of) — is in the `stages_completed` array |
| `file_exists` | Pipeline has no state file; completion = output exists | GC checks if `file` exists in the job directory |
| `glob_exists` | Output filenames are dynamic (not known at manifest time) | GC checks if `pattern` matches any files in the job directory |

### Optional fields

| Field | Type | Meaning |
|-------|------|---------|
| `completion_check.required_stages` | `string[]` | Alternative to `required_stage` for `pipeline_state_stages` checks. Any-of match — completion fires if **any** stage name in the list is found in `stages_completed`. Useful for cross-version schema compatibility (e.g. when a stage gets renamed but old job dirs still exist on disk). Cannot be combined with `required_stage` in the same manifest. |
| `input_files_are_intermediate` | `bool` | If `true`, all files in the job root that are not in `final` or `keep` are treated as intermediate (useful when the agent stages input files from SharePoint) |
| `final_patterns` | `string[]` | Glob patterns for final output files (use instead of `final` when filenames are dynamic, e.g. `"outputs/*.pptx"`) |

### The `_uploaded` marker

The `_uploaded` marker is **not your responsibility**. The orchestrating agent creates a zero-byte `_uploaded` file in the job directory after successfully uploading all `final` files to SharePoint. The GC script uses this as the signal to delete finals.

Your pipeline code should never create, read, or depend on `_uploaded`.

### How GC works (for reference)

```
For each job directory in /canvas/<your-mcp-name>/:
  1. Check completion using your manifest's completion_check
     - Not complete → skip entirely
     - Complete → delete intermediate files
  2. Check for _uploaded marker
     - Not present → warn, keep finals
     - Present → delete final files
  3. Never touch keep or never_delete_root files
```

### Keeping your manifest in sync

**You own your manifest.** If you add a new file to your pipeline, classify it in `gc_manifest.json` in the same PR. If you rename a stage referenced in `completion_check`, update the manifest. If you add a new MCP query tool that reads from a file, move that file from `intermediate` to `keep`.

The GC script has zero pipeline-specific logic — it trusts your manifest completely.

---

## 3. Deliverables Convention

### When this applies

If your MCP pipeline produces **final output files** intended for long-term storage (PDFs, PPTX decks, DOCX reports, HTML reports, etc.), those deliverables must be uploaded to SharePoint following the standard path convention.

If your MCP is a stateless connector or only writes transient data, skip this section.

### Standard SharePoint path

All pipeline deliverables live under a shared root on the authenticated user's OneDrive:

```
OpenClaw/Deliverables/{Skill Name}/
```

Where `{Skill Name}` matches the human-readable pipeline name (title case, spaces allowed). Each pipeline owns exactly one subfolder:

| Pipeline | SharePoint Folder |
|----------|-------------------|
| org-chart-reverser | `OpenClaw/Deliverables/Org Charts/` |
| presentation-engine | `OpenClaw/Deliverables/Presentation Engine/` |
| deep-research | `OpenClaw/Deliverables/Research Reports/` |

### File naming

Use the **canvas project slug** (the job directory name) as a subfolder or filename prefix to keep deliverables from different runs distinguishable:

```
# Single-file deliverable (org-chart, deep-research)
OpenClaw/Deliverables/Org Charts/{slug}-org-chart.pdf
OpenClaw/Deliverables/Research Reports/{Topic} - {YYYY-MM-DD}.html

# Multi-file deliverable (presentation-engine)
OpenClaw/Deliverables/Presentation Engine/{slug}/{Title}.pptx
OpenClaw/Deliverables/Presentation Engine/{slug}/{Title}.docx
```

### Upload mechanism

Deliverables are uploaded by the **orchestrating agent** (not the pipeline code) using `ms-graph-mcp.upload_from_canvas()`. The pipeline writes to the canvas; the agent handles delivery. Document the exact `upload_from_canvas` calls in your repo docs (typically a "Post-Pipeline: Delivery" section in your `README.md` — or in `SKILL.md` for legacy repos that still keep one).

### Adding a new pipeline

When adding a new pipeline with deliverables:
1. Choose a descriptive folder name under `OpenClaw/Deliverables/`
2. Document the upload path in your repo docs
3. Update the `ms-graph-mcp` DRIVE LAYOUT documentation to list the new folder
4. Ensure your `gc_manifest.json` classifies outputs as `final` or `final_patterns`

---

## 4. Reference Examples

### Ephemeral job pattern (presentation-engine)

Pipeline runs once, produces a deck, job directory's outputs are fully
deletable after upload. Uses `glob_exists` completion check and
`final_patterns` because output filenames are dynamic (derived from the
LLM-chosen document title at runtime). The source `blueprint.json` is
preserved in `keep` so the deck remains re-renderable post-upload.

```json
{
  "pipeline": "presentation-engine",
  "completion_check": {
    "type": "glob_exists",
    "pattern": "outputs/*.pptx"
  },
  "files": {
    "intermediate": [
      "outputs/blueprint.autofit.json",
      "outputs/intermediary_brain_v1.json",
      "outputs/intermediary_brain_v1_5.json",
      "outputs/intermediary_brain_v2.json",
      "outputs/final_input.txt"
    ],
    "final_patterns": [
      "outputs/*.pptx"
    ],
    "keep": [
      "blueprint.json",
      "outputs/blueprint.json"
    ],
    "never_delete_root": []
  }
}
```

### Persistent workspace pattern (org-chart-reverser)

Pipeline runs iteratively, many files serve MCP query tools permanently.
Job directory is never fully deleted. Note the `required_stages` (plural)
form — the org renamed its terminal stage from `s4_pdf` to `render_pdf`
in v0.2, and the manifest accepts either so legacy job dirs still pass
the completion gate.

```json
{
  "pipeline": "org-chart-reverser",
  "completion_check": {
    "type": "pipeline_state_stages",
    "file": "pipeline_state.json",
    "required_stages": ["render_pdf", "s4_pdf"]
  },
  "files": {
    "intermediate": [
      "employees.json",
      "linkedin_profiles.json",
      "title_buckets.json",
      "theorg_raw.json"
    ],
    "final": [
      "org_chart.pdf"
    ],
    "keep": [
      "pipeline_state.json",
      "pipeline_metadata.json",
      "cleaned.json",
      "ontology.json",
      "title_mappings.json",
      "org_nodes.json",
      "career_edges.json",
      "supplementary_nodes.json",
      "supplementary_hints.json",
      "hints.json",
      "location_normalizations.json",
      "render_payload.json",
      "adjacency.json"
    ],
    "never_delete_root": [
      ".apify_cache.db"
    ]
  }
}
```
