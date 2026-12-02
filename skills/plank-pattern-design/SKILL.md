---
name: plank-pattern-design
description: >-
  Use when designing, customising, or ordering a piece of furniture with Plank & Pattern over MCP:
  searching the catalogue, creating or updating a project, authoring or fixing an original .kdl
  design, checking compiler diagnostics, or exporting a cut sheet and fabrication pack.
compatibility: >-
  Requires the Plank & Pattern remote MCP server at https://plankpattern.co/mcp (OAuth 2.1 sign-in
  with pnp:read and pnp:author scopes).
---

# Designing furniture with Plank & Pattern

> **Requirement:** This skill requires a connection to the Plank & Pattern remote MCP server
> (`https://plankpattern.co/mcp`, OAuth 2.1 sign-in). Read `pnp://` links below with your host's
> MCP resource reader; if your host does not expose MCP resources, call the `language_get` tool
> instead.

Use this workflow whenever a person wants to design, customise, save, or export a piece of
wooden furniture through the Plank & Pattern MCP server. Never guess design-language syntax from
memory: look it up in the server's `pnp://` resources first.

## 1. Try the catalogue first

Before writing an original `.kdl` file from scratch, check whether the house catalogue already
has a parametric design that fits:

1. Call `catalogue_search` with the furniture type, style, or keywords.
2. Call `catalogue_get` for promising matches to inspect parameters, ranges, materials, and
   joinery.
3. Call `project_create_from_catalogue` with the chosen design slug, parameter overrides, and
   project name (when signed in, the owner email defaults to the caller's account).
4. Give the person the returned `project_url` so they can view the piece in 3D.

To work with an existing project:

- List the caller's projects with `project_list` and inspect one with `project_get`.
- Adjust parameter overrides on a catalogue project with `project_update_params`.
- Record build notes with `project_diary_add`.
- Export a cut sheet or fabrication pack with `project_export`.
- Publish a project only when the person explicitly confirms, via `project_publish`.

## 2. Author an original design

When no catalogue design fits, author an original `.kdl` design in a compile-and-fix loop:

1. Read the [Agent Quickstart](pnp://agent-reference/quickstart) for a minimal valid skeleton and
   the core rules behind most first-draft errors.
2. Look up exact node syntax before writing it: call `language_get`, or read the
   [Design-Language Index](pnp://language/index), [Nodes Reference](pnp://language/nodes),
   [Task Guide](pnp://language/tasks), and [Joinery Contract](pnp://language/joinery-contract).
3. Validate every draft with `design_compile` until `success` is `true`.
   - Fix errors top-to-bottom: parse errors come first, and later stages do not run until parsing
     succeeds.
   - Read warnings as well as errors in `diagnostics` and `check` (clash and joint-contact checks
     run by default). Consult the [Diagnostics Guide](pnp://language/diagnostics) when interpreting
     compiler messages.
4. Save the design with `project_create_from_original_design` and give the person the returned
   `project_url`.
5. For follow-up revisions, fetch the saved source with `project_get_kdl` and update it with
   `project_update_kdl`. If the person wants to submit an original design for catalogue review,
   use `design_submit_for_review` and check its status with `submission_get`.

## 3. Rules that apply to every `.kdl` file

- `join`, never `connect`. Write joints as `join joint=<Name> male=Part@Mark female=Part@Mark`,
  with `Part@Mark` unquoted (never `Part:Mark`).
- A **quoted string is a CEL expression** (`x="width / 2.0"`); a **bare word is a name or enum**
  (`normal=pos_x`). Never quote an enum.
- `units=mm` only. Dimensions are floats (`19.0`, not `19`). `(in)34.5` is an inch literal and
  `inch(x)` converts to millimetres. Z is negative going down from a part's top face.
- Enum lists (`edges`, `faces`) are child nodes. Features on a part are order-independent.
- Some accepted keywords cut no geometry and are reported as skipped warnings in `diagnostics`;
  always read warnings, not only errors.
- Do not invent syntax that is not documented in the [Design-Language Index](pnp://language/index).

## 4. Honesty: a clean compile is not a structural check

A clean `design_compile` result means the file parses, builds geometry, and passes the geometric
checks listed in `checked`. **It does not prove that a piece is strong, stable, safe, or
buildable.** Always read `not_checked` in the `design_compile` output (structural load capacity,
deflection/sag, tipping stability, wood movement, tooling clearances) and never claim a compiled
design is structurally sound without human review.
