<template>
  <!-- uni-app + Vue 3 班前确认页：异常优先总控 + 产线岗位/槽号区间双引擎 + 零跳页选人合并抽屉 -->
  <view class="wo-page">
    <!-- 顶部倒计时提醒条 -->
    <view :class="['wo-deadline-strip', { 'is-submitted': submitted }]">
      <view v-if="submitted" class="wo-inline-ico">
        <svg class="wo-check-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M5 13l4 4L19 7" />
        </svg>
        <text>上次确认：{{ lastConfirmTime }} · 截止修改 18:00</text>
      </view>
      <text v-else>请于班次开始前 10 分钟确认完成</text>
      <text class="wo-countdown">{{ submitted ? '已下发员工端' : '09:42' }}</text>
    </view>

    <!-- 引擎模式切换（按厂区配置启用对应引擎） -->
    <view class="wo-engine-switch">
      <view
        :class="['wo-seg-btn', { active: engine === 'post' }]"
        @tap="engine = 'post'"
      >产线岗位</view>
      <view
        :class="['wo-seg-btn', { active: engine === 'slot' }]"
        @tap="engine = 'slot'"
      >槽号区间</view>
    </view>

    <scroll-view scroll-y class="wo-scroll-area" :scroll-into-view="scrollTargetId">
      <!-- ==================== 引擎 A：产线岗位 ==================== -->
      <template v-if="engine === 'post'">
        <!-- 异常优先待处理摘要卡 -->
        <view class="wo-card">
          <view class="wo-row-between">
            <view>
              <view class="wo-card-title">
                {{ postIssues.length ? `还差 ${postIssues.length} 个岗位未补齐` : '全部产线岗位已就绪' }}
              </view>
              <view class="wo-card-sub">其余岗位已沿用昨日排班，点下方红胶囊直达</view>
            </view>
            <view class="wo-btn-soft" @tap="reuseYesterday">复用昨日</view>
          </view>

          <view class="wo-kpi-grid">
            <view class="wo-kpi-cell"><text class="wo-kpi-val">12</text><text class="wo-kpi-lbl">本班在岗</text></view>
            <view class="wo-kpi-cell"><text class="wo-kpi-val is-brand">+1</text><text class="wo-kpi-lbl">今日调入</text></view>
            <view class="wo-kpi-cell">
              <text :class="['wo-kpi-val', { 'is-err': postIssues.length > 0 }]">{{ postIssues.length ? `-${postIssues.length}` : '0' }}</text>
              <text class="wo-kpi-lbl">缺勤缺口</text>
            </view>
          </view>

          <view v-if="postIssues.length" class="wo-issue-wrap">
            <view
              v-for="p in postIssues"
              :key="p.id"
              class="wo-issue-pill"
              @tap="jumpToPost(p)"
            >● {{ p.line }} {{ p.name }} 缺人 →</view>
          </view>
        </view>

        <!-- 产线切换 + 仅看异常 -->
        <view class="wo-sub-bar">
          <view class="wo-row-gap">
            <view :class="['wo-pill', { active: activeLine === '1#' }]" @tap="activeLine = '1#'">1# 产线</view>
            <view :class="['wo-pill', { active: activeLine === '2#' }]" @tap="activeLine = '2#'">2# 产线</view>
          </view>
          <view :class="['wo-pill wo-inline-ico', { active: onlyIssues }]" @tap="onlyIssues = !onlyIssues">
            <svg v-if="onlyIssues" class="wo-check-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M5 13l4 4L19 7" />
            </svg>
            <text>仅看异常</text>
          </view>
        </view>

        <!-- 岗位列表（HUG 自适应高度卡片） -->
        <view
          v-for="p in visiblePosts"
          :id="`card-${p.id}`"
          :key="p.id"
          :class="['wo-card wo-post-row', { 'is-error': p.people.length === 0 }]"
        >
          <view class="wo-post-left">
            <view class="wo-row-gap">
              <text class="wo-post-name">{{ p.name }}</text>
              <text v-if="p.people.length === 0" class="wo-tag is-err">缺人</text>
              <text v-if="p.people.length >= 2" class="wo-tag is-brand">合并</text>
            </view>
            <text :class="['wo-card-sub', { 'is-err-txt': p.people.length === 0 }]">{{ p.note }}</text>
          </view>
          <view
            v-if="p.people.length === 0"
            class="wo-btn-primary-sm"
            @tap="openPicker(p)"
          >＋ 补人</view>
          <view v-else class="wo-person-chip" @tap="openPicker(p)">
            {{ p.people.join('、') }} ›
          </view>
        </view>
      </template>

      <!-- ==================== 引擎 B：槽号区间 ==================== -->
      <template v-else>
        <view class="wo-card">
          <view class="wo-row-between">
            <text class="wo-card-title">责任槽号覆盖（1001 ~ 1051）</text>
            <text class="wo-slot-stat">{{ slotInfo.covered }}/{{ slotInfo.total }} 有效槽</text>
          </view>
          <view class="wo-track-bar">
            <view
              v-for="cell in slotInfo.cells"
              :key="cell.num"
              :class="['wo-track-cell', `is-${cell.state}`]"
            />
          </view>
          <view class="wo-row-between">
            <text class="wo-card-sub">新卡片固定从最顶部插入 · 自动预填空闲槽</text>
            <view class="wo-btn-soft" @tap="addSlotTop">＋ 顶部添加</view>
          </view>
        </view>

        <view
          v-for="c in slotCards"
          :id="`card-${c.id}`"
          :key="c.id"
          :class="['wo-card', { 'is-error': slotInfo.conflictIds.has(c.id) }]"
        >
          <view class="wo-row-between">
            <text class="wo-post-name">{{ c.people }}</text>
            <text class="wo-del-link" @tap="removeSlot(c.id)">删除</text>
          </view>
          <view class="wo-row-gap">
            <input v-model.number="c.start" type="number" class="wo-num-input" @input="dirty = true" />
            <text>~</text>
            <input v-model.number="c.end" type="number" class="wo-num-input" @input="dirty = true" />
            <view
              v-if="slotInfo.conflictIds.has(c.id)"
              class="wo-btn-primary-sm"
              style="margin-left: auto;"
              @tap="autoFixSlot"
            >自动避让</view>
          </view>
        </view>
      </template>

      <view style="height: 180rpx;" />
    </scroll-view>

    <!-- 吸底操作栏（有未处理项时主按钮变为定位引导；适配底部安全区） -->
    <view class="wo-sticky-footer">
      <view v-if="dirty" class="wo-unsaved-bar">
        <text>有修改未保存</text>
        <text class="wo-link" @tap="dirty = false">撤回修改</text>
      </view>
      <view class="wo-footer-btns">
        <button class="wo-btn-sec" @tap="saveDraft">暂存</button>
        <button
          :class="['wo-btn-main', { 'is-warn': currentIssueCount > 0 }]"
          :loading="submitting"
          @tap="handleMainAction"
        >
          {{ currentIssueCount > 0 ? `还有 ${currentIssueCount} 项待处理（点此定位）` : '确定并提交排班' }}
        </button>
      </view>
    </view>

    <!-- 零跳页底部半屏选人 & 合并抽屉 -->
    <view v-if="pickerOpen" class="wo-sheet-mask" @tap="pickerOpen = false">
      <view class="wo-sheet" @tap.stop>
        <view class="wo-row-between">
          <text class="wo-card-title">选择人员（多选自动合并排班）</text>
          <text class="wo-card-sub" @tap="pickerOpen = false">取消</text>
        </view>
        <view class="wo-picker-grid">
          <view
            v-for="w in workerPool"
            :key="w.code"
            :class="['wo-worker-opt', { selected: pickerSelected.includes(w.name) }]"
            @tap="toggleWorker(w.name)"
          >
            <view class="wo-inline-ico">
              <svg v-if="pickerSelected.includes(w.name)" class="wo-check-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 13l4 4L19 7" />
              </svg>
              <text>{{ w.name }}</text>
            </view>
            <text class="wo-tag is-brand">{{ w.tag }}</text>
          </view>
        </view>
        <button class="wo-btn-main" @tap="confirmPicker">确定（{{ pickerSelected.length }} 人）</button>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue';

