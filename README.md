<div align="center">

<img src="ae5command/icons/hicolor/scalable/apps/ae5-command.svg" width="96" alt="AE-5 Command icon">

# AE-5 Command

**A Sound Blaster Command–style control panel for the Sound Blaster AE-5 and AE-5 Plus on Linux.**

SBX effects · 10-band hardware EQ · Scout Mode · speaker & headphone setup · CrystalVoice · RGB lighting · profiles · 24-bit/192 kHz output · no more alsamixer

![License: MIT](https://img.shields.io/badge/license-MIT-e3262f)
![Platform: Linux](https://img.shields.io/badge/platform-Linux-1c1e22)
![GTK 4](https://img.shields.io/badge/GTK-4-1c1e22)
![Python 3](https://img.shields.io/badge/python-3-1c1e22)

<img src="screenshots/acoustic-engine.png" width="860" alt="Acoustic Engine page">

</div>

---

On Windows, Creative's Sound Blaster Command controls the card's DSP effects, EQ, headphone amp
and lighting. On Linux, the kernel driver exposes most of the same features, but only as a long
list of cryptic `alsamixer` controls. **AE-5 Command** puts them back into a familiar GUI.

Everything runs on the card's own DSP through the in-kernel `snd-hda-codec-ca0132` driver.
There are no PipeWire plugins and no extra CPU load.

> [!NOTE]
> This is an unofficial community project. It is not affiliated with, endorsed by, or supported
> by Creative Technology Ltd. "Sound Blaster" is a trademark of Creative Technology Ltd.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [No more alsamixer: automatic unmute](#no-more-alsamixer-automatic-unmute)
- [Sample rate and bit depth](#sample-rate-and-bit-depth)
- [Lighting](#lighting)
- [Command line](#command-line)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)
- [Building from source](#building-from-source)
- [Contributing](#contributing)
- [License](#license)

## Features

| Page | What you can control |
|---|---|
| **Acoustic Engine** | SBX master switch; Surround, Crystalizer, Bass (with crossover), Smart Volume (Normal / Loud / Night) and Dialog+, each with a level slider |
| **Scout Mode** | One switch that turns on a footstep-focused EQ curve and Smart Volume, then restores your previous settings when you turn it off |
| **Equalizer** | The card's 10-band hardware EQ (31 Hz – 16 kHz, ±24 dB), 14 presets, and your own saved presets |
| **Mixer** | Master, Front, Rear, Center, Subwoofer, Microphone and What U Hear levels, each with mute |
| **Playback** | Speakers ↔ Headphones, headphone auto-switch, output sample rate & bit depth, 2.0 / 2.1 / 4.0 / 4.1 / 5.1 speaker setup with a clickable speaker test, full-range speakers, bass redirection, headphone impedance gain (Low / Medium / High) |
| **Recording** | Mic / Line In / Front Mic, mic level and boost (0–30 dB), CrystalVoice: Focus (beam width), Noise Reduction, Smart Volume, and VoiceFX with 14 voices |
| **Lighting** | External RGB strip: Static, Gradient, Color Cycle, Breathing, Rainbow Wave, Off; brightness, speed, LED count |
| **Settings** | DAC sound filter, profiles, automatic unmute, restore settings at login, and a raw view of every control the driver exposes |

You can also switch the output device, set the master volume and change profile from the
bottom bar on every page.

## Screenshots

| Equalizer | Playback |
|---|---|
| ![Equalizer](screenshots/equalizer.png) | ![Playback](screenshots/playback.png) |
| **Recording** | **Mixer** |
| ![Recording](screenshots/recording.png) | ![Mixer](screenshots/mixer.png) |
| **Lighting** | **Settings** |
| ![Lighting](screenshots/lighting.png) | ![Settings](screenshots/settings.png) |

## Requirements

- **Card:** Sound BlasterX AE-5 or AE-5 Plus. The AE-7 uses the same driver and is detected too,
  but hasn't been tested.
- **Kernel driver:** `snd-hda-codec-ca0132`, included in all mainstream kernels.
- **DSP firmware:** `ctefx-desktop.bin` from the `linux-firmware` package. Without it, the card's
  effects don't work.
- **Desktop:** any desktop that runs GTK 4 apps (COSMIC, GNOME, KDE Plasma, …).
- **Packages:** Python 3, PyGObject with GTK 4, `alsa-utils`. The `.deb` and `.rpm` install
  these for you.
- **Sound server:** PipeWire with WirePlumber, needed only for the *Output Format* feature.

Tested distributions: Pop!_OS 26.04. Other Ubuntu, Debian and Fedora based distributions
should work too.

## Installation

Download the latest package from the [**Releases**](../../releases/latest) page.

### Pop!_OS · Ubuntu · Debian · Linux Mint

```bash
sudo apt install ./ae5-command_1.2.0_all.deb
```

### Fedora · Nobara

```bash
sudo dnf install ./ae5-command-1.2.0-1.noarch.rpm
```

### Any distro, without a package

This installs for your user only. It doesn't install the boot and resume-from-suspend unmute
service (see [automatic unmute](#no-more-alsamixer-automatic-unmute)).

```bash
git clone <this repository's URL>
cd ae5-command
./install.sh
```

`install.sh` uses `apt` for its dependencies. On other distros, install the equivalents of
`python3-gi python3-gi-cairo gir1.2-gtk-4.0 alsa-utils` first.

### Uninstall

```bash
sudo apt remove ae5-command      # or: sudo dnf remove ae5-command
./uninstall.sh                   # if you used install.sh (add --purge to delete profiles)
```

If you changed **Output Format**, set it back to *Default* before uninstalling. Otherwise
PipeWire keeps using that rate.

## Usage

Open **AE-5 Command** from your app launcher, or run `ae5-command`. The app finds the card
automatically.

Changes apply live, the same as on Windows. A few things work differently from Windows:

- **Effects need their master switch.** The Acoustic Engine effects and the EQ only work while
  the *SBX Acoustic Engine* switch is on. Recording effects need *CrystalVoice* on.
- **The card forgets its settings when powered off.** Turn on
  *Settings → Restore settings at login* to reapply your last settings every time you log in.
- **Profiles** save every card setting plus your lighting. Save them in *Settings*, and switch
  between them from the bottom bar.

To try the interface without the card installed:

```bash
ae5-command --demo
```

## No more alsamixer: automatic unmute

On Linux the AE-5 often starts with its outputs muted or at zero volume. Normally that means
opening `alsamixer` and unmuting channels by hand after every boot. AE-5 Command does it
automatically:

| When | How |
|---|---|
| At boot | `ae5-command-unmute.service`, run after the saved ALSA state is restored |
| After suspend / resume | A systemd sleep hook re-runs the service |
| At login | 5 seconds after PipeWire starts (`/etc/xdg/autostart/ae5-command-unmute.desktop`) |
| When the app opens | A message tells you if anything was unmuted |

Only muted switches are turned on, for Master, Front, Rear, Center, Subwoofer and Mic. Only
volumes at exactly zero are raised: Master to 50%, speaker channels to maximum, mic to 60%.
Levels you've set yourself are left alone.

- To turn it off for your login, use *Settings → Unmute the card automatically*.
- To stop the boot and resume part: `sudo systemctl disable ae5-command-unmute`
- To run it by hand: `ae5-command --unmute`

## Sample rate and bit depth

By default, PipeWire converts everything to 48 kHz. *Playback → Output Format* changes that:

| Option | Behaviour |
|---|---|
| **Default** | PipeWire's normal 48 kHz |
| **Match source** | The rate follows what's playing: 44.1 kHz music plays at 44.1 kHz, and so on |
| **Always N kHz** | Everything is resampled to that rate, e.g. *Always 192 kHz* with *24-bit* |

The app only offers rates and bit depths the card itself reports. While audio plays, the
**"Card is running at"** line shows what the hardware is actually receiving, for example
`192 kHz · 24-bit · 2 ch (S32_LE)`. S32_LE is normal: Linux carries 24-bit audio to this type
of card in 32-bit frames.

The setting is stored in two small files, which choosing *Default* removes:

```
~/.config/pipewire/pipewire.conf.d/60-ae5-command.conf
~/.config/wireplumber/wireplumber.conf.d/60-ae5-command.conf
```

> [!IMPORTANT]
> This is **not** a bit-perfect *Direct Mode*. On Linux the card's DSP is always in the
> playback path, and the driver has no way to bypass it. To get as close as possible, set
> *Match source* and turn off the SBX switch, the EQ and Scout Mode.

## Lighting

The Lighting page controls the **external RGB strip** that plugs into the card's LED header.
It uses the `AE-5 LED Strip` ALSA control, which was added to the upstream kernel only
recently.

- On older kernels, the page explains that lighting isn't available yet. Everything else
  works normally.
- The LED on the card itself can't be controlled from Linux.
- Animated modes run while the app is open, or in the background if *Restore settings at
  login* is on.

## Command line

```text
ae5-command                      open the GUI (auto-detects the card)
ae5-command --demo               simulated card, for trying the interface
ae5-command --card N             use ALSA card N instead of auto-detecting
ae5-command --unmute             unmute the card (what you'd do in alsamixer) and exit
ae5-command --restore            re-apply your last settings without opening a window
ae5-command --format 192000:24   set output rate / bit depth (or: match, default)
```

## Troubleshooting

<details>
<summary><b>"Sound Blaster AE-5 not found"</b></summary>

Check the card is detected:

```bash
cat /proc/asound/cards
grep -l "AE-5\|CA0132" /proc/asound/card*/codec#*
```

If it's listed under a different card number, run `ae5-command --card N`.
</details>

<details>
<summary><b>Effects, EQ or Scout Mode do nothing</b></summary>

- Make sure the *SBX Acoustic Engine* switch is on.
- Check the DSP firmware is installed:

  ```bash
  ls /lib/firmware/ctefx-desktop.bin*
  ```

  If it's missing, run `sudo apt install --reinstall linux-firmware` and reboot.
- Check the kernel log for firmware errors: `sudo dmesg | grep -i ca0132`
</details>

<details>
<summary><b>Still no sound after boot</b></summary>

Run `ae5-command --unmute` and read its output, then check the service:

```bash
systemctl status ae5-command-unmute
```

If you still have to change something in `alsamixer`, please
[open an issue](../../issues) with the name of that control.
</details>

<details>
<summary><b>Silence or crackling after changing Output Format</b></summary>

Pick a lower rate, or *Default*. To check which rates your card reports:

```bash
grep -m3 -A2 "rates" /proc/asound/card*/codec#0
```
</details>

<details>
<summary><b>A setting is greyed out</b></summary>

Your kernel's driver doesn't expose that control. Hover over the setting to see the control's
name. *Settings → Advanced* lists every control your driver does expose.
</details>

## How it works

- **Card controls:** the app reads and writes the driver's ALSA mixer controls with `amixer`
  from `alsa-utils`. It needs no root access: your login session already has access to the
  sound card.
- **Control mapping:** control names come from the mainline driver
  ([`sound/hda/codecs/ca0132.c`](https://github.com/torvalds/linux/blob/master/sound/hda/codecs/ca0132.c)).
  EQ values are -24…+24 dB in 1 dB steps, and crossovers are the slider value × 10 Hz.
- **Lighting:** LED frames are written straight to `libasound` through `ctypes`, so animations
  don't start a new process for every frame.
- **Output format:** set through PipeWire and WirePlumber drop-in config files, matched to
  the card by its PCI address so it survives card renumbering.
- **Storage:** settings and profiles are kept in `~/.config/ae5-command/`.

```
ae5command/
├── app.py          GTK 4 user interface
├── backend.py      ALSA control access, card detection, unmute logic
├── audioformat.py  sample rate / bit depth via PipeWire + WirePlumber
├── lighting.py     RGB strip effects and writer
├── profiles.py     profiles, settings and autostart
└── __main__.py     command-line entry point
packaging/
├── build-packages.sh   builds the .deb and .rpm
└── system/             unmute service, sleep hook, login autostart
```

## Building from source

Run from a checkout without installing anything:

```bash
./ae5-command --demo
```

Build the packages. This needs `dpkg-deb`, plus `rpmbuild` for the `.rpm`
(`sudo apt install rpm`). The output goes in `dist/`:

```bash
./packaging/build-packages.sh
VERSION=1.3.0 ./packaging/build-packages.sh   # choose the version number
```

## Contributing

Bug reports and pull requests are welcome. The most useful things to include are:

- your distro, kernel version (`uname -r`) and card (AE-5 or AE-5 Plus)
- the output of `amixer -c N controls` for your card
- for a control that doesn't respond: its name, and what you expected it to do

Testing on the **AE-7** and on non-Ubuntu distributions is especially appreciated.

## License

[MIT](LICENSE)
