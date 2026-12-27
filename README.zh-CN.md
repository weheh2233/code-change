# Code Change

**你的 AI 已经知道怎么写代码了，是时候教它什么时候不该写了。**

[English](README.md) · 简体中文 · [查看 Skill 原文](SKILL.md)

你只想给订单详情加一个字段。打开 PR，却发现项目里多了一套退款算法。

**Code Change** 是一个给 AI 编程助手用的轻量级 Skill，适合在已有项目里改需求、修 Bug。动手之前，先让 AI 找到一个关键问题的答案：**这条业务规则，现在归哪段代码管？**

## 安装

```sh
npx skills add weheh2233/code-change
```

也可以在编程助手的技能目录下新建 `code-change/`，放入 [SKILL.md](SKILL.md)。规则全部写在 Markdown 里，没有钩子、脚本或运行时依赖。

下次改需求时，试试这样说：

> 用 code-change 给订单详情接口增加 `netPaid` 字段。给我看改动，说明测了什么，还有哪些行为没验证。

## 一个字段，两套算法

收据页面已经用 `payments.netPaid(order)` 计算实付金额。现在，订单详情也要展示这个数字。

```diff
  return {
    id: order.id,
-   netPaid: order.captured - order.refunded,
+   netPaid: payments.netPaid(order),
  };
```

两行代码今天可能都能通过测试。等到产品说「退款处理中的金额也要扣掉」，你希望改一处就生效，还是等用户发现订单和收据对不上？

## 少写代码，也可能写错

用户服务查不到人时会抛出 `UserNotFound`，项目已有统一异常处理，把它映射成 HTTP 404。接口里再加一个看似稳妥的兜底，连数据库宕机都会被说成「用户不存在」。

```diff
- const user = await users.getById(id).catch(() => null);
- if (!user) return res.sendStatus(404);
+ const user = await users.getById(id);
  return res.json(user);
```

让已有的异常处理区分这两种失败。如果当前层确实能恢复，`catch` 就应该保留。

*以上是代码评审示例，不是模型实测结果。*

## 动手前，先问一句

| 准备新增 | 先问 |
| --- | --- |
| 工具函数 | 项目里谁已经负责这件事？ |
| 又一次参数校验 | 哪一层已经保证了这个条件？ |
| 工厂或策略类 | 现在到底有哪些行为需要切换？ |
| 自动重试 | 如果第一次其实已经成功了呢？ |
| 默认值 | 业务上真能用这个值，还是它刚好能掩盖配置缺失？ |

好的改动，应该让接手的人顺着主流程就能读懂。该补的回归测试、必要的边界检查、说得清原因的报错，多写几行也值得。

[阅读完整规则](SKILL.md) · [MIT 许可证](LICENSE)
