<template>
  <section class="content-section">
    <div class="container mx-auto px-4">
      <div class="card">
        <div class="card-header">
          <img src="https://img.icons8.com/color/96/000000/museum.png" alt="museum" class="w-16 h-16" />
          <h3>红色文化主题</h3>
        </div>
        <p class="card-desc">了解红色历史故事与人物，沉浸式学习爱国主义教育内容。</p>
        <div class="theme-grid">
          <div class="theme-item">
            <div class="theme-image-wrap">
              <img src="@/assets/images/honglvsquare/彝海结盟1.png" alt="冕宁县 - 彝海结盟" class="theme-image" />
            </div>
            <div class="theme-content">
              <div class="theme-header">
                <h4 class="theme-title">冕宁县 · 彝海结盟</h4>
                <span class="theme-sub">陈家大院</span>
              </div>
              <div class="theme-tags">
                <span class="tag">民族团结</span>
                <span class="tag">艰苦奋斗</span>
              </div>
            </div>
          </div>

          <div class="theme-item">
            <div class="theme-image-wrap">
              <img src="@/assets/images/honglvsquare/巧渡金沙江1.png" alt="皎平渡 - 巧渡金沙江" class="theme-image" />
            </div>
            <div class="theme-content">
              <div class="theme-header">
                <h4 class="theme-title">皎平渡 · 巧渡金沙江</h4>
                <span class="theme-sub">—</span>
              </div>
              <div class="theme-tags">
                <span class="tag">军事智慧</span>
                <span class="tag">挑战体验</span>
              </div>
            </div>
          </div>

          <div class="theme-item">
            <div class="theme-image-wrap">
              <img src="@/assets/images/honglvsquare/主理会议1.png" alt="会理市 - 会理会议" class="theme-image" />
            </div>
            <div class="theme-content">
              <div class="theme-header">
                <h4 class="theme-title">会理市 · 会理会议</h4>
                <span class="theme-sub">古城文脉</span>
              </div>
              <div class="theme-tags">
                <span class="tag">战略决策</span>
                <span class="tag">文化保护</span>
              </div>
            </div>
          </div>

          <div class="theme-item">
            <div class="theme-image-wrap">
              <img src="@/assets/images/honglvsquare/昭觉县三河村1.png" alt="昭觉县三河村 - 脱贫攻坚" class="theme-image" />
            </div>
            <div class="theme-content">
              <div class="theme-header">
                <h4 class="theme-title">昭觉县三河村 · 脱贫攻坚</h4>
                <span class="theme-sub">—</span>
              </div>
              <div class="theme-tags">
                <span class="tag">新时代红色精神</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.content-section { padding: 2rem 0 3rem; }
.card { background: #ffffff; border-radius: 16px; padding: 1.5rem; box-shadow: 0 4px 20px rgba(0,0,0,0.06); }
.card-header { display: flex; align-items: center; gap: .75rem; margin-bottom: .75rem; }
.card-header h3 { font-size: 1.25rem; font-weight: 700; color: #1f2937; }
.card-desc { color: #6b7280; line-height: 1.65; }
.theme-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1rem; margin-top: 1rem; }
.theme-item { background: #fff7f7; border: 1px solid #fee2e2; border-radius: 14px; overflow: hidden; transition: transform .25s ease, box-shadow .25s ease; }
.theme-item:hover { transform: translateY(-4px); box-shadow: 0 10px 24px rgba(0,0,0,0.08); }
.theme-image-wrap { width: 100%; aspect-ratio: 16/10; background: #fff; }
.theme-image { width: 100%; height: 100%; object-fit: cover; display: block; }
.theme-content { padding: .75rem 1rem 1rem; }
.theme-header { display: flex; align-items: baseline; justify-content: space-between; gap: .5rem; margin-bottom: .5rem; }
.theme-title { font-size: 1rem; font-weight: 700; color: #b91c1c; }
.theme-sub { font-size: .875rem; color: #9ca3af; }
.theme-tags { display: flex; flex-wrap: wrap; gap: .5rem; }
.tag { font-size: .75rem; padding: .25rem .5rem; border-radius: 9999px; background: #fee2e2; color: #991b1b; border: 1px solid #fecaca; }
</style>



