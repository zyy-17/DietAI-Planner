<template>
  <div class="app">
    <header class="header">
      <button v-if="isMobile" type="button" class="mobile-menu-btn" aria-label="打开菜单" @click="mobileNavOpen = true">
        ☰
      </button>
      <div class="logo">🌿 <b>智慧膳食</b></div>
      <nav v-if="!isMobile">
        <span v-for="m in topMenus" :key="m.key"
          :class="{ active: activeTopModule === m.key }"
          @click="router.push(m.path)">
          {{ m.icon }} {{ m.name }}
        </span>
      </nav>
      <div class="user-area">
        <el-dropdown @command="handleCommand">
          <span class="user-info">
            <span class="bell-icon">🔔</span>
            <el-avatar :size="28" :src="userStore.avatarUrl || undefined" :icon="UserFilled" />
            <span class="user-label">{{ userStore.username }}</span>
          </span>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item command="profile">👤 个人中心</el-dropdown-item>
              <el-dropdown-item command="settings">⚙️ 系统设置</el-dropdown-item>
              <el-dropdown-item v-if="userStore.role === 'admin'" command="admin">🛠️ 管理后台</el-dropdown-item>
              <el-dropdown-item command="logout" divided>🚪 退出登录</el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>
    </header>

    <!-- 手机/平板端抽屉导航 -->
    <el-drawer
      v-if="isMobile"
      v-model="mobileNavOpen"
      direction="ltr"
      :size="260"
      title="🌿 智慧膳食"
      class="dietai-nav-drawer"
    >
      <div class="drawer-section-title">主模块</div>
      <div v-for="m in topMenus" :key="m.key"
        class="side-item"
        :class="{ selected: activeTopModule === m.key }"
        @click="navAndClose(m.path)">
        <span class="side-icon">{{ m.icon }}</span>
        <span class="side-name">{{ m.name }}</span>
      </div>
      <template v-if="currentSideMenus.length > 0">
        <div class="drawer-section-title">{{ currentModuleTitle }}</div>
        <div v-for="m in currentSideMenus" :key="m.path"
          class="side-item"
          :class="{ selected: isSideActive(m.path) }"
          @click="navAndClose(m.path)">
          <span class="side-icon">{{ m.icon }}</span>
          <span class="side-name">{{ m.name }}</span>
        </div>
      </template>
      <div class="drawer-section-title">更多</div>
      <div v-for="item in auxLinks" :key="item.path"
        class="side-item"
        :class="{ selected: isAuxActive(item.key) }"
        @click="navAndClose(item.path)">
        <span class="side-icon">{{ item.icon }}</span>
        <span class="side-name">{{ item.name }}</span>
      </div>
    </el-drawer>

    <div class="layout">
      <aside v-if="!hideSidebar && !isMobile" :class="{ collapsed: sidebarCollapsed }">
        <div class="side-section" v-if="currentSideMenus.length > 0">
          <div v-if="!sidebarCollapsed" class="section-title">{{ currentModuleTitle }}</div>
          <div v-for="m in currentSideMenus" :key="m.path"
            class="side-item"
            :class="{ selected: isSideActive(m.path) }"
            @click="router.push(m.path)">
            <span class="side-icon">{{ m.icon }}</span>
            <span v-if="!sidebarCollapsed" class="side-name">{{ m.name }}</span>
          </div>
        </div>

        <div class="side-aux">
          <div v-for="item in auxLinks" :key="item.path"
            class="side-item aux-item"
            :class="{ selected: isAuxActive(item.key) }"
            @click="router.push(item.path)">
            <span class="side-icon">{{ item.icon }}</span>
            <span v-if="!sidebarCollapsed" class="side-name">{{ item.name }}</span>
          </div>
        </div>

        <div class="side-bottom" v-if="!sidebarCollapsed">
          健康饮食<br>从今天开始 🌱
        </div>

        <div class="collapse-btn" @click="sidebarCollapsed = !sidebarCollapsed">
          {{ sidebarCollapsed ? '▶' : '◀' }}
        </div>
      </aside>

      <main class="main-content">
        <router-view />
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useUserStore } from '../stores/user'
import { UserFilled } from '@element-plus/icons-vue'
import api from '../utils/api'

