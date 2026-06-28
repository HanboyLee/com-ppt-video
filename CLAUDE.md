# /Users/douzi/Movies/ppt

个人 PPT 制作工作区。基于 `guizang-ppt-skill` 生成单文件 HTML 横向翻页演示稿,适用于分享 / 演讲 / 发布会场景。每次一个 deck,放在当前目录的子目录里。

详细步骤、硬规则、动效细节以 skill 的 `SKILL.md` 为准——本文件不重复,只记**本项目的硬约束与速查入口**。

## 已装技能

**guizang-ppt-skill**(歸藏,单文件 HTML 横向翻页 PPT)

- 风格 A · 电子杂志 × 电子墨水(衬线 + 流体背景,默认)
- 风格 B · 瑞士国际主义(无衬线 + 网格 + IKB / 柠檬黄 / 柠檬绿 / 安全橙)

入口文件:`.agents/skills/guizang-ppt-skill/SKILL.md`

## 默认行为

- **默认中文**:对话、文件名、PPT 文案、注释一律中文。
- **一次只问一个问题**:优先给多选,不堆问题。
- 不主动推荐风格 A / B;让用户在两套之间选(除非用户说"随便 / 你定")。

## 何时启用 skill

满足任一条件,启用 guizang-ppt-skill:

- 用户说"做个 PPT / 分享 / deck"
- 用户提到"杂志风 / 瑞士风 / Swiss Style / horizontal swipe"
- 输出形式是单文件 HTML 且需要横向翻页

## Skill 入口

| 用途 | 路径 |
|---|---|
| 模板 A · 电子杂志风 | `assets/template.html` |
| 模板 B · 瑞士国际主义 | `assets/template-swiss.html`(瑞士风正文页需先读 `references/swiss-layout-lock.md`) |
| 主题色 A(5 套) | `references/themes.md` |
| 主题色 B(4 套) | `references/themes-swiss.md` |
| 版式 A(10 种) | `references/layouts.md` |
| 版式 B(S01–S22) | `references/layouts-swiss.md` |
| 配图提示词 | `references/image-prompts.md` |

## 配图生成 · mmx + skill

本机**没有 GPT-M 2.0**,所有 PPT 配图一律用 `mmx image generate`。
提示词内容(风格、主题、文案)以 skill 的 `references/image-prompts.md` 为准,本节只解决"怎么调用 mmx 把图落到 `images/` 下"。

### 通用骨架

```bash
mmx image generate \
  --prompt "<从 image-prompts.md 抄来的提示词,中文 deck 用中文文案>" \
  --aspect-ratio <比例> \
  --prompt-optimizer \
  --out images/<页号>-<语义>.<ext>
```

**重要参数**:

- `--aspect-ratio`:`21:9`(S22 主图)/ `16:9` / `16:10`(信息图、矩阵)/ `4:3` / `1:1` / `3:2` / `3:4`
- `--prompt-optimizer`:让 mmx 自动润色提示词,出图质量更稳
- `--seed <整数>`:**保留 seed 才能复现**;换 seed = 重出图
- `--out`:单图直接落到指定路径,按 `{页号}-{语义}.{ext}` 命名
- `--subject-ref type=character,image=...`:角色一致性(人物跨页保持)

### 典型场景

**主图(风格 B S22 顶部 hero,21:9)**

```bash
mmx image generate \
  --prompt "Swiss-style documentary photo, subject centered in the safe middle area, <主题>" \
  --aspect-ratio 21:9 \
  --prompt-optimizer \
  --seed 42 \
  --out images/03-hero.jpg
```

**信息图 / 矩阵(风格 B S15 / S16,16:10)**

```bash
mmx image generate \
  --prompt "<image-prompts.md 的矩阵 prompt>" \
  --aspect-ratio 16:10 \
  --prompt-optimizer \
  --out images/07-matrix.png
```

**截图再设计 / 美化(风格 B 16:10)**

```bash
# 1. 先读懂原图
mmx vision describe --image screenshots/raw-01.png --prompt "图里文字、设计语言、关键元素"
# 2. 读 skill 的 references/screenshot-framing.md 决定策略(美化 vs 重画)
# 3. 用改造后的提示词重画
mmx image generate \
  --prompt "<改造后的提示词>" \
  --aspect-ratio 16:10 \
  --prompt-optimizer \
  --out images/05-redesign.png
```

### 配图硬规则

- 风格 A 提示词走"电子杂志 × 电子墨水";风格 B 走"瑞士国际主义 / Swiss Style"
- 中文 deck 的信息图 / UI 图里出现的文字必须中文
- 比例严格用 skill 允许的标准比例,**禁止原图奇葩比例**
- 文件名遵守 `{页号}-{语义}.{ext}`,页号补零便于排序
