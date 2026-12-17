# Tone Forge — Free Offline Modular Synth VST, macOS AU & Visual Modular Synthesizer

<div align="center">

<h3>Patch oscillators, resonant filters, 6-segment envelopes, LFOs, and stereo output effects on a readable live node graph — 28 free node types, 22 effects, 15 factory sounds, and a real-time oscilloscope in standalone, VST3, and macOS AU.</h3>

![Community Edition Free — No Account](https://img.shields.io/badge/Community%20Edition-Free%20%E2%80%A2%20No%20Account-10b981?style=for-the-badge)
![Native Rust DSP — Offline Desktop](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-8b5cf6?style=for-the-badge)
![Free VST3 / macOS AU / Standalone](https://img.shields.io/badge/Formats-Standalone%20%2F%20VST3%20%2F%20AU-2563eb?style=for-the-badge)
![28 Free Nodes / 38 Total Modules](https://img.shields.io/badge/Graph-28%20Free%20%2F%2038%20Total%20Nodes-d97706?style=for-the-badge)
![22 Free FX / 15 Free Sounds / 40 Total](https://img.shields.io/badge/Library-22%20FX%20%E2%80%A2%2015%20Free%20%2F%2040%20Sounds-0f766e?style=for-the-badge)
![61-Key + MIDI + Live Oscilloscope](https://img.shields.io/badge/Play-61--Key%20%2B%20MIDI%20%2B%20Scope-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/tone-forge/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/tone-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/tone-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/tone-forge/download/)

**[Download Community Edition](https://hannes-software.com/tone-forge/download/)** · [Watch demo](https://hannes-software.com/watch/tone-forge/) · **[Audio Demos: 3,600 Hz vs 520 Hz](https://hannes-software.com/tone-forge/#media-samples)** · **[Browser Synthesizer](https://hannes-software.com/tools/online-synthesizer/)**

[Why Tone Forge](#why-tone-forge) · [Compare](#how-tone-forge-compares-to-vcv-rack-cardinal-and-vital) · [Patch Graph](#visual-modular-patch-graph) · [First 3 Patches](#learn-modular-synthesis-your-first-3-patches) · [Nodes & Macros](#node-catalog-output-fx-and-macros) · [DAW Setup](#daw-vst3-au-and-midi-setup) · [Editions](#community-edition-vs-optional-licensed-editions) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Tone Forge visual node-graph modular synthesizer patching two oscillators via red and yellow cables through mixer and filter to output.](https://images.hannes-software.com/assets/tone-forge/screenshots/oscillator-graph-01-adbfd24334.webp)

<sub><strong>Tone Forge</strong> visual <strong>modular synth VST</strong> &amp; standalone workbench — trace audio cables (oscillators → mixer → filter → output) separately from modulation leads, edit live parameters in the inspector, and press <strong>Arrange</strong> anytime to keep your patch legible.</sub>

</div>

---

> [!TIP]
> **Hear live modular synthesis in 10 seconds — no MIDI controller required:** Open **Tone Forge**, load **Classic subtractive** from the 15 free factory sounds, click **Start audio**, and press **Hold to audition C4** (or play the 61-key onscreen / 2-octave computer keyboard). Select the **Lowpass** filter and sweep **Cutoff** downward while watching the live oscilloscope smooth sharp sawtooth harmonics into a warm sine wave in real time.

---

## Why Tone Forge?

Sound designers, producers, and students looking for a **modular synth VST** or trying to **learn modular synthesis** usually hit one of two walls: Eurorack emulators that turn a simple two-oscillator bass patch into a tangled spaghetti wall (or lock DAW VST3 hosting behind a separate upgrade), or fixed-architecture soft synths that hide how oscillators, filters, and envelopes actually wire together.

**Tone Forge** is a native **modular software synthesizer** designed for instant visual clarity both standalone and inside your DAW:

- **Readable node graph instead of cable spaghetti:** Audio routing flows cleanly left-to-right alongside color-coded modulation cables and a right-hand parameter inspector — click **Arrange** anytime to tidy complex patches automatically.
- **Free VST3, macOS AU, and standalone out of the box:** Unlike Eurorack platforms where the free edition is standalone-only, **Tone Forge Community Edition** includes native **VST3** (Windows, macOS, Linux), **Audio Unit (AU)** (macOS), and standalone with **28 node types**, **22 output effects**, and **15 factory sounds**.
- **Built for learning AND real DAW production:** Start with **Classic subtractive**, **FM bell**, and **Ladder bass**, watch the stereo waveform oscilloscope react to every knob turn, and assign **color-coded numbered performance macros** (v0.1.10) for fast DAW automation.
- **Dedicated stereo Output effects lane:** Keep Reverb, Delay, and EQ cleanly separated beneath the synthesis graph so you can bypass wet space at matched loudness without cluttering your oscillator wiring.
- **Zero DRM launcher, zero cloud account, zero subscription:** Runs 100% locally in native Rust on Windows, macOS (Apple Silicon & Intel), and Linux with full DAW project state recall.

---

## How Tone Forge Compares to VCV Rack, Cardinal, and Vital

Searching for alternatives to **VCV Rack** or comparing **Cardinal Modular Synth**, **Vital**, **Surge XT**, and **Voltage Modular**? Each excels at a different workflow:

| Synth | Paradigm | Free DAW Plugin (VST3/AU) | Linux Native | Readable Node Graph | Live Scope + Macros | Wavetable / Granular / Scala | Account / Launcher |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tone Forge** | Visual Node Graph | ✅ Free VST3 + AU | ✅ AppImage + VST3 | ✅ Auto-Arrange | ✅ Built In | ✅ Pro / Team | ✅ None |
| **VCV Rack** | Eurorack Skiff | ❌ Paid Pro Only | ✅ Native | ⚠️ Freeform Cables | ⚠️ Via Modules | ⚠️ Via Modules | ⚠️ VCV Library |
| **Cardinal** | Fixed Open Eurorack | ✅ Free VST3 / CLAP | ✅ Native | ⚠️ Freeform Cables | ⚠️ Via Modules | ⚠️ Fixed Pack | ✅ None |
| **Vital** | Fixed Wavetable | ✅ Free VST3 + AU | ✅ Native | ❌ Fixed Routing | ✅ Built In | ✅ Wavetable | ⚠️ Optional Login |
| **Surge XT** | Hybrid Fixed Synth | ✅ Free VST3 / CLAP | ✅ Native | ❌ Fixed Routing | ✅ Built In | ✅ WT + Scala | ✅ None |
| **Voltage Modular** | Eurorack Skiff | ✅ Nucleus Free | ❌ Win / macOS | ⚠️ Freeform Cables | ⚠️ Via Modules | ⚠️ Add-On Modules | ❌ Account / Sync |

[Read our full comparison: modular synth VST3 vs. standalone workflow →](https://hannes-software.com/tone-forge/help/compare-modular-synth-vst-plugins/)

> [!NOTE]
> **Honest scope boundary:** Tone Forge is a **self-contained visual node-graph synthesizer** focused on clean synthesis pedagogy, fast custom patching, and zero-friction DAW hosting. It does **not** load third-party Eurorack/VCV module plugins and does **not** emulate physical Eurorack rack faceplates. If you want thousands of community-built Eurorack skiff modules, **VCV Rack** and **Cardinal** shine there; if you want a compact, readable **virtual modular synth** with free native VST3/AU hosting, an oscilloscope, and clean modulation routing right out of the box, Tone Forge gets you playing in seconds.

---

## Visual Modular Patch Graph

Every **Tone Forge** patch separates the **audio path** (oscillators → mixer → filter → output effects) from **modulation leads** (6-segment function envelopes, LFOs, and color-coded macros) so you can diagnose any silent or static patch in seconds:

```text
MIDI / 61-Key / QWERTY
          │
          ▼
   Osc 1     Osc 2
  (Saw/FM)  (Sub/WT*)
     └────┬────┘
          ▼
        Mixer
          │
          ▼
  ┌─ Resonant Filter ◄─┐
  │  (LP/BP/HP/Bank)   │
  │                    │
  │  6-Seg Envelope ───┘
  │  + LFO / Macros
  ▼
  Stereo Output FX Strip
  (EQ · Delay · Reverb)
          │
          ▼
   Live Oscilloscope
  Standalone · VST3 · AU
```

<sub><code>*</code> Community Edition unlocks <strong>28 node types</strong> and <strong>22 output effects</strong> (oscillators, FM, filters, 6-segment envelopes, LFOs, routing, EQ/delay/reverb). <strong>Wavetable</strong>, <strong>Granular</strong>, <strong>Additive</strong>, <strong>Spectral Morphing</strong>, <strong>Sample Player</strong>, <strong>Step Sequencer</strong>, and <strong>Scala</strong> tuning import unlock in Professional / Team.</sub>

---

## Learn Modular Synthesis: Your First 3 Patches

**What is a modular synthesizer?** Instead of hiding signal routing inside fixed tabs, you connect raw building blocks directly so every audible change has a visible cable explaining *why* it happened. Try these three hands-on exercises using the free **Community Edition** bank (all with **Hold to audition C4** or a USB MIDI keyboard):

### Patch 1 — Subtractive Cutoff & Resonance Sweep (`Classic subtractive`)

1. Load **Classic subtractive** (or wire one **Saw** oscillator → **Gain / Mixer** → **Lowpass Filter** → **Output**). A saw wave carries rich upper harmonics that give a filter clear work to do.
2. Click **Start audio**, hold **C4**, and note the starting cutoff (around `1.2 kHz`). Watch the sharp teeth on the oscilloscope.
3. Lower **Cutoff** and hold **C4** again — compare our live online recordings **[Bright lead (`3,600 Hz`) vs. Soft lead (`520 Hz`)](https://hannes-software.com/tone-forge/#media-samples)**.
4. Raise **Resonance** gently in small steps while sweeping **Cutoff** to hear a narrow emphasized harmonic peak track across the spectrum, and test **Key tracking around MIDI 60** so higher notes open naturally.

![Tone Forge live filter audition showing band levels on the filter bank and live stereo waveform oscilloscope above color-coded macros.](https://images.hannes-software.com/assets/tone-forge/screenshots/live-filter-audition-01-e6fe0d76f1.webp)

<sub><strong>Live Filter Audition &amp; Oscilloscope</strong> — hold <code>C4</code> while sweeping cutoff, resonance, or filter-bank levels and watch upper harmonics reshape on the output scope above the color-coded performance macros.</sub>

### Patch 2 — Turn a Held Note Into a Punchy Pluck (`Six-Segment Envelope`)

1. Load **Ladder bass** or **Modular Gated multi-segment motion**, or click **Add module** → insert a **Function Generator** and drag a blue modulation cable from its output to your filter’s **Cutoff** modulation input.
2. Set the filter’s static cutoff baseline in the middle of its audible range so the envelope has room to travel upward and back down.
3. In the **Envelope overview**, give segment 1 a **short opening rise** (crisp accent) and segment 2 a **medium decay** (pluck settle), then compare a short tap vs. a held **C4** to hear how the gated release responds to key length.

![Tone Forge six-segment function generator with all six stages visible and blue modulation cable routed to filter cutoff.](https://images.hannes-software.com/assets/tone-forge/screenshots/function-envelope-01-6107add547.webp)

<sub><strong>Six-Segment Function Generator</strong> — sculpt multi-stage attack, decay, and release contours visually and route them cleanly to filter cutoff, pitch, or gain.</sub>

### Patch 3 — FM Metallic Strike & Dry vs. Wet Space (`FM bell` + Output Reverb)

1. Load **FM bell** from the free bank to trace how one oscillator modulates another oscillator’s frequency via a short envelope — creating a bright percussive chime that decays into a pure sustained pitch.
2. Under **Output effects** below the graph, click **Add effect → Reverb**. Start with short **Decay** and modest **Mix**, play a short **C4** with a pause afterward, and toggle **Bypass** at matched output level to check whether reverb tails smear the next note.
3. Insert an **EQ** before vs. after **Reverb** in the serial strip to hear how upstream EQ shapes what excites the reverb tail while downstream EQ sculpts the combined stereo output.

![Tone Forge reverb pedal opened in the stereo Output effects lane below the modular patch graph.](https://images.hannes-software.com/assets/tone-forge/screenshots/output-reverb-01-9813fc1b20.webp)

<sub><strong>Stereo Output Effects Lane</strong> — keep reverb, echo, and tone shaping cleanly beneath your modular patch graph with instant dry/wet bypass comparison.</sub>

[Build your first modular patch →](https://hannes-software.com/tone-forge/help/build-a-first-modular-patch/) · [Filter cutoff & resonance exercise →](https://hannes-software.com/tone-forge/help/filter-cutoff-and-resonance/) · [Envelope modulation guide →](https://hannes-software.com/tone-forge/help/shape-a-patch-with-an-envelope/) · [Dry vs. wet output FX →](https://hannes-software.com/tone-forge/help/compare-dry-and-wet-synth-effects/)

---

## Node Catalog, Output FX and Macros

### Free Community Synthesis Core vs. Expanded Pro / Team Lab

| Area | Community Edition (Free) | Professional & Team Additions |
| --- | --- | --- |
| **Modular Node Types (`28` → `38`)** | Classic oscillators (Saw, Sine, Square, Triangle, FM), mixers, multimode & ladder filters, filter bank, 6-segment function envelopes, LFOs, gain, routing & modulation | **Wavetable**, **Granular**, **Additive**, **Spectral Morphing**, **Sample Player**, **Step Sequencer** & expanded modulation sources |
| **Output Effects Strip (`22` → `30`)** | 22 built-in stereo output effects including Reverb, Echo/Delay, EQ, chorus & dynamics with instant dry/wet bypass | Expanded **30 effects** palette for ambient, rhythmic, and experimental sound design |
| **Factory Patch Library (`15` → `40`)** | **15 factory sounds** including `Classic subtractive`, `FM bell`, `Ladder bass`, and `Modular Gated multi-segment motion` | **40 factory sounds** including the 12 v0.1.10 patches (`Felt Tines`, `Dub Anchor`, `Halo Strings`, and more) |
| **Performance Controls** | 61-key onscreen keyboard, 2-octave computer keyboard, external USB MIDI, live oscilloscope, **color-coded numbered macros** (v0.1.10) | Full custom **sample**, **wavetable**, and **Scala (`.scl`) microtonal tuning** import + personal patch & sound library saving |

---

## DAW VST3, AU and MIDI Setup

### Running the Same Modular Synth Graph in REAPER, Ableton Live, Logic Pro, FL Studio, Bitwig, or Ardour

1. **Create a MIDI / Instrument track** in your DAW (not an audio track — Tone Forge is a virtual synthesizer triggered by MIDI notes).
2. **Insert Tone Forge (`VST3` on Windows/macOS/Linux, or `AU` on macOS)** as the track’s instrument.
3. **Test on a mixed-length MIDI loop:** Draw one long sustained bar followed by three short staccato notes and loop it while editing your envelope release and filter cutoff — this immediately reveals whether a lush bass release collides with rapid notes.
4. **Automate color-coded performance macros:** Map your DAW’s automation lanes or hardware MIDI CC knobs to Tone Forge’s numbered macros so filter sweeps, FM index, and reverb sends stay fast and readable when reopening sessions months later.
5. **Independent DAW project recall:** Your DAW saves the complete patch graph state inside the project file even in **Community Edition**, while **Professional** and **Team** let you save and reload portable patch files and custom sound libraries across standalone and DAW sessions.

---

## Community Edition vs. Optional Licensed Editions

**Tone Forge Community Edition is free to download and use** on Windows, macOS, and Linux — standalone and as a DAW plugin — with zero account or time limit:

| Capability | Community Edition (Free) | Professional & Team (Optional Licensed) |
| --- | :---: | :---: |
| **Standalone App + VST3 (Win/macOS/Linux) + AU (macOS)** | ✅ Included | ✅ Included |
| **Modular Synthesis Node Types** | ✅ **28 node types** | ✅ **All 38 node types** (Wavetable, Granular, Additive, Spectral Morph, Sample Player, Step Sequencer) |
| **Stereo Output Effects in Menu** | ✅ **22 effects** | ✅ **30 effects** |
| **Factory Sound Bank** | ✅ **15 factory sounds** | ✅ **40 factory sounds** |
| **61-Key Keyboard, USB MIDI, Oscilloscope & Color Macros** | ✅ Included | ✅ Included |
| **DAW Project State Save & Recall** | ✅ Included | ✅ Included |
| **Custom Sample, Wavetable & Scala (`.scl`) Tuning Import** | — | ✅ Included |
| **Save & Load Personal Patch Files & Sound Libraries** | — | ✅ Included |

[Compare desktop licensing details on hannes-software.com →](https://hannes-software.com/tone-forge/license/)

---

<div id="downloads"></div>

## Download Tone Forge 0.1.11

Tone Forge Community Edition is free to download and use.

- **Linux x64 (AppImage)** [tone-forge-0.1.11-linux-x64.AppImage](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.11/tone-forge-0.1.11-linux-x64.AppImage) · 53.6 MiB
- **macOS universal** [tone-forge-0.1.11-macos-universal.dmg](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.11/tone-forge-0.1.11-macos-universal.dmg) · 121.2 MiB
- **Windows x64** [tone-forge-0.1.11-windows-x64-setup.exe](https://github.com/hannes-wan/tone-forge-official/releases/download/v0.1.11/tone-forge-0.1.11-windows-x64-setup.exe) · 59.6 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/tone-forge/download/)

<details>
<summary><strong>Platform Install Paths (VST3 / AU) &amp; SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a verified [`SHA256SUMS`](SHA256SUMS) manifest:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `Windows 11`). Also listed on the Microsoft Store. Installs the standalone app and `ToneForge.vst3` under `%LOCALAPPDATA%\Programs\Common\VST3` (add that folder to your DAW’s VST3 scan paths and rescan if needed). Verify via PowerShell:
  `Get-FileHash .\tone-forge-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed, notarized, and stapled for `macOS 13.0+`. Drag **Tone Forge** to **Applications**, `ToneForge.vst3` to **VST3** (`/Library/Audio/Plug-Ins/VST3` or `~/Library/Audio/Plug-Ins/VST3`), and `ToneForge.component` to **Components** (`/Library/Audio/Plug-Ins/Components` or `~/Library/Audio/Plug-Ins/Components`) for Logic Pro / GarageBand AU hosts. Verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distros (`glibc 2.35+`, PipeWire / PulseAudio / ALSA) with native Linux VST3 support. Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x tone-forge-*.AppImage && ./tone-forge-*.AppImage`

</details>

---

## Troubleshooting & Architecture

<details>
<summary><strong>Troubleshooting Matrix — Silent Patch, DAW MIDI Routing, Envelope Motion &amp; Audio Engine (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Standalone plays fine, but the VST3/AU plugin is silent in my DAW** | Track type (MIDI vs. Audio) | Load Tone Forge on a **MIDI / Instrument track** rather than an audio track so MIDI notes trigger the oscillator graph, and confirm MIDI arm/monitoring is on. |
| **Oscilloscope stays completely flat when holding C4** | Audio engine toggle & audio cable chain | Click **Start audio** in the top bar, then trace cables left-to-right from oscillator → mixer → filter → output and verify gain/mixer levels aren’t at zero. |
| **Oscilloscope moves, yet I hear no sound** | OS output device & volume | Check your selected audio output device in Tone Forge settings and confirm system / headphone volume is up. |
| **Moving the filter envelope makes zero audible difference** | Modulation cable, amount & filter baseline | Confirm the envelope’s output connects to the filter’s cutoff modulation port, raise modulation amount, and move the filter’s static cutoff into the middle audible range so it has room to sweep. |
| **Reverb makes fast bass phrases sound muddy** | Output effects decay & bypass check | Shorten Reverb **Decay**, lower **Mix**, or place an **EQ** high-pass upstream in the **Output effects** strip before Reverb. |
| **Linux AppImage does not launch on double-click** | Execute permission or missing `libfuse2` | Run `chmod +x tone-forge-*.AppImage && ./tone-forge-*.AppImage` (or pass `--appimage-extract-and-run`). |

</details>

<details>
<summary><strong>Under the Hood — Native Rust Synthesis Engine, Live Graph Editing &amp; Offline Privacy (Click to Expand)</strong></summary>

<br>

- **Unified standalone & plugin DSP graph:** The standalone workbench, VST3 instrument, and macOS Audio Unit run one shared native Rust synthesis engine with real-time cable edits while audio runs — zero Electron or WebView shell.
- **Clean separation of graph vs. stereo FX:** Keeping post-synthesis effects in a dedicated serial Output strip preserves graph readability for classroom teaching and complex production patches alike.
- **100% local & privacy-first:** Synthesis, MIDI playback, oscilloscope rendering, and DAW recall run locally on Windows, macOS, and Linux without cloud accounts or DRM dongles.

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. What are the best alternatives to VCV Rack for modular synthesis inside a DAW?</strong></summary>

<br>

If you want a **free modular synth VST** that runs directly inside Ableton Live, Logic Pro, REAPER, FL Studio, Bitwig, or Ardour without paying extra for plugin hosting (VCV Rack Free is standalone-only), **Tone Forge**, **Cardinal**, and **Surge XT** (hybrid fixed architecture) are strong local options. **Tone Forge** stands out when you want a **clean visual node graph** (no sprawling Eurorack cable tangle), an integrated stereo oscilloscope, color-coded macros, and identical standalone + **VST3** + macOS **AU** hosting across Windows, macOS, and Linux.

</details>

<details open>
<summary><strong>2. How does Cardinal Modular Synth compare to Tone Forge and other modular synth options?</strong></summary>

<br>

**Cardinal** packages a large fixed set of open-source Eurorack modules in a classic VCV-style rack interface — ideal if you already think in hardware Eurorack HP panels. **Tone Forge** takes a modern **node-graph** approach built from scratch: left-to-right audio wiring, separate modulation cables, one-click **Arrange**, a dedicated stereo **Output effects** strip, a 61-key onscreen keyboard, and built-in **Hold C4** auditioning so beginners and DAW producers can build and read patches fast.

</details>

<details open>
<summary><strong>3. What is included free in Tone Forge Community Edition vs. Professional &amp; Team?</strong></summary>

<br>

**Community Edition** is free to download and use and includes the standalone app, native **VST3** (Windows/macOS/Linux), macOS **AU**, **28 node types**, **22 output effects**, **15 factory sounds**, the 61-key keyboard, external USB MIDI input, live oscilloscope, and DAW project state recall. **Professional** (1 device) and **Team** (up to 3 devices) expand the synthesizer to **38 node types** (adding Wavetable, Granular, Additive, Spectral Morphing, Sample Player, and Step Sequencer), **30 effects**, **40 factory sounds**, custom sample/wavetable/Scala tuning import, and saving/loading personal patch libraries.

</details>

<details>
<summary><strong>4. Can I patch cables and tweak filter or envelope parameters while audio is playing?</strong></summary>

<br>

Yes. Click **Start audio**, hold **C4** (or loop a MIDI clip in your DAW), and wire oscillators, sweep filter cutoff/resonance, or reshape six-segment function envelopes live while watching the oscilloscope react immediately without interrupting audio.

</details>

<details>
<summary><strong>5. Does Tone Forge support wavetable synthesis, granular synthesis, and Scala microtonal tunings?</strong></summary>

<br>

Yes — **Wavetable**, **Granular**, **Additive**, **Spectral Morphing**, **Sample Player**, **Step Sequencer**, and custom **Scala (`.scl`) tuning file** import are all built into **Tone Forge Professional and Team**. You can drop a short audio recording straight into a playable keyboard patch or explore non-12-TET scales offline.

</details>

<details>
<summary><strong>6. Is Tone Forge good for learning modular synthesis as a beginner?</strong></summary>

<br>

Yes — Tone Forge was built to make synthesis transparent. Start with the three free starter presets (**Classic subtractive**, **FM bell**, and **Ladder bass**), follow our guided [first patch](https://hannes-software.com/tone-forge/help/build-a-first-modular-patch/), [filter cutoff](https://hannes-software.com/tone-forge/help/filter-cutoff-and-resonance/), and [envelope shaping](https://hannes-software.com/tone-forge/help/shape-a-patch-with-an-envelope/) exercises, or try quick oscillator waves in our browser **[Online Synthesizer](https://hannes-software.com/tools/online-synthesizer/)** before installing.

</details>

<details>
<summary><strong>7. Does Tone Forge run natively on Linux and Apple Silicon Macs?</strong></summary>

<br>

Yes. Official downloads include a signed and notarized **macOS Universal DMG** (Apple Silicon & Intel, standalone + `VST3` + `AU`), a **Windows x64 installer** (standalone + `VST3`), and a **Linux x64 AppImage** (standalone + native Linux `VST3`).

</details>

<details>
<summary><strong>8. Can I keep my patch inside a DAW song in Community Edition?</strong></summary>

<br>

Yes. DAW host project state saving and recall work independently of license status, so reopening a DAW song restores the exact Tone Forge plugin patch used on that track. Exporting and managing standalone personal patch files and custom sound libraries across sessions unlocks in **Professional** and **Team**.

</details>

<details>
<summary><strong>9. Why does Tone Forge not sound when I insert it on an audio track?</strong></summary>

<br>

Tone Forge is a **synthesizer instrument plugin**, not an audio track insert effect. Place it on a **MIDI / Instrument track** in your DAW so incoming MIDI notes trigger its oscillators and envelopes.

</details>

<details>
<summary><strong>10. Does Tone Forge require a subscription, iLok, or cloud account?</strong></summary>

<br>

No. **Community Edition** works completely offline with no account, no iLok dongle, and no subscription. Optional **Professional** and **Team** editions have no recurring subscription.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software desktop suite runs **100% locally** on Windows, macOS, and Linux:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Type Piano** *(100% Free)* | 88-key virtual grand piano app with 4 engines, live chords & USB MIDI | [hannes-software.com/type-piano/](https://hannes-software.com/type-piano/) |
| **Type Pad** *(100% Free)* | 16-pad typing drum machine, step sequencer & DAW VST3/AU plugin | [hannes-software.com/type-pad/](https://hannes-software.com/type-pad/) |
| **Key Weave** | Chord-driven keyboard accompaniment generator & DAW companion | [hannes-software.com/key-weave/](https://hannes-software.com/key-weave/) |
| **Vocal Forge** | Offline 21-module vocal chain rack (de-esser, opto comp, reverb, VST3/AU) | [hannes-software.com/vocal-forge/](https://hannes-software.com/vocal-forge/) |
| **Thump Forge** | Offline bass amp sim, Vintage SVT preamp & parallel compression (VST3/AU) | [hannes-software.com/thump-forge/](https://hannes-software.com/thump-forge/) |
| **Bus Forge** | Offline mix-bus & mastering VST3/AU rack with LUFS & true-peak meters | [hannes-software.com/bus-forge/](https://hannes-software.com/bus-forge/) |
| **Free Browser Tools** | [Online Synthesizer](https://hannes-software.com/tools/online-synthesizer/) · [Tone Generator](https://hannes-software.com/tools/tone-generator/) · [Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/) · [BPM to ms](https://hannes-software.com/tools/bpm-to-ms/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Tone Forge help](https://hannes-software.com/tone-forge/help/) · [Report a bug](https://github.com/hannes-wan/tone-forge-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Tone Forge installers here. The [software license](LICENSE.md) covers use and redistribution.
