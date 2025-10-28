<template>
  <div class="playground-container">
    <section class="hero-section">
      <div class="container mx-auto px-4">
        <div class="hero-content">
          <div class="hero-title">
            <h1 class="main-title">
              <span class="gradient-text">拓展广场</span>
            </h1>
            <p class="description">
              探索多样化的互动体验，提升认知能力与创造力
            </p>
          </div>
        </div>
      </div>
      <div class="decoration-circle circle-1"></div>
      <div class="decoration-circle circle-2"></div>
      <div class="decoration-shape shape-1"></div>
    </section>
    <section class="cards-section">
      <div class="container mx-auto px-4">
        <div class="cards-grid">
          <div class="feature-card tilt-card"
            @mouseenter="startTiltEffect($event)"
            @mouseleave="stopTiltEffect($event)"
            @mousemove="handleTiltMove($event)"
          >
            <div class="card-icon">
              <img src="https://img.icons8.com/color/96/000000/museum.png" alt="Museum" class="w-16 h-16">
            </div>
            <h3 class="card-title">红旅广场</h3>
            <p class="card-description">走进红色文化与研学活动的互动广场，寓教于乐</p>
            <router-link to="/playground/honglv" class="card-link">
              进入广场
              <i class="fas fa-chevron-right ml-1"></i>
            </router-link>
            <div class="card-border"></div>
          </div>

        <!-- 中医科普（移动到第三个） -->
        <div class="feature-card tilt-card"
          @mouseenter="startTiltEffect($event)"
          @mouseleave="stopTiltEffect($event)"
          @mousemove="handleTiltMove($event)"
        >
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/yin-yang.png" alt="TCM" class="w-16 h-16">
          </div>
          <h3 class="card-title">中医科普</h3>
          <p class="card-description">学习中医体质与舌诊基础，查看示例与权威科普视频，理解“望舌知健康”。</p>
          <router-link to="/playground/tcm" class="card-link">
            进入中医科普
            <i class="fas fa-chevron-right ml-1"></i>
          </router-link>
          <div class="card-border"></div>
        </div>

            <div class="feature-card tilt-card"
            @mouseenter="startTiltEffect($event)"
            @mouseleave="stopTiltEffect($event)"
            @mousemove="handleTiltMove($event)"
          >
            <div class="card-icon">
              <img src="https://img.icons8.com/color/96/000000/artificial-intelligence.png" alt="AI" class="w-16 h-16">
            </div>
            <h3 class="card-title">AI科普知识</h3>
            <p class="card-description">了解人工智能的基本原理与应用，探索AI如何改变我们的生活与学习方式</p>
            <router-link to="/playground/ai-knowledge" class="card-link">
              探索知识
              <i class="fas fa-chevron-right ml-1"></i>
            </router-link>
            <div class="card-border"></div>
          </div>

          <div class="feature-card tilt-card"
            @mouseenter="startTiltEffect($event)"
            @mouseleave="stopTiltEffect($event)"
            @mousemove="handleTiltMove($event)"
          >
            <div class="card-icon">
              <img src="https://img.icons8.com/color/96/000000/brain.png" alt="Brain" class="w-16 h-16">
            </div>
            <h3 class="card-title">心理测评问卷</h3>
            <p class="card-description">帮您做出正确的MBTI人格测试，发现真实的自己，提高自我认知</p>
            <router-link to="/playground/mbti" class="card-link">
              开始测试
              <i class="fas fa-chevron-right ml-1"></i>
            </router-link>
            <div class="card-border"></div>
          </div>

          <div class="feature-card tilt-card"
            @mouseenter="startTiltEffect($event)"
            @mouseleave="stopTiltEffect($event)"
            @mousemove="handleTiltMove($event)"
          >
            <div class="card-icon">
              <img src="https://img.icons8.com/color/96/000000/joystick.png" alt="Controller" class="w-16 h-16">
            </div>
            <h3 class="card-title">3D空间几何互动</h3>
            <p class="card-description">在线探索三维几何体、旋转与截面观察，提升空间感知与操作能力</p>
            <a href="https://www.geogebra.org/3d" class="card-link" target="_blank" rel="noopener noreferrer">
              打开交互
              <i class="fas fa-chevron-right ml-1"></i>
            </a>
            <div class="card-border"></div>
          </div>

        <!-- 新增：儿童教育板块入口（内部页面） -->
          <div class="feature-card tilt-card"
            @mouseenter="startTiltEffect($event)"
            @mouseleave="stopTiltEffect($event)"
            @mousemove="handleTiltMove($event)"
          >
            <div class="card-icon">
              <img src="https://img.icons8.com/color/96/000000/idea.png" alt="Idea" class="w-16 h-16">
            </div>
          <h3 class="card-title">儿童教育板块</h3>
          <p class="card-description">精选启蒙课程与趣味实践：识字拼音、数学思维、科学小实验、安全常识等，一站式学习与练习。</p>
          <router-link to="/playground/education" class="card-link">
            进入学习
            <i class="fas fa-chevron-right ml-1"></i>
          </router-link>
            <div class="card-border"></div>
          </div>

        <!-- 新增：编程启蒙（Scratch） -->
        <div class="feature-card tilt-card"
          @mouseenter="startTiltEffect($event)"
          @mouseleave="stopTiltEffect($event)"
          @mousemove="handleTiltMove($event)"
        >
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/source-code.png" alt="Code" class="w-16 h-16">
          </div>
          <h3 class="card-title">编程启蒙</h3>
          <p class="card-description">通过图形化编程创作动画与小游戏，培养计算思维与创造力。</p>
          <a href="https://scratch.mit.edu/explore/projects/games/" class="card-link" target="_blank" rel="noopener noreferrer">
            打开 Scratch 游戏区
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        

        <!-- 新增：音乐与节奏创作（Chrome Music Lab） -->
        <div class="feature-card tilt-card"
          @mouseenter="startTiltEffect($event)"
          @mouseleave="stopTiltEffect($event)"
          @mousemove="handleTiltMove($event)"
        >
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/musical-notes.png" alt="Music" class="w-16 h-16">
          </div>
          <h3 class="card-title">音乐与节奏创作</h3>
          <p class="card-description">用可视化实验探索声音与节奏，进行趣味音乐创作。</p>
          <a href="https://musiclab.chromeexperiments.com/Experiments" class="card-link" target="_blank" rel="noopener noreferrer">
            打开 Music Lab
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>

        <!-- 新增：安全与应急演练（Ready Kids） -->
        <div class="feature-card tilt-card"
          @mouseenter="startTiltEffect($event)"
          @mouseleave="stopTiltEffect($event)"
          @mousemove="handleTiltMove($event)"
        >
          <div class="card-icon">
            <img src="https://img.icons8.com/color/96/000000/shield.png" alt="Safety" class="w-16 h-16">
          </div>
          <h3 class="card-title">安全与应急演练</h3>
          <p class="card-description">通过小游戏学习应急准备与安全知识，强化自我保护意识。</p>
          <a href="https://www.ready.gov/kids/games" class="card-link" target="_blank" rel="noopener noreferrer">
            进入安全练习
            <i class="fas fa-chevron-right ml-1"></i>
          </a>
          <div class="card-border"></div>
        </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue';