const router = useRouter()
const route = useRoute()
const userStore = useUserStore()

const topMenus = [
  { key: 'today', name: '今日饮食', icon: '🏠', path: '/today' },
  { key: 'mealplan', name: '食谱', icon: '🍲', path: '/meal-plan' },
  { key: 'records', name: '饮食记录', icon: '📋', path: '/records' },
  { key: 'nutrition', name: '营养分析', icon: '📊', path: '/nutrition' },
  { key: 'chat', name: 'AI饮食助手', icon: '🤖', path: '/chat' }
]

const sideMenusMap = {
  today: [
    { name: '今日概览', path: '/today', icon: '🏠' },
    { name: '早餐', path: '/today/breakfast', icon: '🍳' },
    { name: '午餐', path: '/today/lunch', icon: '🥗' },
    { name: '晚餐', path: '/today/dinner', icon: '🍗' },
    { name: '加餐', path: '/today/snack', icon: '🍎' },
    { name: 'AI今日建议', path: '/today/ai-suggest', icon: '🤖' }
  ],
  mealplan: [
    { name: '我的食谱', path: '/meal-plan', icon: '🍲' },
    { name: '食谱广场', path: '/meal-plan/square', icon: '🏛️' }
  ],
  records: [
    { name: '历史记录', path: '/records', icon: '📅' },
    { name: '周记录', path: '/records/week', icon: '📆' },
    { name: '月记录', path: '/records/month', icon: '🗓️' },
    { name: '条件查询', path: '/records/search', icon: '🔍' },
    { name: '饮食统计', path: '/records/stats', icon: '📊' }
  ],
  nutrition: [
    { name: '今日营养', path: '/nutrition', icon: '📊' },
    { name: '营养趋势', path: '/nutrition/trend', icon: '📈' },
    { name: '体重体脂', path: '/nutrition/body-metrics', icon: '⚖️' },
    { name: '营养素分析', path: '/nutrition/nutrients', icon: '🥩' },
    { name: '热量分析', path: '/nutrition/calorie', icon: '🔥' },
    { name: '目标完成度', path: '/nutrition/goal', icon: '🎯' },
    { name: '营养报告', path: '/nutrition/report', icon: '📄' }
  ],
  // AI 饮食助手：所有模式共用同一个模型，不再提供预设方案入口
  chat: []
}

const moduleTitleMap = {
  today: '🏠 今日饮食',
  mealplan: '🍲 食谱',
  records: '📋 饮食记录',
  nutrition: '📊 营养分析',
  chat: '🤖 AI饮食助手'
}

const auxLinks = [
  { key: 'foods', name: '食物库', icon: '🍱', path: '/foods' },
  { key: 'profile', name: '个人中心', icon: '👤', path: '/profile' },
  { key: 'settings', name: '系统设置', icon: '⚙️', path: '/settings' }
]

const activeTopModule = computed(() => {
  const path = route.path
  if (path.startsWith('/today')) return 'today'
  if (path.startsWith('/meal-plan')) return 'mealplan'
  if (path.startsWith('/records')) return 'records'
  if (path.startsWith('/nutrition')) return 'nutrition'
  if (path.startsWith('/chat')) return 'chat'
  return 'today'
})

const currentModuleTitle = computed(() => moduleTitleMap[activeTopModule.value] || '🏠 今日饮食')

const currentSideMenus = computed(() => sideMenusMap[activeTopModule.value] || [])

// AI 饮食助手页面自带三栏布局（会话 / 对话 / 今日营养），不需要外层左侧导航
const hideSidebar = computed(() => activeTopModule.value === 'chat')

const sidebarCollapsed = ref(false)
const isMobile = ref(false)
const mobileNavOpen = ref(false)
let mql = null

function syncViewport() {
  isMobile.value = mql ? mql.matches : window.innerWidth <= 900
  if (!isMobile.value) mobileNavOpen.value = false
}

function navAndClose(path) {
  mobileNavOpen.value = false
  router.push(path)
}

