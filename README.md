<div align="center">

<img src="assets/banner.png" alt="生成视频 Skill — video_generation by oaze-aigc 小羊" width="100%" />

# 🎬 生成视频 Skill

**一句话想法，变成能发的视频。**

六段式提示词 · 分段生成 · 抽帧验收 · 拼接交付

![触发词](https://img.shields.io/badge/触发词-帮我生成视频-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/video-generation-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/video-generation-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

一个给 Muse 用的**标准视频生成 Skill**。它把「抽卡式生成」变成可复现的工作流：

1. **先说清边界**：单段时长、锁脸强弱、额度成本，生成前讲明，不硬承诺
2. **六段式提示词**：规格 / 角色 / 场景 / 节拍 / 镜头 / 声音 + 参考图范围 + 限制清单
3. **分段生成**：超过单段上限的视频按剧情节拍拆段，快照衔接防漂移
4. **拼接**：ffprobe 核对尺寸，ffmpeg 无损拼接
5. **抽帧验收**：每段首/中/尾帧 + 拼接点逐帧核对，漂移写进汇报再交付

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/video-generation-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/video-generation-skill.git
cp -r video-generation-skill ~/workspace/custom-skills/video_generation
```

## 使用

装好后直接说触发词：

> **帮我生成视频**：9:16 竖屏，10 秒，女生在老街回头微笑，参考图用我刚发的这张脸。

也可以这样用：

- 「帮我把这张图片动起来」
- 「做个 30 秒横屏产品视频，分三段」
- 「先帮我写视频提示词和分镜，我确认了再生成」

## 六段式提示词长这样

```text
【规格】10 秒，9:16 竖屏，写实风格，手机原相机质感。
【角色】25 岁女生，黑色长卷发，白色连衣裙，头戴小金冠。
【场景】夏日午后老街，阳光斜照，梧桐树影。
【节拍】0–3s 背对镜头往前走；3–6s 停下；6–10s 回头微笑。
【镜头】中景跟拍，回头时推近面部特写。
【声音】无台词，街道环境音 + 轻柔钢琴。
【参考图范围】只参考脸，不参考衣服和背景。
【限制清单】不要换脸、不要变装、手指完整、不要字幕水印。
```

完整模板和长视频拆段示例见 [`examples/prompt-template.md`](examples/prompt-template.md)。

## 适合谁

- 抖音 / 小红书 / B站 的 AI 视频创作者
- 要做产品演示、角色短片、剧情向视频的人
- 受够了「生成十次九次翻车，想一次说清」的人

## 边界（实话版）

- 单段生成约 5–10 秒，长视频靠分段拼接，段间可能有轻微跳变
- 锁脸是弱项，参考图人物不保证像本人；强身份需求请走换脸路线
- 抽帧只能验画面，音频和口型需要你最终确认
- 不在生成阶段烧字幕（容易错字），字幕后期剪辑加

## 仓库结构

```text
SKILL.md                    # Skill 本体（标准格式）
skill.yaml                  # Skill 元信息
examples/prompt-template.md # 六段式模板 + 拆段示例
examples/cases.md           # 案例记录模板
assets/banner.png           # 横幅图
```

## 作者

小羊（[@oaze-aigc](https://github.com/oaze-aigc)）· 武汉 AIGC 创作者 · 慢慢做，认真做 🐑

MIT License，欢迎 Star / Fork / 提 Issue。

## 相关 Skill

> ⭐ 旗舰 Skill：[微信公众号全链路托管](https://github.com/oaze-aigc/wechat-official-account-ops-skill)（67 Star）——选题、写稿、配图、排版、定时草稿，发表前管理员扫码确认。
