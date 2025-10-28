<template>
  <div class="tcm-container">
    <!-- 页面标题 -->
    <section class="hero-section">
      <div class="hero-content">
        <h1 class="main-title">
          <span class="gradient-text">中医科普</span>
        </h1>
        <p class="description">
          探索中医智慧，了解体质与舌诊基础，学习传统医学的现代应用
        </p>
      </div>
    </section>

    <!-- 板块网格 -->
    <section class="cards-section">
      <div class="cards-grid">
        <!-- 1. 中医舌诊 -->
        <div class="feature-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/tongue.png" alt="Tongue" class="w-16 h-16">
          </div>
          <h3 class="card-title">中医舌诊</h3>
          <p class="card-description">通过观察舌象了解身体状态，学习舌色、苔色、舌形等基础知识，体验智能舌诊系统。</p>
          <router-link to="/health/tongue-detection" class="card-link">
            进入舌诊系统
            <i class="fas fa-chevron-right ml-1"></i>
          </router-link>
          <div class="card-border"></div>
        </div>

        <!-- 2. 体质辨识 -->
        <div class="feature-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/heart-health.png" alt="Constitution" class="w-16 h-16">
          </div>
          <h3 class="card-title">体质辨识</h3>
          <p class="card-description">了解九种中医体质分类：平和质、气虚质、阳虚质等，认识自己的体质特点。</p>
          <a href="https://www.cmntcm.com/zhongyi/tizhishibie/" class="card-link" target="_blank" rel="noopener noreferrer">
            了解体质分类
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        <!-- 3. 经络穴位 -->
        <div class="feature-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/acupuncture.png" alt="Acupoint" class="w-16 h-16">
          </div>
          <h3 class="card-title">经络穴位</h3>
          <p class="card-description">探索人体经络系统和常用穴位，学习基础按摩保健知识，了解经络养生原理。</p>
          <a href="https://www.cmntcm.com/zhongyi/jingluo/" class="card-link" target="_blank" rel="noopener noreferrer">
            探索经络知识
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        <!-- 4. 中药本草 -->
        <div class="feature-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/herbal-medicine.png" alt="Herbs" class="w-16 h-16">
          </div>
          <h3 class="card-title">中药本草</h3>
          <p class="card-description">认识常见中药材，了解中药的性味归经、功效作用，学习中药文化与应用。</p>
          <a href="https://www.cmntcm.com/bencao/" class="card-link" target="_blank" rel="noopener noreferrer">
            认识中药本草
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        <!-- 5. 四季养生 -->
        <div class="feature-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/natural-food.png" alt="Health" class="w-16 h-16">
          </div>
          <h3 class="card-title">四季养生</h3>
          <p class="card-description">学习春夏秋冬的养生要点，了解顺应自然的健康生活方式，掌握饮食调理知识。</p>
          <a href="https://www.cmntcm.com/yangsheng/" class="card-link" target="_blank" rel="noopener noreferrer">
            学习养生知识
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        <!-- 6. 科普视频 -->
        <div class="feature-card video-card">
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/video.png" alt="Video" class="w-16 h-16">
          </div>
          <h3 class="card-title">科普视频</h3>
          <p class="card-description">观看权威中医科普视频，系统学习中医理论与实践知识。</p>
          <div class="video-container">
            <iframe 
              class="video-frame" 
              src="https://www.bilibili.com/blackboard/html5mobileplayer.html?cid=423704986&aid=804920327" 
              allowfullscreen
            ></iframe>
          </div>
          <a href="https://space.bilibili.com/1714347682" class="card-link" target="_blank" rel="noopener noreferrer">
            更多视频
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>
      </div>
    </section>

    <!-- 温馨提示 -->
    <section class="notice-section">
      <div class="notice-card">
        <i class="fas fa-info-circle notice-icon"></i>
        <div class="notice-content">
          <h4 class="notice-title">温馨提示</h4>
          <p class="notice-text">
            本页面内容仅供健康科普与学习参考，不能作为医疗诊断依据。如有健康问题，请及时就医并遵循专业医师的建议。
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
onMounted(() => {
  document.title = '中医科普 - 数字儿童'
})
</script>

