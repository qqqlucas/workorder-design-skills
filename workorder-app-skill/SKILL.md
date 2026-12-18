---
name: workorder-app-skill
description: 基于工单平台（用工系统）移动端与集团 H5 设计规范生成 uni-app + Vue 3 (<script setup>) 页面与业务组件。适用于工单列表、工单详情、班务管理（班前确认/交接班/人员借调/班中安排/结果验收/异常信息）、绩效排名、工单收入、审批底栏、架构/岗位选人与地址定位页面；严格对齐 375px/750rpx 画布规范（#EDEFF3 底色、8px 边距、12px HUG 卡片、3px Tag、6px 按钮、#0E5CE3 主蓝、#05B091 青绿）、4 组状态架构与 Spring Boot / MyBatis-Plus 联调契约。当用户提到移动端、H5、App、uni-app、Vue 3 移动页、班务管理、班前确认、交接班、人员借调、绩效排名、工作量填报或审批底栏时使用本 Skill。
---

# 工单平台移动端 / H5 设计规范 Skill（workorder-app-skill）

## 技术栈与双交付形态

- **uni-app 生产代码模式**（默认研发交付）：`uni-app` + **Vue 3**（`<script setup>` Composition API）+ Vite；`375px` 设计稿 = `750rpx`（`1px = 2rpx`），适配底部安全区 `env(safe-area-inset-bottom)`；后端契约 Spring Boot + MyBatis-Plus（`uni.request` 封装，统一 `Result<T>` 与分页 `IPage`）。
- **单文件 HTML 原型模式**（高频评审交付）：当用户要求生成/优化独立移动端 `.html` 交互原型时，遵循同套 `375px` 视觉 Token 与交互规范，采用单文件自包含输出（内嵌全部 SVG 图标与图片、照片与头像配置默认占位图、PRD 批注用独立悬浮气泡浮窗）。

---

## 覆盖范围与模板优先级

1. **已覆盖场景优先本 Skill**：画布、卡片、状态标签、班务管理（6 模块 + 四引擎）、双边确认流、审批底栏与选人抽屉必须严格遵循 `references/` 规范。
2. **有模板必从模板起步**：优先复制 `templates/*.vue` 改造，保留 `rpx` 尺寸节奏、CSS Token、4 组状态体系、异常优先交互与安全区适配。
3. **未覆盖组件平滑扩展**：低频表单/弹窗可用 `uni-ui` 或原生 `<view>` / `<popup>` 实现，但圆角、色值、投影必须继承 `references/global-style.css`。

---

## 分段阅读指引（按任务按需加载，禁止一次性通读全文）

| 任务类型 | 先读规范（references/） | 参考模板（templates/） |
| --- | --- | --- |
| 首页 / 我的任务 / 我的收入 / 10大工单卡片 | `references/app-screens-and-cards.md` | `templates/WorkOrderHome.vue` |
| 视觉基础 / 卡片 / 字号 / 4 组工单状态 | `references/foundations-and-status.md` | `templates/WorkOrderDetail.vue` |
| 班务管理（班前确认 / 四引擎 / 交接 / 借调） | `references/shift-management.md` | `templates/PreShiftConfirm.vue`、`templates/BilateralApprovalList.vue` |
| 审批底栏 / 选人 / 加载 / 无权限 / 定位键盘 | `references/mobile-components.md` | `templates/WorkOrderDetail.vue` |
| uni.request / 下拉刷新 / 触底分页 / 防重提 | `references/api-contract.md` | `templates/BilateralApprovalList.vue` |
| 浅色 / 深色 Design Token（含蓝卡 3 Token） | `references/global-style.css` | — |

---

## 文件索引

```text
workorder-app-skill/
├── SKILL.md
├── references/
│   ├── global-style.css             # Mobile Tokens（Light/Dark、750rpx/375px、Elevation/1 柔和蓝影）
│   ├── app-screens-and-cards.md     # 希望工单宝首页（无底栏）、左侧4px色条工单卡、蓝橙双彩收入页与10大行业模型
│   ├── foundations-and-status.md    # 栅格、圆角、字号、HUG 卡片与 4 组状态架构
│   ├── shift-management.md          # 班务 6 模块闭环、班前确认异常优先、四引擎与双边确认流
│   ├── mobile-components.md         # 审批底栏、架构/岗位选人、Loading 分层、无权限页与定位键盘
│   └── api-contract.md              # uni.request + Spring Boot / MyBatis-Plus 联调与分页约定
└── templates/
    ├── WorkOrderHome.vue            # uni-app + Vue 3 希望工单宝首页（叠层蓝白卡 + 班务管理 + 日程 + 排名）
    ├── MySchedule.vue               # uni-app + Vue 3 我的日程（周/月可折叠日历 + 每周柱图 + 确认本日工单）
    ├── PreShiftConfirm.vue          # uni-app + Vue 3 班前确认（异常优先 + 槽号轨道 + 零跳页选人）
    ├── WorkOrderDetail.vue          # uni-app + Vue 3 工单详情（16rpx 边距 HUG 白卡 + 4 组状态）
    └── BilateralApprovalList.vue    # uni-app + Vue 3 双边确认页（交接班 / 人员借调同构模板）
```

---

## 核心生成流程

