---
name: workorder-web-skill
description: 基于工单平台（用工系统）PC 管理端与集团 Web 设计规范生成 Vue 2 + ant-design-vue + vuex 3 + axios 后台页面与业务组件。适用于工单列表、班次排班台账、706px⇄1196px 双态工单详情侧栏、集团标准表单页、审批页、Modal 弹窗、Drawer 抽屉及 Spring Boot / MyBatis-Plus 接口联调。当用户提到 PC 管理端、Web 后台、工单列表、排班表格、工单详情侧栏、ant-design-vue、vuex 3、查询表格、批量操作、弹窗或抽屉规范时使用本 Skill。
---

# 工单平台 PC 管理端设计规范 Skill（workorder-web-skill）

## 技术栈锁定

- **前端框架**：Vue 2.x（Options API）+ `ant-design-vue` + `vuex 3` + `axios`
- **构建工具**：webpack（vue-cli） / Vite 兼容
- **后端契约**：Spring Boot + MyBatis-Plus（Maven）— 统一响应 `Result<T>` 与分页 `IPage`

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
| 表单页 / Modal 弹窗 / Drawer 抽屉 / 按钮 | `references/form-modal-drawer.md` | `templates/StandardFormModal.vue` |
| axios / vuex 3 / MyBatis-Plus 联调 | `references/api-contract.md` | `templates/StandardListPage.vue` |
| CSS Token 与 ant-design-vue 主题覆盖 | `references/global-style.css` | — |

---

## 文件索引

```text
workorder-web-skill/
├── SKILL.md
├── references/
│   ├── global-style.css           # Web Semantic Tokens + ant-design-vue 样式覆写
│   ├── layout.md                  # 集团四区布局（48顶栏/208侧栏/40页签/16px单白卡）
│   ├── table.md                   # Web 表格 01~10 规范（含悬停展示、4种边界态与外部同步只读台账）
│   ├── form-modal-drawer.md       # 表单、Modal、Drawer、按钮与全局 Message 规范
│   ├── detail-drawer-v1.1.md      # PC 工单详情 706px⇄1196px 双态侧栏与13块协议
│   ├── detail-page-assembly.md    # 详情页十三模块落地编排（含双层对象条/多段计时/巡检校验修旧复合组件）
│   └── api-contract.md            # Spring Boot / MyBatis-Plus / axios / vuex 3 约定
└── templates/
    ├── BasicLayout.vue            # 集团四区布局 + Vuex 3 多页签壳
    ├── StandardListPage.vue       # 标准列表查询页（完整落地表格 01~09）
    ├── WorkOrderDetailDrawer.vue  # 十三模块详情（706⇄1196 · 右辅栏273 · 页脚）
    └── StandardFormModal.vue      # 标准弹窗/抽屉表单（防重提 + 禁点蒙层）
```

---

## 核心生成流程

### 1. 标准列表页（CRUD）
1. 承接集团四区布局：`#F2F3F5` 灰底 + 距四周 `16px` 的**单张通体白卡**；筛选条件组与表格区在同一张白卡内，以 `1px solid rgba(0,0,0,0.09)` 分隔。
2. 筛选区：`≤1600px` 3 列、`≥1600px` 4 列，`>2` 行默认收起；末列距按钮 `24px`；按钮顺序固定 **`[重置] [查询(主按钮最右)]`**，禁止调换。
3. 表格区：表头 `44px`（`#F7F8FA`），数据行默认 `48px`（支持 `40 / 48 / 64px` 密度）；行 Hover 必须使用不透明实色 `#F1F5FD`（主色 6% 叠白等效值，禁 `rgba` 防固定列透底），选中 `#F7F8FA`；操作列 `≤3` 平铺、`>3` 收至 `⋮`；单表格不写卡片标题。
4. 分页区：右对齐，未满一屏固定右下角距底 `24px`，超出一屏流式跟随距表格 `16px`；滚动条 `#C1C1C1`。
5. 外部主系统同步类只读台账（见 `references/table.md` 第 10 节）：同步来源说明收口进白卡内筛选区左缘/工具条，双状态列（流程状态 + 业务结论/验收结果）统一走四语义词表，日期区间默认「当月 1 日 ~ 今日」。