// 示例数据严格遵守化用名铁律（员工A~F / emp001~006）
const engine = ref('post');
const activeLine = ref('1#');
const onlyIssues = ref(false);
const dirty = ref(false);
const submitted = ref(false);
const submitting = ref(false);
const lastConfirmTime = ref('');
const scrollTargetId = ref('');

const posts = ref([
  { id: 'p1', line: '1#', name: '炉前主操', people: ['员工A'], note: '沿用昨日' },
  { id: 'p2', line: '1#', name: '炉前天车', people: [], note: '昨日员工B已调出 · 待补人' },
  { id: 'p3', line: '1#', name: '中频炉熔炼', people: ['员工C', '员工D'], note: '2人合并排班' },
  { id: 'p4', line: '2#', name: '炉前主操', people: ['员工E'], note: '沿用昨日' },
]);

const workerPool = [
  { code: 'emp006', name: '员工F', tag: '今日调入' },
  { code: 'emp007', name: '员工G', tag: '未分配' },
  { code: 'emp001', name: '员工A', tag: '本班组' },
  { code: 'emp003', name: '员工C', tag: '本班组' },
];

const slotCards = ref([
  { id: 's1', people: '员工A', start: 1001, end: 1020 },
  { id: 's2', people: '员工B、员工C', start: 1018, end: 1045 },
]);

