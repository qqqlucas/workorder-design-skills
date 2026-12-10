<template>
  <!-- 严格遵循集团单白卡 + #000000 9% 分割线 + [重置][查询(最右)] + 表格 01~09 规范 -->
  <div class="wo-list-page">
    <!-- ① 筛选条件组（与下方表格共处同一张白卡，用 1px rgba(0,0,0,0.09) 分割） -->
    <div class="wo-filter-section">
      <a-form layout="inline" class="wo-filter-grid" @submit.prevent="handleSearch">
        <a-form-item label="排班编号">
          <a-input v-model="query.keyword" allow-clear placeholder="请输入编号或班组" />
        </a-form-item>
        <a-form-item label="班次类型">
          <a-select v-model="query.shiftType" allow-clear placeholder="全部班次" style="width: 100%;">
            <a-select-option value="DAY">白班 (08:00-20:00)</a-select-option>
            <a-select-option value="NIGHT">夜班 (20:00-08:00)</a-select-option>
          </a-select>
        </a-form-item>
        <a-form-item label="状态">
          <a-select v-model="query.status" allow-clear placeholder="全部状态" style="width: 100%;">
            <a-select-option value="IN_PROGRESS">进行中</a-select-option>
            <a-select-option value="DONE">已完成</a-select-option>
            <a-select-option value="PENDING">待执行</a-select-option>
            <a-select-option value="ABNORMAL">异常</a-select-option>
          </a-select>
        </a-form-item>

        <template v-if="filterExpanded">
          <a-form-item label="负责人">
            <a-input v-model="query.ownerCode" allow-clear placeholder="输入化用名或工号" />
          </a-form-item>
          <a-form-item label="日期范围">
            <a-range-picker v-model="query.dateRange" style="width: 100%;" />
          </a-form-item>
        </template>

        <!-- 集团铁律：末列距按钮 24px；顺序固定 [重置] [查询(主按钮最右)] -->
        <div class="wo-filter-actions">
          <a class="wo-expand-link" @click="filterExpanded = !filterExpanded">
            {{ filterExpanded ? '收起' : '展开' }}
            <a-icon :type="filterExpanded ? 'up' : 'down'" />
          </a>
          <a-button class="wo-btn-secondary" @click="handleReset">重置</a-button>
          <a-button type="primary" html-type="submit" :loading="loading">查询</a-button>
        </div>
      </a-form>
    </div>

    <!-- ② 工具栏 / 批量操作条 -->
    <div :class="['wo-toolbar', { 'is-batch': selectedRowKeys.length > 0 }]">
      <div class="wo-toolbar-left">
        <template v-if="selectedRowKeys.length > 0">
          <span class="wo-batch-count">已选 {{ selectedRowKeys.length }} 项</span>
          <a-button type="primary" size="small" @click="handleBatchConfirm">批量确定</a-button>
          <a-button size="small" class="wo-btn-secondary" @click="handleExport">批量导出</a-button>
          <a-button size="small" type="danger" ghost @click="handleBatchDelete">批量删除</a-button>
          <a @click="selectedRowKeys = []">取消选择</a>
        </template>
        <template v-else>
          <a-button type="primary" icon="plus" @click="$emit('create')">新增</a-button>
          <a-button class="wo-btn-secondary" @click="handleExport">导出</a-button>
        </template>
      </div>
      <div class="wo-toolbar-right">
        <a-radio-group v-model="density" size="small" button-style="solid">
          <a-radio-button value="compact">紧凑 40</a-radio-button>
          <a-radio-button value="default">标准 48</a-radio-button>
          <a-radio-button value="comfortable">宽松 64</a-radio-button>
        </a-radio-group>
        <a-tooltip title="刷新">
          <a-button icon="reload" size="small" @click="fetchPage" />
        </a-tooltip>
      </div>
    </div>

    <!-- ③ 表格区（绑定 MyBatis-Plus IPage 分页与四语义词表） -->
    <div class="wo-table-body-wrap">
      <a-skeleton v-if="loading && records.length === 0" active :paragraph="{ rows: 6 }" />
      <a-table
        v-else
        :class="['wo-table', `wo-density-${density}`]"
        row-key="id"
        :columns="columns"
        :data-source="records"
        :loading="loading && records.length > 0"
        :row-selection="rowSelection"
        :pagination="false"
        :scroll="{ x: 1220 }"
        :custom-row="customRow"
      >
        <!-- 表头释义 ? Tooltip (150ms) -->
        <span slot="rateTitle">
          综合达标率
          <a-tooltip :mouse-enter-delay="0.15" overlay-class-name="wo-tip-240">
            <template slot="title">
              达标率 = 已完成验收工单数 ÷ 计划总工单数 × 100%，按小时更新。
            </template>
            <a-icon type="question-circle" class="wo-th-help" />
          </a-tooltip>
        </span>

        <!-- 多人堆叠头像 + Popover（保留 150ms 移出宽限期） -->
        <template slot="members" slot-scope="list">
          <div class="wo-avatar-stack">
            <a-avatar
              v-for="m in (list || []).slice(0, 3)"
              :key="m.code"
              size="small"
              class="wo-mini-avatar"
            >
              {{ m.initial }}
            </a-avatar>
            <a-popover v-if="list && list.length > 3" trigger="hover" :mouse-leave-delay="0.15">
              <template slot="content">
                <div class="wo-member-grid">
                  <div v-for="m in list" :key="m.code" class="wo-member-item">
                    <a-avatar size="small" class="wo-mini-avatar">{{ m.initial }}</a-avatar>
                    <div>
                      <div class="wo-m-name">{{ m.name }}</div>
                      <div class="wo-m-code">{{ m.code }}</div>
                    </div>
                  </div>
                </div>
              </template>
              <a-tag class="wo-more-pill">+{{ list.length - 3 }} ▾</a-tag>
            </a-popover>
            <span v-if="!list || list.length === 0">—</span>
          </div>
        </template>

        <!-- 超长文本 300ms Tooltip -->
        <template slot="ellipsis" slot-scope="text">
          <a-tooltip v-if="text" :mouse-enter-delay="0.3" :title="text">
            <span class="wo-ellipsis">{{ text }}</span>
          </a-tooltip>
          <span v-else>—</span>
        </template>

        <!-- 四语义状态（取消/跳过用灰不用红） -->
        <template slot="status" slot-scope="st">
          <span class="wo-status-cell">
            <span class="wo-status-dot" :style="{ background: statusMeta(st).color }" />
            <span>{{ statusMeta(st).label }}</span>
          </span>
        </template>

        <!-- 操作列：≤3 平铺，>3 纵向省略号 ⋮ 收纳 -->
        <template slot="action" slot-scope="text, record">
          <div class="wo-action-cell" @click.stop>
            <a @click="$emit('open-detail', record)">详情</a>
            <a v-if="!record.disabled" @click="$emit('edit', record)">编辑</a>
            <a-popconfirm
              v-if="!record.disabled"
              title="确定删除该条记录吗？"
              ok-text="确定"
              cancel-text="取消"
              @confirm="handleDelete(record)"
            >
              <a class="wo-danger-link">删除</a>
            </a-popconfirm>
            <a-dropdown v-if="!record.disabled" trigger="['hover','click']">
              <a-icon type="more" class="wo-more-icon" />
              <a-menu slot="overlay">
                <a-menu-item @click="handleCopy(record.id)">复制单号</a-menu-item>
                <a-menu-item @click="$emit('view-log', record)">操作日志</a-menu-item>
              </a-menu>
            </a-dropdown>
          </div>
        </template>
      </a-table>
    </div>

    <!-- ④ 合计行与底部分页器（右对齐距右/底 24px） -->
    <div class="wo-summary-row">
      <span>本页合计（共 {{ records.length }} 条）</span>
      <span class="wo-num" style="color: var(--wo-brand); font-weight: 600;">
        结算总额：¥ {{ totalFeeFormatted }}
      </span>
    </div>
    <div class="wo-pagination-wrap">
      <a-pagination
        :current="pagination.current"
        :page-size="pagination.size"
        :total="pagination.total"
        :page-size-options="['10', '20', '50', '100']"
        show-size-changer
        show-quick-jumper
        :show-total="total => `共 ${total} 条`"
        @change="onPageChange"
        @showSizeChange="onSizeChange"
      />
    </div>
  </div>
