<template>
  <!-- PC 工单详情唯一容器：706px 无蒙层只读 ⇄ 1196px 局部蒙层双栏；编排见 references/detail-page-assembly.md -->
  <div
    v-if="visible"
    :class="['wo-detail-layer', { 'is-sidebar-collapsed': sidebarCollapsed }]"
  >
    <!-- 局部蒙层：仅可编辑模块宽态 1196px 开启，覆盖内容区而不遮顶栏(48)/侧栏(208|56)/页签(40) -->
    <div
      v-if="expanded && !readonly"
      class="wo-detail-mask"
      @click="handleMaskClick"
    />

    <div :class="['wo-detail-panel', { 'is-wide': expanded && !readonly }]">
    <!-- 1. 工单头部（固定置顶） -->
    <div class="wo-d-head">
      <div v-if="drillStack.length" class="wo-d-drill-bar">
        <a @click="handleDrillBack"><a-icon type="left" /> 返回上一单（{{ drillStack[drillStack.length - 1] }}）</a>
      </div>
      <div class="wo-d-head-top">
        <div class="wo-d-title-grp">
          <h2 class="wo-d-title">{{ order.title || '工单详情' }}</h2>
          <a-tag v-if="order.typeLabel" color="default">{{ order.typeLabel }}</a-tag>
          <a-tag :color="statusTagColor">{{ statusLabel }}</a-tag>
          <span class="wo-d-code wo-tabular">
            {{ order.id || '—' }}
            <a-icon type="copy" class="wo-copy" title="复制单号" @click="copyOrderId" />
          </span>
        </div>
        <div class="wo-d-actions">
          <template v-if="!readonly">
            <a-button v-if="!expanded" type="primary" size="small" @click="expanded = true">
              {{ isTerminal ? '展开全览' : '展开编辑' }}
            </a-button>
            <a-button v-else size="small" class="wo-btn-secondary" @click="handleCollapse">
              收起预览
            </a-button>
          </template>
          <a-button type="link" size="small" icon="close" @click="handleClose" />
        </div>
      </div>

      <div class="wo-d-meta">
        <span>工单号 <b>{{ order.id || '—' }}</b></span>
        <span>创建人 <b>{{ order.creatorName || '管理员' }}</b></span>
        <span>创建时间 <b>{{ order.createdAt || '—' }}</b></span>
        <span>{{ order.org || '—' }}</span>
      </div>

      <!-- 窄态摘要条：仅双态可编辑模块展示；纯只读单态固定 706px 不展示 -->
      <div v-if="!expanded && !readonly" class="wo-d-narrow-bar">
        <div>
          执行人：<a @click="expanded = true">{{ executorSummary }}</a>
          <span class="wo-sep">|</span>
          结果摘要：<b>{{ summaryText }}</b>
          <span class="wo-sep">|</span>
          关联工单：<a @click="expanded = true">{{ relatedList.length }} 条</a>
        </div>
        <span class="wo-narrow-hint">只读速览 · 无底栏</span>
      </div>
    </div>

    <!-- 2. 内容工作区：灰底 + 左主栏 / 右辅栏两块白面 -->
    <div class="wo-d-body">
      <div class="wo-d-left">
        <!-- ① 任务信息：m02 属性 + m03 作用对象 + m04 任务要求 -->
        <section class="wo-d-section">
          <header class="wo-d-sec-hd">
            <h3>基本信息与作用对象</h3>
            <span>设备系统字段直读</span>
          </header>

          <div :class="['wo-kv-grid', expanded ? 'cols-3' : 'cols-2']">
            <div v-for="(kv, i) in attrsList" :key="'a' + i" class="wo-kv">
              <span class="k">{{ kv[0] }}</span>
              <span class="v">{{ kv[1] || '—' }}</span>
            </div>
          </div>

          <div v-if="order.target" class="wo-obj-card">
            <div class="wo-obj-main">
              <span class="wo-obj-ico">设</span>
              <div>
                <div class="wo-obj-name">{{ order.target.name }}</div>
                <div class="wo-obj-sub">{{ order.target.code }} · {{ order.target.meta }}</div>
              </div>
            </div>
            <div class="wo-obj-kv">
              <div v-for="(t, i) in order.target.kv || []" :key="'t' + i">
                <b>{{ t[1] || '—' }}</b>
                <span>{{ t[0] }}</span>
              </div>
            </div>
          </div>

          <table v-if="requirements.length" class="wo-d-table">
            <thead>
              <tr><th style="width:132px">任务要求与检查项</th><th>内容 / 执行标准</th></tr>
            </thead>
            <tbody>
              <tr v-for="(r, i) in requirements" :key="'r' + i">
                <td class="strong">{{ r[0] }}</td>
                <td>{{ r[1] || '—' }}</td>
              </tr>
            </tbody>
          </table>
        </section>

        <!-- ② 执行过程：m05 时间轴 / m06 过程度量 / m07 证据照片（无可用 Tab 时整节不渲染） -->
        <section v-if="visibleProcTabs.length" class="wo-d-section">
          <header class="wo-d-sec-hd">
            <h3>执行过程</h3>
            <span>横向 Tab 切换 · 节省纵向空间</span>
          </header>

          <div v-if="visibleProcTabs.length > 1" class="wo-proc-tabs">
            <button
              v-for="t in visibleProcTabs"
              :key="t.key"
              :class="['wo-proc-tab', { active: activeProc === t.key }]"
              @click="procTab = t.key"
            >
              {{ t.label }}
            </button>
          </div>

          <!-- m05 动态时间轴 -->
          <div v-if="activeProc === 'timeline'">
            <div v-if="!timelineItems.length" class="wo-empty-box">暂无时间节点记录</div>
            <ol v-else class="wo-timeline">
              <li
                v-for="(n, i) in timelineItems"
                :key="n.id || i"
                :class="['wo-tl-item', n.state]"
              >
                <span class="wo-tl-dot">
                  <a-icon v-if="n.state === 'done'" type="check" />
                  <template v-else>{{ i + 1 }}</template>
                </span>
                <div class="wo-tl-label">{{ n.label }}</div>
                <div class="wo-tl-person">{{ n.person || '待指派' }}</div>
              </li>
            </ol>
          </div>

          <!-- m06 过程度量 -->
          <div v-else-if="activeProc === 'metrics'">
            <div v-if="kpis.length > 1" class="wo-kpi-strip">
              <div v-for="(k, i) in kpis" :key="'k' + i" class="wo-kpi">
                <span>{{ k[0] }}</span>
                <b>{{ k[1] }}</b>
              </div>
            </div>

            <div v-for="(m, i) in metrics" :key="'m' + i">
              <div class="wo-sub-title">{{ m.title }}</div>
              <div class="wo-kv-grid cols-2">
                <div v-for="(f, j) in m.fields" :key="'f' + j" class="wo-kv">
                  <span class="k">{{ f[0] }}</span>
                  <span class="v">{{ f[1] || '—' }}</span>
                </div>
              </div>
            </div>

            <div v-for="(tb, i) in tables" :key="'tb' + i">
              <div class="wo-sub-title">
                {{ tb.title }}
                <span class="wo-sub-note">共 {{ (tb.rows || []).length }} 行</span>
              </div>
              <div class="wo-table-scroll">
                <table class="wo-d-table">
                  <thead>
                    <tr>
                      <th
                        v-for="(c, ci) in tb.cols"
                        :key="ci"
                        :class="{ num: isNumCol(c) }"
                      >{{ c }}</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-if="!(tb.rows || []).length">
                      <td :colspan="tb.cols.length" class="wo-td-empty">暂无数据</td>
                    </tr>
                    <tr v-for="(row, ri) in tb.rows" :key="ri">
                      <td
                        v-for="(cell, ci) in row"
                        :key="ci"
                        :class="{ num: isNumCol(tb.cols[ci]) }"
                      >{{ cell || '—' }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <div v-if="!kpis.length && !metrics.length && !tables.length" class="wo-empty-box">
              暂无过程度量数据
            </div>
          </div>

          <!-- m07 证据照片与附件 -->
          <div v-else-if="activeProc === 'photos'">
            <div v-if="!photos.length" class="wo-empty-box">暂未上传现场照片或附件</div>
            <div v-else class="wo-ph-row">
              <div v-for="(p, i) in photos" :key="'ph' + i" class="wo-ph">
                <div :class="['wo-ph-img', { none: !p.count }]">
                  <a-icon type="picture" />
                </div>
                <div class="wo-ph-cap">
                  {{ p.label }}<template v-if="p.count"> · {{ p.count }} 张</template>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ③ 判定结论与评价结算（m10 + m11）：业务不适用（hasAcceptance === false）时整块隐藏 -->
        <section v-if="order.hasAcceptance !== false" class="wo-d-section">
          <header class="wo-d-sec-hd">
            <h3>判定结论与评价结算</h3>
            <span>结果闭环区</span>
          </header>

          <div v-if="order.grade" class="wo-gauge-wrap">
            <div class="wo-gauge ok">{{ order.grade.letter }}</div>
            <div>
              <b>验收结论：{{ order.grade.letter }}</b>
              <div class="wo-gauge-note">{{ order.grade.note }}</div>
            </div>
          </div>

          <p v-if="order.conclusion" class="wo-conclusion">{{ order.conclusion }}</p>

          <div v-if="!order.grade && !order.conclusion" class="wo-empty-box">
            工单尚未产生验收与评级结论
          </div>
        </section>

        <!-- ④ 处理动态与编辑记录（m13）：只读工单不渲染 -->
        <section v-if="canEdit" class="wo-d-section">
          <header class="wo-d-sec-hd">
            <h3>处理动态与编辑记录</h3>
            <span>编辑留痕可追溯</span>
          </header>

          <div class="wo-log-tabs">
            <button
              v-for="t in logTabs"
              :key="t.key"
              :class="['wo-log-tab', { active: logFilter === t.key }]"
              @click="logFilter = t.key"
            >{{ t.label }}</button>
          </div>

          <div v-if="!filteredLogs.length" class="wo-empty-box">
            暂无{{ logFilter === 'all' ? '' : logLabel }}记录
          </div>
          <div v-for="(l, i) in filteredLogs" :key="'l' + i" class="wo-log-item">
            <b>{{ l.actor }}</b> {{ l.content }}
            <span v-if="l.type === 'edit'" class="wo-log-edit">编辑</span>
            <div class="wo-log-time">{{ l.time }}</div>
          </div>
        </section>

        <!-- 窄态：右辅栏三块折落主栏，信息不丢；轻量工单无右栏数据时不渲染 -->
        <template v-if="!expanded && hasRightColumn">
          <section class="wo-d-section">
            <header class="wo-d-sec-hd"><h3>执行人（{{ executors.length }}）</h3><span>只读</span></header>
            <div v-if="!executors.length" class="wo-empty-box">暂未指派执行人</div>
            <div v-for="(ex, i) in executors" :key="'ex' + i" class="wo-actor">
              <span class="wo-av">{{ (ex.name || '').slice(-1) }}</span>
              <div>
                <div class="wo-actor-name">{{ ex.name }}</div>
                <div class="wo-actor-role">
                  {{ ex.role }}<template v-if="ex.code"> · {{ ex.code }}</template>
                </div>
              </div>
            </div>
          </section>

          <section v-if="payList.length" class="wo-d-section">
            <header class="wo-d-sec-hd"><h3>计价 / 工时</h3><span>只读</span></header>
            <div v-for="(p, i) in payList" :key="'p' + i" class="wo-pay-row">
              <span>{{ p[0] }}<em v-if="p[1]">{{ p[1] }}</em></span>
              <b>{{ p[2] }}</b>
            </div>
          </section>

          <section v-if="relatedList.length" class="wo-d-section">
            <header class="wo-d-sec-hd"><h3>关联工单（{{ relatedList.length }}）</h3><span>只读</span></header>
            <div v-for="(rel, i) in relatedList" :key="'rel' + i" class="wo-related">
              <a @click="handleDrillDown(rel.id)">{{ rel.id }}</a>
              <div class="wo-related-sub">{{ rel.title }}</div>
            </div>
          </section>
        </template>
      </div>

      <!-- 3. 右辅栏 273px（仅可编辑模块宽态；三块均空时自动隐藏并通栏展示） -->
      <aside v-if="expanded && !readonly && hasRightColumn" class="wo-d-right">
        <section class="wo-d-section">
          <header class="wo-d-sec-hd">
            <h3>执行人（{{ executors.length }}）</h3>
            <span class="wo-sec-act">设备系统推送 · 只读</span>
          </header>
          <div v-if="!executors.length" class="wo-empty-box">暂未指派执行人</div>
          <div v-for="(ex, i) in executors" :key="'rex' + i" class="wo-actor">
            <span class="wo-av">{{ (ex.name || '').slice(-1) }}</span>
            <div>
              <div class="wo-actor-name">{{ ex.name }}</div>
              <div class="wo-actor-role">
                {{ ex.role }}<template v-if="ex.code"> · {{ ex.code }}</template>
              </div>
            </div>
          </div>
        </section>

        <section v-if="payList.length" class="wo-d-section">
          <header class="wo-d-sec-hd"><h3>计价 / 工时</h3><span class="wo-sec-act">设备系统口径</span></header>
          <div v-for="(p, i) in payList" :key="'rpay' + i" class="wo-pay-row">
            <span>{{ p[0] }}<em v-if="p[1]">{{ p[1] }}</em></span>
            <b>{{ p[2] }}</b>
          </div>
        </section>

        <section class="wo-d-section">
          <header class="wo-d-sec-hd"><h3>关联工单（{{ relatedList.length }}）</h3><span class="wo-sec-act">只读</span></header>
          <div v-if="!relatedList.length" class="wo-empty-box">暂无关联工单</div>
          <div v-for="(rel, i) in relatedList" :key="'rrel' + i" class="wo-related">
            <a @click="handleDrillDown(rel.id)">{{ rel.id }}</a>
            <div class="wo-related-sub">{{ rel.title }}</div>
          </div>
        </section>
      </aside>
    </div>

    <!-- 4. 页脚（仅可编辑宽态存在真实提交动作时渲染；纯只读单态与终态无底栏） -->
    <div v-if="expanded && canEdit" class="wo-d-footer is-submit">
      <span class="wo-foot-note">修改仅作用于本工单，提交后写入处理动态</span>
      <a-button class="wo-btn-secondary" @click="handleCollapse">取消</a-button>
      <a-button type="primary" :loading="submitting" @click="handleSave">确定</a-button>
    </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WorkOrderDetailDrawer',
  props: {
    visible: { type: Boolean, default: false },
    readonly: { type: Boolean, default: false },
    sidebarCollapsed: { type: Boolean, default: false },
    maskClosable: { type: Boolean, default: true }, // 仅对只读/终态宽态生效；可编辑态强制禁点蒙层关闭
    dirty: { type: Boolean, default: false }, // 宽态存在未保存修改时开启，收起/关闭/Esc 触发二次确认
    order: {
      type: Object,
      /* 以下为示例占位数据；接入时一律替换为接口真实字段，不得补造 */
      default: () => ({
        id: 'GD-20261208-001',
        title: '检修任务详情',
        typeLabel: '检修',
        status: 'IN_PROGRESS',
        creatorName: '管理员',
        createdAt: '2026-12-08 08:30',
        org: '示例饲料厂',
        summaryText: '预算 1,860.00 元',
        attrs: [
          ['检修类别', '计划性设备检修'],
          ['计划开工', '2026-12-08 08:30'],
          ['责任专业', '机械'],
          ['是否紧急', '常规计划'],
          ['停电联锁', '已挂停电牌'],
          ['领料状态', '已出库 2 项'],
        ],
        target: {
          name: '一号原料磨主减速机',
          code: '设备 102-YL-008',
          meta: '安装位置：原料车间一层',
          kv: [['ABC 分类', 'A'], ['重要程度', '二级'], ['生产组织', '示例饲料厂']],
        },
        requirements: [
          ['技术等级', 'I 级'],
          ['检修工作内容', '更换磨损轴承与油封，联轴器对中找正'],
          ['验收指标', '空载试车 30 分钟无异常'],
        ],
        timeline: [
          { id: 't1', label: '派单下发', person: '员工A', state: 'done' },
          { id: 't2', label: '停电挂牌', person: '员工A', state: 'done' },
          { id: 't3', label: '检修完工', person: '员工B', state: 'done' },
          { id: 't4', label: '提交验收', person: '待指派', state: 'cur' },
        ],
        kpis: [['耗时', '3.2 小时'], ['领用备件', '2 项'], ['试车温度', '46 ℃']],
        metrics: [
          {
            title: '检修记录',
            fields: [
              ['开始时间', '2026-12-08 08:35'],
              ['结束时间', '2026-12-08 11:40'],
              ['停机时长', '3.1 小时'],
              ['对中偏差', '0.03 mm'],
            ],
          },
        ],
        tables: [
          {
            title: '备件与工序',
            cols: ['名称', '规格型号', '数量', '金额(元)'],
            rows: [
              ['调心滚子轴承', '22226', '2 套', '260.00'],
              ['耐高温骨架油封', '氟胶标准件', '4 件', '80.00'],
            ],
          },
        ],
        photos: [{ label: '检修前', count: 1 }, { label: '检修后', count: 1 }],
        conclusion: '试车 46℃ 合格，工完料净，等待点检验收。',
        grade: { letter: 'A', note: '验收人 员工C · 2026-12-08 11:55' },
        executors: [
          { name: '员工B', code: 'emp002', role: '主修' },
          { name: '员工A', code: 'emp001', role: '辅修' },
        ],
        pay: [
          ['标准检修包干工时', '4.0 工时 × 65.00 元/时', '260.00 元'],
          ['备件金额', '2 项', '340.00 元'],
        ],
        relatedOrders: [
          { id: 'WB-XQ-20261206-0091', title: '轴承异响消缺单', status: '已完成' },
        ],
        logs: [
          { time: '2026-12-08 08:30', actor: '设备管理系统', type: 'op', content: '推送工单快照，平台只读建单' },
          { time: '2026-12-08 11:55', actor: '员工B', type: 'op', content: '上传检修对比照并提交验收' },
          { time: '2026-12-08 09:10', actor: '管理员', type: 'edit', content: '补充停电挂牌核对信息' },
        ],
      }),
    },
  },
  data() {
    return {
      expanded: false,
      submitting: false,
      procTab: 'metrics',
      logFilter: 'all',
      drillStack: [], // 关联工单原地钻取回退栈
    };
  },
  computed: {
    isTerminal() {
      return ['DONE', 'CANCELLED'].includes(this.order.status);
    },
    canEdit() {
      return !this.readonly && this.expanded && !this.isTerminal;
    },
    hasRightColumn() {
      return this.executors.length > 0 || this.payList.length > 0 || this.relatedList.length > 0;
    },
    statusLabel() {
      const map = { IN_PROGRESS: '进行中', DONE: '已完成', PENDING: '待执行', CANCELLED: '已取消', ABNORMAL: '异常' };
      return map[this.order.status] || '—';
    },
    statusTagColor() {
      const map = { IN_PROGRESS: 'blue', DONE: 'green', PENDING: 'default', CANCELLED: 'default', ABNORMAL: 'red' };
      return map[this.order.status] || 'default';
    },
    procTabs() {
      return [
        { key: 'timeline', label: '动态时间轴' },
        { key: 'metrics', label: '过程度量' },
        { key: 'photos', label: '证据照片与附件' },
      ];
    },
    /* 只保留有内容的 Tab；只剩一个时不显示页签条 */
    visibleProcTabs() {
      return this.procTabs.filter(t => {
        if (t.key === 'timeline') return this.timelineItems.length > 0;
        if (t.key === 'metrics') return this.kpis.length > 0 || this.metrics.length > 0 || this.tables.length > 0;
        if (t.key === 'photos') return this.photos.length > 0;
        return true;
      });
    },
    activeProc() {
      const keys = this.visibleProcTabs.map(t => t.key);
      return keys.includes(this.procTab) ? this.procTab : (keys[0] || '');
    },
    logTabs() {
      return [
        { key: 'all', label: '全部' },
        { key: 'op', label: '操作' },
        { key: 'edit', label: '编辑' },
      ];
    },
    logLabel() {
      const map = { op: '操作', edit: '编辑' };
      return map[this.logFilter] || '';
    },
    attrsList() {
      return (this.order.attrs || []).filter(kv => this.hasVal(kv && kv[1]));
    },
    requirements() {
      return this.order.requirements || [];
    },
    kpis() {
      return (this.order.kpis || []).filter(k => this.hasVal(k && k[1]));
    },
    metrics() {
      return (this.order.metrics || [])
        .map(m => ({
          ...m,
          fields: (m.fields || []).filter(f => this.hasVal(f && f[1])),
        }))
        .filter(m => m.fields.length > 0);
    },
    tables() {
      return this.order.tables || [];
    },
    photos() {
      return this.order.photos || [];
    },
    executors() {
      return this.order.executors || [];
    },
    payList() {
      return this.order.pay || [];
    },
    relatedList() {
      return this.order.relatedOrders || [];
    },
    timelineItems() {
      return this.order.timeline || [];
    },
    filteredLogs() {
      const list = this.order.logs || [];
      if (this.logFilter === 'all') return list;
      return list.filter(l => l.type === this.logFilter);
    },
    executorSummary() {
      const list = this.executors;
      if (!list.length) return '未指派';
      return list.length > 1 ? `${list[0].name} 等 ${list.length} 人` : list[0].name;
    },
    summaryText() {
      if (this.order.summaryText) return this.order.summaryText;
      if (this.order.grade && this.order.grade.letter) return `验收 ${this.order.grade.letter}`;
      return this.statusLabel;
    },
  },
  watch: {
    order: {
      immediate: true,
      handler() {
        this.procTab = 'metrics';
        this.logFilter = 'all';
      },
    },
  },
  mounted() {
    window.addEventListener('keydown', this.handleKeydown);
  },
  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeydown);
  },
  methods: {
    hasVal(v) {
      if (v === null || v === undefined) return false;
      const s = String(v).trim();
      return s !== '' && s !== '—';
    },
    isNumCol(colName) {
      return /金额|单价|费用|预算|数量|工时|占比/.test(colName || '');
    },
    copyOrderId() {
      const text = this.order.id || '';
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(
          () => this.$message.success(`已复制：${text}`),
          () => this.$message.warning('复制失败，请手动选择单号'),
        );
      } else {
        this.$message.success(`已复制：${text}`);
      }
    },
    confirmDiscard(onConfirm) {
      if (!this.canEdit || !this.dirty) {
        onConfirm();
        return;
      }
      this.$confirm({
        title: '存在未保存修改',
        content: '离开将丢失当前未保存的内容，是否确认放弃？',
        okText: '确定',
        okType: 'danger',
        cancelText: '取消',
        onOk: onConfirm,
      });
    },
    handleKeydown(e) {
      if (!this.visible || e.key !== 'Escape') return;
      this.handleClose();
    },
    handleDrillDown(targetId) {
      if (this.order.id && this.order.id !== targetId) {
        this.drillStack.push(this.order.id);
      }
      this.$emit('drill-down', targetId);
    },
    handleDrillBack() {
      const prevId = this.drillStack.pop();
      if (prevId) this.$emit('drill-down', prevId);
    },
    handleCollapse() {
      this.confirmDiscard(() => {
        this.expanded = false;
      });
    },
    handleMaskClick() {
      // 可编辑态含填写项，严格禁止点击蒙层关闭
      if (this.canEdit || !this.maskClosable) return;
      this.handleClose();
    },
    handleClose() {
      this.confirmDiscard(() => {
        this.expanded = false;
        this.drillStack = [];
        this.$emit('close');
      });
    },
    async handleSave() {
      const ratioSum = this.executors.reduce((s, e) => s + Number(e.ratio || 0), 0);
      if (this.executors.length > 0 && this.executors.some(e => e.ratio !== undefined) && ratioSum !== 100) {
        this.$message.error('执行人占比合计必须等于 100%');
        return;
      }
      this.submitting = true;
      try {
        await new Promise(r => setTimeout(r, 300));
        this.$message.success('保存成功');
        this.$emit('saved', { id: this.order.id });
      } finally {
        this.submitting = false;
      }
    },
  },
};
</script>

