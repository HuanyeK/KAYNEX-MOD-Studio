# KAYNEX MOD Studio

[English](README.md) · 简体中文　|　[官网](https://kaynex.club/) · [Releases](https://github.com/HuanyeK/KAYNEX-MOD-Studio/releases) · [Loader](https://github.com/HuanyeK/KAYNEX-MOD-Loader) · [SDK](https://github.com/HuanyeK/KAYNEX-MOD-SDK)

**[下载 Studio 3.0 Windows x64 版](https://github.com/HuanyeK/KAYNEX-MOD-Studio/releases/tag/studio-3.0-win64)** · 完整解压到可写目录，双击 `KAYNEX-Studio.exe`。需要 .NET Framework 4.8、Edge WebView2 运行时、Visual C++ v14 x64 运行库和 WebGL2。无需单独安装 Python。

**下载前请注意**　可直接建模、导入 OBJ、预览和保存工程。原生模型和地图导出需要自行提供有权使用的兼容模板。压缩包不含模板、游戏或游戏内加载器。

Studio 支持导入 OBJ、编辑零件、对齐贴图和预览碰撞盒。示例工程由底板、楼梯和两根立柱组成。下方截图展示的是另一份自定义场景。

在已有兼容加载环境的测试机上，作者用 Studio 3.0 制作了斜坡。角色能沿坡面行走，车辆撞上斜坡高端的垂直面后停下。未测试驾车飞跃。

## 实测版本的改动

- 重开工程时恢复朝向和流式加载半径，打开无贴图工程时清除前一份贴图。
- 仅一个零件开启碰撞时，碰撞盒跟随该零件。至少要保留一个开启碰撞的零件。
- 物理材质选择会保存在工程里，原生导出暂未应用这个选项。

> [!NOTE]
> **实机演示画质说明**　作者的独立显卡发生故障，本次演示只能使用 AMD 核显，并调低了渲染分辨率。截图中部分模型表面偏暗，纹理细节也不够清晰。画面仅供展示自定义模型在游戏中的加载效果，不能代表其他硬件上的画质。

## 从工坊到游戏实机

**01** · 在九零件场景中选中球体，调整颜色、位置和碰撞盒

![在九零件场景中选中球体，调整颜色、位置和碰撞盒](assets/screenshots/01-studio-parts.png)

**02** · 为十零件场景应用 KAYNEX 贴图，设置地图坐标和朝向

![为十零件场景应用 KAYNEX 贴图，设置地图坐标和朝向](assets/screenshots/02-studio-map.png)

**03** · 游戏内全景，平台、球体和金字塔形构件同时可见

![游戏内全景，平台、球体和金字塔形构件同时可见](assets/screenshots/03-in-game-overview.png)

**04** · 角色站在平台上的近景，表面可见绿色贴图细节

![角色站在平台上的近景，表面可见绿色贴图细节](assets/screenshots/04-in-game-closeup.png)

## 用地标基地试做一次

如果你已有 Studio 3.0 和示例文件，可以先完成一次不改动游戏文件的编辑测试。

1. 保存当前作品，打开解压目录中的 examples 文件夹。
2. 打开 `base.kproj`。场景里应该有一块底板、六级楼梯和两根立柱。预览统计为 **4 个零件、108 个三角面、9 个碰撞盒**。
3. 给其中一根立柱换个颜色，切换实体、线框和碰撞盒视图，看看它们是否对齐。
4. 另存为新工程，再次打开，确认立柱颜色和放置设置都已保留。

KAYNEX 是独立社区项目，与 Rockstar Games 和 Take-Two Interactive 无隶属关系。

## 联系与支持

如需其他支持，请通过以下方式联系我们。

- **邮箱**　[Kavxv9@Gmail.com](mailto:Kavxv9@Gmail.com) · [653569212@qq.com](mailto:653569212@qq.com)
- **Discord**　`huan_ye`
- **QQ**　`653569212`

