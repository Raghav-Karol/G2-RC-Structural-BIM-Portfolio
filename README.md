# G+2 Reinforced Concrete Building — Structural BIM & Detailing Portfolio (PRAC-001)

End-to-end 2D CAD-to-3D Structural BIM modeling, scheduling, RC joint detailing, and red-line coordination package developed in **Autodesk Revit 2026.5** and **LibreCAD**.

## Quick Access Links
- **[10-Page Portfolio PDF (Sheets S-101 to S-108 + Piece B Markup Pickup)](./RaghavKarol_Structural_BIM_Portfolio.pdf)**
- **[Google Drive Package (Native Revit `.rvt` Models + 3–4 Min Video Walkthrough)](https://drive.google.com/drive/folders/13okVaDSMk-TFsVOdBjfzu-wb3y_wECkf?usp=drive_link)**

## Model & Drawing Previews
| 3D Structural Isometric (`S-108`) | Foundation Plan & Notes (`S-101`) |
| :---: | :---: |
| ![3D Isometric](./images/3D_Isometric.png) | ![Foundation Plan](./images/S101_Foundation_Plan.png) |

| Beam-Column Joint Detail (`S-107`) | Piece B Red-Line Markup Pickup (`Rev 1`) |
| :---: | :---: |
| ![Joint Detail](./images/S107_Joint_Detail.png) | ![Piece B Comparison](./images/PieceB_Before_After.png) |

## Project Scope & Engineering Standards
- **Structural System:** 3 × 4 bay orthogonal RC frame (`12,600 mm × 15,600 mm`) across 6 datum levels (`T.O. Footing -1500 mm` to `T.O. Terrace Slab +9900 mm`).
- **Codes & Materials:** IS 456:2000 (Moderate Exposure, Table 16), IS 13920:2016, IS 1786 (Fe500D HYSD), Concrete Grade M25 ($f_{ck} = 25\text{ N/mm}^2$), Clear Cover: Footings 50 mm, Columns 40 mm, Beams 30 mm, Slabs 30 mm.
- **CAD-to-BIM Interoperability:** Drafted a 1:1 mm 6-layer 2D architectural underlay (`G2_RC_Ground_Underlay.dxf`) in LibreCAD, linked Current View Only, aligned via `AL`, and pinned to coordinate grids and the `4500 × 4200 mm` stair shaft opening.

## Verified Master Model Quantities (Clean Baseline — 0 Warnings)
| Category | Specification | Count | Concrete Volume |
| :--- | :--- | :---: | :---: |
| **Structural Columns** | 4 storey lifts: `56 × C1 (300×450 mm)` + `24 × C2 (300×600 mm)` | 80 | 32.37 m³ |
| **Structural Framing** | Plinth, First, Second & Terrace: `60 × B1 (230×450 mm)` + `64 × B2 (230×300 mm)` | 124 | 28.07 m³ |
| **Structural Slabs** | `4 × Slab-150` (150 mm M25 RC; stair shaft opening in bay 3C–4D on First & Second) | 4 | 116.19 m³ |
| **Isolated Pad Footings** | `14 × F1 (1500×1500×450 mm)` + `6 × F2 (1800×1800×500 mm)` with 3D `12Ø` bottom rebar | 20 | 23.90 m³ |
| **Total** | **Unified Material: Concrete – Cast-in-Place Concrete (M25)** | **228** | **200.53 m³** |

## Drawing Sheet Index & Coordination Pickup
- **S-101:** Foundation Plan (`1:100`), Typical Footing Section `F1` (`1:20`) & General Structural Notes
- **S-102:** Plinth & Ground Floor Framing Plan (`1:100`)
- **S-103:** Typical Floor Framing Plan (First & Second) (`1:100`)
- **S-104:** Terrace Framing Plan (`1:100`)
- **S-105:** Building Sections `A-A` & `B-B` (`1:50`)
- **S-106:** Structural Schedules & Quantities (`200.53 m³`)
- **S-107:** Typical Beam-Column Joint Detail (`1:20` Drafting View)
- **S-108:** 3D Structural Isometric View (Locked Orientation)
- **Piece B (Rev 1):** Executed an 8-point red-line coordination pickup (`35 mm` beam-column gap check at `4E`, `B3 230×600` girder upsizing, `B2` infill beam, `900 × 600 mm` MEP slab opening, mid-span column on Grid `B` with load-path note, `F3` footing upsizing at `3C`, `90°` column rotation at `1C`, and `Slab-175` First Floor revision updating concrete volume to `205.79 m³`).

> *Disclaimer: Practice-only BIM documentation model; member dimensions and reinforcement callouts are standardized practice parameters and not construction-issued structural calculations.*