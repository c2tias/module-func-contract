# 面向对象规范（页面对象 / C++ 类 / 类迁移与删除）

适用范围：C++ 类、以 `struct` + 基类首成员实现的静态页面对象、页面 / 类的迁移与删除。分层见 [`../SKILL.md`](../SKILL.md)；契约头与模块地图的通用规则见 [`contract-docs.md`](contract-docs.md)；协作见 [`agent-workflow.md`](agent-workflow.md)。

---

## UI 页面对象形态（静态分配 + C 风格继承，推荐模式）

- **页面类型用 C 风格 struct**，静态分配（不 malloc）；实现内部可以是 C++。
- 基类 `Page` 放在每种页面 struct 的**首位**（C 的继承）。
- 页面实例与数据（选项数组、图标、回调）**全部在装配层**（如 `user/`）。
- 框架层（如 `app/ui/`）只提供：页面类型、`ui_xxx_page_init()`、绘制原语、消息队列、调度函数 `ui_proc()`、刷新策略。
- 页面栈用**链表**（如 `page->last_page`，天然是栈，静态，无堆）。
- 输入**统一成消息队列**：装配层把按键翻成 `ui_msg_t` 投递，`ui_proc()` 消费。
- 刷屏函数由**装配层注入**：如 `ui_attach_flush(hw_display_flush)`。

```c
/* 框架层 —— 只认类型，不认内容 */
typedef struct ListPage { Page base; uint8_t n; Option* opts; uint8_t sel; } ListPage;
void ui_list_page_init(ListPage*, uint8_t n, Option* opts, ui_cb_t cb);
void ui_attach_flush(void (*flush)(void));
void ui_msg_send(ui_msg_t m);
void ui_proc(uint32_t ms);

/* 装配层 —— 页面实例 + 数据 + 菜单 */
static Option menu_opts[] = {{"Music", ICO_MUSIC}, /* … */};
static ListPage menu_page;
static bool menu_cb(PageAddr p, ui_msg_t m) { if (m==UI_MSG_CLICK) ui_page_push(&music_page); return true; }
void user_ui_init(void) { ui_attach_flush(hw_display_flush);
                          ui_list_page_init(&menu_page, 10, menu_opts, menu_cb);
                          ui_set_home(&menu_page); }
```

---

## C++ 类与契约头

**伞形 include**：C++ 类不能拆，类的 public 方法必须连类体可见，所以契约头 `#include` 本模块公开头（声明只有一份，不会漂移）。

- 类及 public 方法属于公开类型声明：契约头只保留声明，不写 `/* class X … */` 块，也不逐方法写文档。
- 改类签名 / 语义，或新增 / 删除 public 方法：同轮改公开头，并同步模块地图的接口补充说明、符号位置与线程模型。
- 类的使用约束（参数 / 返回、调用上下文、生命周期等）写在模块地图；契约头只通过伞形 include 暴露类声明。

---

## 页面 / 类的迁移与删除

- **页面迁移（Phase D）**：装配层用页面类型 + 数据 + 回调重写，删掉旧 `class Page_X`；旧类名不得继续留在契约头、公开头、文档、构建文件或 include 路径里。
- **删掉页面类 / 模块时**：同轮删掉公开头中的类声明与 include、契约头对应入口、模块地图的相关说明。
- 想保留迁移史：移到项目归档文档（如 `archive/legacy_*/README.md`），并在模块地图留**一行**指路，不要留整节。

---

## 改动检查清单

- [ ] 新增 / 删除的类或 public 方法已随公开头、`_api.h` 的 include 链对外可见
- [ ] 类签名 / 语义变化已同步到模块地图（接口补充说明 + 符号位置 + 线程模型）
- [ ] 没有残留的旧页面类名、旧实现头引用、已删章节
- [ ] 相关文档已同步更新（git 提交由主 agent 执行，见 [`agent-workflow.md`](agent-workflow.md)）
