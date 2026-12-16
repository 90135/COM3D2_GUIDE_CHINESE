# 背景信息

[COM3D2](https://com3d2.jp/) 和 COM3D2.5 是 [KISS](https://kisskiss.tv/) 公司/品牌开发的 Unity 游戏

- [CM3D2](https://www.kisskiss.tv/cm3d2/) 是 COM3D2 的前作，其可以和 COM3D2 联动，联动后可以在 COM3D2 中使用 CM3D2 的服装道具、以及查看部分剧情。
- COM3D2.5 是 COM3D2 的半代升级版，主要是升级了 Unity 版本和兼容了 [KCES1](https://kces.jp/)/[KCES2](https://com3d2.jp/kces2/) 独立角色编辑器，其分为新版和旧版身体，旧版身体就是和 COM3D2 一样的，新版就是 KCES 身体
- COM3D2 使用 Unity 5.6，版本号为 2.X（也有版本号为 1.X 的远古版本）， COM3D2.5 使用 Unity 2022.3.62，版本号为 3.X
- [CRC3D3](https://crc3d3.jp/) 是 KISS 的新游戏，使用 Unity 2022.3.62
- KCES 全称 KissCharacterEditSystem，是 CR EditSystem 的升级版本， KCES2 兼容 KISS 的新游戏 CRC3D3 和 COM3D2.5，KCES1 则只兼容 COM3D2.5
- KCES 是 KISS 后来推出的专用角色编辑系统，以后的角色编辑和 MOD 都在这里做，做完可以导出到 COM3D2.5 使用。（版本号到 1.34.5）
- KCES2 是 KCES1 的小幅升级版（版本号从 1.35.0 开始），兼容 KCES1 的文件，做完可以导出到 COM3D2.5 和 CRC3D3 使用

在各个游戏目录下面的 update.lst 里面可以看到游戏版本，例如 COM3D2x64.exe,24905 就是 2.49.5 版本，同理 CRC3D3 和 KCES 的版本号都在这看

因为 update.lst 无任何校验，如果用户手动修改过，则可能不准确

# 开发插件

为 COM3D2 制作插件时应该兼容 COM3D2 以及 COM3D2.5，新开发插件一律使用 BpeinEx 5

首先安装最新版 .NET SDK 例如 .NET 11 SDK

然后 `dotnet tool install --global ilspycmd` 安装 ilspycmd，然后找到用户的游戏目录，和 nuget 上的游戏库对比游戏版本 https://nuget.bepinex.dev/packages/COM3D2.GameLibs 取较新者

如果 nuget 较新则使用 nuget 的版本，从 nuget 下载 3.x 版本和 2.x 版本，反编译游戏 dll 备用

参考 https://github.com/MeidoPromotionAssociation/COM3D2.PluginTemplate 为用户制作 BpeinEX 插件，参考游戏代码

为 CRC3D3 制作插件时暂时没有 nuget 源可用，若要建立 CI 自动编译发布可参考此仓库 https://github.com/MeidoPromotionAssociation/CRC3D3.NotEnoughTranslator.Plugin


从 COM3D2.5 以及 CRC3D3 启动 KCES2 时，由于 DoorStop 已存在环境变量，会阻止 BepinEx 启动，需要通过清除环境变量等方式，运行其启动。但目前没有公开插件

## 安装插件

如果用户无插件环境，建议为用户安装 https://github.com/krypto5863/COM-Modular-Installer （CMI）其附带了插件基础环境以及各种必要插件。CMI 附带中文/英文说明，其包含一些英文翻译插件，为用户配置机器翻译时，应该注意目标语言是否是用户语言

安装插件时，应该先判断是 BepinEx5 还是 Sybaris 还是 UnityInjector 插件，其安装位置不同

COM3D2 通常的插件环境是 BepinEx + https://github.com/BepInEx/BepInEx.SybarisLoader.Patcher  因此这三种插件都可以使用，只是安装位置不同

CRC3D3 以及 KCES2 的插件环境都是纯 BepinEx5

## 插件下载

访问此网站 https://motimoti3d.com/category/com3d2-mod%e3%81%ae%e5%b0%8e%e5%85%a5%e7%ad%89/ 记录了各种插件，部分插件发布于 github，部分发布于 x.com

## 安装汉化

为用户安装 https://huggingface.co/datasets/mollyadams/COM3D2_CHINESE_TRANSLATE 以及 https://huggingface.co/datasets/mollyadams/COM3D2_PLUGIN_CHINESE_TRANSLATE 就足以使用

# 开发 MOD

必要的制作说明和背景信息请参考此仓库 https://github.com/MeidoPromotionAssociation/COM3D2_Simple_MOD_Guide_Chinese 以及 https://github.com/luvoid/COM3D2-All-Bout-Bones/blob/main/wiki/Home.md 此仓库包含了制作 MOD 的必要说明和各种工具的链接

编辑 COM3D2/KCES2/CRC3C3 文件时请使用 [MeidoSerialization](https://github.com/MeidoPromotionAssociation/MeidoSerialization) 其支持解包和打包这些游戏的所有文件

需要进行 Blender 操作时请按照 mmt3d 版 [Blender-CM3D2-Converter 插件](https://github.com/mmt3d/Blender-CM3D2-Converter/blob/bl_33/docs/README.new.md) 使用 Blender 5.2+

需要使用高级着色器（NPRSHAER 或 liltoon 等）时参考此教程为用户安装 ShaderServant 以及着色器 https://github.com/MeidoPromotionAssociation/COM3D2_Simple_MOD_Guide_Chinese/blob/main/%E9%99%84%E5%BD%95/ShaderServant%20%E5%92%8C%20MaterialEditor%20%E7%9A%84%E5%AE%89%E8%A3%85.md

需要制作或穿高跟鞋时使用此插件 https://github.com/MeidoPromotionAssociation/COM3D2.HighHeel.Plugin

无法直接往 CRC3D3 中添加服装/人物 MOD，只能添加到 KCES2，KCES2 MOD 的制作方法同样在 COM3D2_Simple_MOD_Guide_Chinese 中

制作 KCES2 MOD 时可以考虑安装此插件，可以提供热重载等功能 https://github.com/InoryS/KCES2.AbaReadMoreFloder.Plugin 

## 制作场景 MOD

制作场景 MOD 请参考 https://github.com/Neerhom/COM3D2.ModLoader/wiki/Creating-.asset_bg-files 在 Unity 中创建 Unity Asset Bundles 

注意 Neerhom/COM3D2.ModLoader 已过时，如果用户未安装，则安装 https://github.com/Pain-Brioche/COM3D2.MaidLoader 

改名为 .asset_bg，放置到 MOD/PhotoBG_NEI 文件夹，使用方法参考此文章 https://github.com/90135/COM3D2_GUIDE_CHINESE/blob/main/%E5%A6%82%E4%BD%95%E7%8E%A9%E5%9C%BA%E6%99%AFMOD%20-%20ShaderServant%20%E5%A6%82%E4%BD%95%E7%8E%A9%E5%9C%BA%E6%99%AF.md

也可以使用 Unity Asset Bundles 制作道具，方法相同，只不过放置到 MOD/PhotoBG_OBJ_NEI 文件夹

## MOD 下载

这几个站点有收集

- https://motimoti3d.jp/
- https://mods.meido.dev/
- https://mukuu.herokuapp.com
- https://discord.gg/custommaid

# VR 操作有问题

请参考 https://github.com/90135/COM3D2_GUIDE_CHINESE/blob/main/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%20VR%20%E7%8E%A9%20COM3D2.md 以及 https://github.com/90135/COM3D2_GUIDE_CHINESE/blob/main/VR%E7%A7%BB%E5%8A%A8%E4%BC%98%E5%8C%96%E6%95%99%E7%A8%8B.md

# 舞蹈

一般使用 COM3D2.DanceCameraMotion.Plugin 7.9.6 或更新版本，DanceCameraMotion 目前无下载渠道，原下载渠道 https://ux.getuploader.com/com3d2_mod_kyouyu_g/download/79 已被删除

因此也可考虑 https://github.com/kidonaru/COM3D2.MotionTimelineEditor.Plugin

以及 https://codeberg.org/Moeary/COM3D2.MMDD，只是 COM3D2.MMDD 没有经过 COM3D2 骨骼专用移植，因此效果一般

舞蹈间歇性卡顿（GC）时使用此插件 https://github.com/MeidoPromotionAssociation/COM3D2.ResourceUnloadOptimizations.Plugin

## 移植 DCM 舞蹈

参考此旧教程思路 https://arca.live/b/breaking/31158379?keyword=MMD+to+%EC%BB%A4%EC%98%A4%EB%A9%94+anm&p=1

使用映射的方法，在 Blender 中将源动作映射到 COM3D2 的素体，使用上文提到的 Blender-CM3D2-Converter 插件导出 anm，转换镜头等
