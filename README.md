# 🎯 Valorant Clip Sorter — 无畏契约高光自动切片与多维归类 Skill

> **把找素材的半小时，还给真正的剪辑！**  
> 专为《无畏契约》国服玩家与剪辑创作者打造的 **AI Agent Skill**——自动识别英雄、枪械、地图与多杀，按 `ACE → 1K` 优先切片，0 额外硬盘占用多维归档，直连剪映 60 帧丝滑剪辑。

![Valorant Clip Sorter Showcase](./assets/cover_16x9.png)

[![支付宝 SkillPay 获取](https://img.shields.io/badge/支付宝%20SkillPay-立即购买%20Skill-1677FF?style=for-the-badge&logo=alipay&logoColor=white)](https://skillpay.alipay.com/public/hush-ai)
[![Platform](https://img.shields.io/badge/Platform-macOS%20Apple%20Silicon-0ea5e9?style=for-the-badge)](#运行环境)
[![Editor](https://img.shields.io/badge/剪映专业版-60fps%20无缝协同-10b981?style=for-the-badge)](#核心能力)

---

## 🎬 官方实测与功能介绍视频（79s · 60fps 真人口播）

👉 **[点击观看完整宣传介绍视频 (`assets/promo.mp4`)](./assets/promo.mp4)**

> 视频涵盖：痛点拆解 → 一条命令全自动扫描 → 三重 HUD 视觉锚点（不惧花哨皮肤 + 过滤开黑队友 + 防跨回合串场）→ `ACE → 1K` 多杀优先与 0 MB 软链接多维归类 → 真实离线筛选画廊与剪映导入演示。

---

## 💳 如何获取与购买（支付宝 SkillPay 官方正版）

本仓库仅作为 **官方功能展示页、宣传视频与购买引导页**，不含源码文件。完整可运行的 Skill 安装包已正式上架至 **支付宝 SkillPay 官方主页（hush-ai）**：

1. **直达支付宝 SkillPay 购买页**：👉 **[https://skillpay.alipay.com/public/hush-ai](https://skillpay.alipay.com/public/hush-ai)**
2. **找到商品**：`Valorant Clip Sorter`（无畏契约高光自动切片与多维归类）
3. **支付宝扫码购买 / 体验**：付款后由 SkillPay 官方安全交付，支持在 **Claude Code / Antigravity / Cursor / Codex / 通义千问办公** 等主流 AI 客户端中直接启用。

详细购买步骤、安装配置与常见问题请查看 👉 **[支付宝 SkillPay 购买与使用指南 (`BUY_ON_SKILLPAY.md`)](./BUY_ON_SKILLPAY.md)**

---

## ✨ 核心能力一览

| 核心痛点 | Valorant Clip Sorter 解决方案 |
| :--- | :--- |
| **皮肤花里胡哨 AI 认错枪/英雄？** | 不靠猜画面！**底部 C/Q/E/X 技能栏**认英雄 + **右上角 Kill Feed 白色剪影**认枪械（细分尚勃勒「猎头」「孤高威仪」、捷风「飓刃」）+ **左上角小地图**认地图。 |
| **和朋友开黑同前缀 ID 混在一起？** | 完整 ID + 英雄头像 + 本人高亮框 + 底部击杀徽章四重校验，**精准过滤开黑队友击杀**。 |
| **官方“无畏时刻”整局合集切串场？** | 识别顶部比分牌与计时跳变，按回合边界严格隔离，**绝不跨回合误合并连杀或切串场**。 |
| **按多杀/英雄/枪械分类硬盘直接爆？** | 实体 MP4 仅存一份在 `01_按击杀数归档/`（严格按 `ACE → 4K → 3K → 2K → 1K` 排序），其余四维全部采用**相对路径软链接（0 MB 额外硬盘占用）**，并自动写入 **macOS Finder 彩色标签**。 |
| **找片进剪映依然麻烦？** | 自动生成**离线网页筛选画廊（`gallery.html`）**，点选英雄/枪械/地图/几杀直接预览，一键复制路径拖进剪映；macOS VideoToolbox 硬件加速切片，**60 帧丝滑无黑帧**。 |

---

## 📂 自动产出的素材库结构预览

```text
无畏契约素材库_已归类/
├── 00_索引与预览/
│   ├── gallery.html                  # 暗黑质感离线筛选画廊（支持播片、多条件筛选、一键复制剪映路径）
│   ├── catalog.csv                   # 全量元数据表格（Excel / Numbers 直接打开）
│   └── catalog.json                  # 结构化索引
├── 01_按击杀数归档/                    # 唯一实体 MP4（自带 macOS Finder 原生彩色标签）
│   ├── 01_五杀_ACE/                   # 🔴 红标
│   ├── 02_四杀_4K/                    # 🟠 橙标
│   ├── 03_三杀_3K/                    # 🟡 黄标
│   ├── 04_双杀_2K/                    # 🟣 紫标
│   ├── 05_单杀_1K/                    # 🔵 蓝标
│   └── 99_待人工复核/                  # ⚪ 低置信度自动隔离，不污染素材库
├── 02_按英雄查看/                      # 相对软链接 (0 MB 额外占用)
├── 03_按枪械查看/                      # 相对软链接（双枪多杀自动挂载两把枪目录）
├── 04_按地图查看/                      # 相对软链接
└── 05_按精彩标签查看/                  # 爆头 / 残局 / 穿墙 / 大招
```

---

## 🛠️ 运行环境

* **系统**：macOS（推荐 Apple Silicon，原生支持 Apple Vision 中文 OCR 与 VideoToolbox 硬件加速）
* **基础工具**：`ffmpeg` + `python3`（核心流程**零第三方 Python 依赖**）
* **支持画面**：无畏契约国服 `4:3 拉伸` 与 `16:9` 原生高光录像（官方“无畏时刻”/ OBS / ShadowPlay 均适用）
