<template>
  <div :class="{ 'has-logo': showLogo, 'sidebar-gradient': isDarkSidebar }" class="sidebar-container">
    <logo v-if="showLogo" :collapse="isCollapse" />
    <el-scrollbar wrap-class="scrollbar-wrapper">
      <el-menu
        :default-active="activeMenu"
        :collapse="isCollapse"
        :background-color="getMenuBackground"
        :text-color="getMenuTextColor"
        :unique-opened="true"
        :active-text-color="theme"
        :collapse-transition="false"
        mode="vertical"
        :class="sideTheme"
      >
        <sidebar-item
          v-for="(route, index) in sidebarRouters"
          :key="route.path + index"
          :item="route"
          :base-path="route.path"
        />
      </el-menu>
    </el-scrollbar>
  </div>
</template>

<script setup lang="ts">
import Logo from './Logo.vue'
import SidebarItem from './SidebarItem.vue'
import variables from '@/assets/styles/variables.module.scss'
import useAppStore from '@/store/modules/app'
import useSettingsStore from '@/store/modules/settings'
import usePermissionStore from '@/store/modules/permission'

const route = useRoute()
const appStore = useAppStore()
const settingsStore = useSettingsStore()
const permissionStore = usePermissionStore()

const sidebarRouters = computed(() => permissionStore.sidebarRouters)
const showLogo = computed(() => settingsStore.sidebarLogo)
const sideTheme = computed(() => settingsStore.sideTheme)
const theme = computed(() => settingsStore.theme)
const isCollapse = computed(() => !appStore.sidebar.opened)

// 是否深色侧栏（渐变生效条件）
const isDarkSidebar = computed(() => {
  return sideTheme.value === 'theme-dark' || settingsStore.isDark
})

// 获取菜单背景色 — 深色时传 transparent 让渐变透出
const getMenuBackground = computed(() => {
  if (settingsStore.isDark) {
    return 'transparent'
  }
  return sideTheme.value === 'theme-dark' ? 'transparent' : variables.menuLightBg
})

// 获取菜单文字颜色
const getMenuTextColor = computed(() => {
  if (settingsStore.isDark) {
    return 'var(--sidebar-text)'
  }
  return sideTheme.value === 'theme-dark' ? variables.menuText : variables.menuLightText
})

const activeMenu = computed(() => {
  const { meta, path } = route
  if (meta.activeMenu) {
    return meta.activeMenu
  }
  return path
})
</script>

<style lang="scss" scoped>
.sidebar-container {
  background-color: v-bind(getMenuBackground);

  // 渐变背景 — 从深翡翠绿到深青蓝
  &.sidebar-gradient {
    background: linear-gradient(180deg, #0a3d2c 0%, #0d3333 35%, #0e2f3d 70%, #0c2535 100%) !important;
  }
  
  .scrollbar-wrapper {
    background: transparent !important;
  }

  .el-menu {
    border: none;
    height: 100%;
    width: 100% !important;
    background: transparent !important;
    
    .el-menu-item, .el-sub-menu__title {
      &:hover {
        background-color: rgba(255, 255, 255, 0.06) !important;
      }
    }

    .el-menu-item {
      color: v-bind(getMenuTextColor);
      
      &.is-active {
        color: var(--menu-active-text, #409eff);
        background-color: rgba(16, 185, 129, 0.12) !important;
      }
    }

    .el-sub-menu__title {
      color: v-bind(getMenuTextColor);
    }
  }
}
</style>