const startTiltEffect = (event: MouseEvent) => {
  const target = event.currentTarget as HTMLElement;
  target.style.transition = 'transform 0.1s ease';
};

const stopTiltEffect = (event: MouseEvent) => {
  const target = event.currentTarget as HTMLElement;
  target.style.transition = 'transform 0.5s ease';
  target.style.transform = 'perspective(1000px) rotateX(0) rotateY(0)';
};

const handleTiltMove = (event: MouseEvent) => {
  const target = event.currentTarget as HTMLElement;
  const rect = target.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;
  
  const centerX = rect.width / 2;
  const centerY = rect.height / 2;
  
  const tiltX = (y - centerY) / 10;
  const tiltY = (centerX - x) / 10;
  
  target.style.transform = `perspective(1000px) rotateX(${tiltX}deg) rotateY(${tiltY}deg)`;
};

onMounted(() => {
  document.title = '拓展广场 - 数字儿童';
});
</script>

<style scoped>
.playground-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #eef6ff 0%, #e0f2fe 40%, #dbeafe 100%);
}

.hero-section {
  padding: 5rem 0 3rem;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #e0f2fe 0%, #dbeafe 50%, #bfdbfe 100%);
}

.hero-content {
  text-align: center;
  position: relative;
  z-index: 10;
}

.hero-title {
  margin-bottom: 2rem;
}

.main-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.gradient-text {
  background: linear-gradient(90deg, #3b82f6 0%, #8b5cf6 100%);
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

.decoration-circle {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(219,234,254,0.8) 0%, rgba(219,234,254,0) 70%);
}

.circle-1 {
  width: 300px;
  height: 300px;
  top: -100px;
  left: -100px;
}

.circle-2 {
  width: 200px;
  height: 200px;
  bottom: -50px;
  right: -50px;
}

.decoration-shape {
  position: absolute;
  background-color: rgba(219,234,254,0.4);
  border-radius: 30px;
}

.shape-1 {
  width: 100px;
  height: 100px;
  transform: rotate(45deg);
  top: 50px;
  right: 100px;
}

.cards-section {
  padding: 4rem 0;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.feature-card {
  padding: 2rem;
  background: linear-gradient(135deg, rgba(255,255,255,0.96) 0%, rgba(240,244,255,0.94) 100%);
  border-radius: 16px;
  box-shadow: 0 10px 28px rgba(99,102,241,0.08);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  cursor: pointer;
  min-height: 320px;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(99,102,241,0.12);
}

.feature-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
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
  background: rgba(59, 130, 246, 0.12);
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
  color: #3b82f6;
  transition: color 0.3s ease;
  margin-top: auto;
}

.card-link:hover {
  color: #2563eb;
}

.card-link.disabled {
  color: #9ca3af;
  cursor: not-allowed;
}

.card-border {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: linear-gradient(90deg, #3b82f6 0%, #8b5cf6 100%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

@media (max-width: 768px) {
  .main-title {
    font-size: 2.25rem;
  }
  
  .description {
    font-size: 1rem;
  }
  
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