const stoppedSet = new Set([1002, 1003, 1004, 1005]);

const postIssues = computed(() => posts.value.filter(p => p.people.length === 0));
const visiblePosts = computed(() =>
  posts.value.filter(p => p.line === activeLine.value && (!onlyIssues.value || p.people.length === 0)),
);

const slotInfo = computed(() => {
  const owners = {};
  for (let s = 1001; s <= 1051; s++) owners[s] = [];
  slotCards.value.forEach(c => {
    for (let s = Math.max(1001, Number(c.start)); s <= Math.min(1051, Number(c.end)); s++) {
      owners[s].push(c.id);
    }
  });
  const conflictIds = new Set();
  const cells = [];
  let covered = 0;
  let total = 0;
  let emptyCount = 0;
  for (let s = 1001; s <= 1051; s++) {
    if (stoppedSet.has(s)) {
      cells.push({ num: s, state: 'stopped' });
      continue;
    }
    total++;
    if (owners[s].length === 0) {
      emptyCount++;
      cells.push({ num: s, state: 'empty' });
    } else if (owners[s].length === 1) {
      covered++;
      cells.push({ num: s, state: 'ok' });
    } else {
      covered++;
      owners[s].forEach(id => conflictIds.add(id));
      cells.push({ num: s, state: 'conflict' });
    }
  }
  const issues = (conflictIds.size > 0 ? 1 : 0) + (emptyCount > 0 ? 1 : 0);
  return { cells, covered, total, conflictIds, issues };
});

const currentIssueCount = computed(() => (engine.value === 'post' ? postIssues.value.length : slotInfo.value.issues));

// 选人抽屉
const pickerOpen = ref(false);
const editingPost = ref(null);
const pickerSelected = ref([]);

function openPicker(p) {
  editingPost.value = p;
  pickerSelected.value = [...p.people];
  pickerOpen.value = true;
}
function toggleWorker(name) {
  const idx = pickerSelected.value.indexOf(name);
  if (idx >= 0) pickerSelected.value.splice(idx, 1);
  else pickerSelected.value.push(name);
}
function confirmPicker() {
  if (!editingPost.value) return;
  editingPost.value.people = [...pickerSelected.value];
  editingPost.value.note = editingPost.value.people.length >= 2 ? `${editingPost.value.people.length}人合并排班` : '已补齐';
  dirty.value = true;
  pickerOpen.value = false;
}

