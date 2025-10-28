<template>
  <div class="honglv-container">
    <section class="hero-section">
      <div class="container mx-auto px-4">
        <div class="hero-content">
          <div class="hero-title">
            <h1 class="main-title">
              <span class="gradient-text">红旅广场</span>
            </h1>
            <p class="description">探索红色文化与研学活动的互动广场</p>
          </div>
        </div>
      </div>
      <div class="decoration-circle circle-1"></div>
      <div class="decoration-circle circle-2"></div>
      <div class="decoration-shape shape-1"></div>
    </section>

    <section class="content-section">
      <div class="container mx-auto px-4">
        <div class="nav-cards">
          <router-link class="nav-card" to="/playground/honglv/themes">
            <div class="icon">
              <img src="https://img.icons8.com/color/96/000000/museum.png" alt="themes" />
            </div>
            <div class="title">红色文化主题</div>
          </router-link>
          <router-link class="nav-card" to="/playground/honglv/study">
            <div class="icon">
              <img src="https://img.icons8.com/color/96/000000/trekking.png" alt="study" />
            </div>
            <div class="title">研学活动</div>
          </router-link>
          <router-link class="nav-card" to="/playground/honglv/quiz">
            <div class="icon">
              <img src="https://img.icons8.com/color/96/000000/open-book.png" alt="quiz" />
            </div>
            <div class="title">知识问答</div>
          </router-link>
        </div>

        <div class="subview">
          <router-view />
        </div>
      </div>
    </section>
  </div>
  
</template>

<script setup lang="ts">
import { onMounted } from 'vue';

onMounted(() => {
  document.title = '红旅广场 - 数字儿童';
});
</script>

<style scoped>
.honglv-container {
  min-height: 100vh;
  background-color: #f9fafb;
}

.hero-section {
  padding: 5rem 0 3rem;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #fef2f2 0%, #fee2e2 100%);
}

.hero-content { text-align: center; position: relative; z-index: 10; }
.hero-title { margin-bottom: 2rem; }
.main-title { font-size: 3rem; font-weight: 700; margin-bottom: 1rem; line-height: 1.2; }
.gradient-text { background: linear-gradient(90deg, #ef4444 0%, #f59e0b 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; color: transparent; }
.description { font-size: 1.25rem; color: #4b5563; max-width: 700px; margin: 0 auto; }

.decoration-circle { position: absolute; border-radius: 50%; background: radial-gradient(circle, rgba(254,226,226,0.8) 0%, rgba(254,226,226,0) 70%); }
.circle-1 { width: 300px; height: 300px; top: -100px; left: -100px; }
.circle-2 { width: 200px; height: 200px; bottom: -50px; right: -50px; }
.decoration-shape { position: absolute; background-color: rgba(254,226,226,0.4); border-radius: 30px; }
.shape-1 { width: 100px; height: 100px; transform: rotate(45deg); top: 50px; right: 100px; }

.content-section { padding: 2rem 0 3rem; }

.nav-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem; max-width: 1100px; margin: 0 auto 1rem; }
.nav-card { background: #ffffff; border-radius: 16px; padding: 1rem; box-shadow: 0 4px 20px rgba(0,0,0,0.06); display: flex; align-items: center; gap: .75rem; border: 1px solid #fce7f3; transition: .25s; }
.nav-card:hover { transform: translateY(-4px); box-shadow: 0 10px 24px rgba(0,0,0,0.08); }
.nav-card .icon img { width: 48px; height: 48px; }
.nav-card .title { font-weight: 700; color: #1f2937; }

.subview { margin-top: 1rem; }

@media (max-width: 768px) {
  .main-title { font-size: 2.25rem; }
  .description { font-size: 1rem; }
}
</style>


