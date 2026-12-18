# 子 agent 完工汇报模板

子 agent 完工后按以下七项向主 agent 汇报（不要自行 git 提交）。同一格式已内置在 [`dispatch-template.md`](dispatch-template.md) 中。

```text
状态（PASS / FAIL / BLOCKED / NOT_RUN / SUBSTITUTED）：
实际动作：
遇到的问题：
剩余问题：
文档更新（已更新的 _api.h / _map.md）：
改动路径（由主 agent 提交）：
待主 agent 处理（构建源列表增删 / 注册回调 / 更新架构地图 / 编译验证 / 归档已修复 bug 条目，列出标题）：
```

状态口径：

- `PASS`：责任范围内的实现、文档、静态自查已完成；编译验收由主 agent 判断。
- `FAIL`：已尝试但未达到目标。
- `BLOCKED`：被外部条件阻塞（写明阻塞原因）。
- `NOT_RUN`：未执行。
- `SUBSTITUTED`：采用了替代方案，需主 agent 确认。

没有依据不得标 `PASS`，也不得声称编译通过。「遇到的问题」写阻塞、异常、与现有代码 / 文档矛盾之处；他人模块的问题只写在这里，不动手改。
