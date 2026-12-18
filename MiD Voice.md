# MiD Voice

<p align="center">
  **Your Microphone. Your Voice. Your Sound.**
</p>

MiD Voice is a Windows microphone enhancement and voice processing application designed to give your microphone a cleaner, richer and more customizable sound.

Whether you're gaming with friends, streaming, recording content or joining online meetings, MiD Voice gives you control over how your voice sounds.

With real-time noise reduction, customizable voice styles and advanced studio controls, you can shape your microphone output to match your personal sound.

**MiD Voice is available in two editions: Portable EXE and NSIS Setup Installer.**

---

## Overview

MiD Voice processes your microphone audio in real time and routes the enhanced output through a virtual microphone device.

Its goal is simple: make microphone audio easier to control, cleaner to listen to and more suitable for everyday communication.

### Highlights

- Real-time microphone processing
- Adjustable background noise reduction
- Multiple built-in voice styles
- Custom equalizer controls
- Pitch and formant adjustment
- Voice clarity and body controls
- De-esser and compression
- Custom audio profiles
- Virtual microphone routing
- Live audio level monitoring
- Modern and minimal Windows interface

---

## Features

### 1. Voice Enhancement

Customize your microphone sound using a collection of built-in voice styles and adjustable audio controls.

Available voice styles:

| Style | Description |
|---|---|
| Natural | Clean and balanced voice |
| Warm | Fuller and softer sound |
| Crisp | Clear and detailed speech |
| Radio | Broadcast-inspired voice |
| Deep | Deeper natural tone |
| Gaming | Clear gaming communication |
| Streamer | Polished streaming voice |
| Ultra Deep | Extra-deep voice profile |
| Mature | Fuller and richer tone |
| Flat | Neutral microphone sound |

You can also adjust voice volume, bass, mid and treble to create your preferred sound.

### 2. Noise Reduction

Reduce unwanted background noise picked up by your microphone.

Noise reduction includes three quick presets:

- **Light:** Gentle noise reduction.
- **Balanced:** Everyday background noise control.
- **Strong:** More aggressive noise reduction.

You can also adjust the noise removal strength manually and enable or disable the Vidar filter.

### 3. Studio Controls

Fine-tune your microphone using advanced sound processing controls.

Available controls include:

- **Equalizer:** Five frequency bands — Bass, Warmth, Mid, Presence and Treble.
- **Pitch:** Adjust the pitch of your voice.
- **Formant:** Change the tonal character of your voice.
- **Clarity:** Adjust vocal definition.
- **De-esser:** Control harsh sibilant sounds.
- **Compression:** Balance differences between quiet and loud speech.
- **Body:** Adjust the fullness of your voice.

These controls let you experiment with different microphone sounds and create a setup that suits your preference.

### 4. Custom Profiles

Save your preferred microphone configurations and switch between them whenever you need.

Profile features:

- Create custom profiles.
- Save your current settings.
- Load saved configurations.
- Export profiles as JSON files.
- Import previously exported profiles.

Your audio preferences can be organized into separate setups for different uses.

### 5. Virtual Microphone

MiD Voice uses a virtual audio device to deliver processed microphone audio to other Windows applications.

When processing is enabled, MiD Voice switches the Windows default microphone to its processed audio output.

When disabled, your original microphone is restored.

Compatible use cases include:

- Discord
- OBS Studio
- Microsoft Teams
- Zoom
- Online multiplayer games
- Voice calls and streaming applications

Applications using a manually selected microphone may require you to select the MiD Voice virtual microphone yourself.

### 6. Live Audio Monitoring

Monitor your microphone input and processed output with live audio level meters.

Additional features:

- Microphone input level.
- Processed output level.
- Microphone test.
- Hear Myself monitoring.

**Tip:** Use headphones when enabling Hear Myself to avoid audio feedback.

### 7. Windows Integration

MiD Voice includes useful Windows features:

- Start with Windows.
- Microphone device selection.
- Refresh audio devices.
- System tray operation.
- Quick keyboard shortcuts.
- Single-instance application support.

Closing the main window keeps MiD Voice running in the system tray. Use the tray menu to reopen the application or quit it completely.

### 8. Personalization

Customize the application's appearance with:

- Dark theme.
- Light theme.
- Follow Windows theme.
- Multiple accent colours.
- Compact controls.

---

## Downloads

MiD Voice provides two Windows executable editions.

### Portable Edition

**File:** `MiD-Voice-Portable-0.1.0.exe`

- Directly launch the application.
- No NSIS installation process.
- Convenient for portable use.
- The required virtual audio device must already be installed.

### Setup Installer

**File:** `MiD-Voice-Setup-0.1.0.exe`

- Full Windows installation.
- Powered by NSIS.
- Installs the MiD Voice application.
- Includes setup for the required virtual audio device.
- Provides a standard Windows installation and uninstallation process.

**Recommendation:** Use the Setup Installer when installing MiD Voice on a new Windows PC for the first time. The Portable Edition is intended for systems where the required audio device is already installed.

---

## Installation Guide

### Setup Installer

1. Download `MiD-Voice-Setup-0.1.0.exe` from the Releases section.
2. Open the installer.
3. Follow the NSIS installation wizard.
4. Approve the Windows permission prompt when the virtual audio device needs to be installed.
5. Restart Windows if required.
6. Launch MiD Voice and select your microphone.
7. Enable microphone processing.

### Portable Edition

1. Download `MiD-Voice-Portable-0.1.0.exe`.
2. Run the executable.
3. Select your microphone.
4. Start using MiD Voice.

The virtual audio device must already be available for processed microphone routing.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Alt + M` | Toggle microphone processing |
| `Alt + H` | Toggle Hear Myself |
| `Alt + 1–9` | Select a voice style |
| `Alt + R` | Refresh audio devices |
| `Alt + P` | Open Profiles |

Shortcuts work while the MiD Voice window is focused.

---

## System Requirements

| Requirement | Support |
|---|---|
| Operating System | Windows 10 / Windows 11 |
| Architecture | 64-bit (x64) |
| Input | Microphone |
| Audio Device | Required virtual audio device |
| Permissions | Administrator approval for driver installation |

---

## Important Notes

- The Setup Installer is recommended for a fresh installation.
- Portable Edition does not perform the full NSIS installation.
- Windows may request administrator permission when installing the virtual audio device.
- Use headphones when monitoring your microphone.
- Unsigned application builds may display a Windows SmartScreen or Unknown Publisher warning. Only run installers obtained from the official MiD Voice release.

---

## Third-Party Notices

MiD Voice includes or uses third-party components.

These components retain their respective licences and terms:

- **Vidar:** Portions of the audio processing and Windows device integration are adapted from Vidar under its MIT licence.
- **VB-Audio Virtual Cable:** Bundled virtual audio driver, distributed under VB-Audio's applicable terms.
- **Manrope:** Interface font distributed under the SIL Open Font License.

Refer to `THIRD_PARTY_NOTICES.md` and the applicable third-party licence files for further details.

---

## Version Information

| Detail | Value |
|---|---|
| Application | MiD Voice |
| Version | 0.1.0 |
| Platform | Windows |
| Architecture | x64 |
| Installer | NSIS |
| Portable | Standalone EXE |
| Developer | MiD |

---

## Copyright & License

Copyright (c) 2026 MiD.

All Rights Reserved.

MiD Voice is proprietary software.

No permission is granted to copy, modify, redistribute, publish or commercially exploit MiD Voice without prior written permission from the copyright holder, except where otherwise permitted by applicable law.

Third-party components remain subject to their respective original licences and terms.

**MiD Voice — Make Your Voice Stand Out.**
