# NanoGig

**The Nano Cortex app for iPhone, iPad and Android.**

[![Download on the App Store](https://img.shields.io/badge/App%20Store-iPhone%20and%20iPad-0d96f6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6833468864)
[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-Android-34a853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=app.nanogig)

[![License](https://img.shields.io/badge/License-NanoGig-orange.svg)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Sponsor-Buy%20me%20a%20coffee-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/johnnyborjomi)

The Neural DSP Nano Cortex sounds huge and shows you almost nothing: a few status LEDs. NanoGig turns your phone or
tablet into the stage display it never had. It connects to the pedal over Bluetooth and follows every footswitch press,
knob turn and tap tempo:

- **The preset name in huge type**, readable from standing height, with the bank and slot label your MIDI controller
  uses.
- **Every block at a glance:** gate, capture, IR and the pre and post effects, each lit in its category colour when on.
- **Tempo and tuner**, and the pedal's own settings, without Cortex Cloud.
- **Control from the screen:** switch presets and turn blocks on and off, or lock the screen so a tap changes nothing.
- **Edit everything** with NanoGig Premium: every parameter of every block, models, captures and IRs, and renaming,
  saving and deleting presets.

Get it from the [App Store](https://apps.apple.com/app/id6833468864) (iPhone and iPad) or
[Google Play](https://play.google.com/store/apps/details?id=app.nanogig) (Android 7.0 or later). The manual is at
**[nanogig.app/docs](https://nanogig.app/docs/)**.

<p>
  <img src="images/iphone-gig.webp" alt="The gig view on an iPhone: preset 8, Clean Chief, with its capture, IR, gate and effect blocks" width="260" />
  <img src="images/iphone-editor.webp" alt="Editing a delay: its model and every parameter" width="260" />
</p>
<img src="images/ipad-gig.webp" alt="The gig view on an iPad" width="640" />

> **Unofficial.** NanoGig is an independent community project, not affiliated with, endorsed by or supported by Neural
> DSP. "Nano Cortex", "Cortex Cloud" and "Neural DSP" are trademarks of Neural DSP Technologies, used here only to
> describe compatibility. The Bluetooth protocol is reverse-engineered. Back up your presets in Cortex Cloud before
> editing, and use it at your own risk.

## Free, and NanoGig Premium

NanoGig is free to use: the gig view, switching presets, blocks on and off, tempo, the tuner and the pedal's settings.
**NanoGig Premium** is a one-time in-app purchase, not a subscription, that unlocks editing. Demo mode in the app lets
you try editing first. More at [nanogig.app/docs/app/features](https://nanogig.app/docs/app/features/#nanogig-premium).

## Coming in the next update

- **Foot controllers:** Bluetooth MIDI footswitches such as the M-VAVE Chocolate, and the XSONIC AIRSTEP.
- **Scenes:** four per preset, called up with a tap.

## Get started

1. Close Cortex Cloud: the Nano Cortex takes one Bluetooth connection at a time.
2. Open NanoGig and tap **Connect**. Allow Bluetooth when your phone asks.
3. Hold **EXIT + CAPTURE** on the pedal for 2 seconds, then tap **Connect** when the pedal is ready.

No pedal at hand? **Tutorial / Demo mode** on the Connect screen runs the app against a pretend pedal.
[Getting started](https://nanogig.app/docs/app/getting-started/) and
[Troubleshooting](https://nanogig.app/docs/app/troubleshooting/) have the details.

## NanoGig Screen

Want a screen that lives by the pedal, with no phone on the floor? **[NanoGig Screen](https://nanogig.app/screen/)** is
firmware for small ESP32 touchscreens, licensed per screen, with ready-made kits.

## Acknowledgements

NanoGig stands on two projects without which it would not exist:

- **[choldy / nano-cortex-web-editor](https://github.com/choldy/nano-cortex-web-editor)** (MIT)
  reverse-engineered the pedal's private Bluetooth protocol: command frames, protobuf field
  maps, packet reassembly and the FX model catalogue all originate there.
- **[rixrix / deskop-nano-cortex](https://github.com/rixrix/deskop-nano-cortex)** (Apache-2.0)
  turned that into a proper specification, built the probe tooling, captured the live events
  and firmware-2.2.1 state dump this project tests against, and set the "everything is
  provisional" standard NanoGig follows.

Thank you both. What NanoGig added on top (the packet framing, the active-preset field, the
preset-changed event, capture/cab state and toggles) was learned from its own sessions with the
pedal. Attributions are in [NOTICE](NOTICE).

## Sponsor this project

NanoGig is free and built in spare time with a pedal on the desk. If it saves you
a squint on stage, you can keep the coffee (and the test presets) coming:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-johnnyborjomi-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/johnnyborjomi)

## Privacy, support, license

- No account and no analytics: the app sends nothing to us. [PRIVACY.md](PRIVACY.md), and the full policy at
  [nanogig.app/privacy](https://nanogig.app/privacy/).
- Best-effort support: [support@nanogig.app](mailto:support@nanogig.app) or
  [GitHub issues](https://github.com/johnnyborjomi/NanoGig/issues): [SUPPORT.md](SUPPORT.md). For pedal problems, use
  Neural DSP's own support.
- Free to use under the NanoGig License: [LICENSE](LICENSE) (no copying or reverse engineering, by people or AI tools).
  Not an official Neural DSP product; no Neural DSP code, firmware, artwork or captures are included; the protocol was
  learned by observing traffic from users' own pedals, not by decompiling Neural DSP software. Provided as is, without
  warranty. You are responsible for what you send to your hardware.

Website: **[nanogig.app](https://nanogig.app/)**
