<template>
  <!-- Confetti overlay -->
  <Teleport to="body">
    <div class="confetti-wrapper" v-if="confettiItems.length">
      <div
        v-for="p in confettiItems"
        :key="p.id"
        class="confetti-particle"
        :style="{
          left: p.x + '%',
          width: p.size + 'px',
          height: p.size + 'px',
          background: p.color,
          animationDuration: p.dur + 's',
          animationDelay: p.delay + 's',
          borderRadius: p.round ? '50%' : '3px',
          transform: `rotate(${p.rot}deg)`
        }"
      />
    </div>
  </Teleport>

  <div class="lottery-container">
    <div class="section-header">
      <h2>🎰 隨機抽籤機</h2>
      <span class="badge">{{ availableCount }} 人可抽</span>
    </div>

    <!-- Main display -->
    <div class="lottery-stage">
      <div class="lottery-display" :class="{ spinning: isSpinning, winner: !isSpinning && result && result !== '已無可抽名單！', 'winner-flash': isWinnerFlash }">
        <!-- 飛出星星 -->
        <div class="star-layer">
          <div v-for="s in flyingStars" :key="s.id" class="flying-star" :style="{ '--ang': s.angle + 'deg' }">{{ s.emoji }}</div>
        </div>
        <div class="display-inner">
          <div class="display-label" v-if="!result">點擊下方開始抽籤</div>
          <div class="display-name" v-else>{{ result }}</div>
        </div>
      </div>
    </div>

    <!-- Controls -->
    <div class="controls-row">
      <button class="btn-start" @click="startLottery" :disabled="isSpinning">
        <span>{{ isSpinning ? '🎲 抽籤中...' : '🎰 開始抽籤' }}</span>
      </button>
    </div>

    <div class="options-row">
      <label class="toggle-label">
        <div class="toggle-switch" :class="{ on: noDuplicate }" @click="noDuplicate = !noDuplicate">
          <div class="toggle-knob"></div>
        </div>
        <span>不重複抽籤</span>
      </label>

      <button class="btn-outline" @click="showEditNames = !showEditNames">
        ✏️ {{ showEditNames ? '收起名單' : '編輯名單' }}
      </button>

      <button class="btn-outline danger" @click="resetDrawn" v-if="drawnList.length > 0">
        🔄 重置已抽
      </button>
    </div>

    <!-- Name editor -->
    <Transition name="slide-down">
      <div class="name-editor" v-if="showEditNames">
        <div class="editor-header">
          <span>📋 名單管理（每行一個名字）</span>
          <button class="btn-save" @click="saveNames">儲存名單</button>
        </div>
        <textarea
          v-model="nameInput"
          class="name-textarea"
          rows="6"
          placeholder="輸入學生姓名，每行一個..."
        ></textarea>
      </div>
    </Transition>

    <!-- Drawn list -->
    <Transition name="slide-down">
      <div class="drawn-list" v-if="drawnList.length > 0">
        <h3>已抽過 <span class="count-badge">{{ drawnList.length }}</span></h3>
        <div class="drawn-items">
          <span
            v-for="(name, i) in drawnList"
            :key="i"
            class="drawn-tag"
            :class="{ latest: i === drawnList.length - 1 }"
          >
            {{ name }}
          </span>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const DEFAULT_NAMES = ['王小明', '李美華', '陳建宏', '黃雨柔', '林家宏', '張佳琪', '吳德昱', '劉品妤', '周怡安', '郭致遠']

const nameInput = ref(DEFAULT_NAMES.join('\n'))
const studentList = ref([...DEFAULT_NAMES])
const result = ref('')
const isSpinning = ref(false)
const noDuplicate = ref(false)
const drawnList = ref([])
const showEditNames = ref(false)
const confettiItems = ref([])
const isWinnerFlash = ref(false)
const flyingStars = ref([])

const availableCount = computed(() => {
  if (!noDuplicate.value) return studentList.value.length
  return studentList.value.filter(s => !drawnList.value.includes(s)).length
})

const saveNames = () => {
  const names = nameInput.value.split('\n').map(s => s.trim()).filter(Boolean)
  studentList.value = names.length > 0 ? names : [...DEFAULT_NAMES]
  drawnList.value = []
  result.value = ''
  showEditNames.value = false
}

// ── Audio ──────────────────────────────────────────────────────────────
let audioCtx = null
function getAudio() {
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)()
    return audioCtx
  } catch { return null }
}

