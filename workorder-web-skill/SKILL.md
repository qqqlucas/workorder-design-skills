---
name: workorder-web-skill
description: 基于工单平台（用工系统）PC 管理端与集团 Web 设计规范生成 Vue 2 + ant-design-vue + vuex 3 + axios 后台页面与业务组件。适用于工单列表、班次排班台账、706px⇄1196px 双态工单详情侧栏、集团标准表单页、审批页、Modal 弹窗、Drawer 抽屉及 Spring Boot / MyBatis-Plus 接口联调。当用户提到 PC 管理端、Web 后台、工单列表、排班表格、工单详情侧栏、ant-design-vue、vuex 3、查询表格、批量操作、弹窗或抽屉规范时使用本 Skill。
---

# 工单平台 PC 管理端设计规范 Skill（workorder-web-skill）

## 技术栈与双交付形态

- **Vue 生产代码模式**（默认研发交付）：Vue 2.x（Options API）+ `ant-design-vue` + `vuex 3` + `axios`，后端契约 Spring Boot + MyBatis-Plus（`Result<T>` / `IPage`），兼容 webpack（vue-cli）/ Vite。
- **单文件 HTML 原型模式**（高频评审交付）：当用户要求生成/优化独立 `.html` 交互原型时，遵循同套视觉 Token 与交互规范，采用单文件自包含输出（内嵌全部 SVG 图标与图片、自绘日期与下拉控件、照片与头像默认占位图、PRD 批注用右下角独立悬浮气泡浮窗）。

---

## 覆盖范围与模板优先级

1. **已覆盖场景优先本 Skill**：布局、表格、筛选、按钮、表单、弹窗、抽屉、PC 工单详情侧栏必须严格遵循 `references/` 规范。
2. **有模板必从模板起步**：优先复制 `templates/*.vue` 改造，保留 DOM 结构、CSS Token、`[重置] [查询]` 按钮顺序、状态词表与防重提逻辑。
3. **未覆盖低频组件**：回退 `ant-design-vue` 原生组件，但色值、圆角、边距、投影必须继承 `references/global-style.css`，禁止硬编码游离色。

---

## 分段阅读指引（按任务按需加载，禁止一次性通读全文）

| 任务类型 | 先读规范（references/） | 参考模板（templates/） |
| --- | --- | --- |
| 四区布局 / 顶栏 / 侧栏 / 多页签 | `references/layout.md` | `templates/BasicLayout.vue` |
| 查询筛选 / 列表表格 / 悬停 / 批量 / 分页 | `references/table.md` | `templates/StandardListPage.vue` |
| PC 工单详情（706⇄1196 双态侧栏） | `references/detail-drawer-v1.1.md` + `references/detail-page-assembly.md` | `templates/WorkOrderDetailDrawer.vue` |
| 表单页 / Modal 弹窗 / Drawer 抽屉 / 按钮 | `references/form-modal-drawer.md` | `templates/StandardFormModal.vue`、`templates/StandardFormDrawer.vue` |
| 字体数字 / Z-Index / 日期控件 / 灯箱 / 权限异常 | `references/foundations-and-components.md` | `references/global-style.css` |
| axios / vuex 3 / MyBatis-Plus 联调 | `references/api-contract.md` | `templates/StandardListPage.vue` |
| CSS Token 与 ant-design-vue 主题覆盖 | `references/global-style.css` | — |

---

## 文件索引

```text
workorder-web-skill/
├── SKILL.md
├── references/
│   ├── global-style.css                 # Web Semantic Tokens（含字体/数字栈/Z-Index/动效/图表色板）
│   ├── foundations-and-components.md    # 字体数字、Z-Index、日期控件、二次确认、灯箱/上传、选人、导入打印与异常页
│   ├── layout.md                        # 集团四区布局（48顶栏/208侧栏/40页签/16px单白卡）
│   ├── table.md                         # Web 表格 01~09 规范（含详情激活行、悬停展示、4种边界态与只读台账）
│   ├── form-modal-drawer.md             # 表单、Modal、Drawer、按钮与全局 Message 规范
│   ├── detail-drawer-v1.1.md            # PC 工单详情 706px⇄1196px 双态侧栏（宽态局部蒙层 + 钻取回退）
│   ├── detail-page-assembly.md          # 详情页十三模块落地编排（含双层对象条/多段计时/巡检校验修旧复合组件）
│   └── api-contract.md                  # Spring Boot / MyBatis-Plus / axios / vuex 3 约定
└── templates/
    ├── BasicLayout.vue                  # 集团四区布局 + Vuex 3 多页签壳
    ├── StandardListPage.vue             # 标准列表查询页（完整落地表格 01~09）
    ├── WorkOrderDetailDrawer.vue        # 十三模块详情（706 无蒙层 ⇄ 1196 局部蒙层 · 钻取栈 · 脏数据拦截）
    ├── StandardFormModal.vue            # 标准弹窗表单（防重提 + 禁点蒙层）
    └── StandardFormDrawer.vue           # 标准抽屉表单（460px · 45%蒙层 · 防重提 · 校验滚顶）
```

