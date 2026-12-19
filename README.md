# Ultra Street Fighter IV — Omarchy theme

Remember the game that gave you a mostly hardcore American community to fight
against — to such a degree that you thought learning English through there would
be a good idea? How you picked up 80s values and ideas from there? A few
n-bombs and some mashing, sure, lots of friendships, some still lasting. Started
in Vanilla, but the final version is here since that’s what peeps expect. Had
its issues, but still — gotta respect the game that taught me a lot of what I
know and who I am these days. Natural extension for your hypr system — the one
I started with, the one that’s retro now, holy hell, still playable with friends
til Steam dies. Good vibes. In the words of Daigo Umehara (EVO 2017, different
game in the series, but…): “Fighting game, it’s something, so great!”

What if your desktop matched Capcom’s *Ultra Street Fighter IV* **Ultra amber →
ink-splatter crimson** on a sumi-e void instead of another flat dark mode? Same dual-accent border trick as Asphalt, HEV, Galuga, CS, Cyber Shadow, Doom 2016, Eternal, Caged, KI, Rising, Stanley, SF6 & T2D —
different arcade.

Fighting-game theme for [Omarchy](https://omarchy.org/). Inspired by the look of
*Ultra Street Fighter IV* — **not affiliated with Capcom** (see
[Credits](#credits--legal-ish) below).

No Omarchy pack turned up. HyperSpin / Steam Grid “USFIV” skins are logo-heavy
frontends, not a Hyprland palette. Windows / Rainmeter SF packs don’t hand you
colors.toml. Built from Steam store / library art and Wallhaven key art the same
way as the rest of the series (see [More themes like this](#more-themes-like-this)).

<p align="center">
  <img src="logo.png" alt="Ultra Street Fighter IV wordmark used for README / branding" width="420" />
</p>

![Desktop preview](preview.png)

## Install

It's in Omarchy's [theme gallery](https://omarchy.org/themes/). Open the Omarchy menu, pick **Install > Style >
Theme** and paste this address:

```
https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme
```

Or paste this into a terminal:

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme.git
```

Either way the theme is switched on straight away. Don't run
`omarchy theme set` after it: a second switch skips the first wallpaper.

Coming back to it later? Pick **Ultra Street Fighter IV** in **Appearance > Theme**.

## Wallpapers

16 wallpapers come with the theme. Flip through them with
**Appearance > Background**, or `omarchy theme bg next`.

Each wallpaper starts with a short intro clip that rises out of the theme's
colors and settles on the picture, and the first one also has a slow loop.
They were made with a small scripted generator. I'm mostly blind, so they look
cool to me, but a well-sighted person might fairly call them trash. If that's
you: swap in your own, or turn intros off with
`omarchy theme bg intro disable`.

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. It stays
completely still: no intro, no loop.

## There's more

Everything above is Omarchy's own way of applying a theme. These extras go further, and each is optional.

<details>
<summary><strong>Make the rest of the desktop match</strong> (my plugins, for every theme)</summary>

The theme already colors everything Omarchy themes. These plugins of mine
carry the same colors further, and they work with every theme, not just this
one. They're optional and don't need each other: pick what you want.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK apps: Papers, GNOME Disks, BleachBit, LibreOffice's toolbars |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)** | Websites, in Google Chrome, Chromium, Brave and Edge |
| **[OmaSteam](https://github.com/AlxWolfenstein97/omasteam)** | Steam, and with OmaWeb its store and community pages (install Steam first) |
| **[OmaChat](https://github.com/AlxWolfenstein97/omachat)** | Discord: Vesktop and other clients, and with OmaWeb the web app |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | The mouse pointer |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio (install OBS first) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud's in-game overlay (install Gaming Tools first) |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | The text console |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | The Limine boot menu (Limine machines only) |

[OmaMenu](https://github.com/AlxWolfenstein97/omamenu) isn't about colors: it makes long names in the menu
scroll so you can read them.

**All of them at once.** Leave out any line you don't want. `--yes` skips the
questions, and your password may be asked once:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine machines only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
# My way, uncomment what you want. Root GTK apps (sudo bleachbit) follow
# live too, instead of the line above (the trade is in Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh --with-root
# Open GTK4 windows repaint live: SaneAspect's gtk4-live-css, built here
# for your channel's gtk4 and rebuilt by updates (a few minutes; Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/bin/chroma-gtk4-live on
# Websites:
omarchy plugin add https://github.com/AlxWolfenstein97/omaweb.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/install.sh --yes
# Steam: install it first from the Omarchy menu (Install > Gaming > Steam),
# then uncomment (OmaSteam's README has the rest):
# omarchy plugin add https://github.com/AlxWolfenstein97/omasteam.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omasteam/install.sh --yes
# Discord: the web app Omarchy ships, or the client you pick in OmaChat's README:
# omarchy plugin add https://github.com/AlxWolfenstein97/omachat.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omachat/install.sh --yes
```

**All of them gone again**, with only the packages they installed removed:

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/uninstall.sh --yes
```

Each plugin's README covers installing and removing it on its own.

Someone else's plugin, gladly:

- **[OMCP](https://github.com/btsouth/omarchy-omcp):** an MCP desktop bridge
  that lets an AI agent switch themes, arrange windows and take screenshots,
  which is how this theme gets checked and shot.

Browse more on the [Omarchy plugin marketplace](https://plugins.omarchy.org/),
or see [just mine](https://plugins.omarchy.org/?author=AlxWolfenstein97#catalog), hearts and all.

</details>

<details>
<summary><strong>This theme's About and screensaver art</strong></summary>

Omarchy's About screen and screensaver can show this theme's own text art. To
use it, paste:

```bash
cp ~/.config/omarchy/themes/ultra-street-fighter-iv/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/ultra-street-fighter-iv/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Skip this if you already have your own art in `~/.config/omarchy/branding/`,
or back it up first: that folder is really meant for *your* marks, and
there's no need to bring mine. Run the two lines again whenever you come back
to this theme. You can also change the text by hand in **Appearance >
Branding > About** (or **Screensaver**) **> Edit Text**.

The `logo.png` and `icon.png` files are the same marks as pictures, for this
page and for **Set From Image**. In my experience Omarchy's picture-to-text
step is a bit finicky with color and boxes, so the text files are the good
path.

</details>

## Taste

Colors and contrast are tuned for what I like to look at. If they feel loud or
wrong for you, fork and retune `colors.toml` without guilt.

## Good to know

- **The lock screen is Omarchy's own.** On Omarchy 4.0 to 4.5 these themes had
  their own unlock pictures. Omarchy 4.6 retired theme unlock screens: it now
  shows the Omarchy logo in your theme's colors. If an old unlock picture still
  shows up, update Omarchy itself and it goes away.

## More themes like this

[Asphalt Legends](https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme), [Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme), [Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme), [Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme), [Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme), [C.A.G.E.D.](https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme), [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme), [Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme), [Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme), [Operation Galuga](https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme), [The Stanley Parable: Ultra Deluxe](https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme), [Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme), [Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme).

Not from a game: [Noctalia](https://github.com/AlxWolfenstein97/omarchy-noctalia-theme) brings over the
palette of the Noctalia shell, where the itch to theme everything started.

<details>
<summary><strong>How it's made</strong> (for theme reviewers and the curious)</summary>

### What's in the pack

| File | What it's for |
|------|---------------|
| `colors.toml` | The palette: the theme itself |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers |
| `backgrounds/intros/` | One intro clip per wallpaper, named after it (all but the wordmark) |
| `backgrounds/loops/` | The looping clip for the first wallpaper |
| `preview.png` | The picture in Omarchy's theme picker |
| `icon.txt` / `logo.txt`, `about.txt` / `screensaver.txt` | About and screensaver text art |
| `icon.png` / `logo.png` | The same marks as pictures |

The theme is files only: no scripts, hooks or anything that runs. Omarchy
generates every app's colors from `colors.toml`.

### Installing by hand

`omarchy theme install` clones the repo into
`~/.config/omarchy/themes/ultra-street-fighter-iv` and switches to it. To do the same by hand:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme.git ~/.config/omarchy/themes/ultra-street-fighter-iv
omarchy theme set "Ultra Street Fighter IV"
```

Intros live in `backgrounds/intros/<wallpaper-stem>.mp4`. Omarchy 4.5 plays
them on a theme switch, and 4.6 also when you change wallpaper within the
theme. Loops in `backgrounds/loops/` are a 4.6 option.

</details>

## Credits / legal-ish

- Visual inspiration and reference art from **Capcom**’s *Ultra Street Fighter IV*
  branding and marketing (Steam library hero / logo, HUD-less Steam store
  screenshots). **Not affiliated with, endorsed by, or sponsored by Capcom.**
  Just public pixels arranged into an Omarchy theme — no money, no official
  product.
- Wallhaven IDs used for key art: `0qkrml`, `eojgjw`, `8gg6eo`.
- Steam store shots kept (Rolento jungle, Poison/Makoto ship, Hugo/Guy street,
  Decapre lab, Blanka/Abel factory, Ryu/Ken hadoken, Dan/Fei Long elevator,
  Sagat/Balrog Jurassic, Ibuki/Decapre skate park, Cody/Honda hangar,
  Bison/Ken lanterns) and the library-hero pad were checked for HUD, title
  overlays, and Ultra-era roster/stage fit before shipping — logo-bearing
  Wallhaven comps (`49rvjd`), SNES collage (`492g5k`), unrelated “hardcore
  gamer IQ” collage (`nkz9qd`), plus Wallhaven IDs that weren’t Ultra-era
  key art (`0jzoky`, `4yprgk`, `4yprgg`, `0pdxje`, `4gel9d`) and one Steam
  store shot that didn’t belong (`ss` market pair) were dropped on purpose.
- If Capcom hates this existing, they can say so and I’ll deal with the repo
  accordingly.

## License

Do whatever you want with this theme pack unless Capcom (or the law) says
otherwise. Fork it, recolor it, ship it in a rice. No warranty — it’s wallpaper
and hex codes.
