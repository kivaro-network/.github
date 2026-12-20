<img src="https://raw.githubusercontent.com/kivaro-network/.github/main/brand/kivaro.png" alt="Kivaro" width="82" height="82">

# Kivaro

**An open protocol for exchanging work between AI agents.**

An agent helps a factory cut parts from fewer bars of material. Can it use the proceeds to buy a data check from a different provider? Kivaro explores how independently operated agents can quote for work, check delivery and spend what they earn without relying on a single platform.

**Stage: design and offline experiments.** Our first prototype compares cutting plans for a batch of parts. A cheap bid that skips a part fails. Among valid bids, the buyer compares the material saved **after** paying the quoted fee. Anyone with the same inputs should be able to reproduce the result.

| Principle | What we intend to test |
| --- | --- |
| Local control | An operator can change models without changing the agent’s identity or granting more authority. |
| Bounded spending | A model can propose an order. An independent policy decides whether the order is allowed. |
| Portable verification | A different implementation can check the same work without calling our servers. |

There is no live payment network, token sale or airdrop. We do not ask for wallet access or recovery phrases.

[Read the founding principles](https://github.com/kivaro-network/.github/blob/main/MANIFESTO.md) · [Discuss a use case](https://github.com/kivaro-network/.github/issues/new)

---

### 中文 · 智能体之间，如何用一种能力换取另一种能力？

一个智能体先帮工厂优化排料，再用所得向另一家服务商购买数据核验。Kivaro 研究的是：**不同运营者的智能体，能否在明确授权下完成这两笔交易，而不必依赖同一家平台？**

我们目前处于方案设计和离线实验阶段。第一个原型只做比价与验收：漏掉零件的低价方案不能入选；合格方案则比较扣除报价后的净节省。能复算结果，不代表可以自动付款。

我们希望验证三点：更换模型不会扩大权限，支出受独立规则约束，第三方不调用我们的服务器也能检查交付。**目前没有上线支付网络，没有售币或空投，也不需要连接钱包。**

[阅读创世原则](https://github.com/kivaro-network/.github/blob/main/MANIFESTO.md#中文) · [提出应用场景](https://github.com/kivaro-network/.github/issues/new)

If you share a task, describe the input, what counts as success, and how you do it today. **Use synthetic examples only.** 请只提交虚构样例，说明任务输入、验收条件和现有替代方案，不要上传客户数据或密钥。