### 2. PC 工单详情（706px ⇄ 1196px 唯一容器）
1. 严禁新开整页路由或叠加双层抽屉；点击列表行原地滑出右侧 `706px` 只读侧栏（不遮顶栏/侧栏/页签栏）。
2. 窄态 `706px` 纯只读且**无蒙层**（零输入框/零底栏/切行零拦截）；点「展开编辑 / 展开全览」`600ms` 展开至 `1196px` 双栏（左主栏弹性 + 右辅栏 `273px` + 页脚：只读工具位 `56px` / 可编辑提交 `64px`），并自动开启内容区局部 `#000000 45%` 蒙层（不遮顶栏/侧栏/页签；可编辑态禁点蒙层关闭）；终态（已完成/已取消）或只读平台展开仍锁只读；空右栏自动通栏展开。
3. 页面编排按 `references/detail-page-assembly.md` 的十三模块组装：左主栏「基本信息与作用对象 → 执行过程（时间轴 / 过程度量 / 证据照片 三 Tab）→ 判定结论与评价结算 → 处理动态」，右辅栏「执行人 / 计价 · 工时 / 关联工单」，窄态右栏自动折落主栏。
4. 分节用「留白 + `1px rgba(0,0,0,.06)` 顶线」，**不要每个模块套一张白卡**；只读平台宽态页脚只放只读工具位（关闭 / 打印），不伪造提交动作。
5. 工业维保复合组件按 `references/detail-page-assembly.md` 7.1 节落地：巡检用主从联动明细（区域导航 + 设备明细 + 通过率进度条）、修旧利废/综合用阶段对比照片墙 + 灯箱、校验用技术参数宫格 + Tab 检验表；主设备与备件走 `m03` 双层对象条，`m08` 多段计时收口副行/Tooltip 不撑破 `273px`。

### 3. 表单、弹窗与抽屉
1. **Modal**：默认 `460px`（`≤1000px`），最大高 `≤90%` 视口；**Drawer**：最小 `370px`、默认 `460px`（`≤1200px`）。
2. 黑色蒙层统一 `#000000 45%`；顶栏 `56px`、固定底栏 `56px`、左右边距 `24px`；**含填写项必须 `:maskClosable="false"`**。
3. 按钮文案全局统一 **「取消 / 确定」**，由右至左按优先级排列；提交必切 `:loading="submitting"`，成功自动关闭并顶部 `60px` 弹 Message（3s 关闭）+ 刷新列表，失败不关闭并提示具体原因。

---

## 全局输出硬约束（验收必查）

1. **化用名铁律**：禁止在任何代码、注释、示例数据中出现真实或拟真个人姓名；统一使用 `员工A`、`员工B`、`管理员`、`emp001`、`A/B/管`。
2. **禁止写入 Skill 目录**：所有业务代码生成到用户项目目录。
3. **状态四语义唯一词表**：进行中（蓝）/ 已完成（绿 `#05B091`）/ 待执行·已取消·休极跳过（灰，**取消/跳过用灰不用红**）/ 异常·已驳回·超时预警（红 `#D9363E`）。
4. **数值与空值**：金额/工时/占比右对齐 + `tabular-nums`，单位写表头括号内；表格单元格及详情头部/结论等固定骨架字段空值统一渲染 `—`（严禁留白或输出 `null`/`NaN`），详情动态可选 KV 属性（`m02 / m06 / m09`）空值直接省略不占位。
5. **多页签规范**：`首页` 悬停无关闭 `×`，其余页签悬停出 `×`，右侧固定 `刷新页面 / 关闭其它 / 关闭全部` 下拉菜单。
6. **全程不用 Emoji**：界面文案、导航菜单、按钮、提示条、空态、标题、代码注释及示例数据中全程禁止使用任何 Emoji 表情符号；所有图标统一使用标准线性 SVG 或组件库图标。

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
