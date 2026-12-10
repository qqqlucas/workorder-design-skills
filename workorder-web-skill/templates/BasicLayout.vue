<template>
  <!-- 集团 WEB 端四区标准布局：48px 顶栏 + 208/56px 侧栏 + 40px 页签栏 + 16px 单白卡内容区 -->
  <a-layout class="wo-basic-layout">
    <!-- ① 顶部导航 (48px) -->
    <a-layout-header class="wo-topbar">
      <div class="wo-topbar-left">
        <span class="wo-brand-mark">◆ 企业集团</span>
        <span class="wo-vsep" />
        <span class="wo-app-title">用工管理系统</span>
      </div>
      <div class="wo-topbar-right">
        <a-badge :dot="unreadCount > 0">
          <a-icon type="bell" class="wo-top-icon" @click="$emit('open-notice')" />
        </a-badge>
        <span class="wo-vsep" />
        <a class="wo-top-link" @click="$emit('open-feedback')">问题反馈</a>
        <span class="wo-vsep" />
        <a-dropdown>
          <span class="wo-user-entry">
            <a-avatar size="small" class="wo-user-avatar">管</a-avatar>
            <span>{{ currentUser.name }}</span>
            <a-icon type="down" style="font-size: 11px;" />
          </span>
          <a-menu slot="overlay">
            <a-menu-item key="profile">个人设置</a-menu-item>
            <a-menu-divider />
            <a-menu-item key="logout">退出登录</a-menu-item>
          </a-menu>
        </a-dropdown>
      </div>
    </a-layout-header>

    <a-layout class="wo-shell-body">
      <!-- ② 左侧导航 (208px 可折叠至 56px) -->
      <a-layout-sider
        v-model="collapsed"
        :width="208"
        :collapsed-width="56"
        theme="light"
        class="wo-sidebar"
      >
        <a-menu
          mode="inline"
          :selected-keys="[activeKey]"
          :default-open-keys="['shift']"
          class="wo-side-menu"
          @click="handleMenuClick"
        >
          <a-menu-item key="home">
            <a-icon type="home" />
            <span>首页</span>
          </a-menu-item>
          <a-sub-menu key="shift">
            <span slot="title">
              <a-icon type="schedule" />
              <span>班务管理</span>
            </span>
            <a-menu-item key="schedule-list">班次排班列表</a-menu-item>
            <a-menu-item key="handover-list">交接班记录</a-menu-item>
            <a-menu-item key="borrow-list">人员借调</a-menu-item>
          </a-sub-menu>
          <a-sub-menu key="system">
            <span slot="title">
              <a-icon type="setting" />
              <span>系统管理</span>
            </span>
            <a-menu-item key="account-list">账号管理</a-menu-item>
            <a-menu-item key="role-list">角色管理</a-menu-item>
          </a-sub-menu>
        </a-menu>
        <div class="wo-sidebar-footer">
          <a-icon
            :type="collapsed ? 'menu-unfold' : 'menu-fold'"
            class="wo-collapse-trigger"
            @click="collapsed = !collapsed"
          />
        </div>
      </a-layout-sider>

      <a-layout class="wo-right-column">
        <!-- ③ 导航页签栏 (40px · 首页悬停无关闭 / 其他页签悬停出 × / 右侧下拉) -->
        <div class="wo-tabbar">
          <div class="wo-tabbar-list">
            <div
              v-for="tab in visitedViews"
              :key="tab.key"
              :class="['wo-nav-tab', { active: tab.key === activeKey }]"
              @click="handleSelectTab(tab.key)"
            >
              <span>{{ tab.title }}</span>
              <a-icon
                v-if="tab.closable"
                type="close"
                class="wo-tab-close"
                @click.stop="handleCloseTab(tab.key)"
              />
            </div>
          </div>
          <a-dropdown placement="bottomRight">
            <span class="wo-tab-more"><a-icon type="down" /></span>
            <a-menu slot="overlay" @click="handleTabMenu">
              <a-menu-item key="refresh">刷新页面</a-menu-item>
              <a-menu-item key="closeOthers">关闭其它</a-menu-item>
              <a-menu-item key="closeAll">关闭全部</a-menu-item>
            </a-menu>
          </a-dropdown>
        </div>

        <!-- ④ 内容区域 (#F2F3F5 底色 · 四周严格 16px 间距 · 单张通体白卡) -->
        <a-layout-content class="wo-content-viewport">
          <div class="wo-content-white-card">
            <slot />
          </div>
        </a-layout-content>
      </a-layout>
    </a-layout>
  </a-layout>
</template>

<script>
// 模板基于 Vue 2 + ant-design-vue + Vuex 3（可替换为 mapState / mapMutations）
export default {
  name: 'BasicLayout',
  data() {
    return {
      collapsed: false,
      unreadCount: 0,
      currentUser: { name: '管理员', code: 'admin001' },
      activeKey: 'schedule-list',
      visitedViews: [
        { key: 'home', title: '首页', closable: false },
        { key: 'schedule-list', title: '班次排班列表', closable: true },
      ],
      menuTitleMap: {
        home: '首页',
        'schedule-list': '班次排班列表',
        'handover-list': '交接班记录',
        'borrow-list': '人员借调',
        'account-list': '账号管理',
        'role-list': '角色管理',
      },
    };
  },
  methods: {
    handleMenuClick({ key }) {
      if (!this.visitedViews.some(v => v.key === key)) {
        this.visitedViews.push({
          key,
          title: this.menuTitleMap[key] || key,
          closable: key !== 'home',
        });
      }
      this.activeKey = key;
      this.$emit('route-change', key);
    },
    handleSelectTab(key) {
      this.activeKey = key;
      this.$emit('route-change', key);
    },
    handleCloseTab(key) {
      const idx = this.visitedViews.findIndex(v => v.key === key);
      if (idx === -1) return;
      this.visitedViews.splice(idx, 1);
      if (this.activeKey === key) {
        this.activeKey = this.visitedViews[Math.max(0, idx - 1)].key;
      }
    },
    handleTabMenu({ key }) {
      if (key === 'refresh') {
        this.$emit('refresh-current', this.activeKey);
      } else if (key === 'closeOthers') {
        this.visitedViews = this.visitedViews.filter(v => !v.closable || v.key === this.activeKey);
      } else if (key === 'closeAll') {
        this.visitedViews = this.visitedViews.filter(v => !v.closable);
        this.activeKey = 'home';
      }
    },
  },
};
</script>

<style scoped>
.wo-basic-layout { height: 100vh; overflow: hidden; background: var(--wo-bg-page); }
.wo-topbar {
  height: var(--wo-topbar-h);
  line-height: var(--wo-topbar-h);
  padding: 0 16px;
  background: var(--wo-bg-canvas);
  border-bottom: 1px solid var(--wo-border-divider-subtle);
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.wo-topbar-left, .wo-topbar-right { display: flex; align-items: center; gap: 12px; }
.wo-brand-mark { font-weight: 700; color: #C1323A; font-size: 15px; }
.wo-vsep { width: 1px; height: 16px; background: var(--wo-border-default); display: inline-block; }
.wo-app-title { font-size: 16px; font-weight: 500; color: #000; }
.wo-top-icon { font-size: 16px; cursor: pointer; color: var(--wo-text-primary); }
.wo-top-link { color: var(--wo-text-primary); font-size: 14px; }
.wo-user-entry { display: inline-flex; align-items: center; gap: 6px; cursor: pointer; }
.wo-user-avatar { background: var(--wo-brand-bg-subtle); color: var(--wo-brand); font-weight: 600; }

.wo-shell-body { flex: 1; min-height: 0; overflow: hidden; }
.wo-sidebar { border-right: 1px solid var(--wo-border-divider-subtle); display: flex; flex-direction: column; }
.wo-sidebar /deep/ .ant-layout-sider-children { display: flex; flex-direction: column; height: 100%; }
.wo-side-menu { flex: 1; overflow-y: auto; border-right: 0; }
.wo-sidebar-footer {
  height: 44px;
  border-top: 1px solid var(--wo-border-divider-subtle);
  padding: 0 18px;
  display: flex;
  align-items: center;
}
.wo-collapse-trigger { font-size: 16px; color: var(--wo-text-secondary); cursor: pointer; }

.wo-right-column { flex: 1; min-width: 0; display: flex; flex-direction: column; overflow: hidden; }
.wo-tabbar {
  height: var(--wo-tabbar-h);
  background: var(--wo-bg-canvas);
  border-bottom: 1px solid var(--wo-border-divider-subtle);
  padding: 0 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.wo-tabbar-list { display: flex; align-items: center; overflow-x: auto; }
.wo-nav-tab {
  height: 28px;
  padding: 0 12px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: var(--wo-text-primary);
  cursor: pointer;
  position: relative;
  border-radius: 4px;
}
.wo-nav-tab + .wo-nav-tab::before {
  content: "";
  position: absolute;
  left: 0;
  top: 6px;
  bottom: 6px;
  width: 1px;
  background: var(--wo-border-default);
}
.wo-nav-tab.active { color: var(--wo-brand); font-weight: 500; }
.wo-tab-close { font-size: 10px; opacity: 0; color: var(--wo-text-tertiary); transition: opacity 0.12s; }
.wo-nav-tab:hover .wo-tab-close, .wo-nav-tab.active .wo-tab-close { opacity: 1; }
.wo-tab-more { width: 28px; height: 28px; display: inline-flex; align-items: center; justify-content: center; cursor: pointer; }

.wo-content-viewport {
  flex: 1;
  min-height: 0;
  padding: var(--wo-page-gutter);
  background: var(--wo-bg-page);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.wo-content-white-card {
  flex: 1;
  min-height: 0;
  background: var(--wo-bg-canvas);
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
}
</style>
