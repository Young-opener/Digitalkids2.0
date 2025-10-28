<template>
  <div class="edu-container">
    <h1 class="title">儿童教育板块</h1>
    <p class="subtitle">启蒙课程 + 趣味实践，一站式学习体验</p>

    <div class="edu-grid">
      <div class="edu-card" v-for="(item, idx) in items" :key="idx">
        <div class="icon">{{ item.icon }}</div>
        <h3 class="card-title">{{ item.title }}</h3>
        <p class="card-desc">{{ item.desc }}</p>
        <a class="card-link" :href="item.link || '#'" target="_blank">了解更多</a>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const items = [
  {
    icon: '🔤',
    title: '识字拼音',
    desc: '循序渐进识字与拼音练习，打好语言基础。',
    link: 'https://pbskids.org/games/reading/' // PBS Kids Reading Games
  },
  {
    icon: '🔢',
    title: '数学思维',
    desc: '数感培养与图形逻辑训练，提升思维能力。',
    link: 'https://www.mathplayground.com/logic.html' // Math Playground 逻辑/思维类
  },
  {
    icon: '🧪',
    title: '科学小实验',
    desc: '安全易操作的小实验，激发科学兴趣。',
    link: 'https://spaceplace.nasa.gov/menu/games/' // NASA Space Place 科学小游戏
  },
  {
    icon: '🛡️',
    title: '安全常识',
    desc: '校园与家庭安全知识，强化自我保护意识。',
    link: 'https://www.ready.gov/kids/games' // FEMA Ready Kids 安全与应急小游戏
  }
]

onMounted(() => {
  document.title = '儿童教育板块 - 数字儿童'
})
</script>

<style scoped>
.edu-container { max-width: 1200px; margin: 0 auto; padding: 32px 16px; }
.title { font-size: 28px; font-weight: 800; margin-bottom: 6px; }
.subtitle { color: #6b7280; margin-bottom: 20px; }
.edu-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 16px; }
.edu-card { background: #fff; border: 1px solid #eef2ff; border-radius: 14px; padding: 18px; box-shadow: 0 6px 16px rgba(0,0,0,.04); transition: .25s; }
.edu-card:hover { transform: translateY(-6px); box-shadow: 0 12px 24px rgba(0,0,0,.08); }
.icon { font-size: 28px; margin-bottom: 8px; }
.card-title { font-weight: 700; margin-bottom: 6px; }
.card-desc { color: #4b5563; line-height: 1.6; margin-bottom: 10px; }
.card-link { color: #3b82f6; font-weight: 600; }
</style>

