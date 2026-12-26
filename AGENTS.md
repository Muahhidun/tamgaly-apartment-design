# AGENTS.md — Handoff Instructions for AI Coding & Design Agents

This repository contains the complete architectural replanning, photorealistic renders, and interactive fullscreen WebGL2 3D visualizations for a **63.17 m²** brick apartment in **ЖК Tamğaly (SVOYDOM, Astana, Kazakhstan)**.

**Before making any edits or answering design questions, read [`CONTEXT.md`](CONTEXT.md) in full.** It contains the exact metric coordinates, fixed structural constraints, full iteration history, and confirmed user preferences.

## Communication Language
- Always communicate with the user in **Russian** (unless they switch languages).
- Keep responses concise, practical, and grounded in exact real-world metric dimensions (`м`, `см`, `м²`).

## Repository Structure
```text
├── AGENTS.md                        # Entry point for AI agents (this file)
├── CONTEXT.md                       # Complete project brief, exact geometry, history & preferences
├── README.md                        # Project overview, room table & quick-start guide
├── index.html                       # Mobile-friendly launcher for all 3D models & renders
├── source/
│   └── plan_original.jpg            # Original developer floor plan brochure (ЖК Tamğaly, 63.17 m²)
├── 3d/
│   ├── tamgaly_replan_clean_3d.html # CURRENT ACTIVE VERSION (Iteration 4: isolated dirty entry + laundry + cabinet-lounge)
│   ├── tamgaly_euro3_3d.html        # Iteration 3: Euro-3 without moving existing walls
│   └── tamgaly_apartment_3d.html    # Iteration 2: Original 2-room plan with custom interior edits
└── renders/
    ├── 01_base_2room_v1.jpg         # Photorealistic cutaway render — Iteration 1
    ├── 02_base_2room_v2.jpg         # Photorealistic cutaway render — Iteration 2
    ├── 03_euro3_replan.jpg          # Photorealistic cutaway render — Iteration 3 (Euro-3)
    └── 04_clean_zone_replan.jpg     # CURRENT ACTIVE RENDER — Iteration 4 (Clean-zone replan)
```

## Non-Negotiable Constraints (Do Not Break)
1. **Fixed Exterior Shell (`X ∈ [0.00, 9.65]`, `Z ∈ [0.00, 7.04]`, `H = 3.00 m`):**
   - Never move exterior walls, windows, brick piers, main entrance door, or plumbing risers:
     - Top facade windows (`z = 0`, 50 cm brick): W1 `[0.65, 2.45]`, pier `[2.45, 3.85]`, W2 `[3.85, 5.65]`, pier `[5.65, 6.95]`, W3 Loggia `[6.95, 9.10]`.
     - Main entrance door (`z = 7.04`): `X ∈ [6.48, 7.46]`.
     - Plumbing Riser 1 (original bathroom/kitchen right-bottom): `X ≈ 7.8..9.65, Z ≈ 4.5..7.04`.
     - Plumbing Riser 2 (additional developer riser between living & hallway): `X ≈ 3.15..3.67, Z ≈ 6.40..7.04`.
   - New interior partitions must always land on solid brick piers (`[2.45, 3.85]` or `[5.65, 6.95]`), never into window glass.
2. **Confirmed User Preferences (Keep Unless Explicitly Changed):**
   - **Zero dirty-zone transit:** No room-to-room path (especially to Bathroom or Kitchen-Living) may cross the entrance doormat.
   - **Couple now + adaptable for kids later:** The 3rd room is a functional Home Office + Chill/Guest Lounge with a fold-out sofa-bed (convertible to a nursery later without renovation), NOT a wasted second bedroom.
   - **Bathroom:** Open built-in bathtub with **NO glass partition across the tub**.
   - **Master Bedroom:** Wife's vanity with backlit LED mirror + bouclé pouf by the window; illuminated tinted-glass sliding wardrobe.
   - **Entry:** Pouf + vertical oak slats with hooks right next to the entrance door.
   - **Loggia:** 2 lounge armchairs + small coffee table facing the panoramic park view.
   - **Window treatments:** Curtains + sheer tulle in rooms (never bare windows).
   - **Visual Realism:** Realistic architectural materials and accurate real-world furniture proportions — never cartoonish.
3. **Standalone 3D HTML Technical Rules:**
   - Every file in `3d/` is a **100% self-contained single-file WebGL2 PBR application** with **zero external CDN dependencies** (works completely offline and inside strict CSP sandboxes and mobile Safari on iPhone).
   - Maintain demand-driven rendering (`scheduleRender()`) so it doesn't drain iPhone battery or stall headless browser screenshots.
   - Keep `window.__tamgaly` test hooks (`selectCamera`, `setLight`, `setFullWalls`, `setDims`, `renderNow`) working for visual QA.
   - Verify edits visually on both desktop (`1280×800`) and iPhone portrait (`390×844`) viewports with zero console/WebGL errors before delivering changes.
