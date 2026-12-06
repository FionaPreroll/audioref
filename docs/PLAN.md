# Plan

What was decided in the planning of AudioRef on 2026-11-07, with the versions of that day, and the next steps. Versions move on: check them again when a step starts.

## Scope

- **Goal:** a VST3 and CLAP plugin that corrects the frequency response of headphones toward a neutral target in the monitoring path of a DAW, so budget and consumer headphones get closer to studio monitoring.
- **Use:** private and non-commercial only, see the disclaimer in the README: oratory1990 prohibits unlicensed commercial use of his measurements.
- **Headphones first:** Bose QC25, Sony WH-1000XM4, AKG K240 Studio. All three are in AutoEQ's oratory1990 measurements and in OPRA.
- **DAWs:** Bitwig and FL Studio. Neither has a monitoring path for effects like Reaper's, so the plugin goes last on the master track.
- **Sample rates:** 44.1 to 192 kHz.
- **ANC modes:** not used so far, but offered where the data has them (ANC on, ANC off, passive).
- **Priority:** usability before refinements of the signal processing. Picking the headphones is enough; everything else has safe defaults.
- **The render guard is essential** (Fiona, 2026-11-08): AudioRef bypasses itself while the host exports offline, so the headphone correction never ends up in a mix, in the VST3 and the CLAP version alike. A host or framework bug that breaks it gets fixed, e.g. in the fork of nih-plug, not worked around by leaving the guard out.
- **Not planned for now:** own measurements, room or speaker simulation with BRIRs, correction outside the DAW.

## Headphone data

AudioRef ships OPRA's whole database, so all of its headphones correct without a download and nothing needs to be chosen (Fiona, 2026-11-09; on 2026-11-08 it was an excerpt for the three headphones above): `data/opra/database_v1.jsonl`, unchanged, under CC BY-SA 4.0, built into the plugin, compressed. A newer version of OPRA's database, or a measurement and a target, users load from files they downloaded themselves, or let `cargo xtask fetch-profiles` fetch them into a folder outside the repository. oratory1990's raw measurements have no license and are not shipped; his EQ presets come through OPRA, where he publishes them himself.

| Source | Format | Holds | Terms |
|---|---|---|---|
| AutoEQ, `measurements/oratory1990/data/over-ear/*.csv` | CSV `frequency,raw`: 695 points from 20 Hz to 19.96 kHz, each 1.01 times the last, 0 dB at 1 kHz | Raw frequency responses, digitized from oratory1990's PDFs | AutoEQ's MIT license covers its code, not the data; oratory1990 prohibits unlicensed commercial use |
| AutoEQ, `targets/*.csv` | The same CSV grid | Target curves, e.g. Harman over-ear 2018 | As above |
| AutoEQ, `measurements/oratory1990/name_index.tsv` | TSV `url, source_name, name, form, rig` | The measurement rig of each model, e.g. GRAS 43AG | As above |
| OPRA, `dist/database_v1.jsonl` | JSON lines of vendors, products and EQs; an EQ is a list of filter bands (`peak_dip`, `low_shelf`, `high_shelf`, …) with frequency, gain and Q, and an overall gain | Ready presets, also per mode (ANC on/off, passive) | CC BY-SA 4.0: name the preset's author, visibly |

The rig matters: the Harman target was defined on a GRAS rig, which oratory1990 uses, so measurement and target fit without a compensation.

## Stack

