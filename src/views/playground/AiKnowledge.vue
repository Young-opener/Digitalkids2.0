<template>
  <div class="container">
    <!-- 标题区域 -->
    <h1 class="main-title">
      <i class="fas fa-rocket"></i>
      青衿执炬 AI领航
    </h1>
    
    <p class="subtitle">
      <i class="fas fa-trophy"></i>
      三下乡专栏——成果展示
    </p>

    <!-- 视频区域-->
    <div class="video-container">
      <video 
        controls 
        :poster="posterImage"
        preload="metadata"
        class="responsive-video"
      >
        <source :src="videoSource" type="video/mp4">
        您的浏览器不支持视频播放
      </video>
    </div>

    <div class="text-container">
      <!-- 文本内容卡片 -->
      <div v-for="(card, index) in textCards" :key="index" class="text-card">
        <div class="card-icon">
          <i :class="card.icon"></i>
        </div>
        <p>{{ card.content }}</p>
      </div>
    </div>
      
    <p class="subtitle">
      <i class="fas fa-trophy"></i>
      三下乡专栏——照片展示
    </p>

    <!-- 轮播图区域 -->
    <div class="carousel-container" 
         @touchstart="touchStart"
         @touchend="touchEnd"
         @touchmove="touchMove"
    >
      <div class="carousel" :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
        <div v-for="(slide, index) in carouselSlides" :key="index" class="slide">
          <img 
            v-lazy="slide.image"
            loading="lazy"
            decoding="async"
            class="carousel-img"
          >
        </div>
      </div>
      
      <!-- 轮播指示器 -->
      <div class="indicators">
        <span 
          v-for="(slide, index) in carouselSlides" 
          :key="index" 
          :class="{ active: currentIndex === index }"
          @click="goToSlide(index)"
          class="indicator-dot"
          :aria-label="`切换到幻灯片 ${index + 1}`"
        ></span>
      </div>
      
      <!-- 轮播控制按钮 -->
      <button 
        class="carousel-control prev" 
        @click="prevSlide"
        aria-label="上一张"
      >&lt;</button>
      <button 
        class="carousel-control next" 
        @click="nextSlide"
        aria-label="下一张"
      >&gt;</button>
    </div>
    
    <!-- 照片墙区域 -->
    <div class="photo-gallery">
      <div class="photo-grid">
        <div v-for="(photo, index) in photoGallery" :key="index" class="photo-item">
          <img 
            v-lazy="photo" 
            :alt="`AI技术图片 ${index + 1}`" 
            class="photo-img"
            loading="lazy"
            decoding="async"
            @click="openPhotoPreview({url: photo, alt: `AI技术图片 ${index + 1}`}, index)"
          >
        </div>
      </div>
    </div>
    <div class="text-container">
      <!-- 文本内容卡片 -->
      <div v-for="(card1, index) in textCards1" :key="index" class="text-card">
        <div class="card-icon">
          <i :class="card1.icon"></i>
        </div>
        <h2><strong>{{ card1.title }}</strong></h2>
        <p>{{ card1.content }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// @ts-nocheck
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue';

// 直接导入资源文件
import posterImage from '../../assets/aipart/微信图片_20251019223333_5_343.jpg';
import videoSource from '../../assets/aipart/3090ef2f1f06d3bddeac94dc55165fce.mp4';
import carouselImg1 from '../../assets/aipart/9bdda312bc94afc1adebe2f53db84bf2.jpg';
import carouselImg2 from '../../assets/aipart/d3ea550e53eed436.jpg_750x10000x1.webp';
import carouselImg3 from '../../assets/aipart/b20e37ad4e6f9f86.jpg_750x10000x1.webp';
import carouselImg4 from '../../assets/aipart/c04bef0f5a43a8e62632bff601c84e2d.jpg';
import img1 from '../../assets/aipart/DSC06987.jpg';
import img2 from '../../assets/aipart/DSC06991.jpg';
import img3 from '../../assets/aipart/DSC07060.jpg';
import img4 from '../../assets/aipart/DSC07096.jpg';
import img5 from '../../assets/aipart/DSC07115.jpg';
import img6 from '../../assets/aipart/DSC07130.jpg';
import img7 from '../../assets/aipart/DSC07158.jpg';
import img8 from '../../assets/aipart/DSC07246.jpg';
import img9 from '../../assets/aipart/DSC07286.jpg';
import img10 from '../../assets/aipart/DSC07294.jpg';
import img11 from '../../assets/aipart/DSC07302.jpg';
import img12 from '../../assets/aipart/DSC07317.jpg';
import img13 from '../../assets/aipart/DSC07318.jpg';
import img14 from '../../assets/aipart/DSC07327.jpg';
import img15 from '../../assets/aipart/DSC07365.jpg';
import img16 from '../../assets/aipart/DSC07372.jpg';

// 响应式数据
const currentIndex = ref(0);
let timer: number | null = null;

// 触摸事件相关
const touchStartX = ref(0);
const touchEndX = ref(0);

// 资源路径已在顶部通过import导入

// 文本卡片数据
const textCards = [
  {
    icon: 'fas fa-file-alt',
    content: '2025年全国文化科技卫生"三下乡"活动以"青春为中国式现代化挺膺担当"为主题。关于提升青少年数字素养的战略部署，切实增强儿童科技创新能力与数字时代核心竞争力。2025年7月，成都理工大学宜宾校区"青衿执炬，AI领航"实践团队积极响应"人工智能助力教育"的号召，携自主研发的"智塑童程"AI平台，前往四川省宜宾市三江新区江宸社区开展为期15天的儿童AI启蒙教育暑期实践活动。'
  },
  {
    icon: 'fas fa-robot',
    content: 'AI赋能，智趣相融。从AI科普教育到AI技术体验，"青衿执炬，AI领航"团队依托"智塑童程"AI平台的各项前沿技术，帮助孩子们形成3D模型智能分析、语音交互技术等"一线式"AI技术知识体系，带领孩子们掀开AI技术的神秘"面纱"。当孩子们挥舞双手操控虚拟模型，当语音指令瞬间触发知识图谱，人工智能的种子已悄然扎根。'
  },
  {
    icon: 'fas fa-users',
    content: '他们的实践，不仅是一次"三下乡"志愿服务，更是一堂堂生动的科技启蒙课，让青春在人工智能教育领域绽放异彩。"能用自己的专业知识为孩子们打开科技之窗，用自己的绵薄之力回馈社会，这带给了我充实感与成就感。"实践团队队长的话道出了每一位团队成员的心声。'
  }
];

// 轮播图数据
const carouselSlides = [
    {
      image: carouselImg1,
    },
    {
      image: carouselImg2,
    },
    {
      image: carouselImg3,
    },
    {
      image: carouselImg4,
    }
  ];

// 照片墙数据
const photoGallery = [
    img1, img2, img3, img4, img5, img6,
    img7, img8, img9, img10, img11, img12,
    img13, img14, img15, img16
  ];
  //pt2文本数据
  const textCards1 = [
  {
    icon: 'fas fa-file-alt',
    title:'AI科技辅课堂，健康知识润童心',
    content: '科技发展，创新教学模式；智慧课堂，培育健康素养。传统的健康科普往往枯燥乏味，而团队则借助AI技术，让健康知识“活”了起来。他们利用“智塑童程”AI平台的图像识别技术，向孩子们展示上传舌苔照片后，AI系统生成的个性化健康建议，如“注意饮水”。“我们运用AI技术将抽象的健康知识可视化，让健康科普更生动有趣。”'
  },
  {
    icon: 'fas fa-robot',
    title:'AI教育谱新篇，虚拟交互新体验',
    content: '“未来，你们甚至可以在家里‘走进’千里之外的古迹。”主讲队员的话瞬间激起孩子们的学习兴趣。为了让孩子们更直观地感受3D模型应用和手势识别技术，团队展示了“智塑童程”AI平台的3D建模和手势识别功能。只需一个摄像头，系统就能捕捉孩子们的手部动作，让他们通过手势操控虚拟模型。“AI不仅能‘看见’你的动作，更能‘理解’你的意图。”主讲队员用通俗易懂的语言向小观众们耐心讲解技术背后的原理。这种沉浸式的科技体验，让孩子们对AI的未来应用充满想象。'
  },
  {
    icon: 'fas fa-users',
    title:'AI技术承非遗，文化传承新思路',
    content: '“AI与非遗教学相融合的最突出优势就是帮助创作者实现非遗创作的个性化。”主讲队员介绍，“无论是喜欢传统纹样还是现代创意，无论是第一次接触剪纸还是有一定基础，AI都能给出恰到好处的建议。”现场可以看到，小朋友们通过语音或绘图向AI表达需求后，短短几秒就能获得心仪的剪纸模板，大大提升了他们的学习效率和创作热情。'
  }
];

// 轮播相关方法
const startCarousel = () => {
  if (timer) clearInterval(timer);
  
  timer = setInterval(() => {
    currentIndex.value = (currentIndex.value + 1) % carouselSlides.length;
  }, 5000); // 5秒轮播间隔
};

const goToSlide = (index: number) => {
  if (timer) clearInterval(timer);
  currentIndex.value = index;
  startCarousel();
};

const prevSlide = () => {
  if (timer) clearInterval(timer);
  currentIndex.value = (currentIndex.value - 1 + carouselSlides.length) % carouselSlides.length;
  startCarousel();
};

const nextSlide = () => {
  if (timer) clearInterval(timer);
  currentIndex.value = (currentIndex.value + 1) % carouselSlides.length;
  startCarousel();
};

// 触摸事件处理
const touchStart = (e: TouchEvent) => {
  touchStartX.value = e.changedTouches[0].screenX;
};

const touchEnd = () => {
  // 检测滑动方向
  const diff = touchStartX.value - touchEndX.value;
  
  // 如果滑动距离超过50px才切换幻灯片
  if (Math.abs(diff) > 50) {
    if (diff > 0) {
      nextSlide();
    } else {
      prevSlide();
    }
  }
};

const touchMove = (e: TouchEvent) => {
  touchEndX.value = e.changedTouches[0].screenX;
};

// 打开照片预览
function openPhotoPreview(photoObj: { url: string; alt: string }, index: number) {
  const previewContainer = document.createElement('div');
  previewContainer.className = 'photo-preview-overlay';
  
  const previewContent = document.createElement('div');
  previewContent.className = 'photo-preview-content';
  
  const previewImage = document.createElement('img');
  previewImage.src = photoObj.url;
  previewImage.alt = photoObj.alt;
  previewImage.className = 'preview-image';
  
  const closeButton = document.createElement('button');
  closeButton.className = 'close-preview';
  closeButton.textContent = '×'; // 关闭图标
  closeButton.addEventListener('click', () => {
    document.body.removeChild(previewContainer);
  });
  
  previewContent.appendChild(previewImage);
  previewContent.appendChild(closeButton);
  previewContainer.appendChild(previewContent);
  document.body.appendChild(previewContainer);
}

// 生命周期钩子
onMounted(() => {
  startCarousel();
  
  const link = document.createElement('link');
  link.rel = 'stylesheet';
  link.href = 'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css';
  document.head.appendChild(link);
  
  nextTick(() => {
    // 兜底：1.2s 后若仍未渲染，再尝试一次
    setTimeout(() => renderAiPie(), 1200);
    // 直接尝试一次，确保侧栏首次可见也能渲染
    renderAiPie();
  });
});

onBeforeUnmount(() => {
  // 清理定时器
  if (timer) {
    clearInterval(timer);
    timer = null;
  }
});

// 动态加载 ECharts（优先本地包，失败则CDN）
async function loadECharts() {
  try {
    const mod = await import('echarts');
    // 兼容不同打包形态
    // @ts-ignore
    return (mod && (mod.default || mod));
  } catch (err) {
    return await new Promise((resolve, reject) => {
      const w = window as any;
      if (w.echarts) return resolve(w.echarts);
      const script = document.createElement('script');
      script.src = 'https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js';
      script.onload = () => resolve((window as any).echarts);
      script.onerror = reject;
      document.body.appendChild(script);
    });
  }
}

async function renderAiPie() {
  try {
    const echarts = await loadECharts();
    const el = document.getElementById('ai-pie-chart');
    if (!el) return;
    const tryInit = () => {
      const rect = el.getBoundingClientRect();
      if ((rect.width || el.clientWidth) === 0 || (rect.height || el.clientHeight) === 0) {
        return false;
      }
      // 兜底最小高度
      if (!el.style.height && !el.style.minHeight) {
        el.style.minHeight = '300px';
      }
      const chart = echarts.init(el, undefined, { renderer: 'svg' });
      const data = [
        { name: '3D手势操控体验', value: 65 },
        { name: 'AI科普小视频', value: 15 },
        { name: '红色教育动画/故事', value: 10 },
        { name: 'AI拼音/教学互动', value: 5 },
        { name: '中医启蒙互动', value: 5 }
      ];
      chart.setOption({
        tooltip: { trigger: 'item', formatter: '{b}: {c}% ({d}%)' },
        legend: { bottom: 0 },
        animation: false,
        series: [{
          name: '偏好占比',
          type: 'pie',
          radius: ['35%', '70%'],
          roseType: 'area',
          itemStyle: { borderRadius: 6 },
          label: { formatter: '{b}\n{c}%' },
          data
        }]
      });
      const resize = () => chart.resize();
      window.addEventListener('resize', resize);
      // 首次主动触发一次
      chart.resize();
      return true;
    };

    // 若容器尺寸为 0，等待尺寸可用再初始化
    if (!tryInit()) {
      if ('ResizeObserver' in window) {
        const ro = new ResizeObserver(() => {
          if (tryInit()) {
            ro.disconnect();
          }
        });
        ro.observe(el);
      } else {
        // 兜底：下一帧重试
        requestAnimationFrame(() => tryInit());
      }
    }
  } catch (e) {
    console.warn('ECharts 加载失败', e);
  }
}

// 仅在区块进入视口时才渲染图表
function observeAiPie() {
  const target = document.getElementById('ai-pie-chart');
  if (!target) return renderAiPie();
  if (!('IntersectionObserver' in window)) return renderAiPie();
  const io = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        renderAiPie();
        io.disconnect();
      }
    });
  }, { rootMargin: '600px 0px' });
  io.observe(target);
}

