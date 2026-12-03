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

Design, customise, save, and export wooden furniture over MCP. Never guess syntax: draft from this
cheat sheet and use targeted `language_get` lookups on demand.

## 1. Catalogue first

1. `catalogue_search` (compact summaries, no sliders) by furniture type, style, or keywords.
2. `catalogue_get` on the chosen slug for sliders, materials, and joinery.
3. `project_create_from_catalogue` with slug, overrides, name, and `units: "in"` or `"mm"`, then
   share `project_url`.

Existing projects: `project_list`, `project_get`, `project_update_params`, `project_diary_add`,
`project_export`, and (only after explicit confirmation) `project_publish`.

## 2. Original design workflow

1. **Draft from §3–§5** (or [Agent Quickstart](pnp://agent-reference/quickstart)) instead of reading
   multiple full reference pages upfront.
2. **Targeted `language_get` lookups** instead of whole multi-feature pages:
   - Single node/cut/joint: `node="dado"`, `node="mortise_and_tenon"`, `node="taper"` (~300–800 B).
   - Single diagnostic: `code="bad_reference"` (or the full code).
   - Heading or recipes: `section="..."` (+ optional `page`), or `page="idioms"` (compiling recipes)
     and `page="woodworking-standards"` (ergonomics, stock sizes, spans, clearances) when listed in
     [Design-Language Index](pnp://language/index).
3. **Compile & fix via `design_compile`** until `success` is `true` and `check.clean` is `true`:
   fix parse errors top-to-bottom first; read warnings (skipped cuts, clashes, join gaps) too.
   Clash and join-gap diagnostics include world-space part bounds (`min`/`max` mm) for 1-pass fixes.
   Pass `cut_list=true` (+ `units: "in"` for imperial) when quoting cut sizes.
4. **Save & revise:** `project_create_from_original_design` (with `units: "in"` or `"mm"`) and share
   `project_url`. Revise with `project_get_kdl` + `project_update_kdl`; submit via
   `design_submit_for_review` and check via `submission_get`.

## 3. Minimal compiling skeleton

```kdl
project name="Apron Frame" units=mm schema_version=1 {
    params {
        leg_dim   45.0 min=32.0 max=64.0 step=1.0 label="Leg Section" category="Stock"
        leg_len  700.0 min=400.0 max=900.0 step=10.0 label="Leg Length" category="Envelope"
        apron_len 400.0 min=200.0 max=1200.0 step=10.0 label="Apron Length" category="Envelope"
        apron_h  100.0 min=60.0 max=140.0 step=5.0 label="Apron Height" category="Stock"
        apron_th  20.0 min=16.0 max=25.0 step=1.0 label="Apron Thickness" category="Stock"
        apron_y "(leg_dim - apron_th) / 2.0"
    }
    materials { material Ash type=hardwood }
    component Leg role=leg {
        stock Ash leg_dim leg_dim leg_len
        mark MortiseX x=leg_dim y="leg_dim / 2.0" z=-55.0 normal=pos_x
    }
    component Apron role=apron {
        stock Ash apron_len apron_th apron_h
        mark Shoulder x=0.0 y="apron_th / 2.0" z="0.0 - apron_h / 2.0" normal=neg_x
    }
    joinery mortise_and_tenon name=ApronJoint {
        tenon_thickness 8.0; tenon_length 25.0; clearance 0.2; centering axis=z
    }
    assembly Root {
        part Leg_FL instance=Leg { by top_sw; pos x=0.0 y=0.0 z=0.0 }
        part Apron_Front instance=Apron { by top_sw; pos x=leg_dim y=apron_y z=-5.0 }
        join joint=ApronJoint male=Apron_Front@Shoulder female=Leg_FL@MortiseX
    }
}
```

## 4. Sliders, units, quoting, and placement

- **Exposed sliders:** Put `min=`, `max=`, `step=`, `label=`, `category=` (and `unit_display="in"`
  for imperial lengths) on every user-facing **literal** param so the 3D viewer shows sliders; put
  **none** on derived CEL params (`apron_y "..."`).
- **Units:** Geometry is always mm (floats like `19.0`, never `19`); `project` accepts `units=mm` or
  `units=in`. For imperial: write lengths with `(in)` literals (`(in)12`, `(in)"5/8"`, `(in)"11 3/8"`,
  `(in)"1'"`; `inch(0.625)` inside CEL), set `units=in` + `unit_display="in"`, snap to a 1/16" grid
  (1/32" clearances), pass `units: "in"` to `design_compile` and project create/update, and quote
  fractional inches.
- **Quoting & enums:** Quoted string = CEL expression (`x="width / 2.0"`); bare word = name/enum
  (`normal=pos_x`). Never quote an enum. `edges`/`faces` lists are child nodes.
- **Placement (`by` + `rot`):** `z=0.0` is top face (Z negative downward). `by` is local *before*
  `rot`: either anchor each corner (`by top_sw`, `by top_se`, `by top_ne`, `by top_nw`) with **no**
  `rot`, or keep `by top_sw` and rotate `0`/`90`/`180`/`270` — **never mix** `by top_se` +
  `rot z=90.0` (swings out of assembly). See [Parts & Assemblies](pnp://language/parts-and-assemblies).
- **Joins & marks:** Always `join` (never `connect`), unquoted `Part@Mark` (never `Part:Mark`),
  marks on meeting faces with opposing outward normals (dot ≈ `-1`). See
  [Joinery Contract](pnp://language/joinery-contract) and [Diagnostics](pnp://language/diagnostics).

## 5. Top joints & cuts

```kdl
// Joints (under project; wire: join joint=Name male=A@M1 female=B@M2)
joinery mortise_and_tenon name=MT { tenon_thickness 8.0; tenon_length 25.0; clearance 0.2 }
joinery half_lap          name=HL { depth_ratio 0.5; clearance 0.2 }          // also cross_lap
joinery dovetail_through  name=DT { slope "1:7"; pin_count 4; clearance 0.2 } // or dovetail_half_blind
joinery dowel             name=DW { diameter 8.0; count 2; depth 18.0; clearance 0.2 }
joinery domino            name=DM { size 6; spacing 150.0; clearance 0.2 }    // sizes: 4 5 6 8 10
joinery stile_and_rail    name=SR { groove_width 6.0; groove_depth 10.0; stub_tenon_length 10.0 }
joinery miter             name=MI { angle 45.0 }
joinery butt              name=BT { }

// Cuts (inside component/part after stock)
dado      face=pos_x width=19.0 depth=6.0 offset=300.0            // across grain
groove    face=pos_x width=6.0  depth=8.0 offset=12.0             // with grain
rabbet    face=pos_x edge=pos_y width=12.0 depth=6.0              // or { edges top_n }
chamfer   size=3.0 { edges top_perimeter }                        // same for roundover
taper     start_z=0.0 end_z=-600.0 target_dim=28.0 { faces pos_x pos_y }
hole      diameter=8.0 depth=20.0 x=50.0 y=25.0 z=0.0 normal=pos_z // depth=0.0 = through
trim      reference=world normal=pos_z at=0.0 { faces pos_x }     // floor-level splayed legs (side face)
```

## 6. Structural honesty

A clean `design_compile` proves parsing, geometry build, and geometric checks in `checked` — **not**
strength, sag, tipping stability, wood movement, or tooling. Always inspect `not_checked` and never
claim a design is structurally sound without human review.
