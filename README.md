# 通用 Word 格式设计 · word-format-design

为报告、讲义、方案、会议材料、问卷、记录表、练习册等 Word 文档设计和调整版式。保留已有正文，重点处理字体、标题层级、编号、图表、公式、填写区域、页眉页脚和分页。

## 能做什么

- 根据文档用途、附件模板和明确要求确定纸张、页边距、分栏与样式。
- 用语义样式、原生表格、编号、字段和可编辑公式保持文档可编辑。
- 按实际填写动作安排横线、方格、短字段和绘图区。
- 检查最终保存版本的内容、有效字体与全部页面的渲染结果。

默认参数是设计起点；用户要求与指定模板优先。技能不自动扩写正文，不预设考试结构，也不默认添加封面或配套版本。

## 安装与使用

将本仓库完整保存为 `word-format-design` 文件夹，放入当前工具配置的技能目录；保留 `SKILL.md`、`references/` 和 `agents/` 的相对位置。使用支持加载此类 Skill 的智能体，并提供待处理文档、模板及具体格式要求。

示例提示：

> 使用 $word-format-design，保留附件正文内容，统一标题、表格、图注和页码，修正分页，并检查最终字体。

> 使用 $word-format-design，为实验记录表设计可打印版式，预留手写记录和绘图区。

> 使用 $word-format-design，参考附件模板排一份培训讲义，包含公式和两栏内容，保持公式可编辑。

> 使用 $word-format-design，先讨论会议材料的格式方案，暂时不要生成文件。

## 文件说明

| 文件 | 内容 |
|---|---|
| [SKILL.md](SKILL.md) | 技能入口、工作流程与交付要求 |
| [agents/openai.yaml](agents/openai.yaml) | 展示名称、简介与默认提示 |
| [references/layout-and-numbering.md](references/layout-and-numbering.md) | 页面、样式、编号与分页 |
| [references/media-and-formulas.md](references/media-and-formulas.md) | 图像、原生表格与公式 |
| [references/writing-areas.md](references/writing-areas.md) | 留白、横线、方格与填写容量 |
| [references/verification.md](references/verification.md) | 保存后的字体、结构与逐页核验 |

## 运行条件

本仓库提供工作指引与参考资料。生成或修改 DOCX 需要运行环境具备相应文档工具；若环境提供 documents 文档技能，按技能指引使用其作者工具与渲染流程。最终字体与页面核验还需要可用字体及可靠的渲染或预览能力。

环境能力不足时，应说明受影响的对象和未完成的核验，不将未核验结果标为全部通过。

