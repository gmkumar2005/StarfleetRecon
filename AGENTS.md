---
name: AGENTS
description: Common Agent Execution Boundaries
version: 2.2
---

# AGENTS.md

## 1. Project Scope

All project deliverables must be Markdown (`.md`) documents.

All project changes and deliverables must be contained under `artifacts/`. Each specialist-role must create its artifacts using this directory template:

`artifacts/{epic-slug}-{epic-id}/{role-name}/`

Replace `{epic-slug}` with the parent Epic's slug and `{role-name}` with the assigned specialist-role name.

Do not place project deliverables elsewhere in the repository.

## 2. Work Boundaries

The project is limited to research, analysis, evaluation, and documentation.

The following activities are outside the project scope:

- Source code creation or modification.
- Software or feature implementation.
- Creation of standalone design or architecture artifacts.
- Development, build, or deployment activities.
- Modification of application implementations or infrastructure.

## 3. Task Execution Rules

- Before starting an assigned Bead, identify its parent Epic and check the Epic's current status using the BR interface.
- If the parent Epic is `open`, transition it to `in-progress` using BR before proceeding.
- For any other Epic status, proceed with the assigned task.
- Before starting work, inspect the assigned Bead for recommended skills and suggested MCP services. Review and consider these recommendations when selecting the capabilities needed for the task.
- Record findings and recommendations in the role's designated artifact directory. Clearly label recommendations and assumptions; do not describe them as approved decisions.
- Restrict modifications to the assigned task's artifacts and explicitly authorized project files.

## 4. Artifact Provenance and Versioning

Every newly created Markdown artifact must include YAML front matter containing:

```yaml
---
title: Artifact Title
created_by: specialist-role
bead: bead-slug
created_at: YYYY-MM-DDTHH:MM:SSZ
version: 1.0
updated_by: specialist-role
updated_at: YYYY-MM-DDTHH:MM:SSZ
---
```

Apply the following rules:

- `title`: Descriptive artifact title.
- `created_by`: Specialist-role that originally created the artifact.
- `bead`: Slug of the Bead under which the artifact was created.
- `created_at`: Original creation timestamp in UTC using ISO 8601.
- `version`: Start at `1.0`. Increment when the artifact is substantively amended.
- `updated_by`: Specialist-role responsible for the latest substantive amendment.
- `updated_at`: Timestamp of the latest substantive amendment in UTC.

When amending an existing artifact:

- Preserve its original `created_by`, `bead`, and `created_at` values.
- Update `version`, `updated_by`, and `updated_at`.
- Do not remove or rewrite existing provenance metadata.
- Preserve the original authorship even when another specialist-role performs subsequent amendments.

## 5. Filesystem and Data Access Restrictions

Agents must not access:

- `.git/`
- `.beads/`
- `.ntm/`
- `.omp/`

Direct database access is prohibited, including SQL queries, SQLite commands, database connections, and scripts or tools that read or modify these databases.

Use only the designated interfaces for BR (Bead operations) and BV (Bead inspection and visualization). Do not bypass these interfaces through filesystem, database, shell, or API access.

## 6. Completion and Handover

Complete assigned work only when its acceptance criteria are met and the resulting work is documented.

If work cannot be completed, preserve the progress and provide an accurate handover covering its status, outstanding work, and blockers. Do not report incomplete work as complete.

---

Every agent must follow these boundaries and leave assigned work in a state that supports reliable continuation.