function jumpToPost(p) {
  activeLine.value = p.line;
  scrollTargetId.value = `card-${p.id}`;
}
function reuseYesterday() {
  posts.value.forEach(p => {
    if (p.people.length === 0) { p.people = ['员工F(调入)']; p.note = '已复用昨日补齐'; }
  });
  dirty.value = true;
  uni.showToast({ title: '已复用昨日排班', icon: 'none' });
}
function addSlotTop() {
  slotCards.value.unshift({ id: `s${Date.now()}`, people: '员工G', start: 1046, end: 1051 });
  dirty.value = true;
}
function removeSlot(id) {
  slotCards.value = slotCards.value.filter(c => c.id !== id);
  dirty.value = true;
}
function autoFixSlot() {
  const sorted = [...slotCards.value].sort((a, b) => a.start - b.start);
  for (let i = 1; i < sorted.length; i++) {
    if (sorted[i].start <= sorted[i - 1].end) sorted[i].start = sorted[i - 1].end + 1;
  }
  dirty.value = true;
  uni.showToast({ title: '已自动避让重叠槽号', icon: 'none' });
}
function saveDraft() {
  dirty.value = false;
  uni.showToast({ title: '草稿已暂存', icon: 'none' });
}
async function handleMainAction() {
  if (currentIssueCount.value > 0) {
    if (engine.value === 'post' && postIssues.value[0]) jumpToPost(postIssues.value[0]);
    uni.showToast({ title: '已定位到待处理项', icon: 'none' });
    return;
  }
  submitting.value = true;
  try {
    await new Promise(r => setTimeout(r, 300));
    submitted.value = true;
    dirty.value = false;
    lastConfirmTime.value = '09:42';
    uni.showToast({ title: '提交成功，已下发员工端', icon: 'success' });
  } finally {
    submitting.value = false;
  }
}
</script>

<style scoped>
.wo-page { min-height: 100vh; background: var(--wo-bg-canvas); display: flex; flex-direction: column; }
.wo-deadline-strip {
  padding: 12rpx 24rpx; background: var(--wo-warning-soft); color: var(--wo-warning);
  display: flex; justify-content: space-between; font-size: 24rpx;
}
.wo-deadline-strip.is-submitted { background: var(--wo-success-soft); color: var(--wo-success); }
.wo-countdown { font-weight: 700; font-variant-numeric: tabular-nums; }

