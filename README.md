# Cost Runaway Diagnostic Package

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
Run a health-check on your **AI agent's cost controls** — locally, read-only.
**No secret values and no file contents ever leave your machine.** The report
contains only names, counts, versions and recommendations, so it is safe to
share back with us for a cost-remediation proposal.


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
git clone https://github.com/tanbopiao/cost-runaway-diagnostic.git && cd cost-runaway-diagnostic

# 3. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**；何时用哪个组件见根目录 `SKILL.md`。
## What it checks

- **Usage tracking** — are model calls metered at all (per-call token
  accounting, usage logs, tracking libraries), or is the bill a monthly
  surprise?
- **Budget & limits** — is there a spend cap or monthly limit configured, and
  is it enforced?
- **Unbounded retry loops** — source files with `while True`-style loops
  calling model APIs with no max-retry count or backoff (the classic way a
  quiet afternoon becomes a five-figure bill)
- **Output caps** — model-calling files that set no `max_tokens` limit
- **Caching** — repeated prompts with no response cache
- **Model choice** — flagship models hardcoded with no cheaper fallback path

## Quick start (2 steps)

Requires Python 3.8+. **No dependencies to install** — standard library only.

1. Unzip and point it at the directory where your agent project lives:

   ```bash
   python cost_diagnose.py /path/to/your/agent/project
   ```

2. Open the report — written to `cost_diag_reports/cost_diagnostic_report.md`
   (and `.json` for machine reading).

## Options

```bash
python cost_diagnose.py <project_dir> \
    --output ./my-reports \      # where reports are written
    --json                       # also print JSON to stdout
python cost_diagnose.py <project_dir> \
    --compare cost_diag_reports/cost_diagnostic_report.json
                                 # diff with a previous run: new/resolved/persisting
```

## Fix verification: finding IDs and before/after comparison

Every finding carries a stable ID (e.g. `COST-NO-TRACKING`,
`COST-UNBOUNDED-RETRY:<file>`, `COST-NO-MAX-TOKENS`) and a rough self-fix
effort estimate in person-hours. After fixing, re-run with `--compare`
against the previous JSON report: the report lists **resolved**, **new**,
**severity changes** and **persisting** findings. Use "high N→0" as the
acceptance criterion instead of a gut feeling.

## Reading the report

Findings are ranked **high → medium → low → info**. Each finding carries a
concrete recommendation. Typical first-run results on an unreviewed
deployment: unbounded retry loops (high), no usage tracking (medium), no
budget cap (medium), no output caps (medium).

## Sharing the report

Send `cost_diagnostic_report.md` (or the `.json` file) back to us — we will
turn it into a phased cost-remediation proposal: cap the runaway paths first,
then add tracking and budgets, then optimize model routing.

## License

MIT — see [LICENSE](LICENSE).

## MCP / Skill 封装

- **MCP**：`pip install mcp && python mcp_server.py`（stdio 传输），暴露只读体检工具；门面依赖 `mcp>=1.0`，诊断内核保持纯标准库。
- **Skill**：仓库根目录带 `SKILL.md`（Agent Skills 格式），可直接挂入支持技能的智能体。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is cost-runaway-diagnostic?**
Cost Runaway Diagnostic Package (cost-runaway-diagnostic) — Run a health-check on your AI agent's cost controls — locally, read-only.. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