function isSideActive(path) {
  return route.path === path
}

function isAuxActive(key) {
  const path = route.path
  if (key === 'foods') return path.startsWith('/foods')
  if (key === 'profile') return path.startsWith('/profile')
  if (key === 'settings') return path.startsWith('/settings')
  return false
}

onMounted(async () => {
  mql = window.matchMedia('(max-width: 900px)')
  syncViewport()
  mql.addEventListener?.('change', syncViewport)
  window.addEventListener('resize', syncViewport)
  if (userStore.token && !userStore.avatarUrl) {
    userStore.fetchProfile()
  }
  if (userStore.token) {
    await userStore.fetchAndApplyTheme()
    try {
      const data = await api.get('/user/settings')
      if (data) sidebarCollapsed.value = data.collapsedSidebar ?? false
    } catch (e) {}
  }
  window.addEventListener('settings-changed', onSettingsChanged)
})

onUnmounted(() => {
  mql?.removeEventListener?.('change', syncViewport)
  window.removeEventListener('resize', syncViewport)
  window.removeEventListener('settings-changed', onSettingsChanged)
})

function onSettingsChanged() {
  const val = localStorage.getItem('sidebarCollapsed')
  if (val !== null) sidebarCollapsed.value = val === '1'
}

function handleCommand(command) {
  if (command === 'logout') {
    userStore.logout()
    router.push('/login')
  } else if (command === 'profile') {
    router.push('/profile')
  } else if (command === 'settings') {
    router.push('/settings')
  } else if (command === 'admin') {
    router.push('/admin')
  }
}
</script>

