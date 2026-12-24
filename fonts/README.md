# Fonts

Ammar's font files, exactly as he supplied them. They are the ones baked into the release APKs so the build
can be reproduced if the build machine is lost.

## What each file replaces inside the APK

| File here | Replaces this entry in the APK |
|---|---|
| `mw_bold.ttf` | `assets/fonts/mw_bold.ttf` |
| `num.otf` | `assets/fonts/num.otf` |
| `rcondensedbold.ttf` | `assets/fonts/rcondensedbold.ttf` |
| `rextrabold.ttf` | `assets/fonts/rextrabold.ttf` |
| `ritalic.ttf` | `assets/fonts/ritalic.ttf` |
| `rmedium.ttf` | `assets/fonts/rmedium.ttf` |
| `rmediumitalic.ttf` | `assets/fonts/rmediumitalic.ttf` |
| `rmono.ttf` | `assets/fonts/rmono.ttf` |

Copy them in byte-identical - same name, same bytes. Telegram loads them by those exact paths, so renaming or
resubsetting changes nothing for the better and risks breaking text rendering.

## Stock fonts that stay untouched

Telegram also ships these, and they are **not** replaced:

```
assets/fonts/gram.ttf              assets/fonts/mw_bolditalic.ttf
assets/fonts/rmono_var.ttf         assets/fonts/currency_symbols.txt
```

## Notes

- Telegram has no `res/font` entries, so `assets/fonts/` is the whole font surface.
- `num.otf` is small (about 4 KB) and only covers digits.
- The HushTelegram patch set also has a "Use system font" switch. It starts off, and it must stay off for
  these files to be what the app draws with.
- All 8 were checked as valid sfnt fonts before use: the table directory parses and no table points past the
  end of the file.
