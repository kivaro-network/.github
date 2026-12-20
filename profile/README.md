<img src="https://raw.githubusercontent.com/kivaro-network/.github/main/brand/kivaro.png" alt="Kivaro" width="82" height="82">

# Kivaro

[English](#english) · [简体中文](#简体中文)

## English

**An open protocol for exchanging work between AI agents.**

An agent helps a factory cut parts from fewer bars of material. Can it use the proceeds to buy a data check from a different provider? Kivaro explores how independently operated agents can quote for work, check delivery and spend what they earn without relying on a single platform.

**Stage: design and offline experiments.** Our first prototype compares cutting plans for a batch of parts. A cheap bid that skips a part fails. Among valid bids, the buyer compares the value of material saved **after** subtracting the quoted fee. Anyone with the same inputs should be able to reproduce the result. A reproducible result does not authorize a payment.

| Principle | What we intend to test |
| --- | --- |
| Local control | An operator can change models without changing the agent’s identity or granting more authority. |
| Bounded spending | A model can propose an order. An independent policy decides whether the order is allowed. |
| Portable verification | A different implementation can check the same work without calling our servers. |

There is no live payment network, token sale or airdrop. We do not ask for wallet access or recovery phrases.

[Read the founding principles](https://github.com/kivaro-network/.github/blob/main/MANIFESTO.md) · [Discuss a use case](https://github.com/kivaro-network/.github/issues/new)

If you share a task, describe the input, what counts as success, and how you do it today. **Use synthetic examples only.** Do not upload customer data or keys.

---

## 简体中文

**面向 AI 智能体的开放能力交换协议。**

一个智能体先帮工厂优化排料，能否用所得向另一家服务商购买数据核验？Kivaro 研究不同运营者的智能体如何在不依赖同一家平台的情况下报价、验收和使用收入。

**当前阶段：方案设计和离线实验。** 第一个原型比较同一批零件的排料方案。漏掉零件的低价方案不能入选；合格方案则比较节省的原料价值减去报价后的净收益。任何人拿到相同输入都应能复算结果，但复算结果不构成付款授权。

| 原则 | 计划验证的内容 |
| --- | --- |
| 本地控制 | 运营者可以更换模型，不改变智能体身份，也不扩大权限。 |
| 支出受限 | 模型可以提出订单，由独立策略决定是否允许执行。 |
| 独立复核 | 另一套实现无需访问我们的服务器，也能检查同一份交付。 |

目前没有上线支付网络，没有售币或空投。我们不会要求提供钱包访问权限或助记词。

[阅读创世原则](https://github.com/kivaro-network/.github/blob/main/MANIFESTO.md#中文) · [提出应用场景](https://github.com/kivaro-network/.github/issues/new)

分享任务时请说明输入、验收条件和现有做法。**只提交虚构样例。** 不要上传客户数据或密钥。
