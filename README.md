# WiiRevive AHB

**Experimental Wii homebrew recovery WAD manager for consoles where the HackMii Installer refuses to install.**

WiiRevive AHB is an unofficial adaptation of YAWM ModMii Edition with hardware-access initialization derived from CleanRip. It is intended for troubleshooting and restoring homebrew functionality on an original Wii that you own.

## What it does

- Attempts to obtain AHB hardware access while running on IOS58.
- Displays the AHB access status and active IOS before opening the WAD manager.
- Provides YAWM's WAD management and homebrew application launching features.
- Refuses to proceed to its main menu if AHB access is unavailable.
- Includes a plain startup diagnostic screen intended to improve readability.

## How it was launched (tested method)

1. Launch the original YAWM via LetterBomb using ModMii's HackMii Solutions setup.
2. From the original YAWM, launch the modified WiiRevive AHB `boot.dol` from the SD card.
3. Check that the diagnostic screen reports **AHB ACCESS: ENABLED** and **Running on IOS58**.
4. Continue to the WAD manager and select the compatible, authorized WADs you need to install. Do not uninstall system IOS files.

This is the launch sequence reported by the original tester. It does not guarantee compatibility with every WAD or Wii console.

## Real-world test

On December 4, 2026, one original Wii with a persistent HackMii Installer failure successfully launched this modified YAWM and displayed **AHB ACCESS: ENABLED** and **Running on IOS58**. The tester reported successful installation of a homebrew channel and a WiiWare title. The tester subsequently accessed the separate d2x cIOS Installer and reported successful installation of cIOS slots 248–251.

**HackMii itself continued to report an installation failure.** This project is an alternative recovery aid, not a verified fix for HackMii, and it does not install BootMii or provide brick protection. Testing is limited to one console; the menu also exhibited display issues.

## Downloads

- [Latest GitHub Actions builds](https://github.com/inegro34/YAWM-AHB/actions)
- [Successful diagnostic build, December 4, 2026](https://github.com/inegro34/YAWM-AHB/actions/runs/47420763883)

Open a successful run and download its artifact. Extract the archive; the executable is named `boot.dol` for compatibility with Wii homebrew loaders. GitHub Actions artifacts may expire and may require signing in.

The build includes the DOL, ELF, corresponding source archive and upstream source revision identifiers. It does not include Nintendo IOS files, commercial games or WAD collections.

## Important safety notes

- Experimental software: not a general-purpose unbricking tool.
- Original Wii only; Wii U vWii and Wii mini compatibility have not been established.
- Use only on your own console and with files you are authorized to use.
- Back up your NAND where possible before modifying system software.
- Do not uninstall system IOS files or install unknown or mismatched WADs. If the interface is unreadable or unstable, stop.
- A successful build or AHB status screen does not establish that every installation will succeed.

## Build and credits

GitHub Actions builds the project using the pinned devkitPPC 2024-06-12 container and packages the modified source. See the [workflow](.github/workflows/build-yawm-ahb.yml) for build configuration.

This is an independent experimental derivative, not an official release of either upstream project.

- [YAWM ModMii Edition](https://github.com/modmii/YAWM-ModMii-Edition) — original WAD manager and its contributors.
- [CleanRip](https://github.com/emukidid/cleanrip) — hardware-access initialization and its contributors.
- [devkitPro](https://devkitpro.org/) — Wii development toolchain.

Upstream copyright and license notices apply; see the corresponding source package and upstream projects.
