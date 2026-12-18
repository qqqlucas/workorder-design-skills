<template>
  <!-- uni-app + Vue 3 我的日程（严格对齐 1002:3245 & 1002:3055） -->
  <view class="wo-sched-page">
    <scroll-view scroll-y class="wo-sched-scroll">
      <!-- 1. 周/月可折叠日历卡 -->
      <view class="wo-card">
        <view class="wo-row-b">
          <view class="wo-row-g">
            <text class="wo-ym-arr" @tap="shiftPeriod(-1)">‹</text>
            <text class="wo-ym-txt">{{ periodTitle }}</text>
            <text class="wo-ym-arr" @tap="shiftPeriod(1)">›</text>
          </view>
          <text class="wo-month-done">已完成{{ monthDoneTotal }}单</text>
        </view>

        <view class="wo-week-head">
          <text v-for="w in ['日','一','二','三','四','五','六']" :key="w" class="wo-wh">{{ w }}</text>
        </view>

        <view class="wo-day-grid">
          <view
            v-for="d in visibleDays"
            :key="d.key"
            :class="['wo-day-cell', { 'is-muted': d.muted }]"
            @tap="selectedDay = d.day"
          >
            <view :class="['wo-shift-dot', `dot-${d.shiftType}`]" />
            <view :class="['wo-day-num', { 'is-selected': selectedDay === d.day && !d.muted }]">{{ d.label }}</view>
            <text class="wo-day-sub">{{ d.rest ? '休' : `${d.count}单` }}</text>
          </view>
        </view>

        <!-- 展开月视图时展示：每周工单分布 5 柱渐深蓝柱图 -->
        <view v-if="monthExpanded" class="wo-week-chart">
          <text class="wo-chart-title">每周工单分布</text>
          <view class="wo-bars">
            <view v-for="(b, i) in weeklyDist" :key="b.label" class="wo-bar-col">
              <view class="wo-bar-wrap">
                <view class="wo-bar" :style="{ height: b.pct + '%', background: barColors[i] }" />
              </view>
              <text class="wo-bar-lbl">{{ b.label }}</text>
            </view>
          </view>
        </view>

        <view class="wo-fold-row" @tap="monthExpanded = !monthExpanded">
          <text class="wo-fold-arr">{{ monthExpanded ? '⌃' : '⌄' }}</text>
        </view>
      </view>

      <!-- 2. 当日班次与工单数卡 -->
      <view class="wo-card">
        <view class="wo-row-g">
          <view :class="['wo-shift-icon', `ic-${currentDayInfo.shiftType}`]">
            <svg v-if="currentDayInfo.shiftType === 'night'" class="wo-shift-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20 14.5A8 8 0 0 1 9.5 4a8 8 0 1 0 10.5 10.5z" />
            </svg>
            <text v-else-if="currentDayInfo.rest">休</text>
            <svg v-else class="wo-shift-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="4" />
              <path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4" />
            </svg>
          </view>
          <view>
            <view class="wo-shift-name">{{ currentDayInfo.shiftLabel }}</view>
            <view class="wo-shift-time">{{ currentDayInfo.timeRange }}</view>
          </view>
        </view>
        <view class="wo-day-kpi">
          <view class="wo-dk-item"><text class="k">今日工单</text><text class="v">{{ currentDayInfo.count }}</text></view>
          <view class="wo-dk-item"><text class="k">已完成</text><text class="v">{{ currentDayInfo.done }}</text></view>
        </view>
      </view>

      <!-- 3. 当日工单列表卡 -->
      <view class="wo-card">
        <view class="wo-row-b">
          <text class="wo-date-hd">{{ String(month).padStart(2,'0') }}-{{ String(selectedDay).padStart(2,'0') }}</text>
          <text class="wo-filter-txt" @tap="cycleFilter">{{ filterStatus }} ▾</text>
        </view>
        <view
          v-for="item in filteredDayOrders"
          :key="item.id"
          class="wo-order-item"
          @tap="$emit('open-order', item)"
        >
          <text :class="['wo-tag', item.status === '已完成' ? 'is-ok' : 'is-brand']">{{ item.status }}</text>
          <view class="wo-oi-title-row">
            <text class="wo-oi-title">{{ item.title }}</text>
            <text class="wo-oi-cat">{{ item.cat }}</text>
          </view>
          <view class="wo-row-b wo-oi-dates">
            <text>{{ item.startDate }}</text>
            <text>{{ item.endDate }}</text>
          </view>
        </view>
      </view>

      <view style="height: 160rpx;" />
    </scroll-view>

    <!-- 吸底双按钮：红框「反馈」 + 主蓝「确认本日工单」 -->
    <view class="wo-bottom-bar">
      <button class="wo-btn-feedback" @tap="$emit('feedback')">反馈</button>
      <button class="wo-btn-confirm" :loading="submitting" @tap="confirmToday">
        {{ confirmed ? '本日工单已确认' : '确认本日工单' }}
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue';

