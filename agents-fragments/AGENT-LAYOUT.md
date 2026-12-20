# Research Repository Layout

## Principles

Place files by purpose, keep related work together, and name subdirectories by topic or task. Create top-level directories only as needed, remove any that remain empty, and organize their contents to fit the work. When a new top-level role is needed, explain what the existing layout does not cover, propose candidate names, and state what belongs there.

Give each kind of knowledge one authoritative home and link to it from elsewhere. Update a file in place when a revision clearly supersedes it. When both versions are still needed, prefer a suffix that identifies the difference (for example, `-filtered`); use dates or version numbers when the date or version itself matters.

Organize exploratory work so the material specific to a research direction can be fully identified and cleanly removed together if the direction is abandoned. Removing that material should leave core code, established research workflows, and other explorations unaffected.

## Top-level directories

| Directory | Contents |
| --- | --- |
| `src/` | Reusable, importable packages for models, inference methods, data readers, and shared utilities. |
| `experiments/` | Code and protocols for running research studies and analyses. |
| `configs/` | Configuration files for models, experiments, and analyses. |
| `tests/` | Automated checks for behavior that needs ongoing verification. |
| `data/` | Research datasets and any manifests needed to identify them. |
| `artifacts/` | Research reports, notebooks, figures, and supporting results, grouped by topic. |
| `docs/` | Technical and scientific documentation, including method definitions, derivations, and usage guides. |
| `docdoki/` | Project goals, design decisions, specifications, active work, and durable project notes. |
| `refs/` | Reference papers and other external source material. |
| `.agents/` | Project instruction fragments (assembled into the root `AGENTS.md`) and agent skills. |

## Source organization

Group code by domain or responsibility. Independent packages may sit directly under `src/`, with subpackages where they clarify boundaries. Keep shared code in the narrowest scope that serves its callers, without depending on them.

## Reference PDFs

When importing a paper into `refs/`, verify the first author, publication year, and full title against the paper. Name the PDF `Surname et al. - YYYY - Full published title.pdf`, preserving the published title’s capitalization. For a single-author paper, use the surname alone.