</template>

<script>
// 示例数据严格遵守化用名铁律：员工A / emp001，严禁真实姓名
export default {
  name: 'StandardListPage',
  data() {
    return {
      loading: false,
      filterExpanded: false,
      density: 'default',
      selectedRowKeys: [],
      query: { keyword: '', shiftType: undefined, status: undefined, ownerCode: '', dateRange: [] },
      pagination: { current: 1, size: 20, total: 2 },
      records: [
        {
          id: 'PB-2026120801',
          teamName: '电解运行甲1班',
          shiftLabel: '白班',
          members: [
            { initial: 'A', name: '员工A', code: 'emp001' },
            { initial: 'B', name: '员工B', code: 'emp002' },
            { initial: 'C', name: '员工C', code: 'emp003' },
            { initial: 'D', name: '员工D', code: 'emp004' },
          ],
          remark: '1010~1013 槽阳极异常紧急加换极作业，已完成巡检复核',
          rate: 96.5,
          feeAmount: 12480.0,
          status: 'DONE',
        },
        {
          id: 'PB-2026120802',
          teamName: '焙烧2甲班',
          shiftLabel: '夜班',
          members: [{ initial: 'E', name: '员工E', code: 'emp005' }],
          remark: '',
          rate: 78.0,
          feeAmount: 9850.5,
          status: 'IN_PROGRESS',
        },
      ],
    };
  },
  computed: {
    columns() {
      return [
        { title: '排班编号', dataIndex: 'id', width: 160, fixed: 'left' },
        { title: '班组', dataIndex: 'teamName', width: 160 },
        { title: '班次', dataIndex: 'shiftLabel', width: 90 },
        { title: '关联人员', dataIndex: 'members', width: 170, scopedSlots: { customRender: 'members' } },
        { title: '作业说明', dataIndex: 'remark', width: 220, scopedSlots: { customRender: 'ellipsis' } },
        {
          dataIndex: 'rate',
          width: 130,
          align: 'right',
          sorter: (a, b) => a.rate - b.rate,
          slots: { title: 'rateTitle' },
          customRender: val => (val != null ? `${val.toFixed(1)}%` : '—'),
        },
        {
          title: '结算工费(元)',
          dataIndex: 'feeAmount',
          width: 140,
          align: 'right',
          sorter: (a, b) => a.feeAmount - b.feeAmount,
          customRender: val => (val != null ? `¥ ${Number(val).toFixed(2)}` : '—'),
        },
        { title: '状态', dataIndex: 'status', width: 110, scopedSlots: { customRender: 'status' } },
        { title: '操作', key: 'action', width: 160, fixed: 'right', scopedSlots: { customRender: 'action' } },
      ];
    },
    rowSelection() {
      return {
        selectedRowKeys: this.selectedRowKeys,
        onChange: keys => { this.selectedRowKeys = keys; },
        getCheckboxProps: record => ({ props: { disabled: Boolean(record.disabled) } }),
      };
    },
    totalFeeFormatted() {
      const sum = this.records.reduce((acc, r) => acc + (Number(r.feeAmount) || 0), 0);
      return sum.toLocaleString('zh-CN', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    },
  },
  methods: {
    statusMeta(st) {
      const map = {
        IN_PROGRESS: { label: '进行中', color: 'var(--wo-status-info)' },
        DONE: { label: '已完成', color: 'var(--wo-status-success)' },
        PENDING: { label: '待执行', color: 'var(--wo-status-neutral)' },
        CANCELLED: { label: '已取消', color: 'var(--wo-status-neutral)' },
        ABNORMAL: { label: '异常', color: 'var(--wo-status-error)' },
      };
      return map[st] || { label: '—', color: 'var(--wo-status-neutral)' };
    },
    customRow(record) {
      return {
        on: {
          click: () => this.$emit('open-detail', record),
        },
      };
    },
    async fetchPage() {
      this.loading = true;
      try {
        // 对接 Spring Boot + MyBatis-Plus: axios.get('/api/schedule/page', { params: { current, size, ...query } })
        await new Promise(r => setTimeout(r, 200));
      } finally {
        this.loading = false;
      }
    },
    handleSearch() {
      this.pagination.current = 1;
      this.fetchPage();
    },
    handleReset() {
      this.query = { keyword: '', shiftType: undefined, status: undefined, ownerCode: '', dateRange: [] };
      this.handleSearch();
    },
    onPageChange(page) { this.pagination.current = page; this.fetchPage(); },
    onSizeChange(current, size) { this.pagination.current = 1; this.pagination.size = size; this.fetchPage(); },
    handleDelete(record) {
      this.records = this.records.filter(r => r.id !== record.id);
      this.$message.success('删除成功');
    },
    handleBatchConfirm() { this.$message.success(`已批量确定 ${this.selectedRowKeys.length} 项`); this.selectedRowKeys = []; },
    handleBatchDelete() { this.$message.success('批量删除成功'); this.selectedRowKeys = []; },
    handleExport() { this.$message.info('正在导出数据...'); },
    handleCopy(id) { this.$message.success(`已复制单号：${id}`); },
  },
};
</script>

<style scoped>
.wo-list-page { flex: 1; min-height: 0; display: flex; flex-direction: column; }
.wo-filter-section {
  padding: 16px 24px;
  border-bottom: 1px solid var(--wo-border-section-divider);
}
.wo-filter-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(220px, 1fr)) auto;
  gap: 12px 20px;
  align-items: center;
}
@media (min-width: 1600px) {
  .wo-filter-grid { grid-template-columns: repeat(4, minmax(220px, 1fr)) auto; }
}
.wo-filter-grid /deep/ .ant-form-item { display: flex; margin-right: 0; width: 100%; }
.wo-filter-grid /deep/ .ant-form-item-control-wrapper { flex: 1; }
.wo-filter-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 8px;
  padding-left: 24px;
}
.wo-expand-link { margin-right: 4px; font-size: 13px; }

