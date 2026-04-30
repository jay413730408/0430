<template>
  <div class="timer-container">
    <div class="section-header">
      <h2>⏱️ 小組報告計時器</h2>
    </div>

    <!-- Preset buttons -->
    <div class="presets">
      <button
        v-for="min in [3, 5, 10]"
        :key="min"
        class="preset-btn"
        :class="{ active: totalSeconds === min * 60 && !isRunning }"
        :disabled="isRunning"
        @click="setTimer(min * 60)"
      >
        <span class="preset-min">{{ min }}</span>
        <span class="preset-label">分鐘</span>
      </button>

      <div class="custom-input-wrap" :class="{ disabled: isRunning }">
        <input
          type="number"
          v-model.number="customMin"
          class="custom-input"
          min="1"
          max="60"
          placeholder="自訂"
          :disabled="isRunning"
          @keyup.enter="setTimer(customMin * 60)"
        />
        <button class="custom-set-btn" :disabled="isRunning || !customMin" @click="setTimer(customMin * 60)">
          設定
        </button>
      </div>
    </div>

    <!-- SVG Circular Timer -->
    <div class="timer-stage">
      <svg viewBox="0 0 220 220" class="timer-svg">
        <!-- Track -->
        <circle
          cx="110" cy="110" r="90"
          fill="none"
          stroke="#e8eaf0"
          stroke-width="10"
        />
        <!-- Progress arc -->
        <circle
          cx="110" cy="110" r="90"
          fill="none"
          :stroke="timerColor"
          stroke-width="10"
          stroke-linecap="round"
          :stroke-dasharray="circumference"
          :stroke-dashoffset="dashOffset"
          transform="rotate(-90 110 110)"
          class="progress-arc"
        />
        <!-- Glow filter -->
        <defs>
          <filter id="glow">
            <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
            <feMerge>
              <feMergeNode in="coloredBlur"/>
              <feMergeNode in="SourceGraphic"/>
            </feMerge>
          </filter>
        </defs>
        <!-- Time text -->
        <text
          x="110" y="100"
          text-anchor="middle"
          font-family="'Courier New', monospace"
          font-size="38"
          font-weight="900"
          :fill="timerColor"
          filter="url(#glow)"
        >{{ formatTime(seconds) }}</text>
        <text
          x="110" y="130"
          text-anchor="middle"
          font-family="'Microsoft YaHei', sans-serif"
          font-size="13"
          fill="#aaa"
        >{{ statusLabel }}</text>
      </svg>

      <!-- Critical flash overlay -->
      <div class="critical-flash" v-if="isCritical"></div>
    </div>

    <!-- Time up banner -->
    <Transition name="bounce-in">
      <div class="finished-banner" v-if="finished && seconds === 0">
        ⏰ 時間到！
      </div>
    </Transition>

    <!-- Control buttons -->
    <div class="controls">
      <button class="btn-ctrl start" @click="start" :disabled="isRunning || seconds === 0">
        ▶ 開始
      </button>
      <button class="btn-ctrl pause" @click="pause" :disabled="!isRunning">
        ⏸ 暫停
      </button>
      <button class="btn-ctrl reset" @click="reset">
        ↺ 重設
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const RADIUS = 90
const circumference = 2 * Math.PI * RADIUS

const seconds = ref(0)
const totalSeconds = ref(0)
const isRunning = ref(false)
const finished = ref(false)
const customMin = ref(null)
let timer = null

const progress = computed(() => {
  if (totalSeconds.value === 0) return 1
  return seconds.value / totalSeconds.value
})

const dashOffset = computed(() => circumference * (1 - progress.value))

const timerColor = computed(() => {
  if (totalSeconds.value === 0) return '#667eea'
  if (progress.value > 0.5) return '#4ecdc4'
  if (progress.value > 0.2) return '#f9ca24'
  return '#ff6b6b'
})

const isCritical = computed(() => seconds.value <= 10 && isRunning.value && seconds.value > 0)

const statusLabel = computed(() => {
  if (finished.value && seconds.value === 0) return '時間到！'
  if (isRunning.value) return '倒數中...'
  if (seconds.value > 0) return '準備開始'
  return '請選擇時間'
})

const setTimer = (s) => {
  reset()
  seconds.value = s
  totalSeconds.value = s
  finished.value = false
}

const start = () => {
  if (seconds.value <= 0) return
  isRunning.value = true
  finished.value = false
  timer = setInterval(() => {
    seconds.value--
    if (seconds.value <= 0) {
      clearInterval(timer)
      isRunning.value = false
      seconds.value = 0
      finished.value = true
    }
  }, 1000)
}

