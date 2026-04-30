<template>
  <div class="qa-container">
    <div class="section-header">
      <h2>🙋 即時反饋與投票</h2>
      <span class="badge status-badge" :class="step">{{ statusText }}</span>
    </div>

    <!-- 階段 1：教師設定題目與選項 -->
    <Transition name="fade-slide" mode="out-in">
      <div v-if="step === 'setup'" class="card-box setup-stage" key="setup">
        <div class="input-group">
          <label>發起問題</label>
          <input 
            type="text" 
            v-model="question" 
            class="qa-input title-input" 
            placeholder="請輸入您想詢問學生的問題..." 
          />
        </div>

        <div class="options-setup">
          <label>設定選項</label>
          <TransitionGroup name="list" tag="div" class="option-list">
            <div v-for="(opt, i) in options" :key="opt.id" class="option-item">
              <span class="opt-label">{{ String.fromCharCode(65 + i) }}</span>
              <input 
                type="text" 
                v-model="opt.text" 
                class="qa-input" 
                :placeholder="'選項 ' + (i + 1)" 
              />
              <button class="btn-icon danger" @click="removeOption(i)" :disabled="options.length <= 2" title="移除選項">✕</button>
            </div>
          </TransitionGroup>
          <button class="btn-outline add-opt-btn" @click="addOption">＋ 新增選項</button>
        </div>

        <div class="action-row">
          <button class="btn-primary" @click="startPoll">🚀 開始投票</button>
        </div>
      </div>

      <!-- 階段 2：進行投票中 -->
      <div v-else-if="step === 'active'" class="card-box active-stage" key="active">
        <h3 class="live-question">{{ question || '未命名問題' }}</h3>
        <p class="hint-text">請同學進行作答 (點擊選項模擬投票)</p>

        <div class="voting-grid">
          <button 
            v-for="(opt, i) in options" 
            :key="opt.id" 
            class="vote-btn" 
            @click="castVote(i)"
          >
            <span class="vote-letter">{{ String.fromCharCode(65 + i) }}</span>
            <span class="vote-text">{{ opt.text || '未命名選項' }}</span>
            <span class="vote-count-badge" v-if="opt.votes > 0">{{ opt.votes }} 票</span>
          </button>
        </div>

        <div class="action-row">
          <div class="total-votes">目前總票數：<strong>{{ totalVotes }}</strong></div>
          <button class="btn-primary danger" @click="endPoll">🛑 結束投票並看結果</button>
        </div>
      </div>

      <!-- 階段 3：顯示結果 -->
      <div v-else class="card-box results-stage" key="results">
        <h3 class="live-question">{{ question || '未命名問題' }}</h3>
        <div class="total-votes-result">共收集了 {{ totalVotes }} 份回答</div>

        <div class="results-list">
          <div v-for="(opt, i) in options" :key="opt.id" class="result-row">
            <div class="result-info">
              <span class="res-letter">{{ String.fromCharCode(65 + i) }}</span>
              <span class="res-text">{{ opt.text || '未命名選項' }}</span>
              <span class="res-stats">{{ opt.votes }} 票 ({{ getPercent(opt.votes) }}%)</span>
            </div>
            <div class="progress-track">
              <div 
                class="progress-fill" 
                :style="{ width: getPercent(opt.votes) + '%' }"
              ></div>
            </div>
          </div>
        </div>

        <div class="action-row center">
          <button class="btn-outline" @click="resetQA">↺ 發起新問題</button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

let nextId = 3
const step = ref('setup') // 'setup' | 'active' | 'results'
const question = ref('')
const options = ref([
  { id: 1, text: '', votes: 0 },
  { id: 2, text: '', votes: 0 }
])

const statusText = computed(() => {
  if (step.value === 'setup') return '準備中'
  if (step.value === 'active') return '🟢 投票進行中'
  return '📊 結果結算'
})

const totalVotes = computed(() => {
  return options.value.reduce((sum, opt) => sum + opt.votes, 0)
})

const getPercent = (votes) => {
  if (totalVotes.value === 0) return 0
  return Math.round((votes / totalVotes.value) * 100)
}

const addOption = () => {
  if (options.value.length >= 6) return // 上限 6 個選項
  options.value.push({ id: nextId++, text: '', votes: 0 })
}

const removeOption = (index) => {
  if (options.value.length > 2) {
    options.value.splice(index, 1)
  }
}

const startPoll = () => {
  if (!question.value.trim()) question.value = '大家對這部分的理解程度如何？'
  options.value.forEach((opt, i) => {
    if (!opt.text.trim()) opt.text = `選項 ${String.fromCharCode(65 + i)}`
    opt.votes = 0
  })
  step.value = 'active'
}

const castVote = (index) => {
  options.value[index].votes++
}

const endPoll = () => {
  step.value = 'results'
}

const resetQA = () => {
  step.value = 'setup'
  question.value = ''
  options.value = [
    { id: nextId++, text: '', votes: 0 },
    { id: nextId++, text: '', votes: 0 }
  ]
}
</script>

