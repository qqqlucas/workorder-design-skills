<template>
  <!-- uni-app + Vue 3 工单详情页：16rpx 边距 HUG 无描边白卡 + 4 组状态架构 + 审批/操作吸底栏 -->
  <view class="wo-detail-page">
    <scroll-view scroll-y class="wo-detail-scroll">
      <!-- 头部摘要卡（3 主态 + 3 独立业务线标签） -->
      <view class="wo-card">
        <view class="wo-row-between">
          <text class="wo-title">{{ detail.title }}</text>
          <text :class="['wo-status-main', `is-${detail.primaryStatus}`]">{{ primaryLabel }}</text>
        </view>
        <view class="wo-row-gap">
          <text class="wo-tag-sm is-neutral">分配：{{ detail.assignStatus }}</text>
          <text class="wo-tag-sm is-brand">验收：{{ detail.acceptStatus }}</text>
          <text v-if="detail.appealStatus" class="wo-tag-sm is-warn">申诉：{{ detail.appealStatus }}</text>
        </view>
        <view class="wo-meta-line">
          <text>工单号：{{ detail.id }}</text>
          <text class="wo-copy" @tap="copyId">复制</text>
        </view>
      </view>

      <!-- 基本信息卡（HUG 自适应高度，空值统一「—」） -->
      <view class="wo-card">
        <text class="wo-sec-title">基本信息</text>
        <view class="wo-kv-row"><text class="k">所属班组</text><text class="v">{{ detail.teamName || '—' }}</text></view>
        <view class="wo-kv-row"><text class="k">执行人员</text><text class="v">{{ detail.ownerName || '—' }}</text></view>
        <view class="wo-kv-row"><text class="k">作业区域</text><text class="v">{{ detail.area || '—' }}</text></view>
        <view class="wo-kv-row"><text class="k">计划时间</text><text class="v">{{ detail.planTime || '—' }}</text></view>
        <view class="wo-remark-box">
          <text class="k">任务说明：</text>
          <text class="v">{{ detail.remark || '—' }}</text>
        </view>
      </view>

      <view style="height: 160rpx;" />
    </scroll-view>

    <!-- 集团移动端标准审批/操作吸底栏（左关注图标 + 驳回 + 通过/确定） -->
    <view class="wo-bottom-bar">
      <view :class="['wo-follow-btn', { 'is-active': followed }]" @tap="toggleFollow">
        <svg class="wo-star-svg" viewBox="0 0 24 24" :fill="followed ? 'currentColor' : 'none'" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="12 3 14.9 8.9 21.4 9.8 16.7 14.4 17.8 20.9 12 17.8 6.2 20.9 7.3 14.4 2.6 9.8 9.1 8.9 12 3" />
        </svg>
        <text class="wo-follow-txt">{{ followed ? '已关注' : '关注' }}</text>
      </view>
      <button class="wo-btn-sec" :disabled="submitting" @tap="handleReject">驳回</button>
      <button class="wo-btn-primary" :loading="submitting" @tap="handleApprove">确定</button>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue';

const submitting = ref(false);
const followed = ref(false);

const detail = ref({
  id: 'GD-20261208-001',
  title: '1# 电解槽阳极异常紧急加换极',
  primaryStatus: 'in_progress', // pending | in_progress | done
  assignStatus: '已分配',
  acceptStatus: '待验收',
  appealStatus: '',
  teamName: '电解运行甲1班',
  ownerName: '员工A（emp001）',
  area: 'A1 电解车间 · 1010~1013 槽',
  planTime: '2026-12-08 08:00 - 12:00',
  remark: '完成后上传现场照片并通知班长A核验工作量。',
});

const primaryLabel = computed(() => {
  const map = { pending: '待开始', in_progress: '进行中', done: '已完成' };
  return map[detail.value.primaryStatus] || '—';
});

