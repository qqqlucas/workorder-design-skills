# uni-app (Vue 3) + Spring Boot / MyBatis-Plus 联调契约

## 1. `uni.request` 统一封装约定
- 返回结构与 PC 端严格同源：`Result<T> { code, msg, data }`；分页同源：`IPage<T> { current, size, total, records }`。
- 写操作（排班提交、交接班确认、借调发起、审批通过/驳回）必须绑定 `ref(false)` 的 `submitting` 状态，提交中按钮置 `loading` 且拦截重复点击；失败通过 `uni.showToast({ title: res.msg, icon: 'none' })` 明确提示失败原因。

## 2. 移动端列表下拉刷新与触底分页
- 使用 uni-app 页面生命周期 `onPullDownRefresh`（重置 `current = 1` 覆盖 `records`）与 `onReachBottom`（`records.length < total` 时递增 `current` 追加数据）。
- 底部明确展示三态提示：`加载中...` / `上拉加载更多` / `没有更多了`；列表为空时按「初次无数据」与「筛选无结果」分别展示兜底空态。

## 3. 示例数据化用名铁律
- 所有 mock 数据、注释、截图和模板中禁止出现真实姓名，统一使用：
  - 人员：`员工A (emp001)`、`员工B (emp002)`、`班长A`、`管理员`
  - 班组：`电解运行甲1班`、`焙烧2甲班`、`线杆1甲班`