// 本地图片懒加载指令
const vLazy = {
  mounted(el, binding) {
    const load = () => { el.src = binding.value; };
    el.alt = el.alt || '';
    el.decoding = 'async';
    if (!('IntersectionObserver' in window)) return load();
    const obs = new IntersectionObserver((entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          load();
          obs.disconnect();
        }
      });
    }, { rootMargin: '200px 0px' });
    obs.observe(el);
  }
};
</script>

<style scoped>
.container {
  text-align: center;
  padding: 40px 20px;
  max-width: 1200px;
  margin: 0 auto;
  font-family: 'Microsoft YaHei', -apple-system, BlinkMacSystemFont, sans-serif;
}

/* 主标题样式 */
.main-title {
  color: #2c3e50;
  margin-bottom: 40px;
  font-size: 2.8rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  padding: 15px 25px;
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease;
}

.main-title i {
  color: #4a90e2;
  font-size: 3rem;
  animation: pulse 2s infinite;
}

/* 动画效果 */
@keyframes pulse {
  0% { opacity: 1; }
  50% { opacity: 0.7; }
  100% { opacity: 1; }
}

/* 视频容器样式 - 响应式优化 */
.video-container {
  width: 100%;
  max-width: 1000px;
  margin: 30px auto;
  overflow: hidden;
  border-radius: 12px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.responsive-video {
  width: 100%;
  height: auto;
  aspect-ratio: 16/9;
  object-fit: cover;
}

/* 副标题样式 */
.subtitle {
  margin: 40px 0 30px;
  font-size: 1.25rem;
  color: #34495e;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  font-weight: 500;
}

.subtitle i {
  color: #4a90e2;
  font-size: 1.5rem;
}

/* 文本容器样式 */
.text-container {
  margin-top: 30px;
  display: flex;
  justify-content: space-between;
  gap: 30px;
  flex-wrap: wrap;
}

/* 主内容 + 侧栏布局 */
.content-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 320px;
  gap: 20px;
  align-items: start;
}
.main-col { min-width: 0; }
.sidebar { position: sticky; top: 90px; align-self: start; }

