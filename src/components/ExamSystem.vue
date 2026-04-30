<template>
  <div class="exam-container">
    <div class="section-header">
      <h2>📝 線上測驗系統</h2>
      <span v-if="!submitted" class="progress-label">{{ answeredCount }} / {{ questions.length }} 已作答</span>
    </div>

    <!-- Progress bar -->
    <div class="progress-bar-wrap" v-if="!submitted">
      <div class="progress-bar" :style="{ width: progressPercent + '%' }"></div>
    </div>

    <!-- Questions -->
    <template v-if="!submitted">
      <TransitionGroup name="question-list" tag="div">
        <div v-for="(q, i) in questions" :key="q.id ?? i" class="question-card">
          <div class="question-top">
            <span class="q-num">Q{{ i + 1 }}</span>
            <span class="q-type-badge" :class="'type-' + q.type">
              {{ typeLabel(q.type) }}
            </span>
          </div>
          <div class="question-title">{{ q.question }}</div>

          <div class="options">
            <div
              v-for="(opt, j) in q.options"
              :key="j"
              class="option-card"
              :class="{ selected: isSelected(i, j) }"
              @click="selectOption(i, j, q.type)"
            >
              <span class="option-letter">{{ optionLetter(j) }}</span>
              <span class="option-text">{{ opt }}</span>
              <span class="option-check" v-if="isSelected(i, j)">✓</span>
            </div>
          </div>
        </div>
      </TransitionGroup>

      <div class="submit-area">
        <button class="btn-submit" @click="submit" :disabled="answeredCount < questions.length">
          {{ answeredCount < questions.length ? `還有 ${questions.length - answeredCount} 題未作答` : '📤 提交答案' }}
        </button>
        <button class="btn-outline" @click="resetExam">重新開始</button>
      </div>
    </template>

    <!-- Result -->
    <template v-else>
      <!-- Score banner -->
      <div class="result-banner">
        <div class="score-ring-wrap">
          <svg viewBox="0 0 120 120" class="score-ring-svg">
            <circle cx="60" cy="60" r="50" fill="none" stroke="rgba(255,255,255,0.2)" stroke-width="8"/>
            <circle
              cx="60" cy="60" r="50"
              fill="none"
              stroke="white"
              stroke-width="8"
              stroke-linecap="round"
              :stroke-dasharray="scoreCircumference"
              :stroke-dashoffset="scoreOffset"
              transform="rotate(-90 60 60)"
              class="score-arc"
            />
          </svg>
          <div class="score-inner">
            <div class="score-number">{{ score }}</div>
            <div class="score-denom">/ {{ questions.length }}</div>
          </div>
        </div>

        <div class="result-right">
          <div class="result-emoji">{{ resultEmoji }}</div>
          <div class="result-msg">{{ resultMsg }}</div>
          <div class="result-percent">正確率 {{ Math.round(score / questions.length * 100) }}%</div>
        </div>
      </div>

      <!-- Review -->
      <div v-for="(q, i) in questions" :key="i" class="question-card review" :class="isCorrect(i) ? 'correct' : 'incorrect'">
        <div class="question-top">
          <span class="q-num">Q{{ i + 1 }}</span>
          <span class="result-icon">{{ isCorrect(i) ? '✅' : '❌' }}</span>
          <span class="q-type-badge" :class="'type-' + q.type">{{ typeLabel(q.type) }}</span>
        </div>
        <div class="question-title">{{ q.question }}</div>

        <div class="options">
          <div
            v-for="(opt, j) in q.options"
            :key="j"
            class="option-card review-opt"
            :class="{
              'opt-correct': isAnswerKey(q, j),
              'opt-wrong':  isWrongAnswer(i, j, q),
            }"
          >
            <span class="option-letter">{{ optionLetter(j) }}</span>
            <span class="option-text">{{ opt }}</span>
            <span class="opt-mark" v-if="isAnswerKey(q, j)">✓ 正確</span>
            <span class="opt-mark wrong" v-else-if="isWrongAnswer(i, j, q)">✗ 您的答案</span>
          </div>
        </div>

        <div class="explanation" :class="isCorrect(i) ? 'exp-correct' : 'exp-wrong'">
          <strong>{{ isCorrect(i) ? '✓ 答對！' : '✗ 答錯！' }}</strong> {{ q.explanation }}
        </div>
      </div>

      <button class="btn-submit retry" @click="resetExam">🔄 重新測驗</button>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const questions = ref([])
const answers = ref([])
const submitted = ref(false)
const score = ref(0)

