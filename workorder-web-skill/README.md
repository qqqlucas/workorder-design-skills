# workorder-web-skill · 工单平台 PC 端设计规范

Vue 2 + ant-design-vue + vuex 3 + axios 的工单平台 PC 管理端设计规范与模板，含列表、详情侧栏、表单弹窗、布局与接口约定。

## 目录

| 路径 | 内容 |
| --- | --- |
| `SKILL.md` | 入口：场景路由、模板优先级、生成流程 |
| `references/` | 规范正文：布局、表格、表单弹窗、工单详情（v1.1 + 十三模块编排）、接口约定、全局样式 |
| `templates/` | 可直接复制的 Vue 2 模板：布局、列表页、详情侧栏、表单弹窗 |

## 使用方式

- **开发落地**：先读 `SKILL.md`，按场景跳到对应 `references/*.md`；页面从 `templates/*.vue` 起步改造，保留 DOM 结构、CSS Token、按钮顺序与状态词表。
- **AI 协作**：把整个目录放入 skills 目录，或在对话中引用 `SKILL.md`。

## 技术栈

Vue 2.x（Options API）+ ant-design-vue + vuex 3 + axios；后端 Spring Boot + MyBatis-Plus，统一 `Result<T>` 与 `IPage`。

## 更新

```bash
git pull
```

本仓库是规范的唯一来源；规范变更走提交记录，模板同步更新后在此拉取即可。

## 版本

见 `CHANGELOG.md`。
