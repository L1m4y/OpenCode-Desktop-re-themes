# Troubleshooting

## `the source archive is already modified`

`info` compares the renderer main chunk against its recorded SHA-256 hash. A
mismatch means the archive was patched before, usually by an earlier build of
this project or by another tool.

Reinstall the official package:

```bash
# Linux example; use the equivalent for your package manager
sudo pacman -S opencode-desktop
```

Then run `python -m oc_theme info` again. If you are certain the existing
modification is harmless, pass `--force` to `build`.

## `theme map already contains 'graphite'`

The source archive already has a theme with that id. Either you are building on a
patched archive, or the id collides with a bundled theme. Use a different id:

```bash
python -m oc_theme build --theme-id my-theme --theme-name "My Theme"
```

`python -m oc_theme info` lists the ids that are already present.

## `could not locate the lazy theme import map`

The renderer no longer contains the expected `./themes/<id>.json` import
pattern. This usually means the package changed its theme loading strategy.

Extract the main chunk (see `docs/BUILD.md`) and search for `themes/`:

```bash
grep -o '\./themes/[a-z0-9-]*\.json' /tmp/main.mjs | head
```

If the pattern is gone, the patch approach needs to change. Do not force a build;
a missing anchor means the output would not register the theme.

## `node --check failed`

The generated JavaScript does not parse. The message includes the file and the
line/column from Node. Common causes:

- a theme id or name that breaks the surrounding syntax (use letters, digits and
  hyphens for ids);
- an anchor that matched more than the intended snippet, so the insertion landed
  inside a string or a comment.

Inspect `build/main-patched.mjs` around the reported position. The build does not
write the archive when this check fails.

## The theme is installed but not listed

Check that the archive in place is the one you built:

```bash
python -m oc_theme info
```

The theme list at the end of the output should include your id. If it does, and
the app still does not show it, close the app fully (including the tray icon) and
reopen it. Electron caches the renderer bundle for the lifetime of the process.

## The theme is listed but the interface is unchanged

The generated theme is dark-only. In light mode the patch deliberately does
nothing, so the default light theme remains readable. Switch the app to dark
mode to see it.

In dark mode, two possibilities:

1. The stylesheet injection did not apply. `verify` reports `theme patch` as
   failed if the guarded injection is missing or duplicated.
2. The app version renders surfaces through tokens that are not in the flattened
   list. Run `python -m oc_theme tokens` and compare with the CSS variables in the
   renderer's stylesheet.

The second case is a coverage gap, not a broken build. Add the missing variable
names to `CLASSIC_FLAT_TOKENS` or `V2_FLAT_TOKENS` in `oc_theme/tokens.py`.

## Colors are a few shades off

The renderer adds a small offset to flat dark surfaces. The default
`--render-shift 3` compensates for that, so `--base-color "#323232"` renders as
`#323232` instead of `#353535`. If a release changes the offset, adjust the
value. `--render-shift 0` disables compensation.

## The archive is huge and the build is slow

`app.asar` is around 235 MB and contains about 11,800 files. The builder reads
every file to preserve it byte-for-byte and to recompute integrity hashes, so a
build reads and rewrites the whole archive and needs roughly twice the archive
size in free disk space. This is expected.

## `verify` reports `payload coverage`

The entry ranges do not cover the payload exactly. This points at a bug in the
writer or at a source archive with an unusual layout. The message names the first
problem range:

- `gap between X and Y`: no entry owns those bytes;
- `partial overlap`: two entries claim overlapping but not identical ranges;
- `range ends past the payload`: an entry points beyond the end of the file.

Exact duplicate ranges are allowed because the packer deduplicates identical
files.

## macOS and Windows

This project does not support them. Those builds are code-signed and validate the
ASAR header hash through a mechanism this tool does not update. Installing a
patched archive there will either be rejected or break the signature.

## Version notes

These notes record the changes observed across the versions patched during
development.

| Version | Notes |
| --- | --- |
| 2.5.1 | `main-C0oR8sic.js`, padding 2, 47 stock themes. No structural changes: same anchors as 2.4.4 (`X` wrapper → `.textContent=r` → `dataset.theme=t`, patch `r+=`/`i=`). Applying function renamed `H8t` → `L5t`; cosmetic minifier variation absorbed automatically. |
| 2.4.4 | `main-C8a9FiQ2.js`, padding 0, 47 stock themes. Applying function `q8t()` now uses `r` for the full CSS and `i` for the background (was `s`/`l`); the builder adapted to `.textContent=r` and patches `r+=`/`i=`. Wrapper back to `X` (generic). No deep structural changes. |
| 2.4.3 | `main-zAID91sB.js`, padding 3, 47 stock themes. Wrapper changed from `X` to `Z`; Lo() renamed again (`p6t` → `B6t`); theme establishment now uses `.textContent=u` and `.dataset.theme=t`; CSS flat built with `K3t(a)` inside `U6t()`; background derived from `H6t(...)`. 11 new themes added; existing themes recalibrated for WCAG 2.2 contrast. |
| 2.4.2 | `main-CUPJjWAj.js`, padding 1, 36 stock themes. Function and variable names changed again (Lo: `r6t` → `p6t`); lazy import wrapper still `X`; registry still a `Map`; palette patterns unchanged. |
| 2.4.0 | `main-DoxG7_yM.js`, padding 3, 36 stock themes. Function and variable names changed again (Lo: `f0t` → `r6t`); lazy import wrapper still `X`; registry still a `Map`; palette patterns unchanged. |
| 2.3.2 | `main-DJeK9LOU.js`, padding 0, 36 stock themes. Function and variable names changed again (Lo: `x0t` → `f0t`); lazy import wrapper still `X`; registry still a `Map`; palette patterns unchanged. |
| 2.3.0 | `main-CEQaLS28.js`, padding 2, 36 stock themes. Registry is now a `Map` (`new Map(Object.entries({...}))`); lazy import wrapper still `X`; theme variable names changed but the palette patterns are unchanged. |
| 2.2.7 | `main-4ARnaxQn.js`, padding 2, 36 stock themes. Main chunk updated; framing unchanged from 2.2.6. |
| 2.2.6 | `main-riyX3xdz.js`, padding 2, 36 stock themes. Main chunk and framing updated; otherwise the same structural patches apply. |
| 2.2.5 | `main-DH32_HOX.js`, padding 3, 36 stock themes. Builds and verifies. |
| 2.2.3 | Lazy import wrapper `Q`; padding, main chunk and theme list are read from the archive. |
| 2.0.x | Lazy import wrapper `G`; the builder reads it from the anchor. |

The 2.2.5 archive used for testing also carried one theme from an external tool;
the count above is the stock set. When a release changes an anchor, the build
fails with a message naming the missing piece; update the corresponding pattern.
