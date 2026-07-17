# Paper to Obsidian Note

将研究论文转化为可审核的 Obsidian 笔记的 Codex skill。它先深读论文与可用补充材料，呈现核心工作和完整的**渲染式笔记预览**，仅在用户明确确认后才创建 `.md` 文件。

## 特性

- 支持 PDF、DOI、论文链接、预印本或粘贴的正文。
- 先检查本地是否安装 Obsidian Markdown skill；缺失时提供 [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) 安装选项并暂停。
- 先展示问题、方法、贡献、证据与局限，再展示完整笔记预览。
- 对深度学习论文覆盖网络架构、张量形状、核心模块、损失函数、训练/推理流程、数据、实验和消融。
- 方法介绍默认尽可能详尽：按前向执行顺序覆盖每个命名阶段、分支、特征融合、归一化、残差路径、采样、预测头和后处理，并说明其输入输出、形状、公式、动机及与相邻步骤的关系。
- 使用 Obsidian 属性、双链、callouts、LaTeX 与必要时的 Mermaid 图。
- 严格区分论文中的事实与笔记作者的解释，避免补造缺失细节。
- 预览不是代码块中的原始 Markdown；它应在对话中以标题、公式、表格和提示块的渲染效果呈现。

## 安装

将仓库克隆到 Codex skills 目录：

```powershell
git clone https://github.com/w-qilong/paper-to-obsidian-note.git "$env:USERPROFILE\.codex\skills\paper-to-obsidian-note"
```

重启 Codex 或开启一个新任务，使其发现该 skill。

## 使用

在任务中直接提供论文并调用：

```text
Use $paper-to-obsidian-note to turn this PDF into a Chinese Obsidian note.
```

也可以用自然语言，例如：

```text
请将这篇论文整理为 Obsidian 笔记。先让我查看核心概述和渲染后的完整预览；我确认后再生成文件。
```

## 工作流

1. 检查 Obsidian Markdown skill 是否可用。
2. 阅读正文、图表、附录和可用的补充材料。
3. 显示中文核心概述。
4. 生成完整 Obsidian 笔记并以渲染样式预览。
5. 等待明确的“确认生成”。
6. 将通过审核的内容写入用户指定的 Obsidian vault，并检查 YAML、双链、公式、callout 和 Mermaid 语法。

> [!important]
> 此 skill 不会因为仅收到论文或预览请求就保存笔记。写入或覆盖 `.md` 文件必须有用户的明确确认。

## 输出内容

对于包含模型设计的论文，笔记会尽可能基于原文包含：

- 输入、中间表征与输出的符号和张量形状；
- 架构数据流、核心模块及其设计动机；
- 完整训练目标及所有可获得的损失项、权重与监督信号；
- 训练数据、增强、优化器、学习率策略、算力与推理后处理；
- 量化对比、消融实验、局限性与可复现检查清单。

缺失的细节会明确标注为“provided source 中未说明”，而非推测补全。

## 仓库结构

```text
.
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 依赖

- Codex
- [Obsidian Markdown skill](https://github.com/kepano/obsidian-skills)（用于 Obsidian Flavored Markdown）
- 与输入格式相匹配的读取能力，例如 PDF skill
