# waveOD Studio on the web

Edits a Valeton GP-150 from the browser, over the USB cable. There is nothing to install.

**Open it: https://ricardojlrufino.github.io/waveod-studio-web/**
· without a pedal: [the demonstration](https://ricardojlrufino.github.io/waveod-studio-web/?demo)

> Unofficial and in development, provided as is. It is the interface of [waveOD](https://github.com/zxmarcos/waveod)'s Studio, by
> Marcos Medeiros, made to run as a page and to talk to the GP-150. It is not Valeton's, nor waveOD's own release.

This repository has only the built page: the files here are generated, so changes to them are lost at the next version.

## What you need

- **A GP-150 with the [VFX GP-150 firmware](https://github.com/ricardojlrufino/vfx-gp150-firmware)**, in a version that answers this
  editor. The one published there on 25 December 2026 **does not have it yet**. Valeton's firmware does not answer it.
- **Chrome, Edge or Opera** on a computer.
- A USB data cable.

## Using it

1. Connect the pedal and open the page. The browser asks to allow MIDI devices the first time.
2. The page connects by itself, and again if the pedal restarts.

- **Chain**: effects, parameters, routing, scenes and saving.
- **Presets**: rename, move, copy, delete, export and import.
- **IRs and NAM captures**: `.wav` and `.nam` (A2-Lite) files into the 20 slots of each.
- **VFX**: new effects, from `.vfx` files or from [ToneFX Hub](https://tonefx-hub.com). Installing one restarts the pedal: save the
  preset first.

The page has no server: presets and files go from the browser straight to the pedal. The VFX screen reads ToneFX Hub's public list.

## From a file, without the site

Download the ZIP from [Releases](https://github.com/ricardojlrufino/waveod-studio-web/releases), unpack it and open `index.html` in
Chrome, Edge or Opera. Only ToneFX Hub and TONE3000 need the internet.

## Other connections

| Address | Talks to |
|---|---|
| `/` | the GP-150 on USB |
| `/?midi=NAME` | the same, on a MIDI port with another name |
| `/?ws=ws://HOST:PORT` | a program that speaks waveOD's editor protocol over a WebSocket |
| `/?demo` | nothing: the demonstration, with made-up data |

- From the site, the browser asks to allow access to the local network before a WebSocket.
- Bluetooth is offered, but the pedal's firmware does not answer this editor over it yet.

## Licences

waveOD is under the MIT licence. It, the packages in the page and the Barlow Semi Condensed font (SIL Open Font License) have their
texts in `licenses/`. Product names and logos belong to their owners.
