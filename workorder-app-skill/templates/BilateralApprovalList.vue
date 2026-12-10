<template>
  <!-- uni-app + Vue 3 双边确认流同构模板：交接班 & 人员借调共用（待确认驳回/确定 + 历史记录） -->
  <view class="wo-page">
    <view class="wo-tabs">
      <view :class="['wo-tab', { active: activeTab === 'pending' }]" @tap="activeTab = 'pending'">待我确认 ({{ pendingList.length }})</view>
      <view :class="['wo-tab', { active: activeTab === 'history' }]" @tap="activeTab = 'history'">历史记录</view>
    </view>

    <scroll-view scroll-y class="wo-list-scroll">
      <view v-for="item in displayList" :key="item.id" class="wo-card">
        <view class="wo-row-between">
          <text class="wo-title">{{ item.title }}</text>
          <text :class="['wo-tag', `is-${item.status}`]">{{ statusText(item.status) }}</text>
        </view>
        <view class="wo-kv"><text class="k">发起方</text><text class="v">{{ item.fromTeam }} · {{ item.fromActor }}</text></view>
        <view class="wo-kv"><text class="k">接收方</text><text class="v">{{ item.toTeam }} · {{ item.toActor }}</text></view>
        <view class="wo-kv"><text class="k">发起时间</text><text class="v">{{ item.createdAt }}</text></view>
        <view class="wo-note">{{ item.summary || '—' }}</view>

        <view v-if="item.status === 'pending'" class="wo-card-actions">
          <button class="wo-act-sec" @tap="handleDecision(item, 'rejected')">驳回</button>
          <button class="wo-act-pri" @tap="handleDecision(item, 'done')">确定</button>
        </view>
      </view>

      <view v-if="displayList.length === 0" class="wo-empty">暂无相关记录</view>
    </scroll-view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue';

const activeTab = ref('pending');
const list = ref([
  {
    id: 'HO-20261208-01',
    title: '夜班 → 白班交接确认',
    fromTeam: '电解运行乙1班',
    fromActor: '班长B',
    toTeam: '电解运行甲1班',
    toActor: '班长A',
    createdAt: '2026-12-08 07:55',
    summary: '1010~1013 槽已完成换极；1002~1005 停槽正常。',
    status: 'pending',
  },
  {
    id: 'BR-20261208-02',
    title: '人员借调申请（员工F）',
    fromTeam: '电解运行甲1班',
    fromActor: '班长A',
    toTeam: '焙烧2甲班',
    toActor: '班长C',
    createdAt: '2026-12-08 08:10',
    summary: '借调支援 1# 产线炉前天车白班作业。',
    status: 'done',
  },
]);

const pendingList = computed(() => list.value.filter(i => i.status === 'pending'));
const displayList = computed(() => (activeTab.value === 'pending' ? pendingList.value : list.value));

function statusText(st) {
  return { pending: '待确认', done: '已完成', rejected: '已驳回' }[st] || '—';
}
function handleDecision(item, nextStatus) {
  item.status = nextStatus;
  uni.showToast({ title: nextStatus === 'done' ? '已确定' : '已驳回', icon: 'none' });
}
</script>

<style scoped>
.wo-page { min-height: 100vh; background: var(--wo-bg-canvas); display: flex; flex-direction: column; }
.wo-tabs { background: var(--wo-bg-surface); display: flex; border-bottom: 1rpx solid var(--wo-border-default); }
.wo-tab {
  flex: 1; text-align: center; height: 84rpx; line-height: 84rpx; font-size: 28rpx;
  color: var(--wo-text-secondary); position: relative;
}
.wo-tab.active { color: var(--wo-brand); font-weight: 600; }
.wo-tab.active::after {
  content: ""; position: absolute; bottom: 0; left: 30%; right: 30%; height: 4rpx; background: var(--wo-brand);
}
.wo-list-scroll { flex: 1; padding: 16rpx; box-sizing: border-box; }
.wo-card {
  background: var(--wo-bg-surface); border-radius: var(--wo-radius-card); padding: var(--wo-card-pad);
  margin-bottom: 16rpx; box-shadow: var(--wo-shadow-card); display: flex; flex-direction: column; gap: 14rpx;
}
.wo-row-between { display: flex; justify-content: space-between; align-items: center; }
.wo-title { font-size: 30rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-tag { font-size: 22rpx; padding: 4rpx 12rpx; border-radius: var(--wo-radius-tag); }
.wo-tag.is-pending { background: var(--wo-warning-soft); color: var(--wo-warning); }
.wo-tag.is-done { background: var(--wo-success-soft); color: var(--wo-success); }
.wo-tag.is-rejected { background: var(--wo-error-soft); color: var(--wo-error); }
.wo-kv { display: flex; justify-content: space-between; font-size: 26rpx; }
.wo-kv .k { color: var(--wo-text-auxiliary); }
.wo-kv .v { color: var(--wo-text-primary); }
.wo-note { background: var(--wo-bg-subtle); border-radius: 12rpx; padding: 16rpx; font-size: 26rpx; color: var(--wo-text-heading); }
.wo-card-actions { display: flex; gap: 16rpx; padding-top: 6rpx; }
.wo-act-sec { flex: 1; height: 72rpx; line-height: 72rpx; border-radius: var(--wo-radius-btn); background: var(--wo-bg-secondary); font-size: 28rpx; }
.wo-act-pri { flex: 1.4; height: 72rpx; line-height: 72rpx; border-radius: var(--wo-radius-btn); background: var(--wo-brand); color: #FFFFFF; font-size: 28rpx; }
.wo-empty { text-align: center; padding: 120rpx 0; color: var(--wo-text-auxiliary); font-size: 28rpx; }
</style>