<style scoped>
.qa-container {
  max-width: 780px;
  margin: 0 auto;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 24px;
}

.section-header h2 {
  font-size: 1.9em;
  font-weight: 800;
  color: #2d3748;
}

.badge {
  padding: 4px 14px;
  border-radius: 20px;
  font-size: 0.85em;
  font-weight: 600;
  transition: all 0.3s;
}
.status-badge.setup { background: #e2e8f0; color: #4a5568; }
.status-badge.active { background: #c6f6d5; color: #22543d; animation: pulse 2s infinite; }
.status-badge.results { background: #fed7d7; color: #742a2a; }

@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(72, 187, 120, 0.4); }
  70% { box-shadow: 0 0 0 6px rgba(72, 187, 120, 0); }
  100% { box-shadow: 0 0 0 0 rgba(72, 187, 120, 0); }
}

.card-box {
  background: white;
  border: 2px solid #e8eaf0;
  border-radius: 18px;
  padding: 30px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.05);
}

.input-group { margin-bottom: 24px; }
.input-group label, .options-setup label {
  display: block;
  font-size: 15px;
  font-weight: 700;
  color: #4a5568;
  margin-bottom: 8px;
}

.qa-input {
  width: 100%;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  padding: 12px 14px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.2s;
}
.qa-input:focus { border-color: #667eea; }
.title-input { font-size: 18px; font-weight: 600; padding: 14px 16px; }

.option-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 12px;
}
.option-item {
  display: flex;
  align-items: center;
  gap: 10px;
}
.opt-label {
  font-weight: 800;
  color: #667eea;
  width: 24px;
  text-align: center;
}

.btn-icon {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  font-weight: bold;
  transition: 0.2s;
}
.btn-icon.danger { background: #fed7d7; color: #c53030; }
.btn-icon.danger:hover:not(:disabled) { background: #fc8181; color: white; }
.btn-icon:disabled { opacity: 0.4; cursor: not-allowed; }

.add-opt-btn { width: 100%; padding: 10px; border-style: dashed; }

.action-row {
  margin-top: 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.action-row.center { justify-content: center; }

.btn-primary {
  padding: 14px 28px;
  font-size: 16px;
  font-weight: 700;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  box-shadow: 0 4px 14px rgba(102, 126, 234, 0.3);
  transition: all 0.2s;
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4); }
.btn-primary.danger { background: linear-gradient(135deg, #fc8181, #e53e3e); box-shadow: 0 4px 14px rgba(229, 62, 62, 0.3); }

.btn-outline {
  padding: 12px 24px;
  font-size: 15px;
  font-weight: 600;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  background: white;
  color: #4a5568;
  cursor: pointer;
  transition: all 0.2s;
}
.btn-outline:hover { border-color: #667eea; color: #667eea; }

/* Active stage */
.live-question {
  font-size: 1.6em;
  font-weight: 800;
  color: #2d3748;
  margin-bottom: 6px;
  text-align: center;
}
.hint-text {
  text-align: center;
  color: #718096;
  margin-bottom: 24px;
}

.voting-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 16px;
}
.vote-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  background: #f7fafc;
  border: 2px solid #e2e8f0;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.2s;
  text-align: left;
  position: relative;
}
.vote-btn:hover { background: #ebf4ff; border-color: #a3bffa; transform: translateY(-2px); }
.vote-btn:active { transform: scale(0.98); }

.vote-letter {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: #cbd5e0;
  color: white;
  font-weight: 800;
  display: flex;
  align-items: center;
  justify-content: center;
}
.vote-btn:hover .vote-letter { background: #667eea; }
.vote-text { flex: 1; font-size: 16px; font-weight: 600; color: #2d3748; }
.vote-count-badge {
  background: #667eea;
  color: white;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 700;
}

.total-votes { font-size: 16px; color: #4a5568; }
.total-votes strong { font-size: 1.2em; color: #667eea; }

/* Results stage */
.total-votes-result { text-align: center; margin-bottom: 30px; color: #718096; font-weight: 600; }

.results-list { display: flex; flex-direction: column; gap: 20px; }
.result-row { display: flex; flex-direction: column; gap: 8px; }
.result-info { display: flex; align-items: center; gap: 10px; }
.res-letter { font-weight: 800; color: #a0aec0; }
.res-text { flex: 1; font-size: 16px; font-weight: 700; color: #2d3748; }
.res-stats { font-weight: 800; color: #667eea; }

.progress-track {
  width: 100%;
  height: 12px;
  background: #edf2f7;
  border-radius: 10px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 10px;
  transition: width 1s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Transitions */
.fade-slide-enter-active, .fade-slide-leave-active { transition: all 0.3s ease; }
.fade-slide-enter-from { opacity: 0; transform: translateY(15px); }
.fade-slide-leave-to { opacity: 0; transform: translateY(-15px); }

.list-enter-active, .list-leave-active { transition: all 0.3s ease; }
.list-enter-from { opacity: 0; transform: translateX(-20px); }
.list-leave-to { opacity: 0; transform: translateX(20px); }
</style>