# Leopard 2A6 for Gunner HEAT PC

## Description

This mod by 芝士大嘴蛙 (DDDDWWWWDZW) adds the Leopard 2A6 as a separate vehicle in GHPC. One Leopard 2A6 spawns on the shooting range by default. In missions that support vehicle customization, select **Leopard 2A6 (FRG)** in the vehicle menu.

豹 2A6 加入 GHPC！默认只在射击场额外生成一辆，其他支持自定义载具的任务可在菜单中选择。按 **B** 打开车长周视仪，按 **N** 切换白光和白热成像。

## Download

[Download the latest release](https://github.com/DDDDWWWWDZW/Leo2A6_Mod_For_GHPC/releases/latest) and choose the **official.zip** file under **Assets**. GitHub's automatic source archives do not contain the mod.

## Requirements

- Gunner HEAT PC (Windows)
- MelonLoader with the `net35` runtime. This build uses MelonLoader 0.7.3 Open-Beta.

## Install

1. Install MelonLoader for GHPC and close the game.
2. Extract **both files** from the release ZIP directly into `<GHPC install>\Bin\Mods`. Keep the names unchanged and leave the pack intact.
3. Launch GHPC and open the shooting range.

```text
Bin\Mods\
├── ModmakerLeopard2A6.dll
└── ModmakerLeopard2A6.m1pack
```

安装时请下载发布页中以 `-official.zip` 结尾的附件，将 DLL 和 m1pack 一起解压到游戏的 `Bin\Mods` 目录。无需单独解压 m1pack。

## Contents

- Leopard 2A6 exterior and interior with green and NATO three-color paint schemes
- Rh120-L55 120 mm gun with barrel recoil, DM53 (L55) APFSDS and DM12A1 HEAT-MP-T
- 42 rounds split between the turret ready rack (15) and hull reserve (27)
- PERI R17A2 commander sight with 4× and 12× magnification, daylight optics and white-hot thermal imaging
- Gun-relative clock bearings, commander override and gunner fire control with movement compensation
- Composite and spaced armor, spall liners, internal component damage and X-ray views
- Independent suspension and tracks, pivot steering, moving antennas and brake lights
- 61 t, 1,500 hp, four forward gears and two reverse gears. Configured top speeds are 62 km/h forward and 28 km/h in reverse.

<img width="2559" height="1439" alt="image" src="https://github.com/user-attachments/assets/8cd97be7-0ab5-4743-aa87-d3c6a70e2d76" />
<img width="2559" height="1439" alt="image" src="https://github.com/user-attachments/assets/61c91d5b-9e24-47df-825b-ba1b90730839" />


## Commander controls

| Default control | Action |
| --- | --- |
| B | Enter or leave the commander sight |
| N | Switch between daylight and thermal views while in the sight |
| Hold right mouse button | Direct the main gun toward the commander's line of sight |
| Hold middle mouse button | Align the commander's view with the gun |

12 o'clock follows the gun barrel. Daylight shows a rotating clock scale. Thermal view uses a horizontal clock strip with corner brackets at 4× and a fine reticle at 12×.

## Configuration

After the first launch, close GHPC and edit the existing section in `Bin\UserData\MelonPreferences.cfg`. Restart the game to apply changes.

```ini
[ModmakerLeopard2A6]
Livery = "green"
CommanderSightKey = "B"
SpawnOnRange = true
```

Set `Livery` to `"nato"` for NATO three-color camouflage. Set `SpawnOnRange` to `false` to disable the extra shooting-range vehicle.

首次启动后退出游戏，在上述配置文件中将 `Livery` 改为 `"nato"` 即可切换北约三色迷彩，改回 `"green"` 恢复绿色涂装。
