# 怪头 GUAITOUAI · IP 头像 Skill

> Original IP avatar studio — pick a style, upload your photo, create your personal avatar.

```bash
git clone https://github.com/guaitouai/guaitou.git
```

仓库地址：https://github.com/guaitouai/guaitou
官网：guaitouai.com

把怪头丢给你的 AI 助手：从 59 个原创 IP 里选一个，选场景动作画幅，上传照片，做一张跟脸又好看的怪头头像；也能整组套系出片、做抽卡祝福卡送朋友、玩魔舞、定制微信红包皮。

打造个人 IP 第一步 · 捏出你的怪头头像。

## 怎么用

把整个 `guaitou-ip-avatar` 文件夹（或 SKILL.md + references/）给支持 Skill 的 AI 工具（如 Muse、Muse 等），然后说：

- 「用怪头给我做个头像」——它会让你选 IP、场景、画幅，再上传照片生成
- 「我要魔性接雨水」——直接点名 IP
- 「给我出一套系，6 张」——整组批量出片

不支持 Skill 的聊天工具（如豆包网页版）也可以把 SKILL.md 内容粘贴进对话当说明书用；能不能真出图，取决于那个工具本身有没有生图能力。

## 里面有什么

- `SKILL.md` — 用法与生成铁律（面相优先、妆容写足、数量锁、无文字水印）
- `references/ip-catalog.md` — 59 个 IP 公开目录：名称、副标题、场景名、动作名
- `references/systems.md` — 分类、积分等级、抽卡/套系/发现/玩图规则

## 里面没有什么

核心提示词卡不在里面——那是怪头的产品资产，前台也从不露出。这个 skill 给的是选款目录和方法；生成质量取决于你所用工具的生图模型。想要原版效果，去 guaitouai.com。

## 仓库里放什么

GitHub 仓库里请把 `SKILL.md`、`README.md`、`LICENSE` 和 `references/` 文件夹解压后直接上传（不要只放 zip），这样支持 Skill 的 AI 工具克隆下来就能直接认到。zip 可以留着给人下载。

## Licence

MIT