| Area | Choice | Version on 2026-11-07 | Why |
|---|---|---|---|
| Plugin framework | [nice-plug](https://codeberg.org/RustAudio/nice-plug), the community's successor of nih-plug, through AudioRef's [fork](https://github.com/FionaPreroll/nih-plug) | since 2026-12-05: nice-plug 0.4.2, upstream commit `93940e8` of 2026-10-31, plus four fixes and an addition; before, nih-plug `de42101` of 2026-09-03 | VST3 and CLAP from the same code, parameters, saved state, background tasks, and a bundler. Not from crates.io, see [Dependencies](#dependencies). |
| GUI | egui through `nice-plug-egui` | egui 0.37 (0.31 until 2026-12-05) | The quickest to build, good for plotted curves, own knobs can be drawn, actively maintained. Vizia, styled with CSS, is the alternative; nih-plug pinned a fork of 2024. |
| FFT | realfft (on rustfft) | realfft 3.5.1 | Minimum-phase FIR by cepstrum, convolution. Pure Rust, real-valued FFTs of any length. |
| Hand-over to the audio thread | rtrb or triple_buffer | chosen in its step | New filters reach the audio thread without locks |
| Parsing | serde, serde_json; AutoEQ's CSV by hand | serde 1.0.229, serde_json 1.0.154 | OPRA's JSON lines. AutoEQ's CSV files are two columns of numbers, read with the standard library: the csv crate wouldn't help with the separators and headers of other tools, and would be one more dependency. |
| Texts | Typed texts in `audioref-core`: an enum per area, one exhaustive `match` per language | | A missing translation doesn't compile, nothing is parsed at run time, and tests reach every text. |
| System language | sys-locale | 0.3.2 | Pure Rust, reads the locale of Windows, macOS and Linux |
| File dialog | rfd, without default features, with `xdg-portal` | 0.18.0 | The system's own dialog on Windows, macOS and Linux. On Linux it asks the XDG desktop portal through D-Bus, which it loads at run time, or else runs zenity, so the plugin links no GTK and needs no libraries to build. On macOS, dispatch2 0.3.1 queues it on the main thread after the frame that opens it. |

## Dependencies

- **nice-plug from a fork:** nih-plug's upstream is in maintenance mode; its community carries it on as [nice-plug](https://codeberg.org/RustAudio/nice-plug). AudioRef uses the fork [FionaPreroll/nih-plug](https://github.com/FionaPreroll/nih-plug), branch `main`: nice-plug plus the fixes below, each its own commit, until a release of nice-plug has them. The workspace pins the fork to one commit, and `deny.toml` allows exactly the fork as a source from git: nice-plug takes its CLAP and VST3 bindings, baseview and egui-baseview from crates.io. Dependabot doesn't move git pins: take in new commits of the fork deliberately, see [DEVELOPMENT.md](DEVELOPMENT.md#ci). Fixes that nice-plug takes over drop out of the fork. The commit AudioRef pinned before, on nih-plug (`42b818b`), stays on the fork's branch `audioref`, and the branch `nih-plug` keeps that state too.
- **The fork's fixes** (as of 2026-12-06):
  - VST3, the process mode: `setup_processing` handed the plugin the mode of the host's previous call, so in Bitwig 6 the VST3 took playing for an export and the render guard bypassed it, and vice versa. Upstream has no fix for it; the fork's is its own. nih-plug's issue #71 (Ableton's limiter on after an export) is probably the same bug.
  - Standalone: the wrapper holds itself weakly in the `AsyncExecutor`, as the CLAP and VST3 wrappers already do. Only the program of the screenshots runs standalone.
  - egui, the `ParamSlider`: a click without a drag began a gesture of the parameter that never ended, and the next press began a second one, so Bitwig reported "end parameter edit without a begin" and "nested begin parameter edits". Each press is now exactly one gesture, from pressing to letting go, the double click that resets the value too. AudioRef's **Output** is such a slider. Found in the Cody Sound Suite (2026-12-06).
  - CLAP, the texts: copying a text into the host's buffer cut it after a fixed number of bytes, even inside a character of several bytes, e.g. an arrow, and Bitwig 6 hung while loading a CLAP that handed it such invalid UTF-8. The copy now ends before such a character. Found in the Cody Sound Suite, whose Reverb hung that way (2026-12-06).
  - An addition, which AudioRef doesn't use: the editor can mark the plugin's state as changed (`GuiContext::mark_state_dirty`), for state that isn't a parameter.
  - The fork's own CI on GitHub Actions runs nice-plug's tests on Linux, macOS and Windows, Clippy and the docs.
  - nice-plug has the fork's earlier fixes already: the CLAP state's length is checked before memory is reserved (`state-invalid-random`), and the host rescans the parameters after loading a state (`state-reproducibility-*`); its egui-baseview 0.9 hands the host every key egui doesn't want and has the feature `keyboard_focus_workaround`, which nice-plug-egui offers.
- **The move to nice-plug** (2026-12-05): the plugin's sound and its saved projects stay the same. Old and new build rendered the same input through CLAP and VST3, at 44.1, 48, 96 and 192 kHz, with no correction, presets, designs in both phases, automated parameters and as an export, to the same bits, with the same latency; each loaded the projects the other saved and played them the same. The changes:
  - Denormals: nih-plug set the CPU's flush-to-zero flag around every `process`; nice-plug does so only with its feature `unsafe_flush_denormals`, which AudioRef turns on, so it sounds the same in hosts that don't set the flag themselves. Its filters, the crossfeed's and the limiter's too, decay into denormals after a signal stops: without the flag, the renders above differed there, by at most 2·10⁻³⁴, far below hearing, but not in the same bits; denormals also cost the CPU time.
  - The window: `editor::App` implements nice-plug-egui's `NiceEguiApp`; it sets the look and reads the saved state when the window opens, as before. It asks OpenGL for a framebuffer without sRGB: egui converts the colors itself, and where OpenGL offers none, as Mesa under Xvfb, the window wouldn't open, so `utils/screenshots.sh` no longer patches the framework. egui 0.37 comes with its fonts and its emoji fonts turned on (`monochrome_emoji_fonts`, which draws the stars of the favorites), which nice-plug-egui leaves off. The window looks as before, but for egui's new rasterizer of the fonts and its checkboxes, whose corners it now rounds less; the theme keeps the sliders' round handles.
  - The size of the window, which doesn't change, is no longer saved: projects saved before hold it as the field `editor-state`, which loading leaves out.
  - egui-baseview 0.9 applies `keyboard_focus_workaround` on Linux too, not only on Windows and macOS; `keyboard_focus` in `editor.rs` limits it there the same way.
- **baseview 0.4.2** drops, on macOS, the requests to draw again at once that egui makes while a frame is drawn ([RustAudio/baseview#372](https://github.com/RustAudio/baseview/issues/372)), so the lists, the section of OPRA's database and the sorting after a click on a star waited for the next movement of the mouse. Its master fixes it ([#373](https://github.com/RustAudio/baseview/pull/373)), but no release has the fix yet: until one does, `editor::App` passes those requests on to egui-baseview's repaint notifier as well, as the Cody Sound Suite does. Under Xvfb, an idle window draws as many frames as before: none with the displays off, 20 a second with them on. Once egui-baseview takes a baseview with the fix, that workaround can go.
- **GPLv3:** nice-plug is ISC, its VST3 bindings ([vst3](https://github.com/coupler-rs/vst3-rs)) are MIT or Apache-2.0, as Steinberg's VST3 SDK has been MIT since version 3.8. With nih-plug's vst3-sys, which was GPLv3, no dependency requires the GPL anymore; AudioRef stays GPL-3.0-only.
- **egui's fonts:** egui 0.37 reads its fonts with skrifa, so ttf-parser, unmaintained (RUSTSEC-2026-0192), is gone, as is atty (RUSTSEC-2024-0375) with nih-plug's logger: `deny.toml` ignores no advisory.

## Structure

A Cargo workspace, see [ARCHITECTURE.md](ARCHITECTURE.md):

- `crates/audioref-core`: the logic, parsers, signal processing and texts, without nice-plug, GUI or I/O. `make lint` checks its dependencies.
- `crates/audioref`: the plugin: nice-plug, parameters, saved state, later the GUI, files and background tasks.
- `xtask`: the bundler, `cargo xtask bundle audioref --release`.

## Quality and Security

- 100 % of the lines and functions of `audioref-core` covered by tests; the plugin crate stays thin and is checked by clap-validator (CLAP) and pluginval (VST3, strictness 10) in CI.
- No `unsafe`, no panics outside tests: a panic in a plugin takes the host down.
- Nothing in the audio thread allocates, locks or reads files.
- Every parser of outside input gets a fuzz target.
- Dependencies checked by cargo deny and cargo audit; workflows by zizmor and CodeQL; all actions pinned to commits.

## Tested in DAWs

What Fiona tried by hand, beyond clap-validator and pluginval in CI:

- **Bitwig 6** (2026-11-08): CLAP and VST3; output level and bypass work in both, after the fork's fix of the VST3 process mode. The audio export, offline, came out as expected with both: the render guard bypasses AudioRef. On macOS (2026-11-10) the window kept the space bar from Bitwig while it was in front; fixed with egui-baseview's branch `egui_31`, see the fork's fixes. Tried on 2026-11-20: works, Bitwig's shortcuts reach it while the window is in front.
- **FL Studio on Windows** (2026-11-08): tested, no problems reported. On 2026-11-10: typed text didn't appear in the window's fields; fixed with egui-baseview's branch `egui_31` and its keyboard focus workaround. Tried on 2026-11-20: works, typing into the fields too.

## Next Steps

Each milestone ends with bundles from CI.

1. **Frame (this version, 0.1):** the workspace, a plugin with output level and bypass, CI that builds VST3 and CLAP for Windows, macOS and Linux and checks them with clap-validator and pluginval, the README with the disclaimer.
2. **First correction:** import of OPRA presets, a cascade of biquads, automatic headroom, the render guard (bypass while the host exports offline, checked in Bitwig and FL Studio), and a first window: choosing headphones and mode, the curve, the notice "Private, non-commercial use only".
3. **Own targets:** import of AutoEQ's CSV files and targets (and asking oratory1990 whether AudioRef may ship his measurements of the three headphones; until he agrees, users import them), smoothing, a limit for boosts, a minimum-phase FIR with zero-latency convolution, tilt and bass controls.
4. **Comfort:** crossfeed, mono and swapped channels, a limiter with its display, hints in context, `cargo xtask fetch-profiles`.
5. **Later, maybe:** a linear-phase mode that reports its latency (done, see Linear phase in [ARCHITECTURE.md](ARCHITECTURE.md#linear-phase)), targets that imitate other speakers (translation check), speaker simulation with BRIRs from SOFA files.
