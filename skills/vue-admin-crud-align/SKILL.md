---
name: vue-admin-crud-align
description: Align Vue 3 and Element Plus admin CRUD modules with an existing reference module and a user-provided field list. Use when asked to imitate one module while modifying another, update CRUD fields, or keep API types, create/edit forms, search forms, tables, detail dialogs, dictionaries, related selects, dates, and file uploads consistent in Yudao-style Vue admin projects.
---

# Vue Admin CRUD Alignment

## Goal

Use the reference module for structure and project conventions while treating the user's field list and explicit exceptions as the source of truth. Complete the target module consistently across every requested CRUD surface.

## Establish scope

1. Read repository and nested `AGENTS.md` instructions.
2. Inspect Git status and preserve unrelated or pre-existing changes.
3. Locate the reference module, target module, API definitions, route, shared components, dictionaries, and related-data APIs.
4. Identify explicit exclusions such as “keep the search form unchanged” or “do format checks only.” Apply the latest user instruction when it changes an earlier exclusion.
5. Ask only when the reference or target cannot be located reliably or a missing choice would materially change the result.

## Build a field coverage matrix

Before editing, map every requested field across applicable surfaces:

| Concern | Record |
| --- | --- |
| Data | API property, type, primary key, related IDs and names |
| Form | Component, validation, default value, relation backfill |
| Search | Query property, appropriate control, backend value format |
| List | Column visibility, formatter, Chinese dictionary label |
| Detail | Display label, formatter, attachment preview |
| Transform | Date, dictionary, file, array/string, ID compatibility |

Use this matrix again after editing. Do not consider the task complete while an applicable surface is missing a requested field.

## Implement in layers

### API and data model

- Update the target API interface to the requested fields and realistic types.
- Preserve compatibility fields such as `id` and a business-specific primary key when existing responses use both.
- Remove obsolete generated fields only when the requested field set replaces them.

### Create and edit form

- Reuse the reference module's controls, validation style, width classes, and loading behavior.
- Use searchable related-data selects instead of raw ID inputs when a project API already exists.
- Backfill related names and parent organization IDs/names before submission.
- Use dictionary options for enum fields and restrict options when the user provides an allowed subset.
- Use the project's existing file component for file fields; preserve its string/array model convention.

### Search form

- Align search fields with the current business field set unless the user excludes the search form.
- Include fields that are meaningful query conditions. Do not add attachment or internal-ID searches without an explicit requirement.
- Use related-data selects for project or organization IDs and dictionary selects for enums.
- Remove obsolete and duplicate query properties when the search form is being aligned.
- Keep reset and Enter-to-search behavior consistent with nearby modules.

### List

- Show the requested business fields and hide internal IDs unless explicitly requested.
- Render enums as Chinese labels with the project's dictionary component or helper.
- Render dates with the requested display precision.
- Render file fields as preview links and support comma-separated strings or arrays as required by the existing upload component.
- Preserve selection, pagination, permissions, import/export, edit, and delete behavior.

### Detail dialog

- Add or update a detail dialog by following the reference module's layout and loading pattern.
- Display user-facing names rather than internal IDs by default.
- Apply the same dictionary, date, empty-value, and attachment-preview rules as the list.
- Add the detail action without changing unrelated interaction flows.

## Standard transformations

- Display date-only values as `YYYY-MM-DD` when requested, while submitting `YYYY-MM-DD HH:mm:ss` through the date component's value format.
- Normalize timestamps returned as strings, numbers, or dates before binding them to date controls.
- Use the repository dictionary source for both options and Chinese display labels.
- Prefer existing components such as `UploadFile2`, `dict-tag`, project selects, and shared URL helpers over new implementations.
- Copy patterns from the reference module, not its obsolete business fields.

## Change discipline

- Make the smallest cohesive change across the target module.
- Do not change unrelated business logic, APIs, data structures, permissions, or workflows.
- Do not overwrite user changes. Incorporate overlapping edits when their intent is compatible; report conflicts when it is not.
- Avoid broad CSS overrides and unnecessary refactors.

## Validation safety

- Never run `pnpm install`, `pnpm i`, `npm install`, `yarn install`, or equivalent dependency installation unless the user explicitly authorizes it.
- Never use commands such as `pnpm exec` when they may auto-install missing dependencies.
- When a formatter already exists locally, invoke its verified executable directly and only on changed files.
- If no formatter is safely available, run `git diff --check` and report the limitation.
- Run only the checks authorized by the user. Do not start a server, build, type-check, or run tests when the user requested format validation only.
- Inspect the final diff and Git status. Ensure generated caches or temporary artifacts are not left in the repository.

## Report

State the fields and surfaces changed, the reused project patterns, the validation performed, and any visual or runtime verification limitation. Mention unexpected temporary artifacts or blocked checks explicitly.
