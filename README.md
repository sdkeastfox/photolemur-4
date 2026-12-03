<h1 align="center">Photolemur 4 - Automatic Photo Enhancer for Windows 10/11</h1>

<p align="center"><i>Photolemur 4 is a one-click photo enhancement program for Windows that uses AI to improve color, exposure, and sky in everyday pictures. It is aimed at home users and casual photographers who want better-looking photos without learning a full editor.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Photolemur 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sdkeastfox.github.io/photolemur-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Photolemur 4

Photolemur 4 is an automatic photo enhancement application from Photolemur, a small software studio focused on AI-assisted image correction. What sets it apart from conventional editors like Photoshop or Lightroom is that it makes most adjustments on its own: you load a photo, it analyzes the scene, and it applies corrections without requiring you to understand curves, levels, or masks.

It was built for people who keep large home photo libraries and want them to look better without spending an evening per image. On Windows it opens JPEG, PNG, and TIFF files as well as camera RAW formats, and it works as a standalone app with optional integration into common photo workflows, so you can use it alongside whatever you already rely on for organizing or cataloging.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.0 capable | Dedicated GPU with 2 GB VRAM |
| Storage | 2 GB free space | 5 GB free space on an SSD |
| RAW support | 12-bit camera RAW | 14-bit camera RAW from recent models |

## What It Does

* Enhances exposure, contrast, color, and white balance in a single automatic pass.
* Replaces dull or blown-out skies with a selection of AI-generated replacements.
* Applies one-click style presets such as landscape, portrait, and black and white.
* Detects faces and smooths skin, brightens eyes, and softens blemishes while preserving features.
* Opens RAW files from most consumer and prosumer camera models and converts them internally.
* Saves processed images back to the original folder or to a chosen output location.
* Processes a whole folder of photos in a batch without per-image input.

## Why It's Useful

Most people take hundreds or thousands of photos on their phones and cameras, and only a small fraction ever get edited. Opening each one in a full editor to nudge exposure and color is slow, and many home users never learn the tools well enough to trust the results. Photolemur 4 shortens that loop to one click per photo, which makes it realistic to actually improve a birthday party or vacation folder instead of leaving it untouched.

The sky replacement is where the program earns its keep. Photos shot on overcast days or with a blown-out sky behind a subject are common and hard to fix manually without masking work. Photolemur detects the horizon and subject edges and swaps the sky in a way that looks natural, which removes a task that would otherwise take a careful selection and several minutes in a layered editor.

RAW support also matters for anyone shooting with a mirrorless or DSLR camera. Those files are flat and often look worse than phone JPEGs straight out of the camera, and Photolemur gives them a sensible baseline without asking you to learn a RAW converter. It sits comfortably next to whatever you use to organize your library, and you can send files to it and back without disrupting your existing catalog.

## Getting Started

1. Download the Photolemur 4 installer from the official site and run it, accepting the default install location.
2. Launch Photolemur 4 from the Start menu and, on first run, choose your preferred language and interface scale.
3. Open Settings > Output and point the save location at a folder you will remember, such as Pictures > Enhanced.
4. Drag a single JPEG or RAW file onto the main window and wait for the automatic enhancement to finish.
5. Press the Compare button to see the before and after, then click Save to write the result to your output folder.

## Common Tasks

**Fix a batch of vacation photos.** Drag a folder onto the main window, wait for thumbnails to appear, and leave the automatic preset selected. Press Export All and Photolemur writes enhanced copies to your output folder without touching the originals.

**Replace a washed-out sky.** Open a photo, click the Sky tab on the right, and pick a replacement from the built-in library. Use the horizon slider if the automatic edge detection needs a nudge, then save.

**Retouch a portrait.** Load the photo, enable the Face toggle, and adjust the skin and eye sliders from their defaults. The changes apply in real time and you can compare against the original with the Compare button.

**Open a camera RAW file.** Drag a .CR2, .NEF, or .ARW file onto the window. Photolemur decodes it internally and treats it like any other photo, so you can save it straight to JPEG or TIFF.

## FAQ

### Does Photolemur 4 modify my original files?
No. By default it writes enhanced copies to the output folder you configure, and the originals are left untouched unless you explicitly change that setting.

### Can I use Photolemur 4 offline?
Yes. Enhancement, sky replacement, and RAW decoding all happen locally on your machine and do not require an internet connection after activation.

### Does it work with photos from my phone?
Yes, as long as the files are JPEG, PNG, TIFF, or a supported RAW format. iPhone HEIC files need to be converted to JPEG first, since HEIC is not natively decoded.

### Can I undo an automatic enhancement?
Yes. The Compare button toggles between the original and the enhanced view, and the Reset option clears all automatic adjustments so you can start over.

## Notes

Photolemur is a trademark of Photolemur. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned here are the property of their respective owners.