# wallpapers

Theme wallpapers for my desktop — the per-theme background sets my
[dotfiles](https://github.com/saifulapm/dotfiles) shell fetches at
`chezmoi apply` time.

This repo exists so a machine does not have to download the whole
[omarchy](https://github.com/basecamp/omarchy) source tree (a ~200 MB tarball)
just to get ~100 MB of images out of it.

## Layout

```
<theme>/
  preview.png        optional — wins over backgrounds/ for the switcher tile
  backgrounds/
    0-something.jpg
    1-something.png
```

One directory per theme, named exactly like the theme's `.toml` in the
dotfiles `themes/` directory. The layout mirrors an omarchy theme directory,
so a theme dir here is drop-in for anything that already reads that shape.

`backgrounds/` is enumerated with a plain sorted listing, so the numeric
filename prefixes set the cycle order. Recognised extensions: `.jpg`, `.jpeg`,
`.png`, `.gif`, `.bmp`, `.webp`.

## Consumed by

- `bin/background-next` — cycles `<theme>/backgrounds/` for the active theme,
  then `~/Pictures/Wallpapers` (personal wallpapers stay local, not here).
- `bin/theme-list` — first sorted image is the theme switcher's filmstrip tile,
  unless a `preview.*` file sits in the theme root.

Machines track `main`: `run_after_27-wallpapers.sh` resolves this branch's head
with `git ls-remote`, and refetches only when that SHA differs from the one
stamped in `.rev`. Push here and the next apply on any machine picks it up —
no dotfiles commit needed.

**Do not enable Git LFS on this repo.** The fetch uses GitHub's source tarball,
which would hand out LFS pointer files instead of images.

## Credit

The theme backgrounds are mirrored verbatim from
[basecamp/omarchy](https://github.com/basecamp/omarchy) at commit
[`fd1034f`](https://github.com/basecamp/omarchy/tree/fd1034f71b16aa45d5431ab41ed9e48c89fdac8e/themes),
which ships them under the MIT license — see `LICENSE`, kept verbatim with its
copyright notice. Nothing here is my own photography; this repo is a mirror
kept for install-time convenience.
