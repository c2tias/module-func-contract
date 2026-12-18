---
name: module-func-contract
description: ESP32 / FreeRTOS 固件工程的分层架构（user/app/platform）与主子 agent 协作规范。适用于：新建或迁移工程目录结构、判断模块/函数怎么拆、写或改模块契约头（_api.h）与模块地图（_map.md）、派子 agent 改模块、编译验收与 git 提交、审查跨层 include 与回调注册。
---

# 分层架构与主 / 子 agent 分工（module-func-contract）

本文件只放主规则；细则按文末「读哪个文件」表按需读取。项目特定的约定写在项目自己的文档中，不写进本 skill。

## 术语（本 skill 内含义固定）

| 术语 | 含义 | 谁维护 |
|---|---|---|
| 架构地图 | `ARCHITECTURE_MAP.md`（路径由项目约定）：项目唯一结构化总图，含模块登记表 | 仅主 agent |
| 项目描述 | 设计背景、运行时、功能、接口、构建与验证的叙述文档（如 `PROJECT_DESIGN.md`） | 仅主 agent |
| 契约头 | 模块根目录的 `<module>_api.h`，模块**唯一**对外入口 | 模块负责人 |
| 模块地图 | 模块根目录的 `<module>_map.md`，本模块内部维护资料（文件职责、接口细节、符号位置、依赖、线程模型） | 模块负责人 |

## 规则层级

- **硬约束**：带「硬约束」字样（标题或条款内）；违反视为任务未完成，需返工。
- **默认做法**：写「默认」「优先」；有更合适做法时可偏离，但须在架构地图 / 模块地图 / 完工汇报中说明理由。
- **建议参考**：写「建议」「参考」；不强制，项目已有惯例优先。
- 未标注的条款按默认做法理解。

## 文档预算

目标：文档总量随模块数增长，**不随改动次数增长**。

**硬约束**：

- 不写行号、变更记录、迁移史、“本次改动”类流水（历史看 `git log`）。
- 事实没变就不改文档；纯内部重构、不改外部行为，不改任何文档。
- 同一事实只写一处。契约头里的函数原型是唯一允许的重复（让调用方只读 `_api.h` 就能用），改签名时同轮同步。
- `<module>_bug.md` 只留未修问题；已修复或过期的条目由主 agent 归档到 `archive/bugs/`。

**默认做法**（体量上限，超出须在文档里说明原因）：

| 文档 | 上限 |
|---|---|
| 契约头里每个公开函数的注释 | 约 4 行（原型 + 作用、上下文、约定） |
| 模块地图 `<module>_map.md` | 150 行 |
| 架构地图 | 登记表之外 150 行 |
| 项目描述 | 300 行 |

超限先删冗余，删不动再考虑拆模块。

## 分层架构（user / app / platform + 第三方库层）

```text
user/        设备整合/装配层：入口、页面实例与数据、菜单、电源、启动等
  ↓ 向下调用
app/         业务 + 界面框架：app/ui（页面类型/消息队列/页面栈/状态栏等）与各业务模块
  ↓
platform/    基础设施层（hal 与 lib 同层平级）
  ├── hal/   硬件抽象：总线/外设/存储/驱动适配等（碰硬件的代码）
  └── lib/   基础服务：编解码/算法/工具等（可依赖 hal 和系统库，能否宿主机单测看依赖）
  ↓
第三方库层   上游引入的第三方/厂商组件（managed_components/、third_party/ 等；不按目录名判定）
```

**依赖规则：向下可见，向上不可见**（不是"只能调相邻层"）

| 调用方 | 可以调 | 不可以调 |
|---|---|---|
| `user/` | `app/` + `platform/`（hal、lib）+ 第三方库层 | 无 |
| `app/` | `platform/`（hal、lib）+ 第三方库层 | `user/` |
| `platform/`（hal 与 lib 同层） | 彼此（无循环依赖）+ 第三方库层 + 系统库 / SDK | `app/`、`user/` |
| 第三方库层 | 系统库 / SDK / 自身依赖 | `platform/`、`app/`、`user/` |

