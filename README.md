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
| `矩阵乘法.md` | 矩阵乘法定义、形状匹配规则、与广播的区别 |
| `批量矩阵乘法.md` | bmm 与 matmul 的区别、batch 广播、3D 张量乘法 |
| `转置与维度重排.md` | transpose、permute、view、reshape、contiguous |
| `卷积运算.md` | 离散 2D 卷积（滑动窗口点积）、stride/padding、多通道卷积 |

## 讲解风格

所有笔记遵循统一风格：数学定义 → 具体例子 → 规则/步骤 → PyTorch 代码（固定值 + 运行结果） → 总结。

---

# Linear Algebra — Supplementary Learning Materials for AI/LLM Development

This directory contains study notes on linear algebra concepts needed for AI/LLM development, with a focus on PyTorch practice.

## How to Use

The `.md` files in this directory contain LaTeX math formulas, which will appear as raw code in plain text editors. We recommend using VS Code for proper formula rendering:

### Opening in VS Code

1. Open VS Code
2. `File → Open Folder` → select this repository directory
3. Install extensions: `Ctrl+Shift+X` → search for **Markdown Preview Enhanced** or **Markdown All in One**
4. Open any `.md` file and press `Ctrl+Shift+V` to open the preview panel with rendered math formulas

If the extensions above are already installed, simply press `Ctrl+Shift+V`.

### Alternatives

- [Typora](https://typora.io/) — WYSIWYG Markdown editor with native LaTeX support
- [Obsidian](https://obsidian.md/) — note-taking app with built-in LaTeX support

## Contents

| File | Content |
|------|------|
| `广播机制.md` | Broadcasting rules (math definition + PyTorch code) |
| `矩阵乘法.md` | Matrix multiplication definition, shape matching rules, difference from broadcasting |
| `批量矩阵乘法.md` | bmm vs matmul, batch broadcasting, 3D tensor multiplication |
| `转置与维度重排.md` | transpose, permute, view, reshape, contiguous |
| `卷积运算.md` | Discrete 2D convolution (sliding window dot product), stride/padding, multi-channel convolution |

## Teaching Style

All notes follow a consistent structure: math definition → concrete example → rules/steps → PyTorch code (fixed values + run results) → summary.
