# 🎅 Santa Scholar Codex Pet

A pixel-style Codex desktop pet wearing a Santa hat, glasses, and a formal suit. Santa Scholar can idle, run, wave, jump, wait, review work, and react when a task fails.

[中文](README.md)

<p align="center">
  <img src="assets/preview.gif" alt="Santa Scholar animated preview" width="288">
</p>

## Features

- Compact, readable pixel-style character design
- Nine Codex animation states
- Transparent WebP spritesheet
- Ready to install as a Codex custom pet
- Validated atlas dimensions, transparency, frame counts, and unused cells

## Installation

### Download the ZIP

1. Select **Code → Download ZIP** on this GitHub page.
2. Extract the downloaded archive.
3. Create `~/.codex/pets/santa-scholar/`.
4. Copy `pet.json` and `spritesheet.webp` into that folder.
5. Reopen Codex and select **Santa Scholar** in Appearance settings, or use `/pet` to summon the pet.

The installed folder should look like this:

```text
~/.codex/pets/santa-scholar/
├── pet.json
└── spritesheet.webp
```

### Install with Git

```bash
git clone https://github.com/T-Zevin/Santa-Scholar-Codex-Pet.git
mkdir -p ~/.codex/pets/santa-scholar
cp Santa-Scholar-Codex-Pet/pet.json Santa-Scholar-Codex-Pet/spritesheet.webp ~/.codex/pets/santa-scholar/
```

## Animation States

| State | Purpose |
|---|---|
| `idle` | Calm idle loop and blinking |
| `running-right` | Runs to the right |
| `running-left` | Runs to the left |
| `waving` | Waves hello |
| `jumping` | Jumps in celebration |
| `failed` | Reacts to a failed task |
| `waiting` | Waits for work |
| `running` | Shows active task progress |
| `review` | Reviews or checks results |

Full frame sheet:

![Complete Santa Scholar animation frame sheet](assets/contact-sheet.png)

## Technical Specifications

- Atlas format: WebP with RGBA transparency
- Atlas size: `1536 × 1872`
- Cell size: `192 × 208`
- Atlas layout: `8 × 9`
- Validation result: zero errors and zero warnings

## Files

```text
Santa-Scholar-Codex-Pet/
├── pet.json                 # Pet identity, description, and spritesheet path
├── spritesheet.webp         # Complete animation atlas used by Codex
├── assets/
│   ├── preview.gif          # Animated README preview
│   ├── contact-sheet.png    # Frame sheet for all nine states
│   └── validation.json      # Automated validation result
├── README.md
├── README.en.md
└── LICENSE
```

## License

This project is available under the [MIT License](LICENSE).

Copyright (c) 2026 T-Zevin