.wo-toolbar {
  padding: 12px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.wo-toolbar.is-batch {
  background: var(--wo-brand-bg-subtle);
  border-bottom: 1px solid var(--wo-brand-focus-ring);
}
.wo-toolbar-left, .wo-toolbar-right { display: flex; align-items: center; gap: 8px; }
.wo-batch-count { color: var(--wo-brand); font-weight: 600; font-size: 13px; }

.wo-table-body-wrap { flex: 1; min-height: 0; overflow: auto; padding: 0 24px; }
.wo-density-compact /deep/ .ant-table-tbody > tr > td { padding-top: 8px; padding-bottom: 8px; }
.wo-density-comfortable /deep/ .ant-table-tbody > tr > td { padding-top: 20px; padding-bottom: 20px; }

.wo-th-help { margin-left: 4px; color: var(--wo-text-tertiary); cursor: help; }
.wo-ellipsis { display: block; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.wo-avatar-stack { display: inline-flex; align-items: center; gap: 4px; }
.wo-mini-avatar { background: var(--wo-brand-bg-subtle); color: var(--wo-brand); font-size: 11px; font-weight: 600; }
.wo-more-pill { cursor: pointer; margin: 0; }
.wo-member-grid { display: grid; grid-template-columns: repeat(3, 128px); gap: 8px; max-height: 220px; overflow-y: auto; }
.wo-member-item { display: flex; align-items: center; gap: 6px; padding: 6px; border-radius: 4px; background: var(--wo-bg-subtle); }
.wo-m-name { font-size: 12px; font-weight: 600; color: var(--wo-text-heading); }
.wo-m-code { font-size: 11px; color: var(--wo-text-tertiary); }

.wo-status-cell { display: inline-flex; align-items: center; gap: 6px; }
.wo-status-dot { width: 6px; height: 6px; border-radius: 999px; }
.wo-action-cell { display: inline-flex; align-items: center; gap: 10px; white-space: nowrap; }
.wo-danger-link { color: var(--wo-status-error); }
.wo-more-icon { cursor: pointer; color: var(--wo-text-secondary); }

.wo-summary-row {
  margin: 0 24px;
  height: 40px;
  padding: 0 16px;
  background: var(--wo-table-header-bg);
  border-top: 1px solid var(--wo-border-default);
  border-bottom: 1px solid var(--wo-border-default);
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 13px;
}
.wo-pagination-wrap {
  padding: 16px 24px 24px;
  display: flex;
  justify-content: flex-end;
}
</style>
