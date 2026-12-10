# Spring Boot + MyBatis-Plus + axios + Vuex 3 接口契约

## 1. 后端统一响应体（Spring Boot）
```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {}
}
```
- 成功码默认 `200`（按项目 axios 拦截器为准）；非成功码由拦截器或在调用处通过 `this.$message.error(res.msg)` 弹出具体原因（提交失败时不关闭弹窗/抽屉）。

## 2. 分页请求与响应（MyBatis-Plus `IPage<T>`）
- **请求参数**：`current`（当前页，从 1 开始）、`size`（每页条数，默认 `20`，可选 `10/20/50/100`）、`orderByField`、`isAsc` + 业务筛选条件。
- **响应 `data` 结构**：
```json
{
  "current": 1,
  "size": 20,
  "total": 128,
  "records": [
    {
      "id": "PB-2026120801",
      "teamName": "电解运行甲1班",
      "ownerName": "员工A",
      "ownerCode": "emp001",
      "status": "IN_PROGRESS",
      "feeAmount": 12480.00
    }
  ]
}
```
> 严禁在 mock 数据或注释中出现真实姓名，统一使用 `员工A / 员工B / 管理员 / emp001`。

## 3. Vuex 3 模块约定（Vue 2）
- 多页签状态集中在 `store/modules/tabs.js`：`visitedViews`（始终保留不可关闭的 `home`）、`cachedViews`（配合 `<keep-alive>`）、mutations：`ADD_VIEW / DEL_VIEW / DEL_OTHERS / DEL_ALL`。
- 表格分页请求统一放在 `src/api/<domain>.js` 中通过封装后的 `axios` 实例发起，写操作按钮必须绑定组件内 `submitting` 状态防止重复点击提交。