/* 文本卡片样式 */
.text-card {
  text-indent: 2em;
  width: calc(33.333% - 20px);
  min-height: 320px;
  background: linear-gradient(135deg, #ffffff 0%, #f8f9fa 100%);
  border-radius: 12px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  padding: 30px;
  position: relative;
  transition: all 0.3s ease;
  border: 1px solid #e9ecef;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.text-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
  border-color: #4a90e2;
}

.text-card p {
  margin-top: 50px;
  line-height: 1.7;
  color: #495057;
  text-align: justify;
  flex: 1;
}

/* 卡片图标样式 */
.card-icon {
  position: absolute;
  top: -25px;
  left: 30px;
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #4a90e2 0%, #357abd 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.8rem;
  box-shadow: 0 4px 12px rgba(74, 144, 226, 0.4);
  z-index: 1;
}

/* 轮播容器样式 - 响应式优化 */
.carousel-container {
  width: 100%;
  max-width: 1200px;
  height: auto;
  aspect-ratio: 16/9;
  margin: 30px auto;
  overflow: hidden;
  position: relative;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  cursor: grab;
  touch-action: pan-y;
}

.carousel-container:active {
  cursor: grabbing;
}

.carousel {
  display: flex;
  height: 100%;
  transition: transform 0.6s ease-in-out;
}

.slide {
    min-width: 100%;
    height: 100%;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #f8f9fa;
  }

  .carousel-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
  }
  
  /* 轮播图标题和描述 */
  .carousel-caption {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: linear-gradient(to top, rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0));
    color: white;
    padding: 30px 20px 20px;
    text-align: center;
  }
  
  .carousel-caption h3 {
    margin: 0 0 10px;
    font-size: 1.8rem;
    font-weight: bold;
  }
  
  .carousel-caption p {
    margin: 0;
    font-size: 1.1rem;
    opacity: 0.9;
  }

