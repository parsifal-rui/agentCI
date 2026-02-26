---
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
env:
  OPENAI_API_KEY: ${{ secrets.DRUN_MAAS_KEY }}
  OPENAI_BASE_URL: https://chat.d.run/v1
safe-outputs:
  create-issue:
    title-prefix: "[日报] "
    labels: [report, daily]
engine: codex
---

# daily-repo-status

根据近期仓库动态生成一份简洁的日报，并以 GitHub Issue 形式创建。

## 需要包含的内容

- 近期 Issue、PR、讨论与代码变更摘要
- 进度与目标提醒、亮点
- 项目状态与建议
- 维护者可执行的下一步