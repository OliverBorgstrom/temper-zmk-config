# Temper ZMK Config

My personal [ZMK](https://zmk.dev/) firmware config for the [Temper](https://github.com/raeedcho/temper) — a 36-key wireless split keyboard (3×5 + 3 thumb keys per half).

## Hardware

- 2× [nice!nano v2](https://nicekeyboards.com/nice-nano/) controllers (wireless BLE split)
- SSD1306 128×32 OLED on each half
- Left half is the split **central**

## Firmware

- ZMK pinned to **v0.3.0** (see [`config/west.yml`](config/west.yml) and [`.github/workflows/build.yml`](.github/workflows/build.yml))
- Swedish locale via [joelspadin/zmk-locales](https://github.com/joelspadin/zmk-locales) (`SV_*` keycodes)
- Built automatically by GitHub Actions on every push

## Layout

Swedish QWERTY base with a toggleable Colemak-DH alternative, tuned for programming and text editing.

### Layers

| # | Layer | Access |
|---|-------|--------|
| 0 | Default (QWERTY) | — |
| 1 | Win | toggled from Fun |
| 2 | Colemak (Colemak-DH) | toggled from Fun |
| 3 | Num | hold right thumb |
| 4 | Nav | hold right thumb |
| 5 | Win Nav | Win + Nav (conditional) |
| 6 | Sym | hold left thumb |
| 7 | Win Sym | Win + Sym (conditional) |
| 8 | Fun | Nav + Sym held together (conditional) |
| 9 | Win Fun | Win + Fun (conditional) |

### Mac / Windows mode

The keymap targets **macOS with the Swedish layout** by default. The `Win` key on the Fun layer toggles Windows mode, which overlays only the keys that differ:

| | Mac (default) | Windows |
|---|---|---|
| Left thumb | ⌘ Cmd | Ctrl |
| Undo / cut / copy / paste / redo | ⌘Z ⌘X ⌘C ⌘V ⌘⇧Z | Ctrl+Z/X/C/V/Y |
| Line start / end | ⌘← / ⌘→ | Home / End |
| Toggle line comment (VS Code) | ⌘⇧7 | Ctrl+' |
| `{` `}` `\|` `\` | ⇧⌥8, ⇧⌥9, ⌥7, ⇧⌥7 | AltGr+7, 0, <, + |
| `< >` | HID 0x35 (macOS swaps it with §) | HID 0x64 |
| Screenshot (area) | ⌘⌃⇧4 → clipboard | Print Screen |

ZMK does not persist the toggle, so the board always starts in Mac mode after a reset or deep sleep. Combos work the same in Mac and Windows mode.

### Colemak-DH

The key below `Win` on the Fun layer toggles Colemak-DH. It replaces only the 30 alpha keys, so the thumbs and every other layer are unchanged and it combines freely with Windows mode. The host keeps the Swedish layout.

```
q  w  f  p  b      j  l  u  y  -_
a  r  s  t  g      m  n  e  i  o
z  x  c  d  v      k  h  ,; .: ?!
```

`-`/`_` moves from the home row to the top right corner to make room for `O`. Like Windows mode, the toggle is not persisted: the board starts in QWERTY after a reset or deep sleep.

### Combos

Combos are positional. Colemak-DH puts its most common rolls (`en`, `st`) on the home row, so å and ä use other key pairs there to avoid misfires, and ö keeps its position. Backspace and Enter have no combo in Colemak-DH; use the Nav layer instead.

| Output | QWERTY | Colemak-DH |
|--------|--------|------------|
| å | U + I | U + Y |
| ä | J + K | , + . |
| ö | M + , | H + , |
| Backspace | D + F | — |
| Enter | C + V | — |

### Highlights

- **Mod-morphs** on the base layer: `,`/`;`, `.`/`:`, `?`/`!`, `-`/`_`, and a smart shift that turns into Caps Word.
- **Nav layer** built for editing: sticky mods (Shift / Ctrl / Alt / Gui) on the left home row combine with the arrows, Home/End and Page Up/Down on the right, plus a one-tap clipboard cluster (undo / cut / copy / paste / redo) on the `Z X C V B` positions.
- **Num layer**: one-handed right-hand numpad with decimal point, comma and minus in the inner column.
- **Sym layer**: brackets, braces and parentheses stacked vertically on the left hand.

![Temper Keymap](keymap_img/temper.svg)

## Battery

Both halves report their battery level over BLE — the central (left) half proxies the peripheral's level via `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_PROXY` and `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING`. Windows and macOS only show a single level in their own UI, so use an app such as [zmk-battery-center](https://github.com/kot149/zmk-battery-center) to see both halves.

## Building & flashing

Push to `main` → GitHub Actions builds the firmware → download the artifacts from the run and flash each half.
