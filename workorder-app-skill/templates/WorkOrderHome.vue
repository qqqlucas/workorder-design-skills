<template>
  <!-- uni-app + Vue 3 希望工单宝首页（对齐 982:7199 & 06a 1:7：无底部 TabBar，模块化叠层蓝白卡 + 班长班务管理 + 日程 + 排名） -->
  <view class="wo-home">
    <!-- 1. 叠层「工单收入 + 我的工单」合体卡（支持含收入 / 无收入紧凑顶图双态 + 3/4 列统计） -->
    <view class="wo-hero-stack">
      <view :class="['wo-income-head', { 'is-compact': !showIncome }]" @tap="$emit('open-income')">
        <view class="wo-row-b">
          <text class="wo-inc-title">工单收入</text>
          <text class="wo-inc-more">明细 ›</text>
        </view>
        <view v-if="showIncome" class="wo-inc-nums">
          <view class="wo-inc-col">
            <text class="wo-inc-val"><text class="wo-yen">¥</text>{{ summary.todayIncome }}</text>
            <text class="wo-inc-lbl">今日收入</text>
          </view>
          <view class="wo-inc-col">
            <text class="wo-inc-val"><text class="wo-yen">¥</text>{{ summary.monthIncome }}</text>
            <text class="wo-inc-lbl">当月收入</text>
          </view>
        </view>
      </view>

      <view class="wo-order-overlap" @tap="$emit('open-tasks')">
        <view class="wo-kpi-3">
          <view class="wo-kpi-c"><text class="wo-kpi-n">{{ summary.todayCount }}</text><text class="wo-kpi-l">今日工单</text></view>
          <view class="wo-kpi-c"><text class="wo-kpi-n">{{ summary.todayDone }}</text><text class="wo-kpi-l">今日完成</text></view>
          <view class="wo-kpi-c"><text class="wo-kpi-n">{{ summary.monthCount }}</text><text class="wo-kpi-l">本月工单</text></view>
          <view v-if="summary.monthDone !== undefined" class="wo-kpi-c"><text class="wo-kpi-n">{{ summary.monthDone }}</text><text class="wo-kpi-l">本月完成</text></view>
        </view>
        <view class="wo-row-b wo-order-foot">
          <text class="wo-foot-tip">还有 {{ summary.pendingCount }} 个工单未完成</text>
          <text class="wo-foot-link">查看详情 ›</text>
        </view>
      </view>
    </view>

    <!-- 2. 班务管理卡（仅班长角色展示） -->
    <view v-if="isLeader" class="wo-card">
      <view class="wo-row-b">
        <text class="wo-sec-title">班务管理</text>
        <view class="wo-new-btn" @tap="$emit('new-order')">新建工单</view>
      </view>
      <!-- 图标采用标准线性 SVG（禁止 Emoji）；小程序端可按需替换为 uni-icons -->
      <view class="wo-shift-top2">
        <view class="wo-shift-big" @tap="$emit('open-preshift')">
          <view class="wo-row-b">
            <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <rect x="5" y="4" width="14" height="17" rx="2" />
              <path d="M9 4V2h6v2M9 12l2 2 4-4" />
            </svg>
            <text class="wo-tag-soft">待确认</text>
          </view>
          <view class="wo-row-b"><text class="wo-sb-txt">班前准备</text><text class="wo-arr">›</text></view>
        </view>
        <view class="wo-shift-big" @tap="$emit('open-handover')">
          <view class="wo-row-b">
            <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M7 8h11l-3-3M17 16H6l3 3" />
            </svg>
            <text class="wo-tag-soft">待交班</text>
          </view>
          <view class="wo-row-b"><text class="wo-sb-txt">交接班</text><text class="wo-arr">›</text></view>
        </view>
      </view>
      <view class="wo-shift-grid4">
        <view class="wo-sg-item" @tap="$emit('open-people')">
          <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="8" r="3" />
            <path d="M3 19c0-3 2.7-5 6-5s6 2 6 5" />
            <circle cx="17" cy="9" r="2.5" />
            <path d="M16.5 14.3c2.3.4 4.5 1.9 4.5 4.7" />
          </svg>
          <text class="wo-sg-t">人员管理</text>
        </view>
        <view class="wo-sg-item" @tap="$emit('open-mid')">
          <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M8 6h12M8 12h12M8 18h12M4 6h.01M4 12h.01M4 18h.01" />
          </svg>
          <text class="wo-sg-t">班中安排</text>
        </view>
        <view class="wo-sg-item" @tap="$emit('open-accept')">
          <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="9" />
            <path d="M8.5 12.5l2.3 2.3 4.7-5.3" />
          </svg>
          <text class="wo-sg-t">结果验收</text>
        </view>
        <view class="wo-sg-item" @tap="$emit('open-anomaly')">
          <svg class="wo-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="9" />
            <path d="M12 8v5M12 16h.01" />
          </svg>
          <text class="wo-sg-t">异常信息</text>
        </view>
      </view>
    </view>

    <!-- 3. 个人与我的日程卡 -->
    <view class="wo-card">
      <view class="wo-row-b">
        <view class="wo-row-g">
          <view class="wo-avatar">A</view>
          <text class="wo-sec-title">{{ user.name }}</text>
        </view>
        <text class="wo-more" @tap="$emit('open-schedule')">我的日程 ›</text>
      </view>
      <view v-for="s in schedules" :key="s.day" class="wo-sched-row">
        <text class="wo-sched-day">{{ s.day }}</text>
        <view class="wo-sched-vsep" />
        <view class="wo-sched-mid">
          <text class="wo-sched-time">{{ s.timeRange }}</text>
          <text class="wo-sched-lbl">{{ s.shiftLabel }}</text>
        </view>
        <text v-if="s.clockTag" class="wo-clock-tag">{{ s.clockTag }}</text>
      </view>
    </view>

    <!-- 4. 我的排名卡 -->
    <view class="wo-card">
      <view class="wo-row-b">
        <text class="wo-sec-title">我的排名</text>
        <text class="wo-more" @tap="$emit('open-ranking')">排行榜 ›</text>
      </view>
      <view class="wo-rank-2">
        <view class="wo-rank-box">
          <text class="wo-rank-lbl">日排名</text>
          <text class="wo-rank-val">{{ rank.day }}<text class="wo-rank-den">/{{ rank.total }}人</text></text>
          <text class="wo-trend-up">↑ 上升{{ rank.dayUp }}名</text>
        </view>
        <view class="wo-rank-box">
          <text class="wo-rank-lbl">月排名</text>
          <text class="wo-rank-val">{{ rank.month }}<text class="wo-rank-den">/{{ rank.total }}人</text></text>
          <text class="wo-trend-up">↑ 上升{{ rank.monthUp }}名</text>
        </view>
      </view>
      <view class="wo-rank-week">
        <text class="wo-rank-lbl">周排名 <text class="wo-wk-num">{{ rank.week }}</text>/{{ rank.total }}人</text>
        <text class="wo-wk-up">↑ 上升{{ rank.weekUp }}名</text>
      </view>
    </view>

    <!-- 右下角悬浮反馈球 -->
    <view class="wo-float-bulb" @tap="$emit('open-feedback')">
      <svg class="wo-ico-bulb" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M9 18h6M10 21h4M12 3a6 6 0 0 0-3.6 10.8c.7.5 1.1 1.3 1.1 2.2h5c0-.9.4-1.7 1.1-2.2A6 6 0 0 0 12 3z" />
      </svg>
    </view>
  </view>