function copyId() {
  uni.setClipboardData({ data: detail.value.id });
}
function toggleFollow() {
  followed.value = !followed.value;
  uni.showToast({ title: followed.value ? '关注成功' : '取消成功', icon: 'none' });
}
function handleReject() {
  uni.showModal({
    title: '驳回确认',
    content: '确定驳回该工单吗？',
    cancelText: '取消',
    confirmText: '确定',
    success: res => {
      if (res.confirm) uni.showToast({ title: '已驳回', icon: 'none' });
    },
  });
}
async function handleApprove() {
  submitting.value = true;
  try {
    await new Promise(r => setTimeout(r, 300));
    detail.value.primaryStatus = 'done';
    detail.value.acceptStatus = '已验收';
    uni.showToast({ title: '操作成功', icon: 'success' });
  } finally {
    submitting.value = false;
  }
}
</script>

<style scoped>
.wo-detail-page { min-height: 100vh; background: var(--wo-bg-canvas); display: flex; flex-direction: column; }
.wo-detail-scroll { flex: 1; padding: 16rpx; box-sizing: border-box; }
.wo-card {
  background: var(--wo-bg-surface); border-radius: var(--wo-radius-card); padding: var(--wo-card-pad);
  margin-bottom: 16rpx; box-shadow: var(--wo-shadow-card); display: flex; flex-direction: column; gap: 16rpx;
}
.wo-row-between { display: flex; justify-content: space-between; align-items: flex-start; gap: 16rpx; }
.wo-row-gap { display: flex; flex-wrap: wrap; gap: 12rpx; }
.wo-title { font-size: 34rpx; font-weight: 600; color: var(--wo-text-strong); flex: 1; }
.wo-status-main { font-size: 26rpx; font-weight: 600; padding: 6rpx 14rpx; border-radius: var(--wo-radius-tag); white-space: nowrap; }
.wo-status-main.is-pending { background: var(--wo-bg-secondary); color: var(--wo-text-secondary); }
.wo-status-main.is-in_progress { background: var(--wo-brand-soft); color: var(--wo-brand); }
.wo-status-main.is-done { background: var(--wo-success-soft); color: var(--wo-success); }

.wo-tag-sm { font-size: 22rpx; padding: 4rpx 12rpx; border-radius: var(--wo-radius-tag); }
.wo-tag-sm.is-neutral { background: var(--wo-bg-secondary); color: var(--wo-text-secondary); }
.wo-tag-sm.is-brand { background: var(--wo-brand-soft); color: var(--wo-brand); }
.wo-tag-sm.is-warn { background: var(--wo-warning-soft); color: var(--wo-warning); }

.wo-meta-line { display: flex; justify-content: space-between; font-size: 24rpx; color: var(--wo-text-auxiliary); }
.wo-copy { color: var(--wo-brand); }
.wo-sec-title { font-size: 32rpx; font-weight: 600; color: var(--wo-text-heading); }
.wo-kv-row { display: flex; justify-content: space-between; font-size: 28rpx; }
.wo-kv-row .k { color: var(--wo-text-auxiliary); }
.wo-kv-row .v { color: var(--wo-text-primary); }
.wo-remark-box {
  background: var(--wo-bg-subtle); border-radius: 12rpx; padding: 18rpx; font-size: 26rpx; line-height: 1.5;
}

.wo-bottom-bar {
  position: fixed; left: 0; right: 0; bottom: 0; background: var(--wo-bg-surface);
  border-top: 1rpx solid var(--wo-border-default);
  padding: 16rpx 24rpx calc(24rpx + env(safe-area-inset-bottom));
  display: flex; align-items: center; gap: 16rpx;
}
.wo-follow-btn { display: flex; flex-direction: column; align-items: center; gap: 4rpx; width: 96rpx; color: var(--wo-text-secondary); }
.wo-follow-btn.is-active { color: var(--wo-brand); }
.wo-star-svg { width: 34rpx; height: 34rpx; }
.wo-follow-txt { font-size: 20rpx; }
.wo-btn-sec {
  flex: 1; height: 88rpx; line-height: 88rpx; border-radius: var(--wo-radius-btn);
  background: var(--wo-bg-secondary); color: var(--wo-text-heading); font-size: 32rpx;
}
.wo-btn-primary {
  flex: 1.4; height: 88rpx; line-height: 88rpx; border-radius: var(--wo-radius-btn);
  background: var(--wo-brand); color: #FFFFFF; font-size: 32rpx; font-weight: 500;
}
</style>
