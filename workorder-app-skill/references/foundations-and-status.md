# 移动端视觉基础与 4 组工单状态架构（375px = 750rpx）

## 1. 视口、栅格与卡片基因
- **基准视口**：`375px`（uni-app 中使用 `750rpx`，`1px = 2rpx`），4 列栅格。
- **页面画布**：统一 `#EDEFF3`（`var(--wo-bg-canvas)`）。
- **卡片容器**：
  - 列表/详情卡片左右外边距 **`16rpx`（`8px`）**，卡片间距 `16rpx`，纯白无描边，圆角 **`24rpx`（`12px`）**。
  - 首页/驾驶舱玻璃白卡：80% 半透明白底 `var(--wo-bg-surface-glass)` + 柔和蓝影 `0 8rpx 8rpx rgba(81, 127, 210, 0.05)`。
  - **HUG 自适应高度铁律**：卡片高度一律随内容撑开（`height: auto`），禁止固定高度造成文案折行裁切。
- **字号层级（对齐集团规范）**：
  - `Display/Hero Numeric`：`80rpx Bold / 96rpx`（`40px`，核心 KPI 大数）
  - `Title/Page`：`34rpx Medium / 48rpx`（`17px`，导航栏标题）
  - `Title/Section`：`32rpx Medium / 48rpx`（`16px`，卡片/模块标题）
  - `Body/Default`：`32rpx Regular / 48rpx`（`16px`，正文与主按钮）
  - `Body/Small`：`26rpx~28rpx`（辅助说明）、`Caption`：`22rpx~24rpx`（标签/时间戳）
- **底部导航**：固定 **4-Tab** 架构，必须适配 `env(safe-area-inset-bottom)`。

## 2. 4 组工单状态架构（严格锁定）

### 主状态（仅 3 个 · Medium 尺寸 · 圆角 6rpx）
| 主状态 | 视觉语义 | 色值（Light / Dark） |
| --- | --- | --- |
| **`待开始`** | 中性灰 | `#5C677A` on `#EFF1F5` |
| **`进行中`** | 品牌蓝 | `#0E5CE3` on `#ECF3FD` / Dark `#69B1FF` |
| **`已完成`** | 品牌青绿 | `#05B091` on `#E6F7F4` / Dark `#7EE2A8` |

> **禁止项**：严禁将「临期预警」「异常驳回」「已取消」混为主状态。

### 3 条独立业务线（Small 尺寸 · 按需与主状态组合）
1. **责任分配**：`未分配` / `已分配` / `待确认`
2. **验收**：`待验收` / `已验收` / `验收不通过`（**不包含“无需验收”**）
3. **反馈 / 申诉**：`待处理` / `处理中` / `已解决` / `已驳回`

## 3. 蓝卡与排名精简规范
- 绩效英雄蓝卡内部仅允许使用 3 个精简扩展 Token：`--wo-bg-on-brand-subtle`（`10% 白`）、`--wo-text-on-brand-muted`（`65% 白`，确保车间强光可读）、`--wo-border-subtle`（`5% 黑`）。
- 排名 Top 1 / 2 / 3 轻底徽章直接复用既有语义色（第 1 名 `warning-soft` + `warning`，第 2 名 `secondary` + `secondary`，第 3 名 `error-soft` + `rank-bronze`）。
