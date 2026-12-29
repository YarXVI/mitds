# MIT + Deep Seeking License (`MITDS-1.0`)

[![License: MITDS-1.0](https://img.shields.io/badge/License-MITDS--1.0-0ea5e9.svg)](https://github.com/YarXVI/mitds)

> **“路漫漫其修远兮，吾将上下而求索。”**  
> *"The road ahead is long and far; I shall seek high and low."*

**MITDS-1.0**（`SPDX-License-Identifier: LicenseRef-MITDS-1.0`）是一份受开放研究与开放权重精神（如 DeepSeek 路线）启发的**源码可得（Source-Available）社区协议**：

- **对合规用户比 MIT 更宽松**：唯一主动义务是**保留署名**（无需在编译产物、应用或小片段中打包全文）；显式授予版权、**专利**、数据库、AI/ML 训练、微调与**蒸馏**权限，并附带专利反诉防御。
- **按行为而非点名排除过河拆桥者**：拒绝向从事第 3 条定义之「不良行为（Adverse Conduct）」的主体授权（攻击开源与本地推理、公开能力撤回转内部专享、不对称研究封锁、不对称 VIP 围墙化）。
- **明确的安全港与 30 天自动恢复**：全面保护开放权重实验室、合理的发布前内测/红队窗口（90 天）与学术评审（180 天）、单客户定制模型、正常商业定价、以及下班使用开源代码的大厂员工；停止全部不良行为并持续 30 天自动恢复面向未来的授权。

> **重要声明**：MITDS 是**独立社区协议**，与任何公司或商标持有人无隶属或背书关系。由于第 3 条基于行为对特定主体设限，它属于 **Source-Available**，**不是 OSI 认证的开源许可证**。本文档不构成法律意见。

---

## 与 MIT / MITNC 的核心对比

| 维度 | 经典 MIT | MITNC-1.0 | **MITDS-1.0** |
|---|---|---|---|
| **合规用户义务** | 保留版权声明 + **全文** | 保留版权声明 + **全文 + 排除条款** | **仅需保留署名**（二进制/小片段免附全文） |
| **专利与 AI 授权** | 未显式授予专利 | 未显式授予专利 | **显式授予专利（含反诉终止）+ 训练/微调/蒸馏** |
| **排除机制** | 无 | 静态点名特定公司 | **纯行为判定**（无点名、无黑名单） |
| **开放权重安全港** | 无 | 无 | **显式保护开放权重路线与正常内测/学术评审** |
| **下游无辜用户保护** | — | 有 | **明确不连坐**（不要求审计终端用户） |
| **改过自新机制** | — | 无 | **停止不良行为 30 天自动恢复（仅面向未来）** |
| **OSI 认证** | 是 | 否（Source-Available） | 否（Source-Available） |

---

## 30 秒接入你的项目

1. 下载模板 [MITDS-1.0.txt](MITDS-1.0.txt) 保存为项目根目录 `LICENSE`，把第 4 行替换为你的年份和署名：
   ```text
   Copyright (c) 2026 <Your Name>
   ```
2. 在清单文件中声明 SPDX 标识：
   - **`package.json`**：
     ```json
     "license": "LicenseRef-MITDS-1.0"
     ```
   - **`pyproject.toml`**：
     ```toml
     license = { text = "LicenseRef-MITDS-1.0" }
     ```
3. 在 `README.md` 添加徽章：
   ```markdown
   [![License: MITDS-1.0](https://img.shields.io/badge/License-MITDS--1.0-0ea5e9.svg)](https://github.com/YarXVI/mitds)
   ```

---

## English Summary

**MIT + Deep Seeking License (`MITDS-1.0`)** grants compliant users **broader rights than MIT** — copyright, patent (with defensive termination), database, commercial use, training, fine-tuning, and distillation — with **attribution as the sole affirmative obligation** (no need to bundle the full license text in compiled binaries, apps, or short excerpts).

It excludes any entity solely based on **Adverse Conduct** (Section 3(a)), never by name:
1. Public open-source attacks (broadly banning/restricting open weights, local AI inference, open research, or TDM of openly licensed works);
2. Capability withdrawal & internal-only retention (without a neutral justification applied equally internally, or open weights);
3. Asymmetric research blockades (blocking lawful public AI/ML/scientific/software research while internal research stays unrestricted);
4. Asymmetric VIP-gating of frontier general-purpose capabilities.

**Safe Harbors** (Section 3(b)) explicitly protect open-weight releases, 90-day pre-release/red-team windows, 180-day academic peer review, single-client bespoke models, transparent commercial pricing/quotas, and narrow safety safeguards (CSAM, NCII, CBRN, unauthorized cyberattacks, binding law). Rights **automatically restore prospectively after 30 consecutive days** free of Adverse Conduct.

See full text in [MITDS-1.0.txt](MITDS-1.0.txt) / [LICENSE](LICENSE) and Q&A in [FAQ.md](FAQ.md).
