You need a plugin and two includes.

## 1. Download

| Download | Take these files |
|---|---|
| [PawnPlus](https://github.com/IS4Code/PawnPlus/releases/latest) | `PawnPlus.inc`, and `PawnPlus.dll` (Windows) or `PawnPlus.so` (Linux) |
| [pp_foreach](https://github.com/itsneufox/pp_foreach/releases/latest) | `pp_foreach.inc` from the zip |

## 2. Put the files in the right folder

| File | Folder |
|---|---|
| The two `.inc` files | `qawno/include` |
| `PawnPlus.dll` or `PawnPlus.so` | `plugins` |

## 3. Turn on the plugin

`config.json` is the settings file of your server, in the same folder as `omp-server`. Open it and search for `legacy_plugins`. You find this:

```json
"pawn": {
    "legacy_plugins": [],
```

Write `"PawnPlus"` between the `[ ]`:

```json
"pawn": {
    "legacy_plugins": ["PawnPlus"],
```

Don't change anything else, and keep the comma at the end. If there are other plugins already, put a comma between them: `["mysql", "PawnPlus"]`.

## 4. Check that it works

Make [your first loop](Your-first-loop).

If the log says `Function not registered`, the server didn't load the plugin: go back to steps 2 and 3.

On Linux, compile with `-Z+`.

Don't include it together with another `foreach` or YSI's y_iterate. See [Moving from foreach or y_iterate](Moving-from-foreach-or-y_iterate).

## Versions

It is tested with compiler 3.10.11, and with PawnPlus v1.5.3 and v1.6. Older versions may not work.

---

[<kbd>← Home</kbd>](Home) [<kbd>Your first loop →</kbd>](Your-first-loop)