defineEmits(['open-order', 'feedback']);

const year = ref(2026);
const month = ref(12);
const weekIndex = ref(1); // 周视图下的周次索引（0~3），周态切周、月态切月
const monthDoneTotal = ref(300);
const monthExpanded = ref(false);
const selectedDay = ref(8);
const filterStatus = ref('全部');
const submitting = ref(false);
const confirmed = ref(false);

const barColors = ['#C9D8F8', '#98B7F3', '#6696EE', '#3B7AE8', '#0E5CE3'];
const weeklyDist = [
  { label: '一周', pct: 46 },
  { label: '二周', pct: 48 },
  { label: '三周', pct: 95 },
  { label: '四周', pct: 95 },
  { label: '五周', pct: 30 },
];

const weekDays = [
  { key: '06', day: 6, label: '06', shiftType: 'rest', shiftLabel: '休息', timeRange: '全天休假', rest: true, count: 0, done: 0 },
  { key: '07', day: 7, label: '07', shiftType: 'day', shiftLabel: '白班', timeRange: '08:00-20:00', rest: false, count: 4, done: 4 },
  { key: '08', day: 8, label: '08', shiftType: 'day', shiftLabel: '白班', timeRange: '08:00-20:00', rest: false, count: 6, done: 6 },
  { key: '09', day: 9, label: '09', shiftType: 'mid', shiftLabel: '中班', timeRange: '16:00-24:00', rest: false, count: 3, done: 2 },
  { key: '10', day: 10, label: '10', shiftType: 'night', shiftLabel: '夜班', timeRange: '20:00-08:00', rest: false, count: 4, done: 0 },
  { key: '11', day: 11, label: '11', shiftType: 'day', shiftLabel: '白班', timeRange: '08:00-20:00', rest: false, count: 2, done: 0 },
  { key: '12', day: 12, label: '12', shiftType: 'rest', shiftLabel: '休息', timeRange: '全天休假', rest: true, count: 0, done: 0 },
];

const fullMonthDays = Array.from({ length: 35 }, (_, idx) => {
  const num = idx - 1;
  if (num < 1 || num > 31) {
    return { key: `m-${idx}`, day: num, label: String(num < 1 ? 30 + num : num - 31).padStart(2, '0'), muted: true, shiftType: 'rest', rest: true, count: 0, done: 0 };
  }
  const rest = idx % 7 === 0 || idx % 7 === 6;
  const types = ['day', 'day', 'night', 'mid', 'day'];
  const shiftType = rest ? 'rest' : types[num % types.length];
  return {
    key: `d-${num}`, day: num, label: String(num).padStart(2, '0'), muted: false,
    shiftType, shiftLabel: rest ? '休息' : (shiftType === 'night' ? '夜班' : shiftType === 'mid' ? '中班' : '白班'),
    timeRange: rest ? '全天休假' : '08:00-20:00', rest, count: rest ? 0 : (num === 8 ? 6 : 2), done: rest ? 0 : (num === 8 ? 6 : 2),
  };
});