---

## 核心生成流程

### 1. 标准列表页（CRUD）
1. 承接集团四区布局：`#F2F3F5` 灰底 + 距四周 `16px` 的**单张通体白卡**；筛选条件组与表格区在同一张白卡内，以 `1px solid rgba(0,0,0,0.09)` 分隔。
2. 筛选区：`≤1600px` 3 列、`≥1600px` 4 列，`>2` 行默认收起；末列距按钮 `24px`；按钮顺序固定 **`[重置] [查询(主按钮最右)]`**，禁止调换。
3. 表格区：表头 `44px`（`#F7F8FA`），数据行默认 `48px`（支持 `40 / 48 / 64px` 密度）；行 Hover 必须使用不透明实色 `#F1F5FD`（主色 6% 叠白等效值，禁 `rgba` 防固定列透底），选中 `#F7F8FA`；操作列 `≤3` 平铺、`>3` 收至 `⋮`；单表格不写卡片标题。
4. 分页区：右对齐，未满一屏固定右下角距底 `24px`，超出一屏流式跟随距表格 `16px`；滚动条 `#C1C1C1`。
5. 外部主系统同步类只读台账（见 `references/table.md` 第 09 节）：同步来源说明收口进白卡内筛选区左缘/工具条，双状态列（流程状态 + 业务结论/验收结果）统一走四语义词表，日期区间默认「当月 1 日 ~ 今日」。

### 2. PC 工单详情（706px ⇄ 1196px 唯一容器 / 纯只读单态 706px）
1. 默认新建/重构一律采用右侧侧栏，严禁新开整页路由或叠加双层抽屉（**存量老系统例外**：仅在对存量系统做增量对齐且原系统为多页签双栏详情时，允许沿用原多页签容器）；点击列表行原地滑出右侧 `706px` 只读侧栏（不遮顶栏/侧栏/页签栏）。
2. **纯只读 / 外部推送不可编辑工单采用单态 `706px`**：取消「展开全览 / 收起预览」按钮、窄态摘要条、宽态蒙层与底部页脚栏，保留切行零拦截；模块顺序固定为「基本信息与作用对象 → 执行过程 → 结果（有验收环节才展示）→ 执行人」。
3. **可编辑工单采用 `706px ⇄ 1196px` 双态**：窄态 `706px` 纯只读且**无蒙层**（零输入框/零底栏/切行零拦截）；点「展开编辑」`600ms` 展开至 `1196px` 双栏（左主栏弹性 + 右辅栏 `273px` + `64px` 吸底提交栏），并自动开启内容区局部 `#000000 45%` 蒙层（不遮顶栏/侧栏/页签；可编辑态禁点蒙层关闭）；终态（已完成/已取消）展开仍锁只读；空右栏自动通栏展开。
4. **模块编排与信息归位（严禁平铺大 KV）**：按 `references/detail-page-assembly.md` 十三模块拆解下沉，**严禁将工单详情所有字段直接平铺成一张 KV 网格**——时间类字段必须下沉至 `m05 动态时间轴`，设备/路线/区域类下沉至 `m03 作用对象`，执行标准下沉至 `m04 任务要求`，且原输入字段不得遗漏；执行过程按工单类型动态拆 Tab（**≤5 个**），费用按业务阶段归位（预算归基本信息、实际总费用/备件金额归备件汇总清单），验收人归「结果」不混入执行人，同业务域执行人卡同构；**业务不适用模块整块隐藏，业务适用但暂无数据保留 `—` 占位**，同一内容严禁跨模块重复；严禁把自身单号包装成「关联工单」。
5. 分节用「留白 + `1px rgba(0,0,0,.06)` 顶线」，**不要每个模块套一张白卡**；工业维保复合组件按 `references/detail-page-assembly.md` 7.1 节落地。

### 3. 表单、弹窗与抽屉
1. **容器分工与尺寸**：常规台账默认 **「新增用居中 Modal，编辑用右侧 Drawer」**（字段多/配置复杂的模块新增与编辑可统一走右侧 Drawer `380~460px`）；**Modal** 默认 `460px`（`≤1000px`），最大高 `≤90%` 视口；**Drawer** 最小 `370px`、默认 `460px`（`≤1200px`）；班组任务确认双栏选人弹窗按已选人数自适应宽（`≤4` 人 `795px` 单列，`>4` 人 `985px` 双列）。
2. 黑色蒙层统一 `#000000 45%`；顶栏 `56px`、固定底栏 `56px`、左右边距 `24px`；**含填写项必须 `:maskClosable="false"`**。
3. 按钮文案全局统一 **「取消 / 确定」**，由右至左按优先级排列；提交必切 `:loading="submitting"`，成功自动关闭并顶部 `60px` 弹 Message（3s 关闭）+ 刷新列表，失败不关闭并提示具体原因。

