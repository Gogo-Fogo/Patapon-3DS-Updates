# Patapon on New Nintendo 3DS

[Patapon on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=patapon)

[![Watch Patapon on New 3DS — A Sneak Peek](https://i.ytimg.com/vi/D2_YirYnTB8/maxresdefault.jpg)](https://youtu.be/D2_YirYnTB8)

[Watch the New 3DS XL footage on YouTube](https://youtu.be/D2_YirYnTB8)

Patapon is well into development on New 3DS. Mission gameplay and touch navigation in Patapolis are running, with stereoscopic 3D or 800-pixel-wide 2D on the top screen and the rhythm indicator on the lower screen. I’m targeting the PSP original’s 30 FPS to preserve its animation and drum timing.

The port statically recompiles the PSP’s Allegrex code to C. Rendering goes through citro3d and audio through NDSP. Scripted Azahar runs have cleared missions 1–7 in both wide 2D and stereo. I’m tuning drum-input latency, frame pacing, and audio on the New 3DS XL.

| Mission 4 | Patapolis |
| --- | --- |
| ![Mission 4 in FEVER with the rhythm indicator lit on the lower screen](screenshots/mission-4.jpg) | ![Patapolis with the village and its touch navigation controls on both screens](screenshots/patapolis.jpg) |

*Screenshots captured in Azahar in New 3DS mode.*

## What’s next

I’m finishing the first Patapon before moving on to Patapon 2. I’d also like to tackle Patapon 3 after that. The reference for this port is the US PSP UMD (UCUS-98711 v1.00).

Use **Watch → All Activity** for progress updates. Public builds are pending.

[Georgi Tsvetanski’s portfolio](https://www.tsvetanski.com/)