function playTick() {
  const ctx = getAudio()
  if (!ctx) return
  const osc = ctx.createOscillator(), g = ctx.createGain()
  osc.connect(g); g.connect(ctx.destination)
  osc.type = 'square'
  osc.frequency.setValueAtTime(600 + Math.random() * 600, ctx.currentTime)
  g.gain.setValueAtTime(0.07, ctx.currentTime)
  g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.055)
  osc.start(); osc.stop(ctx.currentTime + 0.055)
}

function playWinner() {
  const ctx = getAudio()
  if (!ctx) return
  const notes = [
    { freq: 523, t: 0,    dur: 0.2 },
    { freq: 659, t: 0.15, dur: 0.2 },
    { freq: 784, t: 0.28, dur: 0.2 },
    { freq: 1047, t: 0.4, dur: 0.55 },
    { freq: 1319, t: 0.4, dur: 0.55 },
    { freq: 1568, t: 0.4, dur: 0.55 },
  ]
  notes.forEach(({ freq, t, dur }) => {
    const osc = ctx.createOscillator(), g = ctx.createGain()
    osc.connect(g); g.connect(ctx.destination)
    osc.type = 'triangle'
    const st = ctx.currentTime + t
    osc.frequency.setValueAtTime(freq, st)
    g.gain.setValueAtTime(0.28, st)
    g.gain.exponentialRampToValueAtTime(0.001, st + dur)
    osc.start(st); osc.stop(st + dur)
  })
}

// ── Visual effects ─────────────────────────────────────────────────────
const launchConfetti = () => {
  const colors = ['#ff6b6b', '#ffd93d', '#6bcb77', '#4d96ff', '#ff6bcd', '#a29bfe', '#ff9f43']
  confettiItems.value = Array.from({ length: 80 }, (_, i) => ({
    id: i,
    x: Math.random() * 100,
    color: colors[i % colors.length],
    size: 7 + Math.random() * 10,
    delay: Math.random() * 0.6,
    dur: 2 + Math.random() * 1.5,
    rot: Math.random() * 360,
    round: Math.random() > 0.5,
  }))
  setTimeout(() => { confettiItems.value = [] }, 3500)
}

function triggerWinnerEffects() {
  // 白色閃光
  isWinnerFlash.value = true
  setTimeout(() => { isWinnerFlash.value = false }, 800)

  // 飛出星星
  flyingStars.value = Array.from({ length: 14 }, (_, i) => ({
    id: i,
    angle: (i / 14) * 360,
    emoji: ['⭐', '✨', '🌟', '💫', '🎉'][i % 5],
  }))
  setTimeout(() => { flyingStars.value = [] }, 1300)
}

const startLottery = () => {
  const available = noDuplicate.value
    ? studentList.value.filter(s => !drawnList.value.includes(s))
    : studentList.value

  if (available.length === 0) {
    result.value = '已無可抽名單！'
    return
  }

  isSpinning.value = true
  result.value = ''
  let count = 0
  let delay = 50

  const spin = () => {
    result.value = available[Math.floor(Math.random() * available.length)]
    playTick()
    count++

    if (count >= 30) {
      isSpinning.value = false
      if (noDuplicate.value && !drawnList.value.includes(result.value)) {
        drawnList.value.push(result.value)
      }
      playWinner()
      launchConfetti()
      triggerWinnerEffects()
      return
    }

    if (count > 22) delay = 80 + (count - 22) * 40
    else if (count > 14) delay = 65

    setTimeout(spin, delay)
  }

  spin()
}

const resetDrawn = () => {
  drawnList.value = []
  result.value = ''
}
</script>

<style scoped>
.lottery-container {
  max-width: 700px;
  margin: 0 auto;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 32px;
}

.section-header h2 {
  font-size: 1.9em;
  font-weight: 800;
  color: #2d3748;
}

.badge {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  padding: 4px 14px;
  border-radius: 20px;
  font-size: 0.85em;
  font-weight: 600;
}

.lottery-stage {
  margin-bottom: 24px;
}

.lottery-display {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  border-radius: 20px;
  padding: 12px;
  box-shadow: 0 12px 40px rgba(240, 147, 251, 0.35);
  transition: box-shadow 0.3s ease;
  position: relative;
  overflow: visible;
}

.lottery-display.spinning {
  animation: stagePulse 0.18s infinite;
  box-shadow: 0 16px 50px rgba(240, 147, 251, 0.6);
}

.lottery-display.winner {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  box-shadow: 0 16px 50px rgba(102, 126, 234, 0.5);
  animation: winnerGlow 1s ease-out;
}

@keyframes stagePulse {
  0%, 100% { transform: scale(1); }
  50%       { transform: scale(1.015); }
}

@keyframes winnerGlow {
  0%   { transform: scale(1.05); }
  50%  { transform: scale(1.02); }
  100% { transform: scale(1); }
}

