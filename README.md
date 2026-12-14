<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for vivid</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

[vivid](https://github.com/sharkdp/vivid) generates `LS_COLORS` for `ls`, `eza`, `fd`, `tree` and friends.

## Usage

1. Copy the themes into vivid's themes folder:

   ```sh
   mkdir -p ~/.config/vivid/themes
   cp themes/limonluk-gece.yml themes/limonluk-sabah.yml ~/.config/vivid/themes/
   ```

2. Generate `LS_COLORS` in your shell's startup file:

   ```sh
   # bash / zsh
   export LS_COLORS="$(vivid generate limonluk-gece)"
   ```

   ```fish
   # fish
   set -gx LS_COLORS (vivid generate limonluk-gece)
   ```

Directories are blue, executables green, symlinks cyan, archives red, media magenta and source files bright blue, following the usual `ls` conventions.

## Building

The files in `dist/` are generated from the template and `palette.json` (shared by all Limonluk ports) with a small dependency-free script:

```sh
python3 build.py template.yml --format hex-ns --ext .yml --out themes
```

## Credits

This port is adapted from the Rosé Pine theme that ships with [sharkdp/vivid](https://github.com/sharkdp/vivid/blob/master/themes/rose-pine.yml) by the [Rosé Pine](https://rosepinetheme.com) team. Limonluk keeps Rosé Pine's neutrals and soft character, and reassigns the accent colours to the canonical ANSI hues. All credit for the original design and structure goes to them. Please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