</template>

<script setup>
defineProps({
  isLeader: { type: Boolean, default: true },
  showIncome: { type: Boolean, default: true }, // false 时切换为「新版无收入（紧凑顶图）」状态
  user: { type: Object, default: () => ({ name: '员工A', code: 'emp001' }) },
  summary: {
    type: Object,
    default: () => ({ todayIncome: '150.00', monthIncome: '12,850.00', todayCount: 3, todayDone: 25, monthCount: 38, monthDone: 38, pendingCount: 2 }),
  },
  schedules: {
    type: Array,
    default: () => [
      { day: '08', timeRange: '08:00～20:00', shiftLabel: '今日白班', clockTag: '未打卡' },
      { day: '09', timeRange: '08:00～20:00', shiftLabel: '明日白班', clockTag: '' },
    ],
  },
  rank: { type: Object, default: () => ({ day: 3, month: 3, week: 3, total: 18, dayUp: 2, monthUp: 2, weekUp: 2 }) },
});
defineEmits(['open-income', 'open-tasks', 'new-order', 'open-preshift', 'open-handover', 'open-people', 'open-mid', 'open-accept', 'open-anomaly', 'open-schedule', 'open-ranking', 'open-feedback']);
</script>

<style scoped>
.wo-home { min-height: 100vh; background: var(--wo-bg-canvas); padding: 16rpx 16rpx 120rpx; display: flex; flex-direction: column; gap: 20rpx; }
.wo-row-b { display: flex; justify-content: space-between; align-items: center; }
.wo-row-g { display: flex; align-items: center; gap: 16rpx; }

