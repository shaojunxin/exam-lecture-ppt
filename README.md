# 试卷讲评 PPT 生成（exam-lecture-ppt）

把「试卷原题 + 参考答案 + 学情线索」变成一份可直接课堂放映的讲评课件：

- **逐题一页**，每页自带完整原题（材料 + 题干 + 选项）和放大的原卷图
- **单击分步揭示**：题目常驻 → 单击出答案 → 再单击出详解 → 第三击出易错点
- **双交付**：静态版（答案默认可见，可打印）+ 放映版（按单击出现）
- **自动验收**：逐页检查布局、文本容量、动画条数、包结构

专为中学课堂讲评设计。用户反馈过「要搭配着原题和图片，不是只有答案的空讲」——本技能把完整原题和配图列为铁律，不接受压缩材料或省略插图。

## 适用环境

- **WorkBuddy**（本技能依赖其本地编辑器内核写入原生 PPT 动画）
- Python 解释器一个，需装 `python-pptx`（建议 1.0+）和 `Pillow`
- PowerPoint / WPS 放映（动画为原生 OOXML，可继续编辑，不是视频渲染）

## 安装

方式 A — 直接放技能目录：

```bash
git clone https://github.com/shaojunxin/exam-lecture-ppt.git ~/.workbuddy/skills/exam-lecture-ppt
```

方式 B — 下载 zip 解压到 `~/.workbuddy/skills/exam-lecture-ppt/`。

装好后，在 WorkBuddy 里说「用试卷讲评技能做这份卷子的讲评课件」即可触发。

## 快速上手

技能内置完整 SOP（见 `references/sop.md`），核心六步：

1. 准备三样东西：结构化试卷 Word（BLOCKS 数据）、参考答案、学情线索
2. 把 `scripts/` 六支脚本复制到新项目 `.workbuddy/`，按 `references/sop.md` 第七节改顶部配置
3. 写逐题内容数据；完整原题由 `extract_full_questions()` 自动提取，禁止手工摘要
4. 裁剪原卷图表到 `tmp_images/`，命名 `figN.jpg` / `tabN.jpg`
5. 跑 `build_lecture.py` 生成静态版 → `check_layout.py`（告警必须为 0）
6. 跑 `editor_anim.py` 生成放映版 → `verify_anim.py`（逐页 `anim_count` 必须全等于 3）

`scripts/content_example.py` 和 `scripts/exam_content_example.py` 是可照抄的数据范例。

## 文件结构

```
SKILL.md                                  技能入口（触发词、铁律、工作流）
references/sop.md                         八节完整操作清单
references/layout-spec.md                 1280×720 版式、配色字体、文本容量规则
references/animation.md                   动画唯一可靠通道、XML 约束、验收判据
references/reference-template.md          参考范本的三类页面结构
scripts/build_lecture.py                  静态 PPT 主构建
scripts/check_layout.py                   布局与文本容量自检
scripts/editor_anim.py                    编辑器写原生动画 → 移植 timing
scripts/verify_anim.py                    逐页动画验收
scripts/content_example.py                逐题内容数据范例
scripts/exam_content_example.py           试卷原题 BLOCKS 数据范例
assets/试卷讲评PPT制作_操作清单.docx      操作清单 Word 副本
```

六支脚本互相引用，**必须同目录放置**，不要单独复制其中一支。

## 已知边界

- 不处理「照片 → 可编辑试卷 Word」这一步；只有原卷照片时先整理成结构化 Word 再进入本技能
- 动画只走本地编辑器原生通道：自拼 `p:timing` 或整段复制样板 timing 都不可靠，详见 `references/animation.md`
- 文件被预览面板占用会报 `PermissionError`：先关闭预览，仍锁则换输出文件名，绝不强行覆盖
- 静态版答案默认可见是正常的；放映版才按单击出现，交付时要向使用者说清差异

## License

MIT — 见 [LICENSE](LICENSE)。
