# 硬件设计层（`hardware/`）

`hardware/` 保存项目硬件的**唯一现行资料**；不参与任何构建角色，不属于 `user/app/platform`，也不要求 `<module>_api.h` / `<module>_map.md` 契约对。分层架构见 [`../SKILL.md`](../SKILL.md)。

```text
hardware/
  schematics/              # 原理图源文件
    datasheets/            # IC 数据手册（一器件一份；SOURCES.md 记来源/型号/版本）
  SCHEMATIC_OVERVIEW.md    # 原理图概论
```

**路径固定（硬约束）**：原理图放 `hardware/schematics/`，IC 数据手册放 `hardware/schematics/datasheets/`，原理图概论为 `hardware/SCHEMATIC_OVERVIEW.md`。

## 原理图概论（`SCHEMATIC_OVERVIEW.md`）的内容与写法

1. 开头写项目作用（只说一次）；不写“一句话总结”或模块简介。
2. 电源路径：输入、转换、保持/开关、充电与保护等路径。
3. 外围器件：器件及作用、接口；**GPIO 使用只在「主 MCU 与外围器件连接」一节写**，其它章节不重复引脚号。
4. 主 MCU 与外围器件的连接关系：引脚、总线、片选、上拉、strapping 等。
5. 有意设计：有意省略 / 共享 / 隔离 / 特殊处理及原因。

## 规则

- **硬约束**：硬件事实以原理图与概论为准；固件中的引脚 / 配置必须与它一致，变更时同步修改概论与代码配置。
- IC 数据手册只作参考，不在概论里复制其参数；概论引用器件名与型号即可。
- **维护权（硬约束）**：硬件设计层由主 agent（或项目指定的硬件负责人）维护；子 agent 只读，发现冲突向主 agent 报告。
- 架构地图的目录树与项目描述应标出 / 链接 `hardware/`，不复制原理图内容。