.wo-hero-stack { border-radius: 24rpx; overflow: hidden; box-shadow: var(--wo-shadow-card); background: #FFFFFF; }
.wo-income-head {
  background: linear-gradient(135deg, #255ED4, #4D7EE6); padding: 28rpx 28rpx 48rpx; color: #FFFFFF;
}
.wo-income-head.is-compact { padding: 24rpx 28rpx 44rpx; }
.wo-inc-title { font-size: 28rpx; color: rgba(255,255,255,0.9); }
.wo-inc-more { font-size: 26rpx; color: rgba(255,255,255,0.85); }
.wo-inc-nums { display: flex; margin-top: 20rpx; gap: 40rpx; }
.wo-inc-col { display: flex; flex-direction: column; gap: 6rpx; }
.wo-inc-val { font-size: 46rpx; font-weight: 700; font-variant-numeric: tabular-nums; }
.wo-yen { font-size: 26rpx; margin-right: 4rpx; }
.wo-inc-lbl { font-size: 24rpx; color: var(--wo-text-on-brand-muted); }

.wo-order-overlap {
  margin-top: -24rpx; background: var(--wo-bg-surface); border-radius: 28rpx 28rpx 24rpx 24rpx;
  padding: 28rpx 24rpx 24rpx;
}
.wo-kpi-3 { display: flex; text-align: center; }
.wo-kpi-c { flex: 1; display: flex; flex-direction: column; gap: 6rpx; }
.wo-kpi-n { font-size: 38rpx; font-weight: 600; color: var(--wo-text-strong); font-variant-numeric: tabular-nums; }
.wo-kpi-l { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-order-foot { margin-top: 24rpx; padding-top: 20rpx; border-top: 1rpx solid var(--wo-border-subtle); font-size: 26rpx; }
.wo-foot-tip { color: var(--wo-text-heading); }
.wo-foot-link { color: var(--wo-text-secondary); }

.wo-card {
  background: var(--wo-bg-surface); border-radius: 24rpx; padding: 26rpx 24rpx;
  box-shadow: var(--wo-shadow-card); display: flex; flex-direction: column; gap: 20rpx;
}
.wo-sec-title { font-size: 32rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-more { font-size: 26rpx; color: var(--wo-text-secondary); }
.wo-new-btn {
  padding: 8rpx 22rpx; border-radius: 999rpx; background: var(--wo-brand-soft); color: var(--wo-brand); font-size: 24rpx; font-weight: 500;
}
.wo-shift-top2 { display: flex; gap: 16rpx; }
.wo-shift-big {
  flex: 1; background: var(--wo-bg-subtle); border: 1rpx solid var(--wo-border-default); border-radius: 16rpx;
  padding: 18rpx; display: flex; flex-direction: column; gap: 16rpx;
}
.wo-tag-soft { font-size: 20rpx; padding: 2rpx 10rpx; border-radius: 6rpx; background: var(--wo-brand-soft); color: var(--wo-brand); }
.wo-sb-txt { font-size: 26rpx; color: var(--wo-text-heading); font-weight: 500; }
.wo-arr { color: var(--wo-text-auxiliary); }
.wo-shift-grid4 {
  display: flex; background: var(--wo-bg-subtle); border-radius: 16rpx; padding: 20rpx 0;
}
.wo-sg-item { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 8rpx; font-size: 24rpx; color: var(--wo-text-heading); }
.wo-ico { width: 38rpx; height: 38rpx; color: var(--wo-text-heading); flex-shrink: 0; }
.wo-ico-bulb { width: 42rpx; height: 42rpx; color: var(--wo-brand); }

.wo-avatar {
  width: 64rpx; height: 64rpx; border-radius: 999rpx; background: var(--wo-brand-soft); color: var(--wo-brand);
  display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 28rpx;
}
.wo-sched-row {
  background: var(--wo-bg-subtle); border-radius: 16rpx; padding: 22rpx 24rpx; display: flex; align-items: center; gap: 20rpx;
}
.wo-sched-day { font-size: 40rpx; font-weight: 600; color: var(--wo-text-strong); width: 56rpx; text-align: center; }
.wo-sched-vsep { width: 2rpx; height: 52rpx; background: var(--wo-border-default); }
.wo-sched-mid { flex: 1; display: flex; flex-direction: column; gap: 6rpx; }
.wo-sched-time { font-size: 32rpx; color: var(--wo-text-heading); font-variant-numeric: tabular-nums; }
.wo-sched-lbl { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-clock-tag { font-size: 22rpx; padding: 6rpx 14rpx; border-radius: 6rpx; background: var(--wo-bg-secondary); color: var(--wo-text-secondary); }

.wo-rank-2 { display: flex; gap: 16rpx; }
.wo-rank-box {
  flex: 1; border: 1rpx solid var(--wo-border-default); border-radius: 16rpx; padding: 20rpx;
  display: flex; flex-direction: column; gap: 10rpx;
}
.wo-rank-lbl { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-rank-val { font-size: 42rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-rank-den { font-size: 24rpx; font-weight: 400; color: var(--wo-text-auxiliary); }
.wo-trend-up {
  align-self: flex-start; font-size: 22rpx; padding: 4rpx 14rpx; border-radius: 999rpx;
  background: var(--wo-success-soft); color: var(--wo-success);
}
.wo-rank-week {
  background: var(--wo-bg-subtle); border-radius: 14rpx; padding: 18rpx 20rpx;
  display: flex; justify-content: space-between; align-items: center;
}
.wo-wk-num { font-size: 34rpx; font-weight: 600; color: var(--wo-text-strong); margin: 0 4rpx; }
.wo-wk-up { font-size: 24rpx; color: var(--wo-success); }

.wo-float-bulb {
  position: fixed; right: 28rpx; bottom: 56rpx; width: 88rpx; height: 88rpx; border-radius: 999rpx;
  background: #FFFFFF; box-shadow: 0 8rpx 24rpx rgba(15,23,42,0.12);
  display: flex; align-items: center; justify-content: center; font-size: 38rpx;
}
</style>
