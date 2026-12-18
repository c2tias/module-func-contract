# module-func-contract

面向 ESP32 / FreeRTOS 固件工程的分层架构（`user/` / `app/` / `platform/`）与主 / 子 agent 协作规范，以 [Agent Skill](https://agentskills.io) 的形式组织。

适用场景：

- 新建或迁移工程目录结构
- 判断模块 / 函数如何拆分
- 编写或修改模块契约头（`<module>_api.h`）与模块地图（`<module>_map.md`）
- 主 agent 派子 agent 修改模块、编译验收与 Git 提交
- 审查跨层 include 与回调注册

## 目录结构

```text
.
├── SKILL.md                      # 主规则入口（skill 触发文件）
└── references/
    ├── agent-workflow.md         # 主 / 子 agent 协作边界、编译、Git、多子 agent 顺序
    ├── contract-docs.md          # 契约头与模块地图的模板和写法
    ├── dispatch-template.md      # 派工文本模板（可直接粘贴给子 agent）
    ├── hardware.md               # 硬件原理 / 数据手册等资料规范
    ├── object-oriented.md        # UI 页面对象、C++ 类契约、页面 / 类迁移与删除
    ├── project-docs.md           # 架构地图、项目描述、归档、边界校验、迁移
    ├── splitting.md              # 模块划分与层边界判断
    └── subagent-report.md        # 子 agent 完工汇报模板
```

`SKILL.md` 只放主规则；细则按其中「读哪个文件」表按需读取。项目特定的约定写在项目自己的文档中，不写进本 skill。

## 安装

克隆到所用 agent 的 skills 目录即可，目录名保持 `module-func-contract`。

```bash
git clone https://github.com/c2tias/module-func-contract.git
```

- **OpenCode**：放到 `~/.config/opencode/skills/module-func-contract/`
- **Claude Code**：放到 `~/.claude/skills/module-func-contract/`
- 其他支持 Agent Skills 的工具：放到其约定的 skills 目录

也可以直接复制本目录到上述位置（Windows 下 `~` 为 `C:\Users\<用户名>`）。

## 使用

安装后，agent 会根据 `SKILL.md` 的 `description` 自动加载；也可以直接在对话中要求：

```text
按 module-func-contract 规范，帮我……
```
