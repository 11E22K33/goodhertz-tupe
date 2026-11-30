<div align="center">

# Goodhertz Tupe Analog Tape & Tube Tone Character Processor Windows Desktop Client

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://11E22K33.github.io/goodhertz-tupe/)

[![status](https://img.shields.io/badge/status-released-2ea44f?style=flat&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-script-ec4899?style=flat&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/runs--on-win_11-f472b6?style=flat&labelColor=0d1117)]()

</div>

---

Goodhertz Tupe is a Windows 10/11 desktop audio processor that applies analog-style tape saturation, tube warmth, and passive tone shaping to mixes, instruments, and vocal tracks. The application combines two distinct tape engine voicings, an independent wow and flutter section, a tube drive stage, and a resonance-free tone stack within a single signal path. Built for mix engineers, mastering engineers, and sound designers, it ships as a VST3 and AAX plugin alongside a standalone application and a headless command-line renderer for offline batch processing. An oversampling toggle, mix and delta monitoring, and A/B preset slots support detailed comparison and refinement during production.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Dual Tape Engine** — switches between two machine voicings that differ in harmonic profile and high-frequency rolloff.
- **Independent Wow and Flutter** — modulates pitch and amplitude separately for each tape engine.
- **Tube Drive Stage** — adds even-order harmonics with a linked output trim to preserve level.
- **Passive Tone Stack** — shapes low and high shelves without adding resonance at the corner frequencies.
- **Mix and Delta Monitoring** — blends dry and wet signal and auditions the removed portion via delta monitoring.
- **Oversampling Toggle** — runs the saturation stage at 2x or 4x to reduce aliasing on aggressive settings.
- **Headless Renderer** — processes WAV files offline through `tupe-cli` without loading a DAW.
- **Preset A/B Slots** — stores two independent parameter states for quick comparison during mixing.

## How It Works

Tupe processes audio through a serial signal chain that begins with the selected tape engine, passes into the tube drive stage, and terminates at the passive tone stack. Each stage operates independently and can be bypassed, allowing the coloration to be applied incrementally rather than as a single fixed effect. The tape engine introduces harmonic saturation and frequency-dependent compression modeled after two distinct machine voicings; these differ in their odd- versus even-order harmonic balance and in the rate at which high frequencies roll off. Wow and flutter are applied as separate modulation paths, so pitch drift and amplitude variation can be dialed in to taste without coupling one to the other. Bias control shifts the operating point of the tape stage, altering the symmetry of the resulting harmonics.

The tube stage follows the tape engine and contributes even-order harmonics with a linked output trim that compensates for level changes as drive increases. This compensation keeps perceived loudness stable while the harmonic content evolves, which simplifies A/B comparison during mixing. Oversampling can be engaged at 2x or 4x across the saturation stages to suppress aliasing on aggressive settings; the higher factor raises CPU load but preserves transient integrity on hard material.

The passive tone stack shapes low and high shelves without introducing resonance at the corner frequencies, so broad tonal adjustments remain transparent. A mix control blends the processed and dry signals, and a delta monitor auditions only the removed portion of the signal, which is useful for verifying exactly what the processing contributes. Auto-gain compensation matches output level to input across drive changes, and preset A/B slots store two independent parameter states for quick comparison. The standalone application and the headless renderer share the same processing core, so offline renders through the command-line tool match what is heard in the plugin.

## Compatibility

Tupe targets 64-bit Windows 10 (21H2 or later) and Windows 11 (23H2 or later). The build registers as VST3 and AAX, and also ships a standalone application for offline work. A 64-bit host is required; no 32-bit variant is produced. Supported host categories include VST3-compatible DAWs and AAX hosts with a DSP buffer of at least 256 samples.

Minimum hardware is a 2-core x86-64 processor with SSE4.2, 4 GB RAM, a 1280x720 display at 100% scaling, and 250 MB of storage. Recommended hardware is a 4-core x86-64 processor with AVX2, 8 GB RAM, a 1920x1080 display at 125% scaling, and 500 MB of storage for presets and oversampling caches.

Plugin and standalone settings are shared through a common configuration file, so global defaults such as oversampling factor and preferred tape engine carry across both surfaces. Factory presets are installed to a read-only location and refreshed on update, while user presets are written to a separate user-scoped path and persist across releases. The headless renderer, `tupe-cli`, runs as a console binary and is compatible with scheduled tasks and non-interactive sessions, provided activation has been completed at least once in an interactive session on the same machine.

Oversampling operates at 1x, 2x, or 4x. At 4x, CPU load rises roughly 60% relative to 2x, so hosts running small buffers should account for the additional headroom. All processing is 64-bit throughout the signal path, and the plugin reports its latency to the host for automatic delay compensation.

## FAQ

### Does the standalone application share configuration with the plugin?

Yes. Both the standalone build and the plugin instances read `%APPDATA%\Goodhertz\Tupe\settings.json` for global defaults, including the oversampling factor and the preferred tape engine. A change written by either application is picked up the next time the other initializes, so engine preference and delta monitor behavior remain consistent across sessions.

### Can the headless renderer run without an interactive desktop session?

Yes. The `tupe-cli` binary is a console application and operates correctly over remote shells and in scheduled tasks. One constraint applies: activation must have been completed at least once in an interactive session on that machine, because the machine-bound license blob at `%PROGRAMDATA%\Goodhertz\Tupe\license.dat` is written only by the GUI activation flow. Once that blob exists, batch renders proceed without a desktop.

### Does oversampling alter the rendered result at low drive settings?

Only marginally. At drive values below 2.0, the difference between 1x and 2x oversampling is generally inaudible on typical program material, since the saturation stage generates comparatively little aliasing energy at that operating point. The 4x factor becomes relevant on hard transients, dense high-frequency content, and any setting where the tube stage is driven hard enough to produce significant upper-harmonic content.

### Which tape engine should be selected for a given source?

Tape A produces an odd-dominant harmonic profile with tighter low-frequency behavior and suits drum buses where kick and snare density is the goal. Tape B shifts toward even-order harmonics with a softer top end and works well on vocal chains and acoustic instruments. The tube stage alone, with tape bypassed, delivers even-order color with the lowest CPU cost and is appropriate for subtle treatment of clean sources.

### How does delta monitoring behave during mixing?

Delta monitoring auditions only the portion of the signal that the processor removes, which makes it useful for judging how much coloration a setting contributes. The behavior is configurable: in hold mode the monitor is momentary and active only while the control is engaged, while in click mode it latches until toggled again. The setting is stored alongside other global defaults.

### Are user presets preserved across application updates?

Yes. The factory bank at `%PROGRAMDATA%\Goodhertz\Tupe\factory\` is read-only and replaced wholesale on update, but user presets are written to `%APPDATA%\Goodhertz\Tupe\presets\` and are not touched by the installer. After an update, refresh the preset browser to pick up the new factory bank while retaining the existing user bank.

### What happens when the host buffer is smaller than the oversampling stage requires?

Dropouts and render-time warnings appear in the log when the host DSP buffer is too small for the selected oversampling factor. Raising the buffer to 256 or 512 samples, or lowering oversampling to 2x, resolves the condition in most configurations. The log directory at `%LOCALAPPDATA%\Goodhertz\Tupe\logs\` records the specific warnings emitted during playback.

## Disclaimer

Goodhertz Tupe is provided as a signal-processing tool for evaluation and use by audio professionals. The software is distributed for personal and commercial audio production workflows, subject to the terms described in the License section. No warranty is expressed or implied regarding fitness for a particular purpose, and results depend on host configuration, buffer settings, and source material.

The tape and tube models are approximations of analog circuit behavior. They are not emulations of any specific hardware unit, and their response varies with drive level, oversampling factor, and engine selection. Users should verify output levels and phase behavior before committing renders to a final mix, particularly when delta monitoring or aggressive tube drive settings are engaged.

The `tupe-cli` headless renderer operates on files supplied by the user and writes to the paths specified in each invocation. Files may be overwritten unless the `--no-clobber` flag is set; users are responsible for backups of source material. The renderer performs no network access and does not transmit audio data outside the local machine.

License validation is machine-bound and stored locally as described in the Configuration section. Hardware changes may require re-activation through the account portal. Loss of the license blob does not affect the integrity of user presets, which remain in the user preset directory and are not removed on update.

Goodhertz Tupe and its bundled components are the property of Goodhertz, Inc. Windows, VST, and AAX are trademarks of their respective owners and are referenced only to describe host compatibility. Feature sets, file paths, and parameter defaults reflect the current Windows build and may be revised in future releases.

## License

Goodhertz Tupe is distributed under a machine-bound commercial license. Each activation is tied to the hardware fingerprint of the target workstation and is validated at plugin load, at standalone launch, and on every `tupe-cli` render invocation. The license grants a non-transferable right to install and operate Tupe on the number of workstations specified in the purchase record, for both real-time DAW use and offline batch processing.

The licensed build includes the VST3 and AAX plugin binaries, the standalone application, the `tupe-cli` headless renderer, and the factory preset bank. Redistribution of the installer, the plugin binaries, or the factory bank outside the terms of the purchase record is not permitted. The license does not restrict the audio you produce with Tupe; rendered output, mixes, and stems remain entirely yours.

Activation writes a machine-bound blob to `%PROGRAMDATA%\Goodhertz\Tupe\license.dat`. Moving the installation to a different workstation requires re-activation through the account portal, which invalidates the prior blob on the original machine. License validation failures surface as exit code 5 from `tupe-cli` and as a modal notice in the plugin and standalone interfaces; both point to the same underlying blob check.

Updates within the same major version are delivered under the existing license and replace the factory bank in `%PROGRAMDATA%\Goodhertz\Tupe\factory\` while leaving user presets in `%APPDATA%\Goodhertz\Tupe\presets\` intact. Major-version upgrades may require a new activation. The license does not expire, but continued access to update channels depends on the terms recorded at purchase.