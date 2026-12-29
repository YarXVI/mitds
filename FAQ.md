# MITDS-1.0 常见问题（FAQ）

### 1. 可以商用吗？可以闭源商用吗？
**可以。** 只要你不从事第 3(a) 条定义的「不良行为（Adverse Conduct）」，你可以免费使用、修改、分发、闭源集成、售卖，也可以用于训练、微调和蒸馏模型。唯一义务是保留署名。

### 2. 这算不算非商业（Non-Commercial）协议？
**不是。** MITDS-1.0 允许一切合规商业用途。它反对的是“吃开源却过河拆桥”的不对称封锁行为，而不是商业公司。

### 3. 为什么说它对普通用户“比 MIT 更宽松”？
- 经典 MIT 要求在所有副本及重要部分中附带**完整许可文本**；MITDS-1.0 第 2 条明确**不要求**在编译后的二进制文件、应用程序或短代码片段中打包全文，只需在合理位置（源码头 / README / 关于页面）保留署名即可。
- 同时，MITDS-1.0 显式授予了**专利权**以及 **AI/ML 训练、微调和蒸馏权**。

### 4. 开放权重实验室（例如 DeepSeek、Qwen 等）会被误伤吗？
**不会。** 第 3(b) 条专门设有安全港：发布无限制开放权重（或等价公平公开访问）、最长 90 天的发布前内测/红队窗口、最长 180 天的学术同行评审、单客户定制私有模型、以及公开透明的商业定价/限流，均明确**不构成**不良行为。

### 5. 如果某大厂是 Excluded Party，该公司的工程师下班用个人电脑写开源项目会受影响吗？
**不会。** 第 3(c) 条写明 `solely while acting on its behalf`（仅在代表该组织行事期间）。个人在非职务活动中完全享有合规授权。

### 6. 云厂商（如托管某 Excluded Party 模型的平台）的其他产品或客户会被牵连吗？
**不会。** 第三方云托管/分销中介**仅在**为 Excluded Party 托管、微调、评测、运营或输送数据的范围内受限，绝不波及其无关产品、开源团队或其他客户。

### 7. 上游如果违约了，已经拿到代码的无辜下游用户会连坐吗？
**不会。** 第 3(d) 条明确规定终止效力**不影响合规下游接收方的权利**；第 3(h) 条也不要求公开分发者审计终端用户。

### 8. 被排除的主体以后改正了怎么办？
第 3(f) 条设有 **30 天自动恢复机制**：停止全部不良行为并持续 30 天后，面向未来的授权**自动恢复**（无需通知、审批或登记）。但恢复仅面向未来，不溯及既往洗白违约期间的行为。

### 9. 它是 OSI 认证的开源许可证吗？
**不是。** 因为第 3 条基于行为对部分主体设限，按 OSI 定义第 5 条属于 **Source-Available（源码可得）社区协议**。

---

## English Quick FAQ

- **Is commercial use allowed?** Yes, including closed-source products and commercial services, as long as you do not engage in Section 3(a) Adverse Conduct.
- **Is it looser than MIT?** Yes for compliant users: attribution only (no need to bundle full license text in binaries/apps/excerpts), plus explicit patent grant (with defensive termination) and explicit training/distillation rights.
- **Are open-weight labs safe?** Yes — Section 3(b) provides explicit safe harbors for open-weight releases, 90-day pre-release/red-team windows, 180-day academic peer review, single-client bespoke models, normal pricing/quotas, and narrow harm safeguards.
- **Are downstream compliant users affected if an upstream party breaches?** No (Section 3(d) & 3(h)).
- **Does a reformed entity regain rights?** Yes — prospectively after 30 consecutive days free of Adverse Conduct (Section 3(f)).
- **Is it affiliated with DeepSeek?** No. `MITDS` stands for *MIT + Deep Seeking* (inspired by open-research ethos and *Li Sao*'s 上下求索). It is an independent community license.