const visibleDays = computed(() => {
  if (monthExpanded.value) return fullMonthDays;
  const start = weekIndex.value * 7;
  const slice = fullMonthDays.slice(start, start + 7);
  return slice.length === 7 ? slice : weekDays;
});
const periodTitle = computed(() =>
  monthExpanded.value ? `${year.value}年 ${month.value}月` : `${year.value}年 ${month.value}月 · 第${weekIndex.value + 1}周`,
);
const currentDayInfo = computed(() => fullMonthDays.find(d => d.day === selectedDay.value && !d.muted) || weekDays[2]);

const dayOrders = [
  { id: 'PV-01', status: '已完成', title: '#001~#005 单晶炉清炉换坩埚', cat: '拉晶', startDate: '2026/12/08', endDate: '2026/12/08' },
  { id: 'PV-02', status: '已完成', title: '210mm 硅片切片张力校准', cat: '切片', startDate: '2026/12/08', endDate: '2026/12/08' },
];
const filteredDayOrders = computed(() =>
  filterStatus.value === '全部' ? dayOrders : dayOrders.filter(o => o.status === filterStatus.value),
);

function shiftMonth(d) {
  month.value += d;
  if (month.value < 1) { month.value = 12; year.value--; }
  if (month.value > 12) { month.value = 1; year.value++; }
}
function shiftPeriod(d) {
  if (monthExpanded.value) {
    shiftMonth(d);
    return;
  }
  const next = weekIndex.value + d;
  if (next < 0) {
    shiftMonth(-1);
    weekIndex.value = 3;
  } else if (next > 3) {
    shiftMonth(1);
    weekIndex.value = 0;
  } else {
    weekIndex.value = next;
  }
}
function cycleFilter() {
  const opts = ['全部', '已完成', '进行中'];
  filterStatus.value = opts[(opts.indexOf(filterStatus.value) + 1) % opts.length];
}
async function confirmToday() {
  submitting.value = true;
  try {
    await new Promise(r => setTimeout(r, 260));
    confirmed.value = true;
    uni.showToast({ title: '已确认本日工单', icon: 'success' });
  } finally {
    submitting.value = false;
  }
}
</script>