<style scoped>
/* 局部工作区层：锚定内容区（不遮挡顶栏 48px / 页签 40px / 侧栏 208px|56px） */
.wo-detail-layer {
  position: fixed;
  top: calc(var(--wo-topbar-h, 48px) + var(--wo-tabbar-h, 40px));
  left: var(--wo-sidebar-w, 208px);
  right: 0;
  bottom: 0;
  z-index: var(--wo-z-detail, 30);
  pointer-events: none;
}
.wo-detail-layer.is-sidebar-collapsed {
  left: var(--wo-sidebar-collapsed-w, 56px);
}
.wo-detail-mask {
  position: absolute;
  inset: 0;
  background: var(--wo-bg-mask, rgba(0, 0, 0, 0.45));
  pointer-events: auto;
  animation: woDetailMaskFade var(--wo-dur-base, 250ms) ease;
}
@keyframes woDetailMaskFade {
  from { opacity: 0; }
  to { opacity: 1; }
}
.wo-detail-panel {
  position: absolute;
  top: 16px;
  right: 16px;
  bottom: 16px;
  width: min(706px, calc(100% - 32px));
  background: var(--wo-bg-detail-shell, #f2f3f5);
  border: 1px solid rgba(0, 0, 0, 0.08);
  border-radius: 8px;
  box-shadow: 0 12px 36px rgba(15, 23, 42, 0.14);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  z-index: 1;
  pointer-events: auto;
  transition: width var(--wo-dur-drawer, 600ms) var(--wo-ease-standard, cubic-bezier(0.22, 1, 0.36, 1));
}
.wo-detail-panel.is-wide { width: min(1196px, calc(100% - 32px)); }
.wo-d-drill-bar { margin-bottom: 6px; font-size: 12px; }
.wo-d-drill-bar a { color: var(--wo-brand, #0e5ce3); cursor: pointer; }

/* 1. 头部 */
.wo-d-head {
  flex-shrink: 0;
  background: var(--wo-bg-canvas, #fff);
  padding: 14px 20px;
  border-bottom: 1px solid var(--wo-border-default, #e0e4eb);
}
.wo-d-head-top { display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; }
.wo-d-title-grp { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; min-width: 0; }
.wo-d-title { font-size: 18px; font-weight: 700; color: var(--wo-text-heading, #1f2633); margin: 0; line-height: 26px; }
.wo-d-code {
  display: inline-flex; align-items: center; gap: 4px; height: 22px; padding: 0 6px;
  border-radius: 3px; background: var(--wo-bg-subtle, #f8f9fb);
  font-size: 12px; color: var(--wo-text-secondary, #5c677a);
}
.wo-copy { color: var(--wo-brand, #0e5ce3); cursor: pointer; }
.wo-d-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
.wo-d-meta {
  margin-top: 6px; display: flex; gap: 16px; flex-wrap: wrap;
  font-size: 12px; color: var(--wo-text-tertiary, #7c8698);
}
.wo-d-meta b { font-weight: 400; color: var(--wo-text-secondary, #5c677a); }
.wo-d-narrow-bar {
  margin-top: 10px; padding: 7px 12px; border-radius: 4px;
  background: var(--wo-bg-subtle, #f8f9fb); font-size: 12px; color: var(--wo-text-secondary, #5c677a);
  display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;
}
.wo-d-narrow-bar a { color: var(--wo-brand, #0e5ce3); cursor: pointer; }
.wo-sep { margin: 0 10px; color: #c9cdd4; }
.wo-narrow-hint { color: var(--wo-text-tertiary, #7c8698); }

/* 2. 主体：灰底 + 两块通透白面 */
.wo-d-body {
  flex: 1; min-height: 0; overflow: auto; padding: 12px;
  display: flex; gap: 12px; align-items: flex-start;
  background: var(--wo-bg-detail-shell, #f2f3f5);
}
.wo-d-left {
  flex: 1; min-width: 0; background: #fff; border-radius: 6px; padding: 20px 24px;
  display: flex; flex-direction: column; gap: 24px;
}
.wo-d-right {
  width: 273px; flex-shrink: 0; background: #fff; border-radius: 6px; padding: 20px 18px;
  display: flex; flex-direction: column; gap: 24px;
}

/* 分节：留白 + 轻顶线，不套白卡 */
.wo-d-section { padding: 0; }
.wo-d-section + .wo-d-section { padding-top: 20px; border-top: 1px solid rgba(0, 0, 0, 0.06); }
.wo-d-sec-hd {
  display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 12px;
}
.wo-d-sec-hd h3 {
  margin: 0; font-size: 14px; font-weight: 700; color: var(--wo-text-heading, #1f2633);
  padding-left: 8px; border-left: 3px solid var(--wo-brand, #0e5ce3); line-height: 1.2;
}
.wo-d-sec-hd > span { font-size: 12px; color: var(--wo-text-tertiary, #7c8698); }
.wo-sec-act { font-size: 12px; color: var(--wo-brand, #0e5ce3); }

/* 任务属性 / 度量 KV */
.wo-kv-grid { display: grid; gap: 10px 20px; }
.wo-kv-grid.cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.wo-kv-grid.cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.wo-kv { display: flex; gap: 8px; font-size: 13px; min-width: 0; }
.wo-kv .k { color: var(--wo-text-tertiary, #7c8698); flex-shrink: 0; min-width: 68px; }
.wo-kv .v { color: var(--wo-text-primary, #454e5f); flex: 1; min-width: 0; word-break: break-all; }

/* 横条对象卡 */
.wo-obj-card {
  margin: 14px 0; padding: 12px 16px; border-radius: 6px; background: var(--wo-bg-subtle, #f8f9fb);
  display: flex; align-items: center; justify-content: space-between; gap: 14px; flex-wrap: wrap;
}
.wo-obj-main { display: flex; align-items: center; gap: 10px; min-width: 0; }
.wo-obj-ico {
  width: 34px; height: 34px; border-radius: 8px; flex-shrink: 0;
  background: var(--wo-brand-bg-subtle, #ebf2ff); color: var(--wo-brand, #0e5ce3);
  display: grid; place-items: center; font-weight: 700; font-size: 14px;
}
.wo-obj-name { font-size: 13.5px; font-weight: 600; color: var(--wo-text-heading, #1f2633); }
.wo-obj-sub { font-size: 11.5px; color: var(--wo-text-tertiary, #7c8698); margin-top: 2px; }
.wo-obj-kv { display: flex; gap: 22px; flex-wrap: wrap; }
.wo-obj-kv div b { display: block; font-size: 13px; font-weight: 600; color: var(--wo-text-heading, #1f2633); }
.wo-obj-kv div span { font-size: 11px; color: var(--wo-text-tertiary, #7c8698); }

/* 详情内表格：无外框，数值列右对齐 */
.wo-d-table { width: 100%; border-collapse: collapse; font-size: 12.5px; }
.wo-d-table th {
  background: var(--wo-table-header-bg, #f7f8fa); color: var(--wo-text-secondary, #5c677a);
  font-weight: 600; text-align: left; padding: 9px 12px; white-space: nowrap;
}
.wo-d-table td {
  padding: 10px 12px; border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  color: var(--wo-text-primary, #454e5f); white-space: nowrap;
}
.wo-d-table tbody tr:last-child td { border-bottom: none; }
.wo-d-table .strong { font-weight: 600; }
.wo-d-table th.num, .wo-d-table td.num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
.wo-table-scroll { overflow: auto; }
.wo-td-empty { text-align: center; color: var(--wo-text-tertiary, #7c8698); padding: 24px 0 !important; }

/* 过程 Tab */
.wo-proc-tabs { display: flex; gap: 16px; border-bottom: 1px solid var(--wo-border-default, #e0e4eb); margin-bottom: 12px; }
.wo-proc-tab {
  border: none; background: none; padding: 6px 0; margin-bottom: -1px; cursor: pointer;
  font-size: 13px; color: var(--wo-text-secondary, #5c677a);
  border-bottom: 2px solid transparent;
}
.wo-proc-tab.active { color: var(--wo-brand, #0e5ce3); font-weight: 600; border-bottom-color: var(--wo-brand, #0e5ce3); }

/* KPI 条 */
.wo-kpi-strip { display: grid; grid-template-columns: repeat(auto-fit, minmax(112px, 1fr)); gap: 10px; margin-bottom: 14px; }
.wo-kpi { background: var(--wo-bg-subtle, #f8f9fb); border-radius: 6px; padding: 10px 14px; min-width: 0; }
.wo-kpi span { display: block; font-size: 11.5px; color: var(--wo-text-tertiary, #7c8698); }
.wo-kpi b {
  display: block; margin-top: 2px; font-size: 18px; font-weight: 700;
  color: var(--wo-text-heading, #1f2633);
  font-variant-numeric: tabular-nums;
}
.wo-sub-title { font-size: 12.5px; font-weight: 700; color: var(--wo-text-heading, #1f2633); margin: 14px 0 8px; }
.wo-sub-note { margin-left: 8px; font-weight: 400; color: var(--wo-text-tertiary, #7c8698); }

/* 里程碑 */
.wo-timeline { display: flex; align-items: flex-start; list-style: none; margin: 0; padding: 4px 0 0; }
.wo-tl-item { flex: 1; text-align: center; position: relative; min-width: 0; }
.wo-tl-item::after {
  content: ""; position: absolute; top: 8px; left: 50%; width: 100%; height: 2px;
  background: var(--wo-border-default, #e0e4eb); z-index: 0;
}
.wo-tl-item:last-child::after { display: none; }
.wo-tl-item.done::after { background: var(--wo-brand, #0e5ce3); }
.wo-tl-dot {
  position: relative; z-index: 1; width: 16px; height: 16px; border-radius: 50%;
  display: inline-flex; align-items: center; justify-content: center;
  background: var(--wo-brand, #0e5ce3); color: #fff; font-size: 10px;
}
.wo-tl-item.todo .wo-tl-dot, .wo-tl-item.cur .wo-tl-dot {
  background: #fff; border: 1px solid var(--wo-border-default, #e0e4eb);
  color: var(--wo-text-tertiary, #7c8698);
}
.wo-tl-item.cur .wo-tl-dot { border-color: var(--wo-brand, #0e5ce3); color: var(--wo-brand, #0e5ce3); }
.wo-tl-label { margin-top: 6px; font-size: 12px; font-weight: 600; color: var(--wo-text-primary, #454e5f); }
.wo-tl-person { margin-top: 2px; font-size: 11px; color: var(--wo-text-tertiary, #7c8698); }

/* 照片 */
.wo-ph-row { display: flex; gap: 12px; flex-wrap: wrap; }
.wo-ph { width: 72px; }
.wo-ph-img {
  width: 72px; height: 72px; border-radius: 6px; cursor: zoom-in;
  background: var(--wo-bg-subtle, #f8f9fb); color: var(--wo-text-tertiary, #7c8698);
  display: grid; place-items: center;
}
.wo-ph-img.none { background: var(--wo-bg-disabled, #f5f6f8); color: #b0b8c7; cursor: default; }
.wo-ph-cap {
  margin-top: 6px; font-size: 11.5px; color: var(--wo-text-tertiary, #7c8698);
  text-align: center; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
}

/* 结论与评级 */
.wo-gauge-wrap { display: flex; align-items: center; gap: 16px; margin-bottom: 12px; }
.wo-gauge {
  width: 56px; height: 56px; border-radius: 50%; flex-shrink: 0;
  display: grid; place-items: center; font-size: 20px; font-weight: 700;
}
.wo-gauge.ok { background: var(--wo-status-success-bg, #e6f7f4); color: var(--wo-status-success, #05b091); }
.wo-gauge-note { margin-top: 2px; font-size: 12px; color: var(--wo-text-tertiary, #7c8698); }
.wo-conclusion {
  margin: 10px 0 0; padding: 10px 12px; border-radius: 4px;
  background: var(--wo-bg-subtle, #f8f9fb); font-size: 12.5px; line-height: 20px;
  color: var(--wo-text-primary, #454e5f);
}

/* 处理动态 */
.wo-log-tabs { display: flex; gap: 6px; margin-bottom: 10px; }
.wo-log-tab {
  border: none; cursor: pointer; padding: 3px 12px; border-radius: 99px;
  background: var(--wo-bg-subtle, #f8f9fb); font-size: 12px; color: var(--wo-text-secondary, #5c677a);
}
.wo-log-tab.active { background: var(--wo-brand-bg-subtle, #ebf2ff); color: var(--wo-brand, #0e5ce3); font-weight: 600; }
.wo-log-item { padding: 8px 0; border-bottom: 1px solid rgba(0, 0, 0, 0.04); font-size: 12.5px; color: var(--wo-text-primary, #454e5f); }
.wo-log-item:last-child { border-bottom: none; }
.wo-log-item b { color: var(--wo-text-heading, #1f2633); }
.wo-log-edit {
  margin-left: 4px; padding: 1px 5px; border-radius: 3px; font-size: 10.5px;
  background: var(--wo-status-warning-bg, #fff8e6); color: var(--wo-status-warning, #d97706);
}
.wo-log-time { margin-top: 2px; font-size: 11px; color: var(--wo-text-tertiary, #7c8698); }

/* 执行人 / 计价 / 关联 */
.wo-actor {
  display: flex; align-items: center; gap: 8px;
  padding: 8px 0; border-bottom: 1px solid rgba(0, 0, 0, 0.04);
}
.wo-actor:last-child { border-bottom: none; }
.wo-av {
  width: 26px; height: 26px; border-radius: 50%; flex-shrink: 0;
  display: grid; place-items: center; font-size: 12px; font-weight: 600;
  background: var(--wo-brand-bg-subtle, #ebf2ff); color: var(--wo-brand, #0e5ce3);
}
.wo-actor-name { font-size: 12.5px; font-weight: 600; color: var(--wo-text-heading, #1f2633); }
.wo-actor-role { margin-top: 1px; font-size: 11px; color: var(--wo-text-tertiary, #7c8698); }
.wo-pay-row {
  display: flex; justify-content: space-between; gap: 8px; padding: 8px 0;
  border-bottom: 1px solid rgba(0, 0, 0, 0.04); font-size: 12.5px;
}
.wo-pay-row:last-child { border-bottom: none; }
.wo-pay-row span { color: var(--wo-text-tertiary, #7c8698); }
.wo-pay-row em { display: block; font-style: normal; font-size: 11px; }
.wo-pay-row b { color: var(--wo-brand, #0e5ce3); text-align: right; }
.wo-related { padding: 7px 9px; border-radius: 4px; background: var(--wo-bg-subtle, #f8f9fb); margin-bottom: 6px; font-size: 12px; }
.wo-related a { color: var(--wo-brand, #0e5ce3); font-weight: 600; }
.wo-related-sub { margin-top: 2px; color: var(--wo-text-secondary, #5c677a); }

.wo-empty-box {
  padding: 20px; border-radius: 6px; text-align: center;
  background: var(--wo-bg-subtle, #f8f9fb); color: var(--wo-text-tertiary, #7c8698); font-size: 12px;
}

/* 4. 页脚 */
.wo-d-footer {
  flex-shrink: 0; height: var(--wo-detail-footer-readonly-h, 56px); padding: 0 24px;
  background: var(--wo-bg-canvas, #fff); border-top: 1px solid var(--wo-border-default, #e0e4eb);
  display: flex; align-items: center; justify-content: flex-end; gap: 8px;
}
.wo-d-footer.is-submit { height: var(--wo-detail-footer-h, 64px); }
.wo-foot-note { margin-right: auto; font-size: 12px; color: var(--wo-text-tertiary, #7c8698); }
</style>