const pause = () => {
  clearInterval(timer)
  isRunning.value = false
}

const reset = () => {
  clearInterval(timer)
  isRunning.value = false
  seconds.value = 0
  totalSeconds.value = 0
  finished.value = false
  customMin.value = null
}

const formatTime = (s) => {
  const m = Math.floor(s / 60)
  const sec = s % 60
  return `${m}:${String(sec).padStart(2, '0')}`
}
</script>

<style scoped>
.timer-container {
  max-width: 560px;
  margin: 0 auto;
  text-align: center;
}

.section-header {
  margin-bottom: 32px;
}

.section-header h2 {
  font-size: 1.9em;
  font-weight: 800;
  color: #2d3748;
}

.presets {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 36px;
  flex-wrap: wrap;
  align-items: center;
}

.preset-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 14px 22px;
  border: 2px solid #e8eaf0;
  border-radius: 16px;
  cursor: pointer;
  background: white;
  transition: all 0.25s ease;
  box-shadow: 0 3px 10px rgba(0,0,0,0.06);
}

.preset-btn:hover:not(:disabled) {
  border-color: #667eea;
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.25);
}

.preset-btn.active {
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-color: transparent;
  color: white;
  box-shadow: 0 6px 18px rgba(102, 126, 234, 0.4);
}

.preset-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
  transform: none;
}

.preset-min {
  font-size: 1.6em;
  font-weight: 900;
  line-height: 1;
}

.preset-label {
  font-size: 0.72em;
  font-weight: 600;
  opacity: 0.75;
  margin-top: 2px;
}

.custom-input-wrap {
  display: flex;
  align-items: center;
  gap: 6px;
  background: white;
  border: 2px solid #e8eaf0;
  border-radius: 16px;
  padding: 8px 12px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.06);
  transition: border-color 0.2s;
}

.custom-input-wrap:not(.disabled):hover {
  border-color: #667eea;
}

.custom-input-wrap.disabled {
  opacity: 0.45;
}

.custom-input {
  width: 56px;
  border: none;
  outline: none;
  font-size: 1em;
  font-weight: 700;
  text-align: center;
  color: #333;
  background: transparent;
}

.custom-input::placeholder {
  color: #bbb;
  font-weight: 500;
}

.custom-set-btn {
  padding: 5px 12px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  font-size: 13px;
  font-weight: 700;
  transition: all 0.2s;
}

.custom-set-btn:hover:not(:disabled) {
  opacity: 0.85;
}

.custom-set-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.timer-stage {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 24px;
}

.timer-svg {
  width: 260px;
  height: 260px;
  filter: drop-shadow(0 8px 24px rgba(0,0,0,0.1));
}

.progress-arc {
  transition: stroke-dashoffset 0.8s ease, stroke 0.6s ease;
}

.critical-flash {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: rgba(255, 107, 107, 0.12);
  animation: flash 0.6s ease-in-out infinite;
  pointer-events: none;
}

@keyframes flash {
  0%, 100% { opacity: 0; }
  50%       { opacity: 1; }
}

.finished-banner {
  background: linear-gradient(135deg, #ff6b6b, #ee5a24);
  color: white;
  padding: 16px 32px;
  border-radius: 16px;
  font-size: 1.4em;
  font-weight: 800;
  margin-bottom: 24px;
  box-shadow: 0 8px 24px rgba(255, 107, 107, 0.4);
  letter-spacing: 2px;
}

.bounce-in-enter-active {
  animation: bounceIn 0.5s ease;
}
.bounce-in-leave-active {
  animation: bounceIn 0.3s ease reverse;
}

@keyframes bounceIn {
  0%   { transform: scale(0.5); opacity: 0; }
  70%  { transform: scale(1.08); }
  100% { transform: scale(1); opacity: 1; }
}

.controls {
  display: flex;
  gap: 14px;
  justify-content: center;
  flex-wrap: wrap;
}

.btn-ctrl {
  padding: 14px 36px;
  font-size: 16px;
  font-weight: 700;
  border: none;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  letter-spacing: 0.5px;
}

.btn-ctrl:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 8px 22px rgba(0,0,0,0.18);
}

.btn-ctrl:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  transform: none;
}

.btn-ctrl.start  { background: linear-gradient(135deg, #4ecdc4, #009688); color: white; }
.btn-ctrl.pause  { background: linear-gradient(135deg, #ffd93d, #f9a825); color: #333; }
.btn-ctrl.reset  { background: linear-gradient(135deg, #ff6b6b, #ee5a24); color: white; }
</style>
