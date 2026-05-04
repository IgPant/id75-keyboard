# ID75 Keyboard — Firmware & Layouts

Custom Vial firmware and layouts for the **YMDK ID75** (RP2040 variant).

## Firmware

Built from [vial-qmk](https://github.com/vial-kb/vial-qmk) with:

- **64 combos** (up from 32)
- **5 layers** (up from 4)
- 48 tap dances, 32 macros, 8 key overrides
- Per-key RGB (VialRGB)

### Flashing

Double-tap the reset button on the PCB, then copy `firmware/ymdk_id75_rp2040_vial.uf2` to the `RPI-RP2` drive.

### Building from source

```bash
git clone https://github.com/vial-kb/vial-qmk.git
cd vial-qmk
make git-submodule
cp -r firmware/* keyboards/ymdk/id75/keymaps/vial/
make ymdk/id75/rp2040:vial
```

## Layouts

Vial layout files (`.vil`), load via [Vial GUI](https://get.vial.today/).

| File | Description |
|------|-------------|
| `layouts/Ortho.vil` | ID75 layout — Colemak-DH with home row mods, combos, mouse layer |
| `layouts/Split.vil` | Split keyboard layout — same config as reference |

### Layer map (Ortho & Split)

| Layer | Purpose |
|-------|---------|
| 0 | Colemak-DH — main typing, home row modifiers via combos & tap dances |
| 1 | Symbols & numpad |
| 2 | Navigation & F-keys |
| 3 | QWERTY |
| 4 | Mouse emulation |
