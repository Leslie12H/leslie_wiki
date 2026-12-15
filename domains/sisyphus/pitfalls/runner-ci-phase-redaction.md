---
name: runner-ci-phase-redaction
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, runner, pytest, redaction]
links: [sisyphus]
---

# Runner 异常摘要的脱敏顺序

**Why**：2026-12-15 本机复现，环境里的短会话标记与 ANSI 颜色序列中的数字相同。先替换环境值会破坏控制序列，造成横跨颜色标记的凭据字段名无法识别，结构化 Cookie 里的值可能进入 pytest 阶段摘要。

**How**：排查时同时控制合成环境值、颜色序列和结构化字段。通过 Runner 的 pytest 报告钩子读取最终 CI JSON，核对安全诊断仍保留，并验证每个合成凭据值都已消失。实现入口为 `runner/sisyphus_runner/ci_phase_evidence.py`，回归入口为 `runner/tests/test_ci_phase_evidence.py` 中的 `test_structured_credentials_do_not_leave_cookie_values_after_delimiters`。
