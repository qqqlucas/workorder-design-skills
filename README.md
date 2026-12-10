# workorder-design-skills · 工单平台设计规范 Skills（私有仓库）

本仓库统一管理工单平台（用工系统）的 AI 设计与前端开发规范 Skills，供研发团队在本地 AI 编程工具（Antigravity、Cursor、Claude Code、Codex 等）中直接调用。

## 包含的 Skills

| Skill 目录 | 适用端 | 技术栈 | 核心覆盖 |
| --- | --- | --- | --- |
| `workorder-web-skill/` | PC 管理端 | Vue 2 + `ant-design-vue` + `vuex 3` + `axios` | 四区布局、列表表格、706px⇄1196px 双态工单详情侧栏、标准表单/弹窗/抽屉、接口契约 |
| `workorder-app-skill/` | 移动端 / H5 | `uni-app` + Vue 3 (`<script setup>`) + Vite | 375px/750rpx 画布、10 大工单卡片、4 组状态体系、班务管理（6 模块 + 四引擎）、双边确认流 |

---

## 开发者快速接入

### 方式一：本地克隆 + 全局注册（推荐，所有项目生效）

1. 将本仓库克隆到本地（需先由仓库管理员添加 Collaborator 权限）：

   ```bash
   git clone https://github.com/qqqlucas/workorder-design-skills.git ~/workorder-design-skills
   ```

2. 在 Antigravity 全局配置 `~/.gemini/config/skills.json` 中注册（若文件不存在则新建）：

   ```json
   {
     "entries": [
       { "path": "~/workorder-design-skills" }
     ]
   }
   ```

3. 后续同步最新规范只需执行：

   ```bash
   cd ~/workorder-design-skills && git pull
   ```

### 方式二：作为项目级 Skill 引入（随业务仓库共享）

将本仓库作为 Git Submodule 或直接复制到业务仓库的 `.agents/skills/` 目录下：

```bash
# 例：在业务仓库根目录执行
mkdir -p .agents/skills
cp -R ~/workorder-design-skills/workorder-web-skill .agents/skills/
cp -R ~/workorder-design-skills/workorder-app-skill .agents/skills/
```

### 方式三：通用 Skills CLI 安装（兼容 Cursor / Claude Code / Codex 等）

```bash
npx skills add https://github.com/qqqlucas/workorder-design-skills.git
```

---

## 日常更新

规范或模板更新后，在本仓库提交并推送；团队成员执行 `git pull` 即可同步最新版本。