<style scoped>
.app { min-height: 100vh; background: #f4f7fa; color: #244b6b; font-family: "Microsoft YaHei", Arial, sans-serif; }
.header { height: 70px; background: #fff; border-bottom: 1px solid #e8edf2; display: flex; align-items: center; padding: 0 28px; }
.logo { width: 190px; font-size: 22px; color: #173f63; white-space: nowrap; }
.logo b { color: #2589ee; }
nav { height: 100%; display: flex; }
nav span { min-width: 105px; height: 100%; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 14px; color: #55738d; transition: all 0.2s; }
nav span:hover { color: #2789ed; }
nav span.active { color: #2589ee; background: #eef7ff; border-bottom: 3px solid #3292f3; }
.user-area { margin-left: auto; }
.user-info { display: flex; align-items: center; gap: 8px; cursor: pointer; color: #55738d; font-size: 14px; }
.layout { display: flex; }
aside { width: 200px; min-height: calc(100vh - 70px); background: #fff; padding: 16px 10px; position: relative; border-right: 1px solid #e8edf2; display: flex; flex-direction: column; overflow-y: auto; transition: width 0.2s; }
aside.collapsed { width: 60px; padding: 16px 6px; }

.side-section { margin-bottom: 12px; }
.section-title { font-size: 12px; color: #8ea1af; padding: 0 15px 8px; font-weight: 600; letter-spacing: 1px; }

.side-item { height: 42px; border-radius: 8px; padding: 0 15px; display: flex; align-items: center; color: #55738d; cursor: pointer; margin-bottom: 4px; font-size: 13px; transition: all 0.2s; white-space: nowrap; }
.side-item:hover { background: #edf7ff; color: #2789ed; }
.side-item.selected { background: #e6f3ff; color: #2589ee; font-weight: 600; }
.side-icon { flex-shrink: 0; font-size: 16px; }
.side-name { margin-left: 6px; overflow: hidden; text-overflow: ellipsis; }
aside.collapsed .side-item { justify-content: center; padding: 0; }

.side-aux { margin-top: auto; padding-top: 12px; border-top: 1px solid #eef2f6; }
.aux-item { height: 38px; font-size: 13px; }

.side-bottom { padding: 16px 15px 8px; color: #69beb6; line-height: 1.8; font-size: 12px; }
.collapse-btn { position: absolute; bottom: 12px; right: 8px; width: 24px; height: 24px; border-radius: 4px; background: #eef2f6; color: #55738d; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 10px; transition: all 0.2s; }
.collapse-btn:hover { background: #dce4ec; color: #2789ed; }
.main-content { flex: 1; min-width: 0; overflow-y: auto; overflow-x: hidden; }

.mobile-menu-btn {
  border: 1px solid #e2e8f0;
  background: #f8fafc;
  color: #244b6b;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  font-size: 18px;
  line-height: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-right: 10px;
  cursor: pointer;
  flex-shrink: 0;
}

.drawer-section-title {
  font-size: 11.5px;
  color: #8ea1af;
  padding: 12px 12px 6px;
  font-weight: 600;
  letter-spacing: 0.05em;
}

@media (max-width: 900px) {
  .header { height: 56px; padding: 0 12px; }
  .logo { width: auto; font-size: 18px; }
  .bell-icon { display: none; }
}

@media (max-width: 600px) {
  .user-label { display: none; }
}
</style>

<style>
html.dark .app { background: #1a1a2e; color: #c8d6e5; }
html.dark .header { background: #16213e; border-bottom-color: #2a3a5c; }
html.dark .logo { color: #c8d6e5; }
html.dark nav span { color: #8ea1af; }
html.dark nav span:hover { color: #74b9ff; }
html.dark nav span.active { color: #74b9ff; background: #1e3a5f; border-bottom-color: #74b9ff; }
html.dark .user-info { color: #8ea1af; }
html.dark aside { background: #16213e; border-right-color: #2a3a5c; }
html.dark .section-title { color: #636e72; }
html.dark .side-item { color: #8ea1af; }
html.dark .side-item:hover { background: #1e3a5f; color: #74b9ff; }
html.dark .side-item.selected { background: #1e3a5f; color: #74b9ff; }
html.dark .side-aux { border-top-color: #2a3a5c; }
html.dark .side-bottom { color: #636e72; }
html.dark .main-content { background: #1a1a2e; }
html.dark .el-card { background: #16213e; border-color: #2a3a5c; color: #c8d6e5; }
html.dark .el-card__header { border-bottom-color: #2a3a5c; color: #c8d6e5; }
html.dark .el-table { background: #16213e; color: #c8d6e5; }
html.dark .el-table tr { background: #16213e; }
html.dark .el-table--striped .el-table__body tr.el-table__row--striped { background: #1a2744; }
html.dark .el-table th.el-table__cell { background: #1a2744; color: #c8d6e5; }
html.dark .el-table td.el-table__cell { border-bottom-color: #2a3a5c; }
html.dark .el-form-item__label { color: #c8d6e5; }
html.dark .el-input__wrapper { background: #1a2744; box-shadow: 0 0 0 1px #2a3a5c inset; }
html.dark .el-input__inner { color: #c8d6e5; }
html.dark .el-select .el-input__wrapper { background: #1a2744; }
html.dark .el-dialog { background: #16213e; }
html.dark .el-dialog__header { color: #c8d6e5; }
html.dark .el-descriptions__body { background: #16213e; }
html.dark .el-descriptions__label { color: #8ea1af; }
html.dark .el-descriptions__content { color: #c8d6e5; }
html.dark .el-statistic__head { color: #8ea1af; }
html.dark .el-statistic__content { color: #c8d6e5; }
html.dark .el-radio__label { color: #c8d6e5; }
html.dark .el-switch__label { color: #8ea1af; }
html.dark .el-button--default { background: #1a2744; border-color: #2a3a5c; color: #c8d6e5; }
html.dark .el-text { color: #c8d6e5; }
html.dark .el-link { color: #74b9ff; }
html.dark .el-tag { border-color: #2a3a5c; }
html.dark .el-divider { border-color: #2a3a5c; }
html.dark .el-progress__text { color: #c8d6e5; }
html.dark .el-timeline-item__content { color: #c8d6e5; }
html.dark .el-timeline-item__timestamp { color: #8ea1af; }
html.dark .el-empty__description p { color: #8ea1af; }
html.dark .el-alert { background: #1a2744; border-color: #2a3a5c; }
html.dark .el-alert__title { color: #c8d6e5; }
html.dark .el-menu { background: #16213e; }
html.dark .el-menu-item { color: #8ea1af; }
html.dark .el-tabs__item { color: #8ea1af; }
html.dark .el-tabs__item.is-active { color: #74b9ff; }
html.dark .el-breadcrumb__inner { color: #8ea1af; }
html.dark .el-page-header__title { color: #c8d6e5; }
html.dark .el-tooltip__trigger { color: #c8d6e5; }
html.dark .el-checkbox__label { color: #c8d6e5; }
html.dark .el-pager li { background: #1a2744; color: #8ea1af; }
html.dark .el-pager li.is-active { color: #74b9ff; }
html.dark .el-pagination button { background: #1a2744; color: #8ea1af; }
html.dark .el-dropdown-menu { background: #16213e; border-color: #2a3a5c; }
html.dark .el-dropdown-menu__item { color: #c8d6e5; }
html.dark .el-dropdown-menu__item:hover { background: #1e3a5f; color: #74b9ff; }
html.dark .el-popover { background: #16213e; border-color: #2a3a5c; }
html.dark .el-message-box { background: #16213e; border-color: #2a3a5c; }
html.dark .el-message-box__title { color: #c8d6e5; }
html.dark .el-message-box__message p { color: #c8d6e5; }
html.dark .el-time-panel { background: #16213e; border-color: #2a3a5c; }
html.dark .el-date-editor { background: #1a2744; }
html.dark .el-picker-panel { background: #16213e; border-color: #2a3a5c; }
html.dark .el-calendar-table td { color: #c8d6e5; }
html.dark .el-input-number { background: #1a2744; }
html.dark .el-textarea__inner { background: #1a2744; color: #c8d6e5; border-color: #2a3a5c; }
html.dark .el-select-dropdown { background: #16213e; border-color: #2a3a5c; }
html.dark .el-select-dropdown__item { color: #c8d6e5; }
html.dark .el-select-dropdown__item.hover { background: #1e3a5f; }
html.dark .el-select-dropdown__item.selected { color: #74b9ff; }
html.dark .el-radio-button__inner { background: #1a2744; border-color: #2a3a5c; color: #c8d6e5; }
html.dark .el-radio-button__original-radio:checked + .el-radio-button__inner { background: #2589ee; border-color: #2589ee; color: #fff; }
html.dark .el-switch.is-checked .el-switch__core { background: #2589ee; border-color: #2589ee; }
html.dark .el-time-picker__panel { background: #16213e; }
html.dark .el-picker-panel__body { background: #16213e; }
html.dark .el-date-table td .el-date-table__cell { color: #c8d6e5; }
html.dark .el-date-table td.current .el-date-table__cell { color: #74b9ff; }
html.dark .el-date-picker__header { color: #c8d6e5; }
html.dark .el-date-picker__header-label { color: #c8d6e5; }
html.dark .el-day-editor { background: #1a2744; }
html.dark .el-col { color: #c8d6e5; }
html.dark .el-row { color: #c8d6e5; }
html.dark .chart-title { color: #c8d6e5 !important; }
html.dark .card-header span { color: #c8d6e5 !important; }
html.dark .settings-page { background: #1a1a2e; }
html.dark .page-tabs { border-bottom-color: #2a3a5c; }
html.dark .tab-item { color: #8ea1af; }
html.dark .tab-item:hover { color: #74b9ff; }
html.dark .tab-item.active { color: #74b9ff; border-bottom-color: #74b9ff; }
html.dark .hint { color: #636e72 !important; }
html.dark .profile-page { background: #1a1a2e; }
html.dark .food-library { background: #1a1a2e; }
html.dark .diet-stats { background: #1a1a2e; }
html.dark .diet-records { background: #1a1a2e; }
html.dark .nutrition-analysis { background: #1a1a2e; }
html.dark .ai-suggest { background: #1a1a2e; }
html.dark .today-diet { background: #1a1a2e; }
html.dark .eval-card { background: #1a2744; }
html.dark .collapse-btn { background: #2a3a5c; color: #8ea1af; }
html.dark .collapse-btn:hover { background: #1e3a5f; color: #74b9ff; }
</style>