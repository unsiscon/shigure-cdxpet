# 时雨 Codex 宠物 / Shigure Codex Pet

![Shigure pixel pet preview](preview/contact-sheet.png)

## 中文说明

这是一个以《舰队Collection》（*Kantai Collection* / *KanColle*）时雨为灵感的像素风桌宠。

设计保留了时雨的主要识别特征：巧克力棕色长发、细侧辫、明亮的青蓝色眼睛、深色水手服、红色领结、黑色过膝袜和深酒红色短靴；同时简化了大型舰装、炮塔、鱼雷和其他复杂机械结构。

这是非官方同人 Codex 宠物，与《舰队Collection》的版权方无隶属或授权关系。

### 文件内容

- `pet.json`：Codex 宠物元数据（`spriteVersionNumber: 2`）
- `spritesheet.webp`：8×11 动画图集，尺寸为 1536×2288 像素
- `preview/contact-sheet.png`：标准动画与视线方向预览
- `preview/look-directions.png`：带方向标签的 16 方向预览

图集包含 9 种标准状态和 16 个视线方向：

- 待机（idle）
- 向右跑 / 向左跑（running-right / running-left）
- 挥手（waving）
- 跳跃（jumping）
- 失败或受阻（failed）
- 等待输入（waiting）
- 工作中（running）
- review / 完成待查看
- 16 方向视线行

### 安装到 Codex 桌面端 / CLI

1. 下载或克隆本仓库。
2. 将 `pet.json` 和 `spritesheet.webp` 复制到本地自定义宠物目录：

   **macOS / Linux**

   ```bash
   mkdir -p ~/.codex/pets/shigure-pixel
   cp pet.json spritesheet.webp ~/.codex/pets/shigure-pixel/
   ```

   **Windows PowerShell**

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.codex\pets\shigure-pixel"
   Copy-Item pet.json, spritesheet.webp "$HOME\.codex\pets\shigure-pixel\"
   ```

3. 重启 Codex，或在可用时使用 **Settings → Pets → Refresh**。
4. 在自定义宠物列表中选择 `shigure-pixel`。

Codex 自定义宠物目前是本地资源。本仓库提供可分享的宠物包，但不会自动替其他用户安装或同步宠物。

### 致谢

角色灵感：*Kantai Collection* 的时雨。

宠物图集与打包：`unsiscon`。

---

## English

A calm pixel-art desktop pet inspired by Shigure from *Kantai Collection* (*KanColle*).

The design keeps the recognizable character cues—chocolate-brown hair with a thin side braid, bright cyan-blue eyes, a dark sailor uniform, a red ribbon, black thigh-high stockings, and dark burgundy boots—while simplifying away the large ship rigging, turrets, torpedoes, and other heavy mechanical equipment.

This is an unofficial fan-made Codex pet. It is not affiliated with or endorsed by the copyright holders of *Kantai Collection*.

## Included

- `pet.json` — Codex pet metadata (`spriteVersionNumber: 2`)
- `spritesheet.webp` — 8×11 animated atlas, 1536×2288 pixels
- `preview/contact-sheet.png` — standard animation and look-direction preview
- `preview/look-directions.png` — labeled 16-direction preview

The atlas contains the nine standard pet states plus sixteen look directions:

- idle
- running-right / running-left
- waving
- jumping
- failed
- waiting
- running
- review
- 16-direction look rows

## Install for Codex desktop / CLI

1. Download or clone this repository.
2. Copy the repository contents to the local custom-pets directory:

   **macOS / Linux**

   ```bash
   mkdir -p ~/.codex/pets/shigure-pixel
   cp pet.json spritesheet.webp ~/.codex/pets/shigure-pixel/
   ```

   **Windows PowerShell**

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.codex\pets\shigure-pixel"
   Copy-Item pet.json, spritesheet.webp "$HOME\.codex\pets\shigure-pixel\"
   ```

3. Restart Codex, or use **Settings → Pets → Refresh** when available.
4. Select `shigure-pixel` from the custom pets list.

Codex custom pets are currently local assets; the repository provides the shareable package, but it does not automatically install or sync the pet for other users.

## Credits

Character inspiration: Shigure from *Kantai Collection*.

Pet atlas and packaging: `unsiscon`.
