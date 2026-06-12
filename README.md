# 慢慢蜗牛配图 · ManMan Snail Illustrations

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、手绘、清爽有创意的正文配图。
>
> 16:9 横版 | 蜗牛 IP「慢慢」 | 纯白手绘 | 青绿壳 + 少量红蓝中文批注 | Codex / Agent Skill

---

## 这个仓库是什么

慢慢蜗牛配图是一个 AI-agent skill，用来指导 AI 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张有记忆点的 16:9 手绘解释图。

默认视觉 IP 是「慢慢」：一只青绿螺旋壳、黑线手绘、空表情的小蜗牛。慢慢不是吉祥物，而是一个把整套系统背在壳里、不慌不忙参与运转的“慢工程师”。它有三个别人没有的机制：

- **壳 = 可移动的系统 / 仓库 / 知识库**（可变形为抽屉塔、档案柜、机房）
- **黏液痕迹 = 天然的路径线**（主流向 / 承接路径 / 学习路线）
- **缩进壳 = 专注 / 防御 / 信息过载**

一句话：**让 AI 不只是“配一张图”，而是把文章里的一个关键认知动作画出来。**

---

## 致敬原项目

这套方法论传承自 **Ian** 的 [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)（小黑）——这条“IP 承担核心认知动作”的配图 skill 谱系的源头。本仓库通过 `git clone` 从原项目继承，**完整保留 Ian 的提交历史**，`upstream` 指向原始仓库。

慢慢是一个**全新的原创蜗牛 IP**，不复用小黑或卷卷的形象。详见 [NOTICE.md](NOTICE.md)。

向 Ian 致敬。🐌➡️🖤

---

## 示例效果

### 知识沉淀进壳（壳 = 系统）

![知识沉淀进壳](examples/images/01-knowledge-settle-into-shell.png)

### 慢即是快（痕迹 = 反超路径）

![慢即是快](examples/images/02-slow-is-fast.png)

这些图片是风格校准样例，不是构图模板。使用时应从当前文章重新发明隐喻，不要照抄。

---

## 视觉风格

- 纯白背景，不要纸纹、米色、阴影、渐变
- 黑色手绘线稿，细线，轻微抖动
- 大量留白，主体只占画面约 40%-60%
- 慢慢的青绿壳是唯一稳定签名色；红蓝中文手写批注克制使用
- 一张图只表达一个核心动作、结构、状态或隐喻
- 慢慢必须参与核心动作（壳/痕迹/缩壳至少用一个），不能只是趴着装饰
- 有创意、清爽、稳，但不幼稚、不卖萌

---

## 安装

克隆仓库：

```bash
git clone <your-fork-url> snail-manman-illustrations
cd snail-manman-illustrations
```

复制 skill 到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./snail-manman-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Agent 里使用：

```text
Use $snail-manman-illustrations 为这篇中文文章设计并生成 5 张慢慢蜗牛正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $snail-manman-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、慢慢在做什么（壳/痕迹/缩壳）、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $snail-manman-illustrations 把下面这篇文章生成 4 张慢慢蜗牛正文配图。
要求：16:9 横版、纯白背景、黑色手绘线稿、青绿壳、少量红蓝中文手写批注。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $snail-manman-illustrations 为“知识库不是堆出来的，而是一层层沉淀进壳里”生成一张正文配图。
画面要清爽，慢慢的壳必须承担核心动作。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── images/
│   └── prompts.md
└── snail-manman-illustrations/        # 真正安装到 Agent 的 skill
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/                  # 慢慢形象与风格校准图
    └── references/
        ├── style-dna.md
        ├── manman-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

---

## 注意事项

- 图片里的中文文字越短越稳定。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- 慢慢必须承担核心动作；如果把壳换成普通圆圈图还成立，说明慢慢太装饰了。
- 示例图只用于校准线条密度、留白、颜色克制和慢慢气质，不要复刻构图。
- AI 图像模型可能出现错字、风格漂移或多余标题，生成后需要检查。

---

## License

MIT License. 保留原作者 Ian 的版权声明，详见 [LICENSE](LICENSE)。
