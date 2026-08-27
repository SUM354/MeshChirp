# MeshChirp — Project Folder

Top-level organization for the MeshChirp desktop app (Meshtastic LoRa chat).

## Layout

| Path | What it is |
|---|---|
| `meshchirp/` | **The live project** — the app source, its own git repo (history, tags, `HANDOFF.md`, `STATUS.md`, `README.md`). All development happens here. |
| `assets/` | Brand assets — app icons and logos (SVG + PNG at common sizes). |
| `Linux/` | Packaged Linux builds (`.deb`), the user guide (HTML/PDF), and screenshots. |
| `archives/` | Historical release snapshots (`meshchirp_vX.Y.Z.zip`). Held for reference; the `meshchirp/` repo + its git tags are the canonical record. |
| `.gitignore` | Ignores `/meshchirp/` so the nested repo isn't double-tracked. |

## Conventions

- The definitive source of truth is the `meshchirp/` repo, not this outer
  folder. New code goes in `meshchirp/`.
- Design mockups (`.html`) live in `meshchirp/mockups/` (and `meshchirp/design/`
  for earlier iterations). Don't drop mockups at this top level.
- This top level only holds non-code deliverables and packaging that sits
  outside the app repo: brand assets, built installers, and archived releases.
