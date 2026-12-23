# Tone Forge

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/tone-forge/download/)
[![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/tone-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/tone-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/tone-forge/download/) [![Local first](https://img.shields.io/badge/Workflow-Local--first-7c3aed?style=flat-square)](https://hannes-software.com/tone-forge/)

> Patch oscillators, filters, and envelopes in a live visual modular synth—VST3, AU & standalone.

Free Community Edition modular synth VST, macOS AU, and standalone virtual modular synthesizer. Patch 28 node types, 22 effects, and 15 sounds live offline.

Connect an oscillator to a filter and see the waveform change as you play. Start with 28 node types and 15 free sounds, standalone or as a plugin.

**Tone Forge Community Edition is free to download and use.** Try a short bass note, then lengthen the envelope. Listen to how the filter changes the attack as you play different notes.

[Download Community Edition](https://hannes-software.com/tone-forge/download/) · [Watch demo](https://hannes-software.com/watch/tone-forge/) · [Product guide](https://hannes-software.com/tone-forge/) · [Help](https://hannes-software.com/tone-forge/help/) · [Report a bug](https://github.com/hannes-wan/tone-forge-official/issues/new?template=bug_report.yml)

## Download Tone Forge 0.1.13

| Platform | Package | Use it when |
| --- | --- | --- |
| Linux x64 (APPIMAGE) | [tone-forge-0.1.13-linux-x64.AppImage](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.13/tone-forge-0.1.13-linux-x64.AppImage) | Portable Linux desktop package |
| macOS universal | [tone-forge-0.1.13-macos-universal.dmg](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.13/tone-forge-0.1.13-macos-universal.dmg) | macOS disk image |
| Windows x64 | [tone-forge-0.1.13-windows-x64-setup.exe](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.13/tone-forge-0.1.13-windows-x64-setup.exe) | Guided Windows installer |

Checksums, installation notes, and the complete platform matrix live on the [official download page](https://hannes-software.com/tone-forge/download/).

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.
- **Disk space:** a few hundred megabytes free for the application and its bundled resources.

## Why Tone Forge exists

Tone Forge is a cross-platform visual modular synthesizer for sound design, synthesis lessons, and custom patching—available both standalone and as a DAW VST3 plugin on Windows, macOS, and Linux.

> **Edition boundary:** The technical sections below describe the complete product surface and can include optional licensed workflows. The exact free Community Edition scope is listed separately below.

### Build a synth patch one cable at a time

Start with a sound you like, then trace the cables to find the oscillator, filter and modulation that give it its character.

### Patch the signal path

Follow each oscillator through the mixer, filter and output. Inspect a module by selecting it in the graph.

### Design the motion

Edit the contour of a multisegment function generator and route it to a parameter such as filter cutoff.

### Audition while you edit

Hold C4 or play through a configured MIDI input. Compare parameter changes against the same note and watch the stereo monitor.

### Process the output

Add a stereo effect after the synth graph. Open its controls in the details panel and compare the sound with processing bypassed.

### Shape a bass sound

- Route an oscillator through a low-pass filter. Send a short envelope to the cutoff so the first part of the note comes through.
- Play the same note on the onscreen keyboard and watch the waveform change on the scope.

### Make a sustained chord move

- Use a slow oscillator to vary the filter. Raise the modulation depth until the movement carries across the chord.
- Compare the patch dry and with effects before saving it.

### Load the synth in your DAW

- The free synth includes 28 node types, 15 sounds, MIDI input and VST3 or AU on macOS.
- Pro adds wavetable and granular synthesis, sample import, alternate tunings and a step sequencer.

## Try a first workflow

### Trace the audio path and establish a reference note

Find the source, mixer, filter, and output in the starting sound. Select the oscillator and open its controls while following the audio connections through the graph. Start the audio engine and audition C4 at a comfortable level. Check the output monitor as you hold and release the same note. If the output stays quiet, trace the route to the output and check the source and gain levels before making more edits.

### Hear a change in the source and filter

Change the selected oscillator's waveform and play C4 again. The notes used for the comparison stay the same, so you can hear how the harmonic content of the source changes. Try the filter cutoff next and compare a few positions. Choose a setting that gives you an audible change with a modest turn. Check the edges into and out of the filter so the selected module is in the audio path you are actually hearing.

### Audition an envelope and an output effect

Connect an envelope to a modulation input on the filter or gain control. Compare a short attack with a slow one on the same note, then vary the release separately. Check the envelope's destination and modulation amount if the comparison is hard to hear. Once the dry patch is playing correctly, add a single output effect and audition a short phrase. Leave space between notes so you can hear what the effect does after the note ends.

## Community Edition is genuinely useful

- 28 node types, 22 effects in the menu and 15 factory sounds
- 61-key keyboard, MIDI input and oscilloscope
- VST3 · AU (macOS)
- Windows · macOS · Linux

Optional licensed workflows are available for people who need the expanded feature set. Licensing details belong on the website; the Community Edition remains the free way to evaluate and use the core product.

## See the real desktop workflow

### Live filter audition

![Live filter audition — Tone Forge](https://images.hannes-software.com/assets/tone-forge/screenshots/live-filter-audition-01-e6fe0d76f1.webp)

Hold C4 and adjust the band levels on the filter bank. The scope above the macros shows the output waveform.

### Oscillators and audio routing

![Oscillators and audio routing — Tone Forge](https://images.hannes-software.com/assets/tone-forge/screenshots/oscillator-graph-01-adbfd24334.webp)

Red and yellow cables connect both oscillators to the mixer. The mix goes through the filter to the output.

### Six-segment function generator

![Six-segment function generator — Tone Forge](https://images.hannes-software.com/assets/tone-forge/screenshots/function-envelope-01-6107add547.webp)

The function generator shows all six stages of the envelope. The blue cable routes the envelope to the filter’s cutoff input.

### Reverb on the output bus

![Reverb on the output bus — Tone Forge](https://images.hannes-software.com/assets/tone-forge/screenshots/output-reverb-01-9813fc1b20.webp)

Open the reverb pedal in the output effects strip to adjust feedback decay, damping and the dry/wet mix.

## Local-first by design

Tone Forge is a desktop workflow. Your working files stay on the machine unless you deliberately export or share them. The product page documents the exact capability boundary so the focused workflow can be evaluated on real evidence.

## Documentation

- [Build and Audition Your First Modular Synth Patch](https://hannes-software.com/tone-forge/help/build-a-first-modular-patch/)
- [Compare dry and wet output in Tone Forge](https://hannes-software.com/tone-forge/help/compare-dry-and-wet-synth-effects/)
- [Modular synth VST3 or standalone? Try the same patch in both](https://hannes-software.com/tone-forge/help/compare-modular-synth-vst-plugins/)
- [Hear filter cutoff and resonance in a modular synth](https://hannes-software.com/tone-forge/help/filter-cutoff-and-resonance/)
- [Shape a synth patch with an envelope](https://hannes-software.com/tone-forge/help/shape-a-patch-with-an-envelope/)

## Frequently asked questions

> **Community scope:** Community Edition includes the standalone app, VST3 and macOS AU plugins, 28 node types, 22 effects, 15 factory sounds, a 61-key keyboard, external MIDI input, and a live oscilloscope. Professional and Team unlock 38 node types (adding wavetable, granular, additive, spectral morphing, and step sequencer), 30 effects, 40 factory sounds, sample/wavetable/Scala tuning import, and saving personal patches and sound libraries.

<details>
<summary><strong>Can I change the synth patch while audio is running?</strong></summary>

Yes. Start audio, select an oscillator, filter, or envelope, and adjust parameters live in the inspector. Use Hold to audition C4 or a connected MIDI keyboard to compare your sound before and after every tweak.

</details>

<details>
<summary><strong>Can I use a MIDI keyboard or DAW?</strong></summary>

Yes. Play with an external MIDI keyboard or the built-in 61-key keyboard and watch the waveform on the oscilloscope. You can run Tone Forge standalone or load it as a plug-in inside your DAW.

</details>

<details>
<summary><strong>Which Tone Forge installer should I download?</strong></summary>

Choose the .exe installer for Windows x64, the universal .dmg for Mac or the .AppImage for Linux x64.

</details>

<details>
<summary><strong>Which Tone Forge installer includes the VST3 plugin?</strong></summary>

The website downloads include the standalone app and VST3 for Windows x64, macOS and Linux x64. The macOS disk image also includes an Audio Unit.

</details>

<details>
<summary><strong>Can I use Tone Forge offline?</strong></summary>

Yes. Synthesis, patching and MIDI playback run on your computer. The free edition needs no account. Website licenses require an internet connection for activation and periodic checks.

</details>

## Community, support, and security

- Bugs: [open a structured bug report](https://github.com/hannes-wan/tone-forge-official/issues/new?template=bug_report.yml)
- Ideas: [request a focused workflow improvement](https://github.com/hannes-wan/tone-forge-official/issues/new?template=feature_request.yml)
- Product help: [documentation and troubleshooting](https://hannes-software.com/tone-forge/help/)
- Private support: [support@hannes-software.com](mailto:support@hannes-software.com)
- Security reports: follow [SECURITY.md](SECURITY.md); do not post sensitive files, credentials, patient data, or private captures in public issues.

## Official repository

This is the official public distribution and community repository for Tone Forge: verified release links, current screenshots, documentation routes, issue intake, and security guidance. Product development happens in a private workspace; public issues here are the right place to report reproducible product behavior and request focused improvements.
