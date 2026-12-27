# [![AI 协会工作门户 · AI Community Project Tracker · 查看试点台账和模板](ross-guide/cover.svg)](https://aiross.wang/apps/ai-portal/)

**[查看试点台账和模板 ↗](https://aiross.wang/apps/ai-portal/)** · [个人主页](https://aiross.wang/projects/ai-association) · [GitHub 版](https://wym671222-cyber.github.io/ai-portal-demo/)

「把培训资料做成知识库」听起来很实用。可等同事问起，怎么证明找答案真的更快、答得也准？我把这件事放进了 AI 协会的示例台账，你可以跟着填一份试点计划，再用成果卡记录哪些问题仍然答错。

[![AI 协会工作门户界面全览](ross-guide/overview.png)](https://aiross.wang/apps/ai-portal/)

左表「需求孵化」一行列出三份交付物，分别是一页纸探索计划、应用原型和成果卡。右表第六章说明一个想法怎样从提出需求走到复盘。

## 给「培训资料知识库」设计一次小测试

1. 在[工作门户](https://aiross.wang/apps/ai-portal/)点「查看探索台账」，搜索「培训资料」，打开「培训资料知识库」。
2. 在「方向详情」里找出业务痛点、人工复核人和验证指标。这个例子要同时比较准确性与耗时。
3. 到「资料中心」打开[一页纸 AI 探索计划](https://aiross.wang/apps/ai-portal/resources/plan.html)，打印或另存模板。挑几道常见问题，写下可用资料、答案依据和复核办法。
4. 让两组人分别用原来的方法和知识库回答同一组问题，记录耗时和答错的题。复盘时用 AI 应用成果卡保留失败样例。

[![AI 协会工作门户 · 给「培训资料知识库」设计一次小测试](ross-guide/detail.png)](https://aiross.wang/apps/ai-portal/)

右侧的「中风险」「优先级高」和「OA 候选待评估」可以同时出现。优先试验、安排复核和决定是否接入业务系统，是三件需要分别判断的事。

> 给每道题留一栏「原文依据」。即使知识库几秒钟就给出了答案，复核人也能回到那一页，判断它有没有漏掉关键条件。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 给兴趣小组分工 | 从「工作总览」的制度执行清单找一项活动，对照章程确定由谁组织、会后留下什么。 |
| 在多个提案里选试点 | 按风险等级、优先级和状态筛选，点开详情，看看谁来复核、缺哪些支持。 |
| 把试验交给下一位同事 | 用成果卡写下适用范围和失败情形，导出 Excel 供讨论，下载 JSON 备份以便换设备导入。 |

### 只筛出一个场景，JSON 备份里为什么有六个？

搜索只改变屏幕上显示的行。默认台账有 6 个场景，JSON 会备份整份台账。分享前请先核对文件内容。

## 使用范围

单位、人物、统计和制度均为方法示例。编辑只保存在当前浏览器，换设备前应先导出备份。公开演示请使用虚构材料。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/ai-portal-demo/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/ai-portal-demo.git
cd ai-portal-demo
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

可检索的任务包括「企业 AI 兴趣协会 章程 活动运行模板」、「AI 试点台账 风险分级 一页纸探索计划 成果卡」。

AI community governance playbook · AI use case register risk assessment Excel export

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）整理的 AI 兴趣协会治理方法与示例台账。

**[打开「AI 协会工作门户」↗](https://aiross.wang/apps/ai-portal/)**　·　[个人主页](https://aiross.wang/projects/ai-association)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