.carousel-container:hover .carousel-img {
  transform: scale(1.02);
}

/* 轮播指示器 */
.indicators {
  position: absolute;
  bottom: 20px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  gap: 12px;
  z-index: 10;
}

.indicator-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: rgba(255, 255, 255, 0.6);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.indicator-dot:hover {
  background-color: rgba(255, 255, 255, 0.8);
  transform: scale(1.1);
}

.indicator-dot.active {
  background-color: white;
  width: 24px;
  border-radius: 6px;
}

/* 轮播控制按钮 */
.carousel-control {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background-color: rgba(255, 255, 255, 0.7);
  color: #333;
  border: none;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  font-size: 24px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  opacity: 0;
  z-index: 10;
}

.carousel-container:hover .carousel-control {
  opacity: 1;
}

.carousel-control.prev {
  left: 20px;
}

.carousel-control.next {
  right: 20px;
}

.carousel-control:hover {
  background-color: white;
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.carousel-control:focus {
  outline: 2px solid #4a90e2;
  outline-offset: 2px;
}

/* 照片墙样式 */
  .photo-gallery {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
  }

  /* 照片网格 - 响应式优化 */
  .photo-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 15px;
    width: 100%;
  }

  /* 照片项样式 */
  .photo-item {
    aspect-ratio: 1;
    overflow: hidden;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.2);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .photo-item:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 16px rgba(0,0,0,0.3);
  }

  .photo-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 8px;
    border: 5px rgb(157, 206, 251) dashed;
    cursor: pointer;
    transition: transform 0.3s ease;
  }
  
  /* 照片预览样式 */
  .photo-preview-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.9);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
  }
  
  .photo-preview-content {
    position: relative;
    max-width: 90%;
    max-height: 90%;
  }
  
  .preview-image {
    max-width: 100%;
    max-height: 80vh;
    object-fit: contain;
    border-radius: 8px;
  }
  
  .close-preview {
    position: absolute;
    top: -40px;
    right: 0;
    background-color: transparent;
    border: none;
    color: white;
    font-size: 32px;
    cursor: pointer;
    padding: 5px 10px;
    border-radius: 50%;
    transition: background-color 0.3s ease;
  }
  
  .close-preview:hover {
    background-color: rgba(255, 255, 255, 0.2);
  }

