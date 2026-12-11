# Patapon on New 3DS

My New Nintendo 3DS XL port of Patapon passes scripted runs of missions 1–7 in Azahar, in both stereoscopic 3D and wide 2D. I’m targeting the PSP original’s 30 FPS and tuning drum timing on the XL. **No public build yet.**

[![Watch Patapon running on a New 3DS XL](https://i.ytimg.com/vi/D2_YirYnTB8/maxresdefault.jpg)](https://youtu.be/D2_YirYnTB8)

## Controls and runtime

The four face buttons are the four drums. The lower screen shows the beat and provides touch navigation in Patapolis. The 3D slider switches between stereoscopic 3D and wide 2D.

The port statically recompiles the PSP’s Allegrex code to C and uses citro3d for graphics and NDSP for audio.

I’ll finish the first Patapon before starting Patapon 2.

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