### 1. 「希望工单宝」首页与「我的任务」列表页
1. 首页**无底部 TabBar**，顶部采用标准手机状态栏（时间/信号/WiFi/电量），模块化卡片流：叠层「工单收入蓝卡（含收入 / 无收入紧凑顶图双态）+ 我的工单白卡（3/4 列统计）」→ 班务管理 6 宫格（班长角色）/ **作业管控复合卡（设备/技术管理角色，不与 MES 重叠且无空占位）**→ 个人与「我的日程」（周切周、月切月）→「我的排名」/「我的绩效」，右下角挂白色圆形蓝色灯泡浮球；**独立业务功能页不强套首页壳**。
2. 「我的任务」列表页采用：顶栏右侧固定**日期选择器**（删冗余系统推送标签）+ 组合搜索框（分类下拉 + 搜索）与右侧 `任务量：N` + 四态 Tab（`全部/待开始/进行中/已完成`；子状态收敛：`待开始`→`待确认/超期`、`进行中`不设子状态条且不显验收态/验收不通过打回为`进行中`+红色`返修`、`已完成`→`验收合格/待验收`）+ **左侧边缘 4px（8rpx）状态色竖条工单卡**，左上角仅三主态、右上角不重复主状态且统一对齐放次级状态；**单卡禁堆过多标签、不加多余「查看详情」按钮**，巡检结果用 KPI 卡片展示。
3. **移动端原生交互与子页跳转**：筛选下拉与日期选择采用移动端原生浮层/日期组件（**严禁 PC 化及多重弹窗叠加**）；工单详情、明细查看、批量编辑、看板等内容较多的页面**一律走子页跳转**（不塞底部弹窗）；详情顶部多字段基础信息可用手风琴展开，「执行信息」采用 **「平铺 + 44px 手风琴」组合**。
4. 「我的收入」采用顶部左蓝（计件工资总额）+ 右暖橙（工单工资 `#FCBC4F`）双彩卡 + 周期下拉 + 过程考核/组织绩效单行卡 + 4 列考核明细表。
5. 状态标签严格遵循 **4 组状态架构**：主状态仅 3 个（`待开始 / 进行中 / 已完成`），叠加 3 条独立 Small 业务线（`责任分配 / 验收[无"无需验收"] / 反馈申诉`）。

### 2. 班务管理页面（班前确认 / 交接班 / 人员借调）
1. **班前确认**：顶部放「待处理摘要卡」（在岗/调入/缺口 + 可点击红胶囊 + 仅看异常），选人与合并排班在底部半屏抽屉内零跳页完成；电解槽号用「可视化覆盖轨道 + 自动避让 + 顶部新增预填空闲槽」；有未处理项时吸底按钮点击自动定位问题项。
2. **交接班 & 人员借调**：复用同一套**双边确认协议**（发起 → 待对方确认[驳回/确定] → 历史记录留痕）。

---

## 全局输出硬约束（验收必查）

1. **化用名边界铁律**：从零新建、规范模板与通用演示 Demo 严禁出现真实或拟真个人姓名，统一使用 `员工A`、`员工B`、`班长A`、`管理员`、`emp001`；**改造用户已提供的 HTML / Figma / PRD 时，默认保留原输入中的姓名**，除非用户明确要求脱敏。
2. **禁止写入 Skill 目录**：所有业务代码必须生成到用户 uni-app 工作区。
3. **圆角与色值严锁**：`Tag 6rpx (3px)`、`Button/Input 12rpx (6px)`、`Card 24rpx (12px)`；主蓝 `#0E5CE3`、完成青绿 `#05B091`、错误红 `#D9363E`；品牌蓝卡内只允许使用 3 个精简扩展 Token（`on-brand-subtle` / `on-brand-muted` / `border-subtle`），禁止私造近色。
4. **HUG 自适应高度**：除导航栏（`88rpx`）与多行文本域外，所有业务卡片禁止写死固定 `height`，避免内容换行裁切。
5. **数字与空值**：全端统一 `PingFang SC` 无衬线字体，**严禁改用 `monospace` 等宽代码字体**；仅对工单号、时间、手机号、数值开启 `font-variant-numeric: tabular-nums`，空值显示 `—`，严禁留白或输出 `null`/`NaN`。
6. **全程不用 Emoji**：界面文案、导航、卡片标题、角色入口、按钮、提示、空态、代码注释及示例数据中全程禁止使用任何 Emoji 表情符号；所有图标统一使用标准线性 SVG 或图标库。
7. **严格忠实于输入 HTML / PRD（禁增多余信息）**：当用户提供 HTML 原型、PRD 文档或接口字段使用本 Skill 生成/改造页面时，**必须严格按照对方提供的信息落地，严禁自行新增未提及的业务字段、状态标签、按钮、操作入口、说明文案、占位数据或装饰模块**。
8. **视觉克制与原型交付规范**：卡片间距统一 `8px`（`16rpx`）且圆角统一；删除业务区多余描述说明文案（统一移入独立悬浮气泡批注，不侵入业务 DOM）；面向一线员工文案去“监管味”；分组/定级由容器表达、不逐项染色、禁滥用大面积刺眼黄底；PC 与 App 拆开独立交付；清除 `【待确认枚举】` 等草稿元文案；每状态筛选项至少保留 1 条样例；独立 HTML 原型内嵌全部图标与图片且配照片与头像默认占位图。

---

## Design Token 集成（uni-app + Vue 3）

1. 将 `references/global-style.css` 复制到 `src/styles/wo-app-tokens.css`，在 `src/App.vue` 的 `<style>` 中全局 `@import './styles/wo-app-tokens.css';`。
2. 浅色模式默认生效；深色模式在页面根 `<view :class="{ 'theme-dark': isDark }">` 切换即可。