.display-inner {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 14px;
  min-height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 30px;
  backdrop-filter: blur(4px);
}

.display-label {
  color: rgba(255, 255, 255, 0.8);
  font-size: 1.3em;
  font-weight: 500;
  letter-spacing: 1px;
}

.display-name {
  color: white;
  font-size: 3.8em;
  font-weight: 900;
  letter-spacing: 4px;
  text-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
}

.controls-row {
  margin-bottom: 16px;
}

.btn-start {
  width: 100%;
  padding: 18px;
  font-size: 18px;
  font-weight: 700;
  border: none;
  border-radius: 14px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  transition: all 0.3s ease;
  letter-spacing: 1px;
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-start:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 10px 28px rgba(102, 126, 234, 0.55);
}

.btn-start:disabled {
  opacity: 0.65;
  cursor: not-allowed;
  transform: none;
}

.options-row {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
  margin-bottom: 24px;
}

.toggle-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 500;
  color: #444;
  user-select: none;
}

.toggle-switch {
  width: 44px;
  height: 24px;
  background: #ddd;
  border-radius: 12px;
  position: relative;
  transition: background 0.3s ease;
  cursor: pointer;
}

.toggle-switch.on {
  background: linear-gradient(135deg, #667eea, #764ba2);
}

.toggle-knob {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 18px;
  height: 18px;
  background: white;
  border-radius: 50%;
  transition: transform 0.3s ease;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.toggle-switch.on .toggle-knob {
  transform: translateX(20px);
}

.btn-outline {
  padding: 8px 18px;
  font-size: 14px;
  font-weight: 600;
  border: 2px solid #c4cbf5;
  border-radius: 50px;
  cursor: pointer;
  background: white;
  color: #667eea;
  transition: all 0.2s ease;
}

.btn-outline:hover {
  background: #f0f2ff;
  border-color: #667eea;
}

.btn-outline.danger {
  color: #ff6b6b;
  border-color: #ffcdd2;
}

.btn-outline.danger:hover {
  background: #fff5f5;
  border-color: #ff6b6b;
}

.name-editor {
  background: white;
  border: 2px solid #e8eaf0;
  border-radius: 14px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
}

.editor-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
  font-size: 14px;
  color: #555;
  font-weight: 600;
}

.btn-save {
  padding: 6px 18px;
  font-size: 13px;
  font-weight: 700;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  transition: all 0.2s ease;
}

.btn-save:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.name-textarea {
  width: 100%;
  border: 2px solid #e8eaf0;
  border-radius: 10px;
  padding: 12px 14px;
  font-size: 14px;
  font-family: 'Microsoft YaHei', sans-serif;
  resize: vertical;
  outline: none;
  transition: border-color 0.2s ease;
  color: #333;
  line-height: 1.8;
}

.name-textarea:focus {
  border-color: #667eea;
}

.drawn-list {
  background: white;
  border: 2px solid #e8eaf0;
  border-radius: 14px;
  padding: 20px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
}

.drawn-list h3 {
  color: #555;
  font-size: 15px;
  margin-bottom: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.count-badge {
  background: #ffe0e0;
  color: #e53e3e;
  padding: 2px 10px;
  border-radius: 12px;
  font-size: 13px;
}

.drawn-items {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.drawn-tag {
  background: #f0f0f0;
  color: #999;
  padding: 6px 16px;
  border-radius: 20px;
  font-size: 14px;
  text-decoration: line-through;
  transition: all 0.3s ease;
}

.drawn-tag.latest {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  text-decoration: none;
  font-weight: 600;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.35);
}

/* ── Winner flash ── */
.lottery-display.winner-flash::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.6);
  animation: lotteryFlash 0.8s ease-out forwards;
  pointer-events: none;
  z-index: 5;
}
@keyframes lotteryFlash {
  0%   { opacity: 1; }
  100% { opacity: 0; }
}

/* ── Flying stars ── */
.star-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: visible;
  z-index: 10;
  border-radius: 20px;
}
.flying-star {
  position: absolute;
  top: 50%;
  left: 50%;
  font-size: 1.5em;
  animation: starFly 1.2s ease-out forwards;
}
@keyframes starFly {
  0%   { opacity: 1; transform: translate(-50%, -50%) rotate(var(--ang)) translateY(0px) scale(1.2); }
  100% { opacity: 0; transform: translate(-50%, -50%) rotate(var(--ang)) translateY(-130px) scale(0.2); }
}

/* Transitions */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
  max-height: 0;
}
.slide-down-enter-to,
.slide-down-leave-from {
  max-height: 400px;
}

</style>
