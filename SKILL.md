---
name: exam-lecture-ppt
display_name: 试卷讲评 PPT 生成
display_name_en: Exam Lecture PPT Generator
description: 把结构化试卷（Word 或照片转录）＋参考答案＋学情线索，生成中学课堂用的逐题讲评 PPT，包含完整原题与放大的原卷图、单击揭示动画、静态版与放映版双交付、逐页布局与动画验收。本技能应在用户要求「试卷讲评课件 / 讲评 PPT / 逐题讲评 / 学情分析课件」时使用，尤其是明确要求原题配图、答案分步揭示、或复用已有试卷 Word 的场景。
description_zh: 把结构化试卷与参考答案变成中学课堂逐题讲评 PPT：完整原题配放大原卷图、单击分步揭示答案与解析、静态版与放映版双交付、逐页布局与动画自动验收。
description_en: Turn a structured exam plus answer key into a click-to-reveal lecture PPT for middle/high school classes, with full question text, enlarged source images, static and presentation builds, and per-slide layout and animation QA.
agent_created: true
source: self
version: "1.0.0"
license: MIT
slug: exam-lecture-ppt
displayName: 试卷讲评 PPT 生成
---

# 试卷讲评 PPT 生成

## 用途与边界

把「试卷原题 + 参考答案 + 学情线索」变成一份可直接在课堂放映的讲评课件：逐题一页、图文并茂、题目常驻而答案分步揭示，并同时产出可打印的静态版。

不处理「照片 → 可编辑试卷 Word」这一步。若输入只有原卷照片，先按配套流程整理成结构化 Word（BLOCKS 数据），再进入本技能；不要跳步，也不要边转录边做课件。

## 五条铁律

1. **逐题页必须自带完整原题与放大原卷图。** 每页独立呈现组内材料全文 + 题干 + 选项 + 对应原卷裁剪图；综合题答案反馈页同样要有设问全文和图。用户明确反馈过「要搭配着原题和图片，不是只有答案的空讲」——把材料压成「（承接上题材料）」、图缩到 200×110px、反馈页只列答案，一律判为不合格。
2. **原题只能自动提取，禁止手工摘要。** 用 `scripts/build_lecture.py` 的 `extract_full_questions()` 遍历试卷 Word 的 BLOCKS 数据，与原文一字不差。宁可重复材料，不要省略。
3. **学情数据必须标来源。** 若由一份作答标记推断，页脚写明「数据依据 + 班级实测数据可直接替换」，禁止伪装成实测成绩。
4. **动画只走本地编辑器原生通道。** 不要自拼 `p:timing`，也不要整段复制旧样板的 timing。完整做法见 `references/animation.md`。
5. **交付说清差异与局限。** 主动说明「静态版答案默认可见、放映版才按单击出现」；列出核对结论、局限（如近方形地图偏小）、以及被替代的过期文件，不静默覆盖。

## 工作流（最小 8 步）

1. 读 `references/sop.md` 与项目记忆（`.workbuddy/memory/MEMORY.md`、当天日志），确认试卷 Word、参考答案、学情线索是否齐备。
2. 把 `scripts/` 六支脚本复制到新项目 `.workbuddy/`，改顶部四处配置：`BASE` / `IMGDIR`、内容数据模块名、`TOTAL` 页数与 `NO_FIG_FACTS`、各脚本 `OUT` 文件名。详见 `references/sop.md` 第七节。
3. 写内容数据：逐题 dict（缺一不可的字段见 `references/sop.md` 第二节）+ 学情页数据；完整原题由 `extract_full_questions()` 自动提取。
4. 裁剪原卷图表到 `tmp_images/`，命名 `figN.jpg` / `tabN.jpg`；题组共用图要在每道题页重复放。
5. 跑 `build_lecture.py` 生成静态版 → 跑 `check_layout.py`，布局与文本容量告警必须清零。
6. 跑 `editor_anim.py`（已有中间包时只跑 `transplant()`）生成放映版 → 跑 `verify_anim.py`，逐页 `anim_count` 必须全等于 3。
7. 做完 `references/sop.md` 第五节的六项校验再交付；静态版一并留作打印备份。
8. 当天把「用户反馈、版式参数、改了哪几行、新交付名」追加进工作区记忆日志，别只留成品。

## 资源索引

| 路径 | 内容 |
| --- | --- |
| `references/sop.md` | 八节完整操作清单：材料确认、内容结构、版面、动画、校验、故障速查、最小 8 步、可复用资产 |
| `references/layout-spec.md` | 1280×720 版式速查、配色字体、图片规格、文本容量估算规则 |
| `references/animation.md` | 动画唯一可靠通道的六步流程、XML 顺序约束、验收判据 |
| `references/reference-template.md` | 参考范本（电白 2023 试卷讲评 PPT）的三类页面结构与已知不一致处 |
| `scripts/build_lecture.py` | 静态 PPT 主构建脚本（python-pptx），含 `extract_full_questions()` |
| `scripts/check_layout.py` | 布局边界、文本容量、揭示形状 ID 自检 |
| `scripts/editor_anim.py` | 编辑器写原生动画 → 移植 timing → 补 `p:transition` |
| `scripts/verify_anim.py` | 逐页验收 `anim_count` |
| `scripts/content_example.py` | 逐题讲评内容与学情页数据范例（照着填新卷） |
| `scripts/exam_content_example.py` | 试卷原题 BLOCKS 结构化数据范例，`extract_full_questions()` 的输入 |
| `assets/试卷讲评PPT制作_操作清单.docx` | 原始清单 Word 副本，可直接打印 |

`scripts/` 内六支脚本互相引用已配平：`build_lecture.py` 导入 `content_example` / `exam_content_example`，`verify_anim.py` 导入 `editor_anim`。**不要只复制其中一支**，六支需同目录放置。

## 运行环境

- 需要一个装了 `python-pptx`（建议 1.0+）与 `Pillow` 的 Python 解释器。若宿主默认 Python 未安装这两个库，就准备一个专用虚拟环境（例如 `python -m venv .venv` 后 `pip install python-pptx pillow`），后续构建、校验、裁图都用它，不要混用解释器。
- 图像裁剪同样用这个解释器（Pillow）。本机示例路径：`D:/image2editable/venv/Scripts/python.exe`（python-pptx 1.0.2）与 `D:/python.exe`（Pillow）——换成你自己机器上的实际路径即可。
- `editor_anim.py` 的 `load_sdk()` 自动在本机 WorkBuddy 插件缓存中定位 `edsdk.py`，依赖本地编辑器内核可用；找不到时先确认 `workbuddy-pptx` 插件已安装。
- 中文必须逐 run 写 `a:ea typeface=微软雅黑`；只设 `a:latin` 会回退主题宋体。

## 关键约束速查

- 两类版式都要保证「每页最后 4 个形状 = 3 个揭示卡 + 底部条」，否则 `shapes[-4:-1]` 定位失败。
- 讲评节奏固定：题目与知识点常驻 → 单击答案 → 再单击解析 → 第三击易错点；综合题反馈页三击分别给 (1)(2)(3) 问答案。
- 文件被预览面板占用时覆盖会报 `PermissionError`：先 `close_file`，仍锁就换输出名，保留旧文件并标注过期，绝不强行覆盖。
