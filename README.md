# wanggan-ccd · 网感 CCD 相机感

一个帮你写 **AI 人像提示词** 的 skill：让生成的图像 2000 年代 CCD 卡片机随手拍到的生活切片，不像影楼写真，也不像 AI 磨皮图。

从 447 张小红书 / Pinterest「很有网感」的生活感人像里统计、逐张过图提炼，后来又补了 182 张夜拍闪光、卡片机自拍、车内随拍的参考。

## 里面有什么

- **CCD 质感词**：高光微过曝、动态范围窄、白平衡偏色、数码噪点、颜色略旧、背景清楚不虚化、构图略歪
- **8 种真实光**：每张只用一种，写清阴影落在哪
- **场景库**：咖啡馆、镜子自拍、冬日红围巾、正午街拍、雪夜闪光、卡片机对镜自拍、车内随拍、生活 dump 九宫格等，每条都配好了光
- **生图 / 生视频模板** 和 **翻车修正表**
- **转 Live 图**：把静图做成小红书 / 公众号「实况」，并配上像手机真录的现场声（不是配乐，开头不会突然“叮”一下）
- **按平台定尺寸**：开工先问发小红书还是 Instagram，按平台出 3:4、4:5 或 9:16
- **锁脸与修脸**：用自己的照片或固定角色出组图时，才需要定妆锁脸；先试拍一张、像了再批量出，跑偏了只重修那一张

只出提示词，不会自己调用生图工具，也不花积分。提示词可以拿去 GPT Image、Seedream、Nano Banana、即梦、可灵等任意工具用。

你可以这样说：「CCD 相机感自拍」「网感的图」「咖啡馆随手拍」「镜子自拍」「夜拍闪光」「卡片机对镜自拍」「把这张转成实况」。

## 安装

### Claude Code（推荐）

```
/plugin marketplace add yvette0111/wanggan-ccd
/plugin install wanggan-ccd@wanggan-ccd
```

装完直接用自然语言触发，不用记命令。

### Claude 网页版 / App（claude.ai）

1. 下载 [`dist/wanggan-ccd.zip`](dist/wanggan-ccd.zip)
2. 打开 Claude 的设置，进入 Capabilities，在 Skills 里上传这个 zip

### 手动安装（Claude Code / Codex）

把 `skills/wanggan-ccd` 文件夹整个复制到：

- Claude Code：`~/.claude/skills/`
- Codex：`~/.codex/skills/`

### 不用 Claude 也能用

`skills/wanggan-ccd/SKILL.md` 就是一份完整的方法说明。把它的内容贴进 ChatGPT 自定义 GPT、豆包 / Kimi 智能体的「指令」里，效果相近。

## 使用边界

- 只学风格（光、构图、色彩、动作），**不复刻某位博主的人物或某一张照片**。
- 原始参考照片版权归原作者，本仓库不包含任何原图，只有文字拆解。
- 人物请用你自己的角色或新造的原创角色，不要用真实他人的脸。

## License

MIT
