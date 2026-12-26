[![AI 协会工作门户 · AI Community Project Tracker](ross-guide/cover.svg)](https://wym671222-cyber.github.io/ai-portal-demo/)

# AI 协会工作门户 · AI Community Project Tracker

**[在线体验 ↗](https://wym671222-cyber.github.io/ai-portal-demo/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

团队收集了一批 AI 点子，接下来要决定谁来试、怎么验证、什么时候复盘。工作门户把治理清单、项目台账和空白模板放在一起，便于组织者从一个具体痛点写出试点计划，再记录实际效果和限制。

[![AI 协会工作门户界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/ai-portal-demo/)

在「工作总览」对照两张表。左侧的制度执行清单列出每件事要做什么、交付什么，右侧的章程结构说明它属于哪一类规则。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 筹建 AI 兴趣小组 | 从工作总览和运行建议中选取适合团队的角色分工、活动节奏和成果审核办法。 |
| 筛选值得试点的场景 | 按申报单位、风险等级、优先级和状态缩小范围，展开单项查看痛点、支持需求与验证方法。 |
| 交接试点材料 | 打印一页纸计划和成果卡，导出 Excel 供讨论，或下载 JSON 备份后再导入。 |

## 使用示例

1. 点「查看探索台账」，在搜索框输入“培训资料”。默认样本会筛出「培训资料知识库」。
2. 阅读「方向详情」，从“课程经验难以复用”这个痛点找到人工复核人，再查看用于比较准确性与耗时的验证指标。
3. 在「资料中心」打开一页纸探索计划，把输入资料、预期输出、复核方法和退出条件分别写清楚。
4. 返回「探索台账」，用「导出Excel」保存工作表，或用「JSON备份」保留完整台账。

![AI 协会工作门户操作示例](ross-guide/detail.png)

筛选后列表只显示 1 个场景，右边保留风险、优先级和验证指标。此时下载的 JSON 仍包含默认台账的全部 6 个场景。

## 使用范围

单位、人物、统计和制度均为方法示例。编辑只保存在当前浏览器，换设备前应先导出备份。公开演示请使用虚构材料。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/ai-portal-demo/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/ai-portal-demo"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

找试点模板时直接读取 resources/plan.html，复盘时读取 resources/result.html。分析台账时优先使用用户已导出的 JSON，读取 scenes 数组并核对记录总数。界面搜索只影响当前视图，不能拿筛选结果数代替备份总数。

- [index.html](./index.html)　门户导航、治理清单与交互台账入口
- [resources/plan.html](./resources/plan.html)　一页纸 AI 探索计划，包含权限、人工复核、效果衡量和退出条件
- [resources/result.html](./resources/result.html)　AI 应用成果卡，包含证据、失败情况和可复用范围
- [resources/governance.html](./resources/governance.html)　学习交流组织的运行建议与职责示例

可检索的任务包括 「企业 AI 兴趣协会 章程 活动运行模板」、「AI 试点台账 风险分级 一页纸探索计划 成果卡」。

AI community governance playbook · AI use case register risk assessment Excel export

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）整理的 AI 兴趣协会治理方法与示例台账。
