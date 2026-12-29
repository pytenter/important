# 华南理工大学 · V12 风格套瓷科研简历（LaTeX / Overleaf）

本项目是在用户上传的 **《套瓷简历.zip》** 原工程上继续修改完成的，参考 V12 一页式简历排版。
左上角已嵌入用户提供的 **华南理工大学校徽及中英文校名图片**，右上角已嵌入用户提供的 **蓝底证件照**。两张图片均保留原始内容，排版时保持长宽比。

## 快速使用

1. 在 [Overleaf](https://www.overleaf.com/) 选择 **New Project → Upload Project**，上传整个 ZIP。
2. 确认主文件是 `cv-llt.tex`，编译器选择 **XeLaTeX**。
3. 运行 Recompile。已在本地连续编译两次，得到 A4 **单页 PDF**。
4. **投递前必须先填写邮箱，并核对学籍、作者署名、项目起止日期和每条成果归属。**

## 目录说明

```text
cv-llt.tex             简历主文件，编辑姓名、联系方式和所有内容
settings.sty           V12 风格字体、蓝色标题、间距和顶部 Logo/照片排版
assets/
  scut_logo.png        本次上传的学校 Logo（已正确引用）
  portrait.jpg         本次上传的证件照（已正确引用）
  README.txt           图片说明
original_backup/       之前 CurVe 原始代码与素材的备份，不参与编译
README.md              本文件
```

### 更换或调整 Logo / 证件照

将新图片以相同文件名上传覆盖：
- `assets/scut_logo.png`：学校 Logo
- `assets/portrait.jpg`：证件照

如果要改图片尺寸，打开 `settings.sty` 搜索 `\CVVDrawHeader`。
- Logo 当前：`\includegraphics[width=5.60cm,height=1.27cm,keepaspectratio]{assets/scut_logo.png}`
- 证件照当前：`\includegraphics[width=2.63cm,height=3.76cm,keepaspectratio]{assets/portrait.jpg}`

源码已经纠正了上一个压缩包中的**图片引用路径错误**：以前条件判断检查的是 `assets/scut_logo.png`，但实际插图却引用了另一张根目录截图。

## 内容调整

- 将 **TrajKV** 提为首项科研经历：轨迹感知 INT2/INT4 选择器、AIME24 +17.77 pp、混合精度压缩域推理和 84.37% 的 KV-runtime 显存节省。
- 保留 **Qwen3.5/GDN、Ling/KDA** persistent INT8 与可学习旋转的两条研究分支，明确区分已获得的端到端结果和仅在 Clean-FP Oracle 下成立的机制诊断。
- 保留 **SilverGuide**，明确仍处于原型研发阶段。
- 课程表的分数尚未提供，**默认隐藏空白课程成绩表**。以后如要恢复 V12 的 3x2 课程表，将 `\CVShowCoursesfalse` 改成 `\CVShowCoursestrue`，填写 `\CVCourseA` 至 `\CVCourseF` 等信息。
- 删除了简历正文中待确认的“专业排名 10/98”：上传文件里的数字与此前其他记录不一致，在正式成绩单确认前不推荐写上去。
- 实际项目起止年月尚未确认，所以右侧暂用“论文稿件已完成 / 进行中 / 开发中”。你可以在 `cv-llt.tex` 开头修改 `\CVTrajDate`、`\CVResearchDate`、`\CVProjectDate`。

## 正式投递前必核实

- **邮箱**：`\CVEmail` 仍是 `【请填写邮箱】`。
- **姓名 / 手机号 / 学院专业**：沿用了你上传 LaTeX 工程中的资料（潘子逸、15626694213、未来技术学院 / 数据科学与大数据技术），请按个人信息和学籍记录核对。
- **TrajKV 论文署名**：上传稿件作者栏写有 `Ziyi Pan` 且以 `†` 标注为同等贡献作者；简历据此标注为“共同第一作者”，投递前请确认这确实是你的署名。
- **论文状态**：仅写“稿件已完成”，**没有**写 ICASSP 已录用或已发表；请不要在状态未确认前补写。
- **科研经历成果归属**：描述的是相应论文和项目的整体成果。如果个别系统实现或实验由合作者完成，请按你的实际个人贡献调整措辞。
- **比较口径**：TrajKV 的 `84.37%` 仅指 16K/B8 下 **KV-runtime 显存**，不是全模型显存；GDN 的 `40.13%` 是依赖 Clean-FP Oracle 的受控实验，而不是端到端部署收益。

## 构建测试

本地编译指令：

```bash
xelatex -interaction=nonstopmode -halt-on-error cv-llt.tex
xelatex -interaction=nonstopmode -halt-on-error cv-llt.tex
```

`curve` 文档类以及 `ctex` / `fontspec` 等依赖由常见 TeX Live 环境（包括 Overleaf）提供。CJK 字体优先 Noto Sans CJK SC，不存在时退回 Fandol。
