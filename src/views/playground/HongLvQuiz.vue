<template>
  <section class="content-section">
    <div class="container mx-auto px-4">
      <div class="card">
        <div class="card-header">
          <img src="https://img.icons8.com/color/96/000000/open-book.png" alt="quiz" class="w-16 h-16" />
          <h3>知识问答</h3>
        </div>
        <p class="card-desc">完成下列问答巩固红色主题知识。答对将获得勋章！</p>

        <div class="quiz-box">
          <div class="quiz-status">
            <span>题目 {{ currentIndex + 1 }} / {{ questions.length }}</span>
            <span>得分 {{ score }}</span>
          </div>

          <div class="quiz-card" v-if="currentIndex < questions.length">
            <h4 class="quiz-question">{{ questions[currentIndex].q }}</h4>
            <div class="quiz-options">
              <button v-for="(opt, i) in questions[currentIndex].options" :key="i"
                      class="quiz-option" :class="{ selected: selectedIndex === i }"
                      @click="selectOption(i)">
                {{ opt }}
              </button>
            </div>
            <div class="quiz-actions">
              <button class="btn" :disabled="selectedIndex===null" @click="submitAnswer">提交</button>
              <button class="btn ghost" @click="skip">跳过</button>
            </div>
          </div>

          <div class="quiz-result" v-else>
            <div class="badge">🎖</div>
            <h4>完成！你的得分：{{ score }} / {{ questions.length }}</h4>
            <div class="quiz-actions">
              <button class="btn" @click="restart">再做一次</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue';

type Question = { q: string; options: string[]; answer: number };

const questions = ref<Question[]>([
  { q: '彝海结盟体现的核心精神是？', options: ['民族团结', '科技创新', '商业合作', '环境保护'], answer: 0 },
  { q: '皎平渡“巧渡金沙江”更强调的是？', options: ['军事智慧', '文物修复', '农业生产', '艺术创作'], answer: 0 },
  { q: '会理会议的学习更侧重于？', options: ['战略决策与文化保护', '自然地理', '动物保护', '体育运动'], answer: 0 },
  { q: '昭觉县三河村的主题关键词是？', options: ['脱贫攻坚/新时代红色精神', '海洋文明', '航天探索', '工业设计'], answer: 0 },
]);

const currentIndex = ref(0);
const selectedIndex = ref<number | null>(null);
const score = ref(0);

const selectOption = (i: number) => { selectedIndex.value = i; };
const submitAnswer = () => {
  if (selectedIndex.value === null) return;
  if (selectedIndex.value === questions.value[currentIndex.value].answer) score.value += 1;
  selectedIndex.value = null;
  currentIndex.value += 1;
};
const skip = () => { selectedIndex.value = null; currentIndex.value += 1; };
const restart = () => { currentIndex.value = 0; selectedIndex.value = null; score.value = 0; };
</script>

<style scoped>
.content-section { padding: 2rem 0 3rem; }
.card { background: #ffffff; border-radius: 16px; padding: 1.5rem; box-shadow: 0 4px 20px rgba(0,0,0,0.06); }
.card-header { display: flex; align-items: center; gap: .75rem; margin-bottom: .75rem; }
.card-header h3 { font-size: 1.25rem; font-weight: 700; color: #1f2937; }
.card-desc { color: #6b7280; line-height: 1.65; }
.quiz-box { margin-top: 1rem; }
.quiz-status { display: flex; justify-content: space-between; color: #6b7280; font-size: .9rem; margin-bottom: .75rem; }
.quiz-card { background: #fff7f7; border: 1px solid #fee2e2; border-radius: 14px; padding: 1rem; }
.quiz-question { font-size: 1.05rem; font-weight: 700; color: #b91c1c; margin-bottom: .75rem; }
.quiz-options { display: grid; grid-template-columns: 1fr; gap: .5rem; }
.quiz-option { text-align: left; background: #ffffff; border: 1px solid #fecaca; border-radius: 10px; padding: .6rem .75rem; color: #374151; transition: .2s; }
.quiz-option:hover { background: #fff1f2; }
.quiz-option.selected { border-color: #f43f5e; background: #ffe4e6; }
.quiz-actions { display: flex; gap: .5rem; margin-top: .75rem; }
.btn { background: #f43f5e; color: #fff; border: none; padding: .5rem .9rem; border-radius: 10px; cursor: pointer; }
.btn:disabled { opacity: .5; cursor: not-allowed; }
.btn.ghost { background: #fff; color: #f43f5e; border: 1px solid #f43f5e; }
.quiz-result { text-align: center; padding: 1.5rem; }
.badge { font-size: 2rem; margin-bottom: .5rem; }
</style>



