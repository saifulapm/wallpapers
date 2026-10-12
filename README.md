# wallpapers

Theme wallpapers for my desktop — the per-theme background sets my
[dotfiles](https://github.com/saifulapm/dotfiles) shell fetches at
`chezmoi apply` time.

This repo exists so the wallpapers are mine to add to and remove from, instead
of arriving as a pinned slice of somebody else's source tree. Machines used to
fetch the whole [omarchy](https://github.com/basecamp/omarchy) tarball and
discard everything but `themes/*/backgrounds/*`.

It is a modest bandwidth win and an honest one: these images are most of what
omarchy's tarball weighs — 111 MB there against 99 MB here, about 11% — so the
reason to split them out is control, not download size.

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

The `starship/` set is the exception to that licence. It came later, from
omarchy's [`d38b70c3`](https://github.com/basecamp/omarchy/commit/d38b70c3c2d7c10a52f4234dbeb6a04be8f900c7),
whose commit says the photographs remain copyright SpaceX and are not
covered by MIT. Omarchy adapted the theme from Erik Johansson's
[Starship To Orbit](https://github.com/erikrjohansson/omarchy-starship-to-orbit-theme).