- `user` 可直接调底层驱动：装配时可直接用 hal 的引脚、NVS、屏、存储，不必绕道 app。
- `hal` 与 `lib` 同层平级，可通过对方的 `_api.h` 相互调用，但**不得形成循环依赖**（出现环就用类型下沉或回调注入解开）。lib 依赖 hal 或 ESP-IDF 时，须在模块地图写明，不能默认可宿主机单测。
- `hal` 需要上层参与时用注册 / 回调注入：由装配层把上层函数传入，hal 只保存函数指针。
- **回调注册归属（硬约束）**：跨层 / 模块间依赖注入类回调统一由主 agent 在装配层（`user/`，或架构地图登记的角色专属装配入口）初始化阶段注册；子 agent 不得自行接入。
- **第三方库层**：上游引入的外部依赖。可被上层调用，不得反向 include 项目内的层；`components/` 可能是项目自有组件，不能仅凭目录名判为第三方，是否纳入由架构地图登记。要封装第三方库时，封装模块放在 `platform/lib` 或 `platform/hal`。
- **跨模块 include（硬约束）**：任何跨模块 include（同层或跨层，含 `platform/hal` 内部子模块之间）只允许目标模块的 `<module>_api.h`，不得 include 目标模块的其它任何头文件。同一模块内部的实现文件之间可互相 include。只有本模块公开头才能被契约头伞形 include（公开头的定义见 [`contract-docs.md`](references/contract-docs.md)）。

> 为什么分 hal / lib：变化原因不同（换板 vs 换算法 / 换库）；同属 `platform` 层，平级。

## 主 / 子 agent 权限一览（唯一权威表，细则见 agent-workflow）

| 动作 | 主 agent | 子 agent |
|---|---|---|
| 编译 / 构建（`idf.py`、`cmake --build`、`make` 等） | **唯一** | 禁止（可做静态自查） |
| git 写操作（add / commit / push / stash / reset / checkout） | **唯一**（push 需授权） | 禁止；只读 `status` / `diff` 可用 |
| 改架构地图、项目描述 | **唯一** | 禁止；只报告 |
| 注册跨层 / 模块间回调 | **唯一** | 禁止；只提供注册入口并在汇报列明 |
| 构建文件、`sdkconfig*`、分区表、tools、生成物、他人模块 | 可改 | 禁止；只报告 |
| 本模块代码、`_api.h`、`_map.md`、`_bug.md` | 视同模块负责人 | **可写**（仅限自己负责的模块目录） |
| 新增 / 删除本模块内部源文件 | 可做 | 可做；构建源列表由主 agent 改，在汇报「待主 agent 处理」写明 |
| 新增 / 移动 / 删除模块或契约文件 | 可做 | **停止并报告** |

> 为什么只有主 agent 编译：ESP-IDF 同一工程共用 `build/`、`sdkconfig`、`dependencies.lock`，多个 agent 同时构建会互相覆盖或卡在锁上，且耗时长。子 agent 用静态自查代替编译，编译错误由主 agent 回传。

**任务分级**：单模块、不改公开接口、不涉及回调 / 跨层依赖的小改动，主 agent 直接做，不必派子 agent（见 [`agent-workflow.md`](references/agent-workflow.md)「任务分级」）。

## 读哪个文件

| 遇到的情况 | 读这个文件 |
|---|---|
| 判断模块 / 函数能不能拆、怎么拆、层边界有疑问 | [`splitting.md`](references/splitting.md) |
| **写 / 改契约头与模块地图**：契约头模板、include guard、线程模型、回调契约与注册 API、模块文件命名与唯一入口 | [`contract-docs.md`](references/contract-docs.md)（子 agent 也读这个） |
| **主 agent 维护项目级文档**：架构地图、项目描述、文档归档、审计问题记录、边界校验、迁移已有项目 | [`project-docs.md`](references/project-docs.md) |
| 判断任务该不该派子 agent、主 / 子 agent 详细边界、编译验收、Git、多子 agent 顺序 | [`agent-workflow.md`](references/agent-workflow.md) |
| 要派子 agent 干活（需要一段可直接粘贴的派工文本） | [`dispatch-template.md`](references/dispatch-template.md) |
| 子 agent 完工要汇报 | [`subagent-report.md`](references/subagent-report.md) |
| UI 页面对象、C++ 类契约块、页面 / 类迁移与删除 | [`object-oriented.md`](references/object-oriented.md) |
| 写 / 改原理图概论、数据手册等硬件资料 | [`hardware.md`](references/hardware.md) |
