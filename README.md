# Shigure Codex Pet

![Shigure pixel pet preview](preview/contact-sheet.png)

A calm pixel-art desktop pet inspired by Shigure from *Kantai Collection* (*KanColle*).

The design keeps the recognizable character cues—chocolate-brown hair with a thin side braid, bright cyan-blue eyes, a dark sailor uniform, a red ribbon, black thigh-high stockings, and dark burgundy boots—while simplifying away the large ship rigging, turrets, torpedoes, and other heavy mechanical equipment.

This is an unofficial fan-made Codex pet. It is not affiliated with or endorsed by the copyright holders of *Kantai Collection*.

## Included

- `pet.json` — Codex pet metadata (`spriteVersionNumber: 2`)
- `spritesheet.webp` — 8×11 animated atlas, 1536×2288 pixels
- `preview/contact-sheet.png` — standard animation and look-direction preview
- `preview/look-directions.png` — labeled 16-direction preview

The atlas contains the nine standard pet states plus sixteen look directions:

- idle
- running-right / running-left
- waving
- jumping
- failed
- waiting
- running
- review
- 16-direction look rows

## Install for Codex desktop / CLI

1. Download or clone this repository.
2. Copy the repository contents to the local custom-pets directory:

   **macOS / Linux**

   ```bash
   mkdir -p ~/.codex/pets/shigure-pixel
   cp pet.json spritesheet.webp ~/.codex/pets/shigure-pixel/
   ```

   **Windows PowerShell**

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.codex\pets\shigure-pixel"
   Copy-Item pet.json, spritesheet.webp "$HOME\.codex\pets\shigure-pixel\"
   ```

3. Restart Codex, or use **Settings → Pets → Refresh** when available.
4. Select `shigure-pixel` from the custom pets list.

Codex custom pets are currently local assets; the repository provides the shareable package, but it does not automatically install or sync the pet for other users.

## Credits

Character inspiration: Shigure from *Kantai Collection*.

Pet atlas and packaging: `unsiscon`.
