<p align="center"><img src="icon.png" width="128" alt="IconStrip icon"></p>

<h1 align="center">IconStrip</h1>

<p align="center">Real icons for your Sanytron UltraBar X: profiles and strip buttons, on any of 16 card themes.</p>

<p align="center"><a href="https://github.com/Xactoblade/iconstrip/releases/latest"><b>Download for Mac</b></a> · free · macOS 14 or later · Apple Silicon and Intel</p>

---

UltraWorkSpace gives a new profile a plain gray gradient, and its image picker only offers Sanytron's hosted glyphs.
IconStrip lists your profiles and strip buttons, suggests an icon for each, and writes the ones you pick into
UltraWorkSpace's project. Then you press **Deploy project** in UltraWorkSpace, as usual.

<p align="center"><img src="screenshots/profiles.png" alt="IconStrip: your profiles as the bar shows them, with a Gradient card, its colors and the icon color"></p>
<p align="center"><img src="screenshots/card-themes.png" alt="IconStrip's card theme gallery, each theme drawn with the profile's own icon"></p>

More on the [IconStrip page](https://adducci-apps.vercel.app/iconstrip/).

## What it does

- **Suggests an icon for every profile:** your Mac app's own icon when a profile is named after an app ("Illustrator"
  gets Adobe Illustrator's icon), the app most of its buttons open, or a line icon that fits what's on it. On macOS 26,
  Apple Intelligence (on device) helps with profiles nothing else explains.
- **Icons from anywhere:** your Mac apps, 1,544 Lucide line icons in any color, or your own image (PNG, JPEG, HEIC, PDF,
  SVG, icns).
- **16 card themes** behind the icon, from Glass and Neon to Aluminum and Holographic, each previewed with your icon.
- **Size and labels:** the icon's size on profiles and buttons, and each button's label on or off.
- **Drawn the way the bar draws it:** previews follow the bar's own cropping, corners and label, so what you see is what
  the strip shows.

## Install

1. Download **IconStrip-x.y.z.dmg** from [Releases](https://github.com/Xactoblade/iconstrip/releases/latest).
2. Open it and drag **IconStrip** to **Applications**.
3. Open IconStrip. It is signed and notarized by Apple, so macOS only asks once whether to open an app from the internet.

You need **UltraWorkSpace** installed and opened at least once, with a project saved. IconStrip edits that project; it
never talks to the bar itself.

## Using it

1. Pick icons, cards and sizes, then press **Apply** (⌘↩). IconStrip quits UltraWorkSpace if it's open, backs up the
   project and writes the icons into it.
2. In UltraWorkSpace, press **Deploy project**. Nothing changes on the bar until you do.

## Safe to try

- Undo (⌘Z) and **Revert All Changes** take back anything not yet applied; **Keep Current** leaves one item as it is.
- Every Apply backs up the project first: **File → Restore From Backup** puts any backup back.
- **Restore Original** takes one profile or button back to how it was before IconStrip.

## Privacy

IconStrip runs entirely on your Mac. It has no account, no analytics and makes no network connections; Apple
Intelligence suggestions run on device.

## Support

Something not working? [Open an issue](https://github.com/Xactoblade/iconstrip/issues) with what you see and your macOS
and UltraWorkSpace versions.

---

IconStrip is free to use. © 2026 Brian Adducci. All rights reserved.
Not made by or affiliated with Sanytron. UltraBar, UltraWorkSpace and LineOS are Sanytron's.
Line icons: [Lucide](https://lucide.dev) (ISC license). Fonts: Racing Sans One and Roboto (SIL Open Font License 1.1).
