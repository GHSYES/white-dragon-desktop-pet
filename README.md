# 白龙桌宠

白龙是一个 Windows 动态桌宠，支持待机、走路、奔跑、坐下、打哈欠、睡觉和点击互动。角色使用 Blender 制作，桌宠程序使用 C# 和 Windows Forms。

![白龙待机动画](idle_preview.gif)

## 下载和运行

在 [Releases](https://github.com/GHSYES/white-dragon-desktop-pet/releases) 下载 Windows x64 ZIP。完整解压，安装 [.NET 9 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/9.0)，打开 `WhiteDragonPet.exe`。可通过系统托盘管理桌宠。

## 动作展示

![基本动作](actions_sheet.png)
![点击互动](click_sheet.png)
![长待机动作](long_idle_sheet.png)

## 源码与制作素材

Release 附件提供程序源码、角色图集、动画脚本、Blender 工程及审查预览。部分 Blender 脚本依赖原工作区的 `模型/Snowdrop-04`，独立运行时需要配置该依赖。

运行包和制作素材分开下载。

## 角色设计参考与致谢

白龙桌宠的角色设计参考了 Codex 龙娘额度桌宠中的立绘。原立绘署名为 **bschili**，白龙桌宠在参考基础上制作了 Q 版三视图、3D 模型和桌宠动画。

上游将 assets/expressions/ 中的 16 张立绘列为 MIT 授权。原版权声明为 Copyright (c) 2026 bschili，完整许可见 [LICENSE-upstream-MIT.txt](LICENSE-upstream-MIT.txt)。[上游项目](https://github.com/778262/codex-dragon-pet)

