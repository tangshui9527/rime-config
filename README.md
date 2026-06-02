# RIME Config (macOS Squirrel)

English-only input method with autocomplete powered by [easy_en](https://github.com/BlindingDark/rime-easy-en).

## Files

| File | Purpose |
|---|---|
| `default.custom.yaml` | Key bindings, schema list, page size |
| `easy_en.custom.yaml` | Mode label text (Predictive / English) |
| `easy_en.schema.yaml` | easy_en schema definition |
| `easy_en.dict.yaml` | English dictionary (from [rime-ice](https://github.com/iDvel/rime-ice)) |
| `squirrel.custom.yaml` | Squirrel appearance (vertical, inline preedit, Google color scheme) |

## Key Bindings

| Key | Action |
|---|---|
| `Shift_L` | Toggle mode, commit current input (no clear) |
| `Shift_R` | Toggle mode, clear current input |
| `Caps_Lock` | Commit raw input |

## Mode Labels

- **Predictive** — autocomplete/suggestion mode (ascii_mode OFF)
- **English** — pure ASCII input (ascii_mode ON)

## Install

```bash
# Clone to Rime config dir
git clone https://github.com/tangshui9527/rime-config.git ~/Library/Rime

# Redeploy via Squirrel menu bar → 重新部署
# Or: killall -HUP Squirrel
```

## Notes

- `build/` and `*.userdb/` are gitignored (auto-generated)
- Dictionary sourced from rime-ice (~25k clean English words)
- Requires macOS [Squirrel](https://rime.im/download/) (鼠须管)
