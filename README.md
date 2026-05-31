# 线性代数 — AI 大模型开发辅助学习资料

本文件夹用于存放 AI/LLM 开发所需线性代数知识的学习笔记，侧重 PyTorch 实践。

## 使用方式

文件夹内的 `.md` 文件包含 LaTeX 数学公式，在普通文本编辑器中会显示为原始代码。推荐使用 VS Code 打开以获得正确的公式渲染：

### 在 VS Code 中打开

1. 打开 VS Code
2. `文件 → 打开文件夹` → 选择本仓库目录
3. 安装扩展：`Ctrl+Shift+X` → 搜索 **Markdown Preview Enhanced** 或 **Markdown All in One**
4. 打开任意 `.md` 文件，`Ctrl+Shift+V` 打开预览面板即可看到渲染后的数学公式

如果已安装以上扩展，直接 `Ctrl+Shift+V` 即可。

### 备用方案

- [Typora](https://typora.io/) — 所见即所得的 Markdown 编辑器，原生支持 LaTeX
- [Obsidian](https://obsidian.md/) — 笔记应用，内置 LaTeX 支持

## 内容索引

| 文件 | 内容 |
|------|------|
| `广播机制.md` | 广播规则（数学定义 + PyTorch 代码） |

## 讲解风格

所有笔记遵循统一风格：数学定义 → 具体例子 → 规则/步骤 → PyTorch 代码（固定值 + 运行结果） → 总结。
