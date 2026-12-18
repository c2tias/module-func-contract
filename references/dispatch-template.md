# 派工模板（主 agent 复制后填空，整段发给子 agent）

子 agent 不会自动读到本 skill，所以规则要随派工文本带上。填好尖括号部分，其余原样保留。

```text
任务：<一句话目标>
你的模块目录（只能写这里）：<如 app/audio/>
先读：<module>_api.h、<module>_map.md；写契约头 / 模块地图时读 <skill 路径>/references/contract-docs.md
本次范围：<要做什么；明确不要碰什么>
接口前置：<被调用模块已完成的 _api.h 变更；没有则写「无」>

硬规则（违反即返工）：
1. 只写你的模块目录。CMakeLists.txt、sdkconfig*、tools、user/、其他模块、架构地图、项目描述一律不碰；发现问题只在汇报里写。
2. 不编译：不运行 idf.py / cmake --build / make，不得声称编译通过。可用 grep 和只读命令自查 include 与符号是否一致。
3. 不执行 git add / commit / push / stash / reset / checkout；只读 git status / diff 可用。
4. 跨模块只 include 对方的 <module>_api.h，不 include 对方其它任何头文件。
5. 不把跨层 / 模块间回调接入初始化或业务代码；只提供注册入口、ops 类型与文档，并在汇报「待主 agent 处理」逐条列出。
6. 新增 / 删除本模块内部源文件可以直接做，但构建源列表由主 agent 改，请在「待主 agent 处理」写清；需要新增 / 移动 / 删除模块或契约文件时，停止并报告。
7. 完工前同步 _api.h / _map.md 中因本次改动而变的事实（原型 / 语义 / 调用上下文 / 文件职责 / 符号位置 / 依赖 / 线程模型 / 内部约束）；事实没变就不动，不写改动记录。契约头每个函数注释约 4 行，模块地图默认不超过 150 行。
8. 若有 todolist 工具：开工前重建，最后一项是「更新文档并完成汇报」。

完工按此格式汇报：
状态（PASS / FAIL / BLOCKED / NOT_RUN / SUBSTITUTED）：
实际动作：
遇到的问题：
剩余问题：
文档更新（已更新的 _api.h / _map.md）：
改动路径（由主 agent 提交）：
待主 agent 处理（构建源列表增删 / 注册回调 / 更新架构地图 / 编译验证 / 归档已修复 bug 条目，列出标题）：
```