/* 响应式设计 - 优化移动端显示 */
@media (max-width: 1024px) {
  .main-title {
    font-size: 2.2rem;
    flex-direction: column;
    gap: 10px;
  }
  
  .text-card {
    width: 100%;
    margin-bottom: 30px;
  }

/* AI 科普知识栏 */
.ai-knowledge {
  margin-top: 30px;
  background: #ffffff;
  border-radius: 16px;
  padding: 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.06);
  border: 1px solid #fee2e2;
}
.ai-knowledge .section-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 6px;
}
.ai-knowledge .section-desc { color: #6b7280; margin-bottom: 12px; }
.ai-grid { display: grid; grid-template-columns: 1.1fr .9fr; gap: 16px; }
.chart-wrap { background: #fff7f7; border-radius: 12px; padding: 8px; }
.chart { width: 100%; height: 360px; }
.extend-title { font-weight: 700; margin-bottom: 8px; }
.extend-list { color: #374151; line-height: 1.7; }
.extend-list ul { list-style: disc; margin-left: 20px; }
@media (max-width: 900px) {
  .ai-grid { grid-template-columns: 1fr; }
  .chart { height: 300px; }
}

@media (max-width: 1100px) {
  .content-grid { grid-template-columns: 1fr; }
  .sidebar { position: static; }
}
  
  .text-container {
    gap: 20px;
  }
}

@media (max-width: 768px) {
  .container {
    padding: 20px 15px;
  }
  
  .main-title {
    font-size: 1.8rem;
    padding: 15px;
  }
  
  .main-title i {
    font-size: 2.2rem;
  }
  
  .subtitle {
    font-size: 1.1rem;
    flex-direction: column;
    gap: 5px;
  }
  
  .carousel-control {
    width: 40px;
    height: 40px;
    font-size: 20px;
  }
  
  .photo-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 10px;
  }
  
  .text-card {
    padding: 20px;
  }
}

@media (max-width: 480px) {
  .photo-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .carousel-control {
    opacity: 1; /* 移动端始终显示控制按钮 */
  }
}
</style>