# Patapon on New 3DS

My New Nintendo 3DS XL port of Patapon passes scripted runs of missions 1–7 in Azahar, in both stereoscopic 3D and wide 2D. I’m targeting the PSP original’s 30 FPS and tuning drum timing on the XL. **No public build yet.**

https://github.com/user-attachments/assets/a37974e1-9b9c-4354-8316-a32fca8e1ba8

[Watch on YouTube](https://youtu.be/D2_YirYnTB8)


## Controls and runtime

The four face buttons are the four drums. The lower screen shows the beat and provides touch navigation in Patapolis. The 3D slider switches between stereoscopic 3D and wide 2D.

The port statically recompiles the PSP’s Allegrex code to C and uses citro3d for graphics and NDSP for audio.

I’ll finish the first Patapon before starting Patapon 2.

## Design notes

- **Why 30 FPS.** Patapon counts beats in game frames, not seconds. At 30 FPS the drums land on the music. Any drop slows the whole rhythm with it, and 60 FPS would play it twice as fast. Holding 30 is about timing, not looks.
- **Audio paced by the DSP.** Music, drums and chants are the PSP’s SAS voices. The port mixes them and queues them to NDSP at 44.1 kHz in 512-frame buffers, and the DSP sets the pace. That removed 0.1 s of latency that built up when the game ran ahead of the audio.
- **Cheap calls on the ARM11.** Every recompiled PSP call used to go through a hash-map lookup. A power-of-two table with linear probing replaced it, because the 804 MHz ARM11 pays for every library call on that path.
- **3D that keeps the beat readable.** Stereo depth comes from each draw’s view-space depth. The drum prompts stay at screen depth. With the 3D slider down, the top screen switches to the 800-pixel wide mode.

## Azahar screenshots

| Mission 4 in FEVER | Patapolis |
| --- | --- |
| ![The army in FEVER and the rhythm indicator below](screenshots/mission-4.jpg) | ![The village and its touch controls](screenshots/patapolis.jpg) |

## Tools and credits

Built with [devkitARM](https://devkitpro.org/), [libctru](https://github.com/devkitPro/libctru), [citro3d](https://github.com/devkitPro/citro3d), [picasso](https://github.com/devkitPro/picasso) and [tex3ds](https://github.com/devkitPro/tex3ds), packaged with [makerom](https://github.com/3DSGuy/Project_CTR) and [bannertool](https://github.com/carstene1ns/3ds-bannertool), and tested in [Azahar](https://azahar-emu.org/) and on a New 3DS XL. I use [Ghidra](https://ghidra-sre.org/) for reverse engineering and [PPSSPP](https://www.ppsspp.org/) for reference runs. Development uses an AI-assisted pipeline with [Claude Code](https://claude.com/claude-code).

- [psprecomp](https://github.com/wizardengineer/psprecomp) by wizardengineer: the PSP static recompiler this port builds on. I added the 3DS backend and patches on top of it.
- [P3P3DS](https://github.com/endercodezz/P3P3DS) by endercodezz: a Persona 3 Portable port that served as a reference for running a recompiled PSP game on New 3DS.

Use **Watch → All Activity** on GitHub to get updates.

[Patapon on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=patapon) · [tsvetanski.com](https://www.tsvetanski.com/)
