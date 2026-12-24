# gnome-rounded-blur

BigCommunity package of [gnome-rounded-blur](https://github.com/kancko/gnome-rounded-blur),
a small native library that adds a blur effect with rounded corners to GNOME Shell.

## Why it is needed

GNOME Shell's own `Shell.BlurEffect` blurs a plain rectangle. Shell surfaces
with rounded corners (panel menus, the calendar, notifications, the dock and the
Big Clipboard panel) then show square blurred tips outside their rounded edges.

This library provides `Blur.BlurEffect`, which applies the rounded mask inside
the blur pass itself. A separate mask effect cannot do this: masking inside the
blur is blurred back into a rectangle, and an offscreen mask outside it stops
the effect from sampling what is behind the surface.

It is used by:

- **Frosted Glass** (`frosted-glass@communitybig.org`, part of Big Gnome Center):
  rounded live blur on all Shell surfaces.
- **Big Clipboard** (`big-clipboard@communitybig.org`): the optional blurred panel
  background. Without this library that option has no effect.

## Behavior and safety

- The library is optional at runtime. Before loading it, each extension checks
  it in a separate `gjs` process with every symbol resolved (`LD_BIND_NOW=1`).
  If the check fails or times out, GNOME Shell keeps running without it: Frosted
  Glass blurs the wallpaper instead and repeats the check, and Big Clipboard's
  blurred panel option has no effect.
- GNOME Shell loads the library once per session. Log out and back in after
  installing or upgrading it.
- It requires GNOME 51. On GNOME 50 the package is installed together
  with the GNOME 51 upgrade by a full system update (`pacman -Syu`).

## Package contents

| Path | Purpose |
|---|---|
| `/usr/lib/libblur-effect-1.0.so*` | Native library |
| `/usr/lib/girepository-1.0/Blur-1.0.typelib` | GObject introspection data (`gi://Blur`) |
| `/usr/share/gir-1.0/Blur-1.0.gir` | Introspection source |
| `/usr/include/blur-effect-1.0/` and `/usr/lib/pkgconfig/blur-effect-1.0.pc` | Development files |

## Source

`upstream/` holds an unmodified copy of the upstream library, so the package
builds only from this repository:

| | |
|---|---|
| Upstream repository | <https://github.com/kancko/gnome-rounded-blur> (branch `master`) |
| Imported release | `v1.0.2` |
| Imported commit | `a4db9e5947b1cea0a05c57768356921420f91293` |

Do not edit files under `upstream/`. Fixes belong upstream; import them with a
new release. A fix that upstream has not released is kept in `patches/` and
applied by the PKGBUILD before the build:

| Patch | What it fixes |
|---|---|
| `0001-keep-the-blur-across-clipped-redraws.patch` | Blurred surfaces flickered while something above them animated. A redraw clipped to part of a surface blurred a framebuffer that already held the surface itself, so that part showed in a different shade for a frame. Such a redraw keeps the last whole blur and asks for a whole redraw. |
| `0002-ask-for-a-whole-redraw-only-when-touched.patch` | The first patch asked for a whole redraw even when the clip did not touch the surface, which Clutter paints all the same. Two blurred surfaces, such as the panel and the dock, then kept redrawing each other about 50 times a second on an idle screen. Applies on top of the first patch. |

Drop a patch when the release that carries its fix is imported.

## Building

The PKGBUILD builds `upstream/` with Meson against the installed mutter, then
checks that the library loads and creates a rounded effect:

```sh
cd pkgbuild
makepkg -si
```

## Maintenance

The library links against mutter's versioned libraries (`libmutter-clutter-51`,
`libmutter-cogl-51`). **Rebuild this package for every new GNOME major release.**
The package depends on that exact mutter major (`mutter>=51`, `mutter<52`), so
pacman holds the next GNOME back until the rebuilt package is in the repository;
raise both numbers in the PKGBUILD when rebuilding.

To import a new upstream release:

```sh
git clone https://github.com/kancko/gnome-rounded-blur.git /tmp/rounded-blur
git -C /tmp/rounded-blur log --oneline a4db9e5..master   # review the changes
rm -rf upstream && mkdir upstream
git -C /tmp/rounded-blur archive <tag> | tar -x -C upstream
```

Then update the release and commit in the table above, check that each patch
in `patches/` still applies or is no longer needed, build the package, and
confirm that `check()` passes against the target mutter.

## License

The library in `upstream/` is licensed under GPL-3.0-or-later by its upstream
authors (`upstream/LICENSE`).
The packaging files in this repository are licensed under the MIT License.