onMounted(async () => {
  try {
    const res = await fetch('/questions.json')
    questions.value = await res.json()
  } catch {
    questions.value = [
      { id: 1, question: 'Vue.js 是什麼？', type: 'single', options: ['前端框架', '後端框架', '資料庫', '伺服器軟體'], answer: 0, explanation: 'Vue.js 是一個用於構建使用者介面的漸進式 JavaScript 前端框架。' },
      { id: 2, question: 'v-if 和 v-show 功能完全相同？', type: 'boolean', options: ['是', '否'], answer: 1, explanation: 'v-if 會真正移除 DOM，v-show 只是切換 CSS display，高頻切換應使用 v-show。' },
      { id: 3, question: 'ref() 用來做什麼？', type: 'single', options: ['創建響應式數據', '創建全局變數', '創建常數', '宣告元件'], answer: 0, explanation: 'ref() 是 Vue 3 Composition API 中創建響應式引用的函數。' },
      { id: 4, question: '下列哪些是 Vue 3 Composition API 的函數？', type: 'multiple', options: ['ref()', 'reactive()', 'computed()', 'watch()'], answer: [0, 1, 2, 3], explanation: '以上四個都是 Vue 3 Composition API 的核心函數。' },
    ]
  }
  answers.value = questions.value.map(q => q.type === 'multiple' ? [] : null)
})

const answeredCount = computed(() =>
  answers.value.filter((a, i) => {
    const q = questions.value[i]
    if (!q) return false
    if (q.type === 'multiple') return a.length > 0
    return a !== null
  }).length
)

const progressPercent = computed(() =>
  questions.value.length > 0 ? (answeredCount.value / questions.value.length) * 100 : 0
)

const scoreCircumference = 2 * Math.PI * 50
const scoreOffset = computed(() =>
  questions.value.length > 0
    ? scoreCircumference * (1 - score.value / questions.value.length)
    : scoreCircumference
)

const resultEmoji = computed(() => {
  const r = score.value / questions.value.length
  if (r === 1) return '🏆'
  if (r >= 0.8) return '🎉'
  if (r >= 0.6) return '👍'
  return '📖'
})

const resultMsg = computed(() => {
  const r = score.value / questions.value.length
  if (r === 1) return '滿分！太厲害了！'
  if (r >= 0.8) return '非常好！繼續保持！'
  if (r >= 0.6) return '不錯！再加把勁！'
  return '多複習一下吧！'
})

const typeLabel = (type) => {
  if (type === 'multiple') return '複選'
  if (type === 'boolean')  return '是非'
  return '單選'
}

const optionLetter = (j) => String.fromCharCode(65 + j)

const isSelected = (i, j) => {
  const a = answers.value[i]
  return Array.isArray(a) ? a.includes(j) : a === j
}

const selectOption = (i, j, type) => {
  if (submitted.value) return
  if (type === 'multiple') {
    const arr = answers.value[i]
    const idx = arr.indexOf(j)
    if (idx === -1) arr.push(j)
    else arr.splice(idx, 1)
  } else {
    answers.value[i] = j
  }
}

const isCorrect = (i) => {
  const q = questions.value[i]
  if (q.type === 'multiple') {
    return JSON.stringify([...answers.value[i]].sort()) === JSON.stringify([...q.answer].sort())
  }
  return answers.value[i] === q.answer
}

const isAnswerKey = (q, j) =>
  Array.isArray(q.answer) ? q.answer.includes(j) : q.answer === j

const isWrongAnswer = (i, j, q) => {
  if (isCorrect(i)) return false
  const a = answers.value[i]
  return Array.isArray(a) ? a.includes(j) && !isAnswerKey(q, j) : a === j && !isAnswerKey(q, j)
}

const submit = () => {
  submitted.value = true
  score.value = questions.value.filter((_, i) => isCorrect(i)).length
}

const resetExam = () => {
  submitted.value = false
  score.value = 0
  answers.value = questions.value.map(q => q.type === 'multiple' ? [] : null)
}
</script>

<style scoped>
.exam-container {
  max-width: 780px;
  margin: 0 auto;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
  flex-wrap: wrap;
  gap: 10px;
}

.section-header h2 {
  font-size: 1.9em;
  font-weight: 800;
  color: #2d3748;
}

.progress-label {
  font-size: 0.9em;
  color: #888;
  font-weight: 600;
}

.progress-bar-wrap {
  background: #e8eaf0;
  border-radius: 8px;
  height: 8px;
  margin-bottom: 28px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 8px;
  transition: width 0.4s ease;
}

.question-card {
  background: white;
  border: 2px solid #e8eaf0;
  border-radius: 18px;
  padding: 26px;
  margin-bottom: 18px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.05);
  transition: border-color 0.3s, box-shadow 0.3s;
}

.question-card:hover:not(.review) {
  border-color: #c4cbf5;
  box-shadow: 0 6px 22px rgba(102,126,234,0.12);
}