<style scoped>
.tcm-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #e0f2fe 0%, #dbeafe 50%, #d1d5f9 100%);
  position: relative;
  overflow: hidden;
}

/* AI Pattern Background */
.tcm-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(circle at 20% 50%, rgba(99, 102, 241, 0.05) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(59, 130, 246, 0.05) 0%, transparent 50%),
    radial-gradient(circle at 40% 20%, rgba(139, 92, 246, 0.03) 0%, transparent 50%);
  pointer-events: none;
  z-index: 0;
}

.tcm-container > * {
  position: relative;
  z-index: 1;
}

/* Hero Section */
.hero-section {
  padding: 4rem 0 3rem;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.1) 0%, rgba(59, 130, 246, 0.1) 100%);
  position: relative;
  overflow: hidden;
}

.hero-section::before {
  content: '🤖';
  position: absolute;
  top: 20px;
  right: 50px;
  font-size: 8rem;
  opacity: 0.03;
  animation: float 6s ease-in-out infinite;
}

.hero-section::after {
  content: '✨';
  position: absolute;
  bottom: 30px;
  left: 80px;
  font-size: 6rem;
  opacity: 0.03;
  animation: float 8s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

.hero-content {
  text-align: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.main-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.gradient-text {
  background: linear-gradient(90deg, #6366f1 0%, #3b82f6 50%, #8b5cf6 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
}

.description {
  font-size: 1.25rem;
  color: #4b5563;
  max-width: 700px;
  margin: 0 auto;
}

/* Cards Section */
.cards-section {
  padding: 4rem 0;
  max-width: 1200px;
  margin: 0 auto;
  padding-left: 1rem;
  padding-right: 1rem;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 2rem;
}

.feature-card {
  padding: 2rem;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.95) 0%, rgba(240, 244, 255, 0.9) 100%);
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.08);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  min-height: 280px;
  border: 1px solid rgba(99, 102, 241, 0.1);
}

.feature-card::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.05) 0%, transparent 70%);
  pointer-events: none;
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 32px rgba(99, 102, 241, 0.15);
  background: linear-gradient(135deg, rgba(255, 255, 255, 1) 0%, rgba(245, 247, 255, 0.95) 100%);
}

.feature-card:hover .card-border {
  opacity: 1;
}

.card-icon {
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  border-radius: 16px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.1) 0%, rgba(59, 130, 246, 0.1) 100%);
}

.card-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 1rem;
}

.card-description {
  font-size: 1rem;
  color: #6b7280;
  line-height: 1.6;
  margin-bottom: 1.5rem;
  flex-grow: 1;
}

.card-link {
  display: inline-flex;
  align-items: center;
  font-weight: 600;
  color: #6366f1;
  transition: color 0.3s ease;
  margin-top: auto;
  text-decoration: none;
}

.card-link:hover {
  color: #4f46e5;
}

.card-border {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: linear-gradient(90deg, #6366f1 0%, #3b82f6 50%, #8b5cf6 100%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

/* Video Card */
.video-card {
  min-height: 400px;
}

.video-container {
  margin: 1rem 0;
  border-radius: 12px;
  overflow: hidden;
  background: #000;
  aspect-ratio: 16 / 9;
}

.video-frame {
  width: 100%;
  height: 100%;
  border: none;
}

/* Notice Section */
.notice-section {
  padding: 2rem 0 4rem;
  max-width: 1200px;
  margin: 0 auto;
  padding-left: 1rem;
  padding-right: 1rem;
}

.notice-card {
  background: linear-gradient(135deg, rgba(219, 234, 254, 0.8) 0%, rgba(191, 219, 254, 0.6) 100%);
  border-radius: 16px;
  padding: 1.5rem 2rem;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.1);
}

.notice-icon {
  font-size: 1.5rem;
  color: #6366f1;
  margin-top: 0.25rem;
  flex-shrink: 0;
}

.notice-content {
  flex: 1;
}

.notice-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #3730a3;
  margin-bottom: 0.5rem;
}

.notice-text {
  font-size: 0.95rem;
  color: #4338ca;
  line-height: 1.6;
  margin: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .main-title {
    font-size: 2rem;
  }
  
  .description {
    font-size: 1rem;
  }
  
  .cards-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .notice-card {
    padding: 1rem 1.5rem;
  }
}
</style>