.wo-engine-switch {
  margin: 16rpx 16rpx 0; background: var(--wo-bg-surface); border-radius: 16rpx; padding: 8rpx;
  display: flex; gap: 8rpx;
}
.wo-seg-btn {
  flex: 1; text-align: center; padding: 14rpx 0; border-radius: 12rpx;
  font-size: 26rpx; color: var(--wo-text-secondary);
}
.wo-seg-btn.active { background: var(--wo-brand); color: #FFFFFF; font-weight: 600; }

.wo-scroll-area { flex: 1; padding: 16rpx; box-sizing: border-box; }
.wo-card {
  background: var(--wo-bg-surface); border-radius: var(--wo-radius-card); padding: var(--wo-card-pad);
  margin-bottom: 16rpx; box-shadow: var(--wo-shadow-card); display: flex; flex-direction: column; gap: 18rpx;
}
.wo-card.is-error { border: 2rpx solid var(--wo-error-border); }
.wo-row-between { display: flex; justify-content: space-between; align-items: center; gap: 12rpx; }
.wo-row-gap { display: flex; align-items: center; gap: 12rpx; }
.wo-card-title { font-size: 30rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-card-sub { font-size: 24rpx; color: var(--wo-text-auxiliary); }
.is-err-txt { color: var(--wo-error); }

.wo-kpi-grid { display: flex; background: var(--wo-bg-subtle); border-radius: 16rpx; padding: 16rpx 0; }
.wo-kpi-cell { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 4rpx; }
.wo-kpi-val { font-size: 32rpx; font-weight: 700; color: var(--wo-text-strong); font-variant-numeric: tabular-nums; }
.wo-kpi-val.is-brand { color: var(--wo-brand); }
.wo-kpi-val.is-err { color: var(--wo-error); }
.wo-kpi-lbl { font-size: 22rpx; color: var(--wo-text-auxiliary); }

.wo-issue-wrap { display: flex; flex-wrap: wrap; gap: 12rpx; }
.wo-issue-pill {
  font-size: 24rpx; padding: 8rpx 16rpx; border-radius: var(--wo-radius-tag);
  background: var(--wo-error-soft); color: var(--wo-error);
}
.wo-sub-bar { display: flex; justify-content: space-between; margin-bottom: 16rpx; }
.wo-pill {
  padding: 10rpx 20rpx; border-radius: var(--wo-radius-btn); background: var(--wo-bg-surface);
  font-size: 24rpx; color: var(--wo-text-secondary);
}
.wo-pill.active { background: var(--wo-brand-soft); color: var(--wo-brand); font-weight: 600; }

.wo-post-row { flex-direction: row; justify-content: space-between; align-items: center; }
.wo-post-left { display: flex; flex-direction: column; gap: 6rpx; }
.wo-post-name { font-size: 30rpx; font-weight: 600; color: var(--wo-text-strong); }
.wo-tag { font-size: 22rpx; padding: 4rpx 10rpx; border-radius: var(--wo-radius-tag); }
.wo-tag.is-brand { background: var(--wo-brand-soft); color: var(--wo-brand); }
.wo-tag.is-err { background: var(--wo-error-soft); color: var(--wo-error); }

.wo-btn-soft {
  padding: 10rpx 18rpx; border-radius: var(--wo-radius-btn); background: var(--wo-brand-soft);
  color: var(--wo-brand); font-size: 24rpx; font-weight: 500;
}
.wo-btn-primary-sm {
  padding: 12rpx 22rpx; border-radius: var(--wo-radius-btn); background: var(--wo-brand);
  color: #FFFFFF; font-size: 26rpx; font-weight: 500;
}
.wo-person-chip {
  padding: 12rpx 20rpx; border-radius: var(--wo-radius-btn); background: var(--wo-bg-secondary);
  font-size: 26rpx; color: var(--wo-text-heading);
}

.wo-track-bar { height: 24rpx; border-radius: 8rpx; overflow: hidden; display: flex; gap: 2rpx; background: #E2E7F0; }
.wo-track-cell { flex: 1; height: 100%; }
.wo-track-cell.is-ok { background: var(--wo-success); }
.wo-track-cell.is-conflict { background: var(--wo-error); }
.wo-track-cell.is-stopped { background: #B0BAC9; }
.wo-slot-stat { font-size: 26rpx; font-weight: 700; color: var(--wo-brand); }
.wo-num-input {
  width: 150rpx; height: 64rpx; text-align: center; border-radius: var(--wo-radius-btn);
  border: 2rpx solid var(--wo-border-default); background: var(--wo-bg-subtle); font-size: 28rpx; font-weight: 600;
}
.wo-del-link { font-size: 24rpx; color: var(--wo-error); }

.wo-sticky-footer {
  position: fixed; left: 0; right: 0; bottom: 0; background: var(--wo-bg-surface);
  border-top: 1rpx solid var(--wo-border-default);
  padding-bottom: env(safe-area-inset-bottom);
}
.wo-unsaved-bar {
  padding: 10rpx 24rpx; background: var(--wo-bg-subtle); display: flex;
  justify-content: space-between; font-size: 22rpx; color: var(--wo-text-secondary);
}
.wo-link { color: var(--wo-brand); font-weight: 600; }
.wo-footer-btns { padding: 16rpx 24rpx 24rpx; display: flex; gap: 16rpx; }
.wo-btn-sec {
  width: 180rpx; height: 88rpx; line-height: 88rpx; border-radius: var(--wo-radius-btn);
  background: var(--wo-bg-secondary); color: var(--wo-text-heading); font-size: 32rpx;
}
.wo-btn-main {
  flex: 1; height: 88rpx; line-height: 88rpx; border-radius: var(--wo-radius-btn);
  background: var(--wo-brand); color: #FFFFFF; font-size: 32rpx; font-weight: 500;
}
.wo-btn-main.is-warn { background: var(--wo-error-soft); color: var(--wo-error); }

.wo-sheet-mask {
  position: fixed; inset: 0; background: var(--wo-bg-scrim); z-index: 50;
  display: flex; align-items: flex-end;
}
.wo-sheet {
  width: 100%; background: var(--wo-bg-surface); border-radius: var(--wo-radius-sheet) var(--wo-radius-sheet) 0 0;
  padding: 28rpx 28rpx calc(32rpx + env(safe-area-inset-bottom)); display: flex; flex-direction: column; gap: 24rpx;
}
.wo-picker-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16rpx; }
.wo-worker-opt {
  padding: 18rpx 20rpx; border-radius: 14rpx; background: var(--wo-bg-subtle);
  border: 2rpx solid var(--wo-border-default); display: flex; justify-content: space-between; align-items: center;
  font-size: 26rpx;
}
.wo-worker-opt.selected { background: var(--wo-brand-soft); border-color: var(--wo-brand); color: var(--wo-brand); }
.wo-inline-ico { display: inline-flex; align-items: center; gap: 6rpx; }
.wo-check-svg { width: 26rpx; height: 26rpx; flex-shrink: 0; }
</style>
