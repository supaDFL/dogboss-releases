# 归途 · The Way Home

《Casualties: Unknown》Windows Steam 版模组 · DogBoss **1.0.0** · [English](#english)

探索新的建筑，跟随能量探测仪寻找首领，收集材料制作装备。支持单人和多人合作。

| 要下载什么 | 获取方式 |
| --- | --- |
| **首次安装** | [下载完整包 · Nexus Mods](https://www.nexusmods.com/scavprototype/mods/1798?tab=files) → Main Files → The Way Home 1.0.0 → Manual Download |
| **可选自动更新** | [下载 DogBoss-Updates.zip](https://github.com/supaDFL/dogboss-releases/releases/download/v1.0.0/DogBoss-Updates.zip) 需先安装完整包 |

GitHub 的 **Code → Download ZIP** 只包含说明和校验文件。完整包由 Nexus Mods 提供，默认手动更新。

## 安装

1. 备份存档。单人和联机均需安装下表中的三个前置组件。启动一次游戏，确认能进入主菜单后退出。
2. 在 Steam 库中右键游戏，选择 **管理 → 浏览本地文件**。将完整包中的 `BepInEx` 文件夹合并到游戏根目录，保留原有配置和其他插件。
3. 确认游戏目录下有 `BepInEx/plugins/Together/DogBoss.dll` 和同包的另外六个 DLL。想自动更新时，再将更新组件解压至同一游戏根目录。
4. 启动游戏，开启「踏上归途」。推荐新开存档。联机由房主决定是否启用，建议全员使用相同版本。

| 前置组件 / Requirements | 测试版本 / Tested version |
| --- | --- |
| [BepInEx 5 x64](https://github.com/BepInEx/BepInEx/releases) | 5.4.23.5 |
| [CUCoreLib](https://www.nexusmods.com/scavprototype/mods/341) | 1.2.1 |
| [Casualties Together](https://github.com/creaturefeaturelarry/casualties-together) | 5.5.11 |

已有 0.9.135 标准版的玩家可开启模组和自动更新，等主菜单提示下载完成后正常退出并重启。恢复手动更新时，先退出游戏，再将 `BepInEx/patchers/DogBoss.Updates.dll` 移出游戏目录。

## English

**[Get the full mod on Nexus Mods](https://www.nexusmods.com/scavprototype/mods/1798?tab=files)** → Main Files → The Way Home 1.0.0 → Manual Download. GitHub’s source archives contain documentation and checksums only.

1. Back up your saves. Install all three requirements listed above, even for single player. Launch the game once, then quit.
2. In Steam, select **Manage → Browse local files**. Merge the mod’s `BepInEx` folder into the game directory. Keep existing plugins and settings.
3. Check for seven DogBoss DLLs in `BepInEx/plugins/Together/`. For automatic updates, also extract the [optional updater](https://github.com/supaDFL/dogboss-releases/releases/download/v1.0.0/DogBoss-Updates.zip) into the game directory. To return to manual updates, close the game and move `BepInEx/patchers/DogBoss.Updates.dll` out of the game directory.
4. Enable The Way Home in the game. A new save is recommended. The host controls whether the mod is active. Use matching versions for co-op.

## 文件校验与署名 · Verification and credits

[下载包 SHA-256 / Archive checksums](SHA256SUMS.txt) · [安装文件 / Installed files](INSTALLED-SHA256.txt) · [署名 / Credits](CREDITS.txt) · [更新通道 / Update channel](https://github.com/supaDFL/dogboss-updates)

校验表中的 `DogBoss-1.0.0.zip` 对应提交给 Nexus Mods 的手动更新包。下载后文件名可能变化。
The checksum for `DogBoss-1.0.0.zip` refers to the manual update build prepared for Nexus Mods. The downloaded filename may differ.