<style scoped>
.wo-sched-page { min-height: 100vh; background: var(--wo-bg-canvas); display: flex; flex-direction: column; }
.wo-sched-scroll { flex: 1; padding: 16rpx; box-sizing: border-box; }
.wo-card {
  background: var(--wo-bg-surface); border-radius: 24rpx; padding: 24rpx;
  margin-bottom: 16rpx; box-shadow: var(--wo-shadow-card); display: flex; flex-direction: column; gap: 20rpx;
}
.wo-row-b { display: flex; justify-content: space-between; align-items: center; }
.wo-row-g { display: flex; align-items: center; gap: 16rpx; }
.wo-ym-arr { font-size: 36rpx; color: var(--wo-text-auxiliary); padding: 0 8rpx; }
.wo-ym-txt { font-size: 32rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-month-done { font-size: 28rpx; color: var(--wo-text-strong); }

.wo-week-head, .wo-day-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 8rpx; text-align: center; }
.wo-wh { font-size: 26rpx; color: var(--wo-text-heading); padding-bottom: 6rpx; }
.wo-day-cell {
  background: var(--wo-bg-subtle); border-radius: 12rpx; padding: 10rpx 0 12rpx;
  display: flex; flex-direction: column; align-items: center; gap: 6rpx;
}
.wo-day-cell.is-muted { opacity: 0.35; }
.wo-shift-dot { width: 8rpx; height: 8rpx; border-radius: 999rpx; }
.dot-day { background: #0E5CE3; }
.dot-night { background: #A875F5; }
.dot-mid { background: #F5A623; }
.dot-rest { background: transparent; }
.wo-day-num {
  width: 52rpx; height: 52rpx; line-height: 52rpx; border-radius: 999rpx;
  font-size: 30rpx; font-weight: 500; color: var(--wo-text-heading);
}
.wo-day-num.is-selected { background: #454E5F; color: #FFFFFF; font-weight: 600; }
.wo-day-sub { font-size: 20rpx; color: var(--wo-text-auxiliary); }

.wo-week-chart { padding-top: 12rpx; display: flex; flex-direction: column; gap: 16rpx; }
.wo-chart-title { font-size: 28rpx; font-weight: 500; color: var(--wo-text-strong); }
.wo-bars { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6rpx; align-items: end; }
.wo-bar-col { display: flex; flex-direction: column; align-items: center; gap: 10rpx; }
.wo-bar-wrap { width: 100%; height: 140rpx; display: flex; align-items: flex-end; }
.wo-bar { width: 100%; border-radius: 10rpx; }
.wo-bar-lbl { font-size: 24rpx; color: var(--wo-text-heading); }
.wo-fold-row { text-align: center; padding-top: 4rpx; }
.wo-fold-arr { font-size: 32rpx; color: var(--wo-text-auxiliary); }

.wo-shift-icon {
  width: 68rpx; height: 68rpx; border-radius: 999rpx; display: flex; align-items: center; justify-content: center;
  color: #FFFFFF; font-size: 30rpx; background: #74A8F0;
}
.wo-shift-svg { width: 34rpx; height: 34rpx; color: #FFFFFF; }
.ic-night { background: #9C7BF4; }
.ic-rest { background: #B0BAC9; }
.wo-shift-name { font-size: 32rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-shift-time { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-day-kpi {
  background: var(--wo-bg-subtle); border-radius: 14rpx; padding: 20rpx 28rpx; display: flex; gap: 60rpx;
}
.wo-dk-item { display: flex; align-items: baseline; gap: 16rpx; }
.wo-dk-item .k { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-dk-item .v { font-size: 32rpx; font-weight: 600; color: var(--wo-text-strong); }

.wo-date-hd { font-size: 32rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-filter-txt { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-order-item {
  padding: 20rpx 0; border-top: 1rpx solid var(--wo-border-subtle); display: flex; flex-direction: column; gap: 12rpx;
}
.wo-tag { align-self: flex-start; font-size: 22rpx; padding: 4rpx 12rpx; border-radius: 6rpx; }
.wo-tag.is-ok { background: var(--wo-success-soft); color: var(--wo-success); }
.wo-tag.is-brand { background: var(--wo-brand-soft); color: var(--wo-brand); }
.wo-oi-title-row { display: flex; align-items: center; gap: 14rpx; }
.wo-oi-title { font-size: 28rpx; color: var(--wo-text-strong); font-weight: 500; }
.wo-oi-cat { font-size: 24rpx; color: var(--wo-brand); }
.wo-oi-dates { font-size: 26rpx; color: var(--wo-text-auxiliary); }

.wo-bottom-bar {
  position: fixed; left: 0; right: 0; bottom: 0; background: var(--wo-bg-surface);
  border-top: 1rpx solid var(--wo-border-default);
  padding: 16rpx 24rpx calc(24rpx + env(safe-area-inset-bottom));
  display: flex; gap: 16rpx;
}
.wo-btn-feedback {
  width: 220rpx; height: 84rpx; line-height: 84rpx; border-radius: 12rpx;
  background: #FFFFFF; border: 2rpx solid #C95B63; color: #B72935; font-size: 28rpx; font-weight: 500;
}
.wo-btn-confirm {
  flex: 1; height: 84rpx; line-height: 84rpx; border-radius: 12rpx;
  background: var(--wo-brand); color: #FFFFFF; font-size: 28rpx; font-weight: 500;
}
</style>
