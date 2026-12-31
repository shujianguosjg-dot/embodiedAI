# Daily embodied-AI paper source bundle（已停止）

原先由 GitHub Actions 每日自动搜集 arXiv / Hugging Face / GitHub 论文证据、并调用模型做全文分析的流程已经停止，不再运行。

## 当前状态

- 定时工作流 `.github/workflows/daily-arxiv-source-bundle.yml` 已删除，不再按 `08:35 Asia/Taipei` 自动运行，也不能再从 Actions 页面手动触发。
- 仓库不再使用 OpenCode / OpenCode Go 做论文分析。
- 历史搜集结果仍保留在 `data/paper-digests/`，包括各日 `YYYY-MM-DD.json` 与 `latest.json`。
- 搜集脚本 `scripts/collect_arxiv_bundle.py` 与依赖 `requirements-arxiv-digest.txt` 仍留在仓库中，仅作历史参考；当前没有任何工作流会调用它们。

## 仓库所有者需要手动处理的事项

本仓库无法代为删除 GitHub Actions secrets。若仓库 Settings → Secrets and variables → Actions 中仍有以下条目，请自行删除：

- `LLM_BASE_URL`
- `LLM_API_KEY`
- `LLM_MODEL`

另外，若仍有外部 ChatGPT 定时任务在读取 `data/paper-digests/latest.json`，需要另行停用；该任务不在本仓库内。
