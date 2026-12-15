---
name: repository-deploy-key-checkout
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, runner, github, ssh]
links: [runner-job-checkout-and-scan-attempt]
---

# 单仓部署公钥与采集凭据核验

**Why:** 页面显示公钥之后，私库采集还依赖仓库侧只读授权、目标仓的凭据引用、checkout 容器的挂载和 SSH 主机身份核验。任何一步缺失都会影响新 Job。

**How to apply:** 用本地合成密钥检查公钥可解析且指纹匹配，再用两个实例读回选定仓库的凭据引用并核对其他仓库。检查 checkout 是唯一持有私钥的容器。分别用有密钥、无密钥两种配置核验 Git clone 和冻结提交回执；只有采集结果与 checkout 的 SHA 一致时才确认采集成功。用 SSH 命令替身时单独标注其是否执行真实主机握手。

入口见 [扫描 Job 构造](https://github.com/world-sim-dev/sisyphus/blob/b6cdd63a/backend/internal/integrations/k8s/scan_job.go) 与 [Runner checkout](https://github.com/world-sim-dev/sisyphus/blob/b6cdd63a/runner/sisyphus_runner/scan_job.py)。

2026-12-15 复核轮换时，覆盖第 201 个仓库从分页接口到凭据选择器的路径。数据库已提交引用后，若确认新指纹失败，用独立连接读回引用，检查旧指纹仍生效，再重复提交同一指纹并断言只切换一次。用例及适用版本见 [Sisyphus #143](https://github.com/world-sim-dev/sisyphus/pull/143)。
