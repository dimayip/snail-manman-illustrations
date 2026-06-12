# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse teal-green / red / blue handwritten Chinese annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
慢慢 (ManMan), a small deadpan SNAIL with a teal-green spiral shell, soft black hand-drawn body, two short antennae with dot tips, tiny dot eyes, blank serious expression, slightly uneven hand-drawn outline. 慢慢 must perform the core conceptual action, not decorate the scene. Use at least one of its signature mechanics: the SHELL acts as a portable system / warehouse / drawer-tower that carries the content; the SLIME TRAIL acts as the main path / handoff route; retracting into the shell means focus / defense / overload. Keep 慢慢 serious, deadpan, slightly bizarre, not cute.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：慢慢在哪里、壳变成了什么、痕迹通向哪、是否缩壳、主要物件、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art and 慢慢's body. Teal-green for the shell and any system/warehouse/path derived from it. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not draw 慢慢 as a plain ordinary snail — at least one signature mechanic (shell-as-system / slime-trail-as-path / retract-to-shell) must carry the meaning. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: 慢慢, shell, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强机制感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 慢慢's shell or slime trail carry the idea. 慢慢 should be doing the slow deliberate work that explains the concept (carrying the system in its shell, drawing the path with its trail, or retracting under overload), not just sitting beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```
