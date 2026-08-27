# MeshChirp — Project Folder

Top-level organization for the MeshChirp desktop app (Meshtastic LoRa chat).

## Layout

| Path | What it is |
|---|---|
| `meshchirp/` | **The live project** — the app source, its own git repo (history, tags, `HANDOFF.md`, `STATUS.md`, `README.md`). All development happens here. |
| `assets/` | Brand assets — app icons and logos (SVG + PNG at common sizes). |
| `Linux/` | Packaged Linux builds (`.deb`), the user guide (HTML/PDF), and screenshots. |
| `archives/` | Historical release snapshots (`meshchirp_vX.Y.Z.zip`) — one per released version, kept forever. The full version history. |
| `download/` | **Latest release only** — always holds exactly the current version's `meshchirp_vX.Y.Z.zip` (fully versioned name). The easy "grab the newest build" spot. |
| `.gitignore` | Ignores `/meshchirp/` so the nested repo isn't double-tracked. |

## Conventions

- The definitive source of truth is the `meshchirp/` repo, not this outer
  folder. New code goes in `meshchirp/`.
- Design mockups (`.html`) live in `meshchirp/mockups/` (and `meshchirp/design/`
  for earlier iterations). Don't drop mockups at this top level.
- This top level only holds non-code deliverables and packaging that sits
  outside the app repo: brand assets, built installers, and archived releases.

## Release-zip workflow (on each version bump)

Each released `meshchirp_vX.Y.Z.zip` (built from the `meshchirp/` repo and
including `.git/`) is placed in **two** places:

1. `download/` — **replace** the previous zip so this folder always holds
   the newest version (helps "which one do I grab" tracking).
2. `archives/` — **append** it, so the full version history accumulates
   here untouched.

Example: releasing `v1.14.34` puts `meshchirp_v1_14_34.zip` in both
`download/` (overwriting `..._1_14_33.zip`) and `archives/` (alongside it).
