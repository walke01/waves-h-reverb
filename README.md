<h1 align="center">Waves H Reverb - Algorithmic Reverb Plugin for Windows 10/11</h1>

<p align="center"><i>Waves H Reverb is a studio reverb plugin from Waves Audio that builds five distinct reverb characters from a single interface. It is aimed at mixing engineers, post-production editors, and sound designers who need flexible room, hall, and plate textures without leaving their DAW.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves H Reverb on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://walke01.github.io/waves-h-reverb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Waves H Reverb

Waves H Reverb is an algorithmic reverb plugin made by Waves Audio, sold as part of the H Series of mixing processors. Unlike convolution reverbs that replay captured impulse responses, it synthesizes its tails in real time, so you can reshape the decay, damping, and early reflections continuously while audio plays. That difference matters when you want a reverb that responds to the mix rather than a fixed snapshot of a real space.

It was built for session work on Windows, where it runs as a VST, VST3, or AAX plugin inside a digital audio workstation. You insert it on an aux return or directly on a track, dial in one of the five reverb types, and blend it with the dry signal. Because it handles mono and stereo input and output, it fits vocal chains, drum buses, and surround-adjacent post-production stems alongside your existing EQ and compression plugins.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 / Ryzen 5 or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any DirectX 9 capable display adapter | Dedicated GPU for large sessions |
| Storage | 500 MB free for installer and plugin files | SSD with 1 GB free |
| Host | VST3, VST2, or AAX capable DAW | 64-bit DAW with sidechain support |

## What It Does

* Generates five algorithmic reverb types, covering room, hall, plate, chamber, and nonlinear characters.
* Shapes decay tails with damping and resonance controls that stay adjustable while playback runs.
* Adjusts early reflection level and timing to change how close or distant a source feels.
* Switches between mono and stereo operation to match the track or bus it sits on.
* Mixes dry and wet signal with a dedicated blend control for parallel-style sends.
* Saves and recalls presets inside the plugin window and through the host's preset system.
* Displays gain reduction and level metering so you can judge how much reverb is actually returning.

## Why It's Useful

Reverb is one of the few processors where the difference between a good and a bad setting is obvious to every listener, and convolution libraries only get you so far. If a vocal was recorded in a small booth and needs to sit in a bigger room, a synthesized tail lets you stretch the decay and pull back the damping until the voice settles into the track instead of sounding pasted on. You are not stuck with whatever space was captured on the impulse.

Post-production work often involves matching reverbs across scenes, and that is slow when each cue needs a different impulse file loaded. With five types and continuous controls, you can dial a consistent room tone and then nudge it scene by scene. The early reflection shaping also helps place dialogue in a visible space without washing out intelligibility, which is a common problem with long halls.

The plugin also saves time on revisions. When a client asks for a drier mix or a larger tail, you move a knob rather than swapping libraries and re-rendering. Because it runs as a standard VST3 or AAX plugin on Windows, it drops into the same session template you already use for EQ and compression, and it recalls with the project file so nothing is lost between sessions.

## Getting Started

1. Run the Waves installer, sign in with your Waves account, and select the VST3 and AAX formats for your DAW during setup.
2. Open your DAW, rescan the plugin folders if needed, and insert Waves H Reverb on an aux return track.
3. Choose a reverb type from the selector, starting with Room for close sources or Hall for pads and vocals.
4. Set the wet/dry mix to fully wet on the aux return, then raise the return fader until the tail sits behind the dry signal.
5. Adjust decay and damping while the track plays, and confirm the change by soloing the return to hear the tail on its own.

## Common Tasks

**Add space to a dry vocal.** Insert H Reverb on a vocal aux, pick the Hall type, push decay to about 2.5 seconds, and lower damping until the tail darkens. Blend the return under the lead so the words stay forward.

**Tighten a drum bus.** Choose the Room type, shorten decay to under a second, and raise early reflections slightly. This glues the kit together without smearing the transients.

**Match reverb across dialogue scenes.** Load the Chamber type, set a moderate decay, and save the preset. Recall it on each dialogue stem and adjust the mix per scene so the room tone stays consistent.

**Create a wide stereo pad.** Switch the plugin to stereo mode, set a long decay on the Plate type, and pan the return opposite the source. Check mono compatibility with your DAW's mono button before printing.

## FAQ

### Can Waves H Reverb run without an internet connection?

Yes. Once the license is activated through Waves Central, the plugin runs offline inside your DAW. You only need a connection for installation and license management.

### Does it work in a 32-bit DAW?

No. Waves H Reverb ships as a 64-bit plugin only, so it requires a 64-bit host application on Windows 10 or 11.

### Can I use it on a send and a track at the same time?

Yes. Each instance is independent, so you can place one on an aux return for shared ambience and another directly on a track for a distinct effect. Both recall with the project.

### How do I remove the reverb tail from a rendered file?

The plugin processes in real time only, so the tail is whatever your mix bus captures. Print the session with enough tail time after the last note, or automate the return fader down at the end.

## Notes

Waves H Reverb is a commercial product of Waves Audio Ltd. Windows, VST, VST3, and AAX are trademarks of their respective owners. Availability and system behavior depend on the installed plugin version and host application.