.question-card.correct { border-color: #4ecdc4; background: #f0fffd; }
.question-card.incorrect { border-color: #ff6b6b; background: #fff5f5; }

.question-top {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}

.q-num {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  font-size: 0.8em;
  font-weight: 800;
  padding: 3px 10px;
  border-radius: 8px;
  letter-spacing: 0.5px;
}

.q-type-badge {
  font-size: 0.75em;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 8px;
}

.type-single   { background: #e3f2fd; color: #1565c0; }
.type-multiple { background: #f3e5f5; color: #6a1b9a; }
.type-boolean  { background: #e8f5e9; color: #2e7d32; }

.result-icon { font-size: 1.2em; }

.question-title {
  font-size: 17px;
  font-weight: 700;
  color: #2d3748;
  line-height: 1.6;
  margin-bottom: 18px;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.option-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 13px 16px;
  background: #f7f8fc;
  border: 2px solid #e8eaf0;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
  user-select: none;
  position: relative;
}

.option-card:hover:not(.review-opt) {
  background: #eef0ff;
  border-color: #b0bef8;
}

.option-card.selected {
  background: linear-gradient(135deg, #eef1ff, #f0ebff);
  border-color: #667eea;
  box-shadow: 0 4px 14px rgba(102, 126, 234, 0.2);
}

.option-letter {
  width: 30px;
  height: 30px;
  border-radius: 8px;
  background: #e8eaf0;
  color: #555;
  font-size: 13px;
  font-weight: 800;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s;
}

.option-card.selected .option-letter {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
}

.option-text {
  flex: 1;
  font-size: 15px;
  color: #333;
  line-height: 1.4;
}

.option-check {
  color: #667eea;
  font-weight: 800;
  font-size: 16px;
}

/* Review options */
.review-opt {
  cursor: default;
}

.opt-correct {
  background: #f0fff4 !important;
  border-color: #4ecdc4 !important;
}

.opt-correct .option-letter {
  background: #4ecdc4 !important;
  color: white !important;
}

.opt-wrong {
  background: #fff5f5 !important;
  border-color: #ff6b6b !important;
}

.opt-wrong .option-letter {
  background: #ff6b6b !important;
  color: white !important;
}

.opt-mark {
  font-size: 12px;
  font-weight: 700;
  color: #4ecdc4;
  white-space: nowrap;
}

.opt-mark.wrong {
  color: #ff6b6b;
}

.explanation {
  margin-top: 16px;
  padding: 14px 16px;
  border-radius: 12px;
  font-size: 14px;
  line-height: 1.7;
}

.exp-correct { background: #f0fff4; color: #276749; border: 1px solid #c6f6d5; }
.exp-wrong   { background: #fff5f5; color: #c53030; border: 1px solid #feb2b2; }

/* Result banner */
.result-banner {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 36px 40px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 36px;
  margin-bottom: 32px;
  box-shadow: 0 12px 40px rgba(102, 126, 234, 0.4);
  flex-wrap: wrap;
}

.score-ring-wrap {
  position: relative;
  width: 110px;
  height: 110px;
  flex-shrink: 0;
}

.score-ring-svg {
  width: 110px;
  height: 110px;
}

.score-arc {
  transition: stroke-dashoffset 1s ease 0.3s;
}

.score-inner {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.score-number {
  font-size: 2.4em;
  font-weight: 900;
  line-height: 1;
}

.score-denom {
  font-size: 0.85em;
  opacity: 0.75;
}

.result-right {
  flex: 1;
  text-align: left;
}

.result-emoji {
  font-size: 2.8em;
  margin-bottom: 6px;
}

.result-msg {
  font-size: 1.5em;
  font-weight: 800;
  margin-bottom: 6px;
  letter-spacing: 0.5px;
}

.result-percent {
  font-size: 0.95em;
  opacity: 0.8;
}

/* Submit area */
.submit-area {
  display: flex;
  gap: 14px;
  justify-content: center;
  margin-top: 30px;
  flex-wrap: wrap;
}

.btn-submit {
  padding: 15px 44px;
  font-size: 16px;
  font-weight: 700;
  border: none;
  border-radius: 14px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  transition: all 0.3s ease;
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
  letter-spacing: 0.5px;
}

.btn-submit:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 10px 28px rgba(102, 126, 234, 0.55);
}

.btn-submit:disabled {
  background: linear-gradient(135deg, #a0a0a0, #808080);
  box-shadow: none;
  cursor: not-allowed;
  transform: none;
}

.btn-submit.retry {
  width: 100%;
  margin-top: 24px;
  background: linear-gradient(135deg, #4ecdc4, #009688);
  box-shadow: 0 6px 20px rgba(78, 205, 196, 0.4);
}

.btn-submit.retry:hover {
  box-shadow: 0 10px 28px rgba(78, 205, 196, 0.55);
}

.btn-outline {
  padding: 15px 30px;
  font-size: 16px;
  font-weight: 700;
  border: 2px solid #e0e4ee;
  border-radius: 14px;
  cursor: pointer;
  background: white;
  color: #888;
  transition: all 0.2s ease;
}

.btn-outline:hover {
  border-color: #ff9999;
  color: #e53e3e;
  background: #fff5f5;
}

/* Transitions */
.question-list-enter-active {
  transition: all 0.35s ease;
}
.question-list-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
</style>
