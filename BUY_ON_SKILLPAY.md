# 💳 支付宝 SkillPay 购买与使用指南

欢迎体验 **Valorant Clip Sorter（无畏契约高光自动切片与多维归类 Skill）**！

---

## 第一步：在支付宝 SkillPay 获取正版 Skill

1. 直达创作者官方主页：**[https://skillpay.alipay.com/public/hush-ai](https://skillpay.alipay.com/public/hush-ai)**
2. 在主页中选择 **`Valorant Clip Sorter`（无畏契约高光自动切片与多维归类）**
3. 使用手机支付宝扫码确认购买（由支付宝 SkillPay 官方担保交易与安全交付）。

---

## 第二步：安装到你的 AI 客户端

购买并获取 Skill 包后，按你使用的 AI 客户端放入对应 Skills 目录即可自动识别：

* **Claude Code / Cursor / Codex / Antigravity（通用 `.agents` 目录）**：
  解压到 `~/.agents/skills/valorant-clip-sorter/` 或当前项目的 `.agents/skills/valorant-clip-sorter/`
* **支付宝 SkillPay 客户端直连**：
  直接在支持 SkillPay 的 AI 工具中授权调用，无需手动配置。

---

## 第三步：一句话开始自动整理素材

安装完成后，在对话里直接发送类似指令：

> “用 `valorant-clip-sorter` 帮我整理 `/Users/你的用户名/Movies/无畏时刻` 里的素材，我的国服 ID 是 `你的游戏ID`，画面是 4:3 拉伸。”

Skill 会自动完成：**增量扫描 → HUD 视觉拼图与中文 OCR 预定位 → 多模态精准打标 → 多杀优先 60fps 硬件切片 → 0 冗余多维软链接 + macOS Finder 彩色标签 + 离线筛选画廊 `gallery.html`**。

---

## 常见问题（FAQ）

* **Q：支持 4:3 拉伸和 16:9 吗？**  
  A：两者全部原生支持，内置两套精准 HUD 区域坐标。
* **Q：需要安装复杂的 Python 依赖包吗？**  
  A：不需要！核心 3 步流程仅需系统自带 `python3` + `brew install ffmpeg` + macOS 原生框架，零 `pip install`。
* **Q：以后打完新游戏再丢进去会重复切旧素材吗？**  
  A：不会。Skill 内置 `state.json` 增量文件指纹追踪，只处理新增的高光视频。
* **Q：怎么反馈问题或获取更新？**  
  A：可直接在支付宝 SkillPay 订单/商品页或本仓库 Issues 留言反馈。
