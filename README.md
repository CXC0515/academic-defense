# Academic Defense | 学术答辩

一个面向学术答辩的 Codex Skill，帮助研究者从论文原文出发，准备幻灯片、双语讲稿、演讲者备注和现场问答。适用于开题、中期、预答辩和毕业答辩。

[查看 11 条核心原则与 7 个专题](skills/academic-defense/SKILL.md)

## 安装

在有仓库访问权限的设备上，下载或克隆仓库，将 [academic-defense](skills/academic-defense/) 文件夹完整复制到 Codex 的个人技能目录。默认安装后应能找到 `~/.codex/skills/academic-defense/SKILL.md`。已有同名技能时，先比较版本并备份本地修改。

在 macOS 或 Linux 上，进入仓库根目录后可执行以下命令。目标目录已存在时会跳过复制。

```sh
root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$root"
if [ ! -e "$root/academic-defense" ]; then
  cp -R skills/academic-defense "$root/"
fi
```

## 使用示例

在 Codex 中提供本次研究的论文、幻灯片或批注路径，说明答辩阶段、语言和时限。按需要选择任务。

- `$academic-defense 请站在导师角度审阅这份开题报告，指出研究问题和验证方案之间的缺口，先不改文件。`
- `$academic-defense 根据论文和最新批注修改 PPT 与双语讲稿。请保留专业术语，对齐备注，并检查每页的证据和转场。`
- `$academic-defense 请围绕我的研究贡献模拟英文答辩。一次问一题，根据我的回答继续追问。`

## 内容与范围

- 从研究目的和方法选择出发，组织论证、呈现结果，区分个人贡献和已有工作。
- 逐句核对中英概念，根据本人试读记录调整讲稿，准备答辩钩子、追问与手机速查材料。
- 依据最新批注复审，区分已核实的结果、合理解释和未验证事项。

仓库只包含技能说明、配套指南和界面元数据。具体文件编辑与渲染能力取决于使用环境。指南中的例子仅供说明。无需将论文、原始数据或个人批注提交到此仓库。
