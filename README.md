# KAYNEX MOD Studio

English · [简体中文](README.zh-CN.md)　|　[Website](https://kaynex.club/) · [Releases](https://github.com/HuanyeK/KAYNEX-MOD-Studio/releases) · [Loader](https://github.com/HuanyeK/KAYNEX-MOD-Loader) · [SDK](https://github.com/HuanyeK/KAYNEX-MOD-SDK)

**[Download Studio 3.0 for Windows x64](https://github.com/HuanyeK/KAYNEX-MOD-Studio/releases/tag/studio-3.0-win64)** · Extract the entire ZIP to a writable folder and run `KAYNEX-Studio.exe`. Requires .NET Framework 4.8, Edge WebView2 Runtime, Visual C++ v14 x64 runtime and WebGL2. No separate Python installation is needed.

**Before downloading**　You can build scenes, import OBJ files, preview and save projects right away. Native model and map export requires compatible, separately authorized templates. The ZIP contains no templates, game files or in-game loader.

Studio combines OBJ import, part editing, texture alignment and collision previews. The sample uses a platform, a staircase and two pillars. The screenshots below show a different, custom scene.

On a PC with a compatible runtime already installed, the author built a ramp in Studio 3.0. A character walked up the slope and a car stopped against its vertical end. A vehicle jump was not tested.

## What changed in the tested build

- Saved projects restore heading and streaming radius. Opening an untextured project clears the previous texture.
- If only one part has collision enabled, its box follows that part. Leave collision enabled on at least one part.
- Physics material choices are recorded in the project but are not applied by the native exporter yet.

> [!NOTE]
> **Demo image quality** The author's dedicated graphics card failed, so this demo was recorded using only integrated AMD graphics at a reduced rendering resolution. Some model surfaces appear dark and fine texture details are hard to see. The screenshots demonstrate in-game model loading. Image quality may differ on other hardware.

## From Studio to the game

**01** · Editing the sphere’s color, position and collision box in a nine-part scene

![Editing the sphere’s color, position and collision box in a nine-part scene](assets/screenshots/01-studio-parts.png)

**02** · Applying the KAYNEX texture and setting map coordinates and heading for the ten-part scene

![Applying the KAYNEX texture and setting map coordinates and heading for the ten-part scene](assets/screenshots/02-studio-map.png)

**03** · In-game overview of the platform, sphere and pyramid-shaped part

![In-game overview of the platform, sphere and pyramid-shaped part](assets/screenshots/03-in-game-overview.png)

**04** · Close-up of the character on the platform with green texture details visible

![Close-up of the character on the platform with green texture details visible](assets/screenshots/04-in-game-closeup.png)

## Try the landmark project

With Studio 3.0 and the example files, you can try the editing workflow without changing any game files.

1. Save your work and locate the examples folder in the extracted ZIP.
2. Open `base.kproj`. Look for a platform, a six-step staircase and two pillars. The preview should report **4 parts, 108 triangles and 9 collision boxes**.
3. Change the color of one pillar. Switch between solid, wireframe and collision views to inspect the result.
4. Save a copy under a new name and reopen it. Check the pillar color and placement settings.

KAYNEX is an independent community project, unaffiliated with Rockstar Games or Take-Two Interactive.

## Contact & Support

For additional support, please contact us using any of the channels below.

- **Email**　[Kavxv9@Gmail.com](mailto:Kavxv9@Gmail.com) · [653569212@qq.com](mailto:653569212@qq.com)
- **Discord**　`huan_ye`
- **QQ**　`653569212`

