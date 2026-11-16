# Keyboard Matrix

How the 56-key keyboard of the Cardputer V1 is scanned. Read from the
**M5Cardputer 1.1.1** driver, `src/utility/Keyboard/` **[SRC]**. Typing,
Backspace and Enter work through this driver **[HW]**.

## Mechanism

56 keys with one GPIO each is impossible, so the keys form a **matrix**: 8 select
lines × 7 read lines = 56 keys with 10 GPIO.

| Function | GPIO | Mode |
|----------|------|------|
| Select | 8, 9, 11 | `OUTPUT` — a 3-bit number (0–7) |
| Read | 13, 15, 3, 4, 5, 6, 7 | `INPUT_PULLUP` — idle 1, pressed 0 |

Three pins cannot be eight lines: they feed a **3→8 decoder** that pulls exactly
one of its eight outputs low. A key is just a switch; the read lines idle high
through the internal pull-ups, and a closed key connects its read line to the
active (low) select line. **Pressed = 0**, which is why the driver inverts the
reading. The decoder part number is not confirmed (see [[Open Questions]]).

## Scan loop

`IOMatrixKeyboardReader::update()` clears the key list and rebuilds it on every call:

1. For `i` in 0..7: `set_output(output_list, i)` drives the select pins with `i`.
2. `get_input(input_list)` reads the 7 pins into one `uint8_t`, one bit per pin.
3. Every set bit `j` is translated from `(i, j)` to a key coordinate `(x, y)`.

`set_output()` does `digitalWrite(11, output & 0b100)`, passing **4**, not 1.
Any non-zero value counts as HIGH.

## From (step, bit) to (column, row)

The character map is 4 rows × 14 columns, but the scan is 8 × 7. Each step covers
**half a row**:

- Steps 0–3 → **odd** columns: `x = 2j + 1`
- Steps 4–7 → **even** columns: `x = 2j`
- Row: `y = 3 - (i mod 4)`

| GPIO | 13 | 15 | 3 | 4 | 5 | 6 | 7 |
|------|----|----|---|---|---|---|---|
| `j` | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| columns `x` | 0,1 | 2,3 | 4,5 | 6,7 | 8,9 | 10,11 | 12,13 |

Example: `a` is `_key_value_map[2][2]`, i.e. `(x 2, y 2)`. Even column → steps
4–7; `j = 1` → **GPIO15**; `y = 2` → **step 5** → select pins `101`
(G8=1, G9=0, G11=1).

Characters come from `const KeyValue_t _key_value_map[4][14]` in `Keyboard.h`
(`{value_first, value_second}` = without / with shift). `updateKeysState()`
walks the key list **twice**: modifiers first, then printable keys, so that
`shift + a` gives `A` regardless of scan order.

## Driver pitfalls (1.1.1)

- **No debouncing** anywhere in the scan path.
- **`isChange()` only compares the number of pressed keys**, not which ones.
  Releasing one key in the same scan in which another is pressed goes 1 → 1:
  no change is reported and **the new character is lost** when typing fast.
- **`lastKeyCode()` no longer exists.** Use `keysState().word`, a
  `std::vector<char>` with the printable characters currently pressed.
- **`M5.begin()` / `M5.update()` do not touch the keyboard.** Only
  `M5Cardputer.begin()` calls `Keyboard.begin()`, and only `M5Cardputer.update()`
  scans it. With plain `M5.update()` the key list stays empty forever.

## Ghosting test

A matrix without per-key diodes shows **ghost keys**: pressing three corners of a
rectangle in the *scan* grid makes the fourth read as pressed. Columns must have
the same parity for a visible rectangle to be a scan rectangle.

1. Valid rectangle: `t` (x5,y1), `u` (x7,y1), `f` (x5,y2), `h` (x7,y2).
2. Press `t`, `u` and `f` together.
3. If an `h` appears, there are no diodes.
4. Repeat with `q`, `e`, `SHIFT` → ghost `s` to rule out coincidence.

**Result [HW] (2026-11-06, one unit):** no ghost key in either rectangle. This
does **not** prove there are diodes: if the decoder outputs are push-pull, the
ghost path is a high-to-low short through the keys and the column may not fall
cleanly to 0. The schematic decides; see [[Open Questions]].