---

## 全局输出硬约束（验收必查）

1. **化用名边界铁律**：从零新建、规范模板与通用演示 Demo 严禁出现真实或拟真个人姓名，统一使用 `员工A`、`员工B`、`管理员`、`emp001`、`A/B/管`；**改造用户已提供的 HTML / Figma / PRD 时，默认保留原输入中的姓名**，除非用户明确要求脱敏。
2. **禁止写入 Skill 目录**：所有业务代码生成到用户项目目录。
3. **状态四语义唯一词表（与 App 端口径映射）**：进行中（蓝）/ 已完成（绿 `#05B091`）/ 待执行·待开始·已取消·休极跳过（灰，**取消/跳过用灰不用红**）/ 异常·已驳回·超时预警（红 `#D9363E`）。跨端对齐时：PC「待执行/待分配」↔ App 主态「待开始」，PC「进行中」↔ App 主态「进行中」，PC「已完成/已验收」↔ App 主态「已完成」，PC「异常/驳回」↔ App 卡片最右侧次级红标（如 `返修 / 超期`）。
4. **数值、字体与空值**：全站统一 `PingFang SC` 无衬线字体，**严禁对工单号/时间/手机号/数值改用 `monospace` 等宽代码字体**；仅对工单号、时间、手机号、数值开启 `.wo-tabular`（`font-variant-numeric: tabular-nums`），金额/工时/占比右对齐、单位写表头括号内；表格单元格及业务适用但当前暂无值的详情字段统一保留结构并渲染 `—`（严禁留白或输出 `null`/`NaN`），业务不适用的模块则整块隐藏。
5. **多页签与工区切换规范**：`首页` 悬停无关闭 `×`，其余页签悬停出 `×`，右侧固定 `刷新页面 / 关闭其它 / 关闭全部` 下拉菜单；多工区切换优先放顶部切换，不在左侧重复叠加工区树；关联紧密的同类配置页可合并。
6. **全程不用 Emoji**：界面文案、导航菜单、按钮、提示条、空态、标题、代码注释及示例数据中全程禁止使用任何 Emoji 表情符号；所有图标统一使用标准线性 SVG 或组件库图标。
7. **禁止原生日期与丑陋原生下拉**：严禁使用 `<input type="date">` / `<input type="datetime-local">` / `<input type="month">`，统一使用 `<a-date-picker>` / `<a-range-picker>`（独立 HTML 原型须自绘统一样式面板与自定义筛选下拉框/箭头）。
8. **严格忠实于输入 HTML / PRD（禁增多余信息）**：当用户提供 HTML 原型、PRD 文档或接口字段使用本 Skill 生成/改造页面时，**必须严格按照对方提供的信息落地，严禁自行新增未提及的业务字段、表格列、筛选项、状态标签、按钮、操作入口、说明文案、假流程节点或装饰模块**；未提供的信息一律不补造。
9. **原型交付、批注分离与 UI 防线**：PC 与 App 端拆开独立交付；业务区零解释性描述文案，PRD 状态映射/口径批注统一收口为右下角独立悬浮气泡浮窗；面向一线员工的文案与 AI 反馈去“监管味”；清除 `【待确认枚举】` 等草稿元文案；每状态筛选项至少保留 1 条样例；独立 HTML 原型内嵌全部图标与图片且配默认占位图；主按钮 Hover 保持白字高对比度、禁重复步进器、Tooltip 不得被容器裁切、删除必配二次确认且置于「取消」左侧。

---

## Design Token 集成（Vue 2 + ant-design-vue）

1. 复制 `references/global-style.css` 到 `src/styles/wo-web-tokens.css` 并在 `src/main.js` 引入。
2. 在 webpack (`vue.config.js`) 中配置 Less `modifyVars` 对齐 `ant-design-vue` 主题色：
   ```js
   // vue.config.js
   module.exports = {
     css: {
       loaderOptions: {
         less: {
           modifyVars: {
             'primary-color': '#0E5CE3',
             'link-color': '#0E5CE3',
             'success-color': '#05B091',
             'error-color': '#D9363E',
             'border-radius-base': '4px',
           },
           javascriptEnabled: true,
         },
       },
     },
   };
   ```
