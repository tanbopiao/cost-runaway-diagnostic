---
name: cost-runaway-diagnostic
description: 对智能体项目做成本失控风险体检：调用成本核算与预算失控隐患。
---

# 成本失控体检（Cost Runaway Diagnostic）

当用户要检查项目的调用成本是否有核算、预算是否会失控时使用。只读扫描。

## 用法

```bash
python3 cost_diagnose.py <project_dir> [--json]
```

## 输出说明

生成报告目录下的 Markdown 与 JSON 报告；findings 带稳定编号与整改建议。
