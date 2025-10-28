<template>
  <div class="app-container">
    <template v-if="!isAuthPage">
      <NavBar class="nav-bar" />
      
      <div class="content-container">
        <SideBar class="side-bar" @update:assistant="updateAssistantVisibility" />
        
        <div class="main-content">
          <router-view></router-view> 
        </div>
      </div>
    </template>
    
    <template v-else>
      <router-view></router-view>
    </template>
    <Live2DAssistant v-if="!isAuthPage && showAssistant" />
    <!-- <MouseFollower /> -->
  </div>
</template>

<script setup lang="ts">
import { computed, defineAsyncComponent, ref } from 'vue';
import { useRoute } from 'vue-router';
// @ts-ignore
import NavBar from './components/NavBar.vue';
// @ts-ignore
import Live2DAssistant from './components/assistant/Live2DAssistant.vue';
// @ts-ignore
import MouseFollower from './components/MouseFollower.vue';

const showAssistant = ref(true);

const updateAssistantVisibility = (value: boolean) => {
  showAssistant.value = value;
};

const SideBar = defineAsyncComponent(() => 
  import('./components/SideBar.vue')
);
const route = useRoute();

// 判断当前路由是否为认证相关页面
const isAuthPage = computed(() => {
  // 数组囊括所有认证界面
  const authRoutes = ['/login', '/register', '/forgot-password', '/reset-password', '/'];
  return authRoutes.includes(route.path);
});
</script>

<style>
@import './styles/main.scss'; 

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg, #e0f2fe 0%, #dbeafe 50%, #bfdbfe 100%);
  overflow: auto;
  position: relative;
}
/* AI 光晕装饰背景 */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image:
    radial-gradient(circle at 15% 25%, rgba(99,102,241,0.08) 0%, transparent 45%),
    radial-gradient(circle at 85% 20%, rgba(59,130,246,0.07) 0%, transparent 40%),
    radial-gradient(circle at 70% 80%, rgba(139,92,246,0.06) 0%, transparent 45%);
  pointer-events: none;
  z-index: 0;
}


.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  position: relative;
  z-index: 1;
}

.nav-bar {
  width: 100%;
}

.content-container {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.side-bar {
  width: 240px;
  transition: width 0.3s;
  z-index: 40;
}

.side-bar.collapsed {
  width: 64px;
}

.main-content {
  flex: 1;
  overflow: auto;
  padding: 20px;
  margin-top: 56px; /* NavBar的高度 */
}
</style>