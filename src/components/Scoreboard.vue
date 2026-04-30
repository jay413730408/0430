<template>
  <div class="scoreboard-container">
    <div class="section-header">
      <h2>📊 小組計分板</h2>
      <button class="btn-add-team" @click="addTeam">＋ 新增小組</button>
    </div>

    <div class="scoreboard-grid">
      <div
        v-for="(group, index) in sortedGroups"
        :key="group.id"
        class="score-card"
        :class="['theme-' + (group.id % 6), { 'first-place': isFirst(group) }, cardFlash[group.id] ? 'card-flash-' + cardFlash[group.id] : '']"
      >
        <!-- Effects layer -->
        <div class="effect-layer">
          <div v-for="ef in (cardFloats[group.id] || [])" :key="ef.id" class="float-label" :class="'fl-' + ef.type">{{ ef.text }}</div>
          <div v-for="sp in (cardSparks[group.id] || [])" :key="sp.id" class="spark-dot" :style="{ '--ang': sp.angle + 'deg' }">⭐</div>
        </div>
        <!-- Rank badge -->
        <div class="rank-badge">
          <span v-if="getRank(group) === 1">🥇</span>
          <span v-else-if="getRank(group) === 2">🥈</span>
          <span v-else-if="getRank(group) === 3">🥉</span>
          <span v-else class="rank-num">#{{ getRank(group) }}</span>
        </div>

        <!-- Remove team -->
        <button class="btn-remove" @click="removeTeam(group.id)" title="移除小組">✕</button>

        <!-- Team name (editable) -->
        <div class="group-name-wrap">
          <input
            v-if="editingId === group.id"
            class="name-input"
            v-model="group.name"
            @blur="editingId = null"
            @keyup.enter="editingId = null"
            ref="nameInputRef"
            @click.stop
          />
          <div v-else class="group-name" @click="startEdit(group.id)">
            {{ group.name }} <span class="edit-hint">✎</span>
          </div>
        </div>

        <!-- Score -->
        <Transition name="score-pop">
          <div class="score-value" :key="group.score">{{ group.score }}</div>
        </Transition>

        <!-- Progress bar -->
        <div class="score-bar-wrap">
          <div
            class="score-bar"
            :style="{ width: maxScore > 0 ? (group.score / maxScore * 100) + '%' : '0%' }"
          ></div>
        </div>

        <!-- Buttons -->
        <div class="btn-group">
          <button class="btn-score minus" @click="addScore(group, -1)">−1</button>
          <button class="btn-score plus1" @click="addScore(group, 1)">+1</button>
          <button class="btn-score plus5" @click="addScore(group, 5)">+5</button>
        </div>
      </div>
    </div>

    <button class="btn-reset" @click="resetAll">↺ 重設所有分數</button>
  </div>
</template>

<script setup>
import { reactive, ref, computed, nextTick } from 'vue'

let nextId = 5

const groups = reactive([
  { id: 1, name: '第一組', score: 0 },
  { id: 2, name: '第二組', score: 0 },
  { id: 3, name: '第三組', score: 0 },
  { id: 4, name: '第四組', score: 0 },
])

const editingId = ref(null)
const nameInputRef = ref(null)

const sortedGroups = computed(() => [...groups].sort((a, b) => b.score - a.score))
const maxScore = computed(() => Math.max(...groups.map(g => g.score), 1))

const getRank = (group) => sortedGroups.value.findIndex(g => g.id === group.id) + 1
const isFirst = (group) => {
  const max = Math.max(...groups.map(g => g.score))
  return max > 0 && group.score === max
}

// ── Audio ──────────────────────────────────────────────────────────────
let audioCtx = null
function getAudio() {
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)()
    return audioCtx
  } catch { return null }
}

function playSound(type) {
  const ctx = getAudio()
  if (!ctx) return
  if (type === 'plus1') {
    const osc = ctx.createOscillator(), g = ctx.createGain()
    osc.connect(g); g.connect(ctx.destination)
    osc.type = 'sine'
    osc.frequency.setValueAtTime(880, ctx.currentTime)
    osc.frequency.setValueAtTime(1108, ctx.currentTime + 0.08)
    g.gain.setValueAtTime(0.3, ctx.currentTime)
    g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.4)
    osc.start(); osc.stop(ctx.currentTime + 0.4)
  } else if (type === 'plus5') {
    // 上升五音階 fanfare
    ;[523, 659, 784, 1047, 1319].forEach((freq, i) => {
      const osc = ctx.createOscillator(), g = ctx.createGain()
      osc.connect(g); g.connect(ctx.destination)
      osc.type = 'triangle'
      const t = ctx.currentTime + i * 0.1
      osc.frequency.setValueAtTime(freq, t)
      g.gain.setValueAtTime(0.28, t)
      g.gain.exponentialRampToValueAtTime(0.001, t + 0.45)
      osc.start(t); osc.stop(t + 0.45)
    })
  } else if (type === 'minus') {
    // 下降鋸齒音
    const osc = ctx.createOscillator(), g = ctx.createGain()
    osc.connect(g); g.connect(ctx.destination)
    osc.type = 'sawtooth'
    osc.frequency.setValueAtTime(400, ctx.currentTime)
    osc.frequency.exponentialRampToValueAtTime(140, ctx.currentTime + 0.5)
    g.gain.setValueAtTime(0.2, ctx.currentTime)
    g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.5)
    osc.start(); osc.stop(ctx.currentTime + 0.5)
  }
}

// ── Visual effects ─────────────────────────────────────────────────────
const cardFlash = reactive({})   // groupId → 'plus1' | 'plus5' | 'minus'
const cardFloats = reactive({})  // groupId → [{id, text, type}]
const cardSparks = reactive({})  // groupId → [{id, angle}]  (only +5)
let _eid = 0

function triggerEffect(group, pts) {
  const gid = group.id
  const eid = _eid++
  const type = pts >= 5 ? 'plus5' : pts > 0 ? 'plus1' : 'minus'

  // 閃光
  cardFlash[gid] = type
  setTimeout(() => { delete cardFlash[gid] }, 700)

  // 浮起數字
  if (!cardFloats[gid]) cardFloats[gid] = []
  const label = { id: eid, text: pts > 0 ? `+${pts}` : `${pts}`, type }
  cardFloats[gid].push(label)
  setTimeout(() => {
    if (cardFloats[gid]) cardFloats[gid] = cardFloats[gid].filter(e => e.id !== eid)
  }, 1100)

  // +5 星星爆炸
  if (pts >= 5) {
    if (!cardSparks[gid]) cardSparks[gid] = []
    const sparks = Array.from({ length: 10 }, (_, i) => ({ id: eid * 100 + i, angle: i * 36 }))
    cardSparks[gid].push(...sparks)
    setTimeout(() => {
      if (cardSparks[gid]) cardSparks[gid] = cardSparks[gid].filter(s => !sparks.find(sp => sp.id === s.id))
    }, 900)
  }
}

const addScore = (group, pts) => {
  group.score = Math.max(0, group.score + pts)
  playSound(pts >= 5 ? 'plus5' : pts > 0 ? 'plus1' : 'minus')
  triggerEffect(group, pts)
}

const addTeam = () => {
  groups.push({ id: nextId++, name: `第${groups.length + 1}組`, score: 0 })
}

const removeTeam = (id) => {
  const idx = groups.findIndex(g => g.id === id)
  if (idx !== -1) groups.splice(idx, 1)
}

const startEdit = async (id) => {
  editingId.value = id
  await nextTick()
  if (nameInputRef.value) nameInputRef.value.focus?.()
}

const resetAll = () => {
  groups.forEach(g => (g.score = 0))
}
</script>

<style scoped>
.scoreboard-container {
  max-width: 1000px;
  margin: 0 auto;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 30px;
  flex-wrap: wrap;
  gap: 12px;
}

.section-header h2 {
  font-size: 1.9em;
  font-weight: 800;
  color: #2d3748;
}

.btn-add-team {
  padding: 10px 22px;
  font-size: 15px;
  font-weight: 700;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  transition: all 0.25s ease;
  box-shadow: 0 4px 14px rgba(102, 126, 234, 0.35);
}

.btn-add-team:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.5);
}

.scoreboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 20px;
  margin-bottom: 28px;
}

.score-card {
  border-radius: 20px;
  padding: 28px 20px 22px;
  text-align: center;
  position: relative;
  transition: all 0.35s ease;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
  color: white;
  overflow: hidden;
}

.score-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255,255,255,0.1);
  border-radius: 20px;
  pointer-events: none;
}

/* Card themes */
.theme-0 { background: linear-gradient(135deg, #ff6b6b, #ee5a24); }
.theme-1 { background: linear-gradient(135deg, #4ecdc4, #009688); }
.theme-2 { background: linear-gradient(135deg, #ffd93d, #f9a825); color: #333; }
.theme-3 { background: linear-gradient(135deg, #a29bfe, #6c5ce7); }
.theme-4 { background: linear-gradient(135deg, #fd79a8, #e84393); }
.theme-5 { background: linear-gradient(135deg, #55efc4, #00b894); }

.theme-2 .group-name,
.theme-2 .score-value,
.theme-2 .rank-badge,
.theme-2 .btn-score,
.theme-2 .rank-num {
  color: #333 !important;
}

.first-place {
  transform: scale(1.06);
  box-shadow: 0 14px 40px rgba(0, 0, 0, 0.2);
  z-index: 1;
}

.rank-badge {
  position: absolute;
  top: 12px;
  left: 14px;
  font-size: 1.5em;
  line-height: 1;
}

.rank-num {
  font-size: 0.7em;
  font-weight: 700;
  color: rgba(255,255,255,0.8);
}

.btn-remove {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 24px;
  height: 24px;
  border: none;
  background: rgba(255,255,255,0.25);
  color: rgba(255,255,255,0.9);
  border-radius: 50%;
  cursor: pointer;
  font-size: 11px;
  line-height: 1;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-remove:hover {
  background: rgba(255,255,255,0.5);
}

.group-name-wrap {
  margin-bottom: 12px;
  margin-top: 10px;
}

.group-name {
  font-size: 1.1em;
  font-weight: 700;
  cursor: text;
  padding: 4px 10px;
  border-radius: 8px;
  transition: background 0.2s;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.group-name:hover {
  background: rgba(255,255,255,0.2);
}

.edit-hint {
  font-size: 0.8em;
  opacity: 0.6;
}

.name-input {
  background: rgba(255,255,255,0.9);
  border: 2px solid rgba(255,255,255,0.9);
  border-radius: 8px;
  padding: 4px 10px;
  font-size: 1em;
  font-weight: 700;
  text-align: center;
  width: 80%;
  color: #333;
  outline: none;
}

.score-value {
  font-size: 4em;
  font-weight: 900;
  line-height: 1;
  margin-bottom: 14px;
  text-shadow: 0 4px 12px rgba(0,0,0,0.15);
  color: white;
}

.score-pop-enter-active,
.score-pop-leave-active {
  transition: all 0.25s ease;
}
.score-pop-enter-from {
  transform: scale(1.4);
  opacity: 0;
}
.score-pop-leave-to {
  transform: scale(0.6);
  opacity: 0;
}

.score-bar-wrap {
  background: rgba(0,0,0,0.15);
  border-radius: 8px;
  height: 8px;
  margin-bottom: 18px;
  overflow: hidden;
}

.score-bar {
  height: 100%;
  background: rgba(255,255,255,0.7);
  border-radius: 8px;
  transition: width 0.5s ease;
  min-width: 4px;
}

.btn-group {
  display: flex;
  gap: 8px;
  justify-content: center;
}

.btn-score {
  flex: 1;
  padding: 8px 4px;
  font-size: 15px;
  font-weight: 700;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
  background: rgba(255,255,255,0.25);
  color: white;
}

.btn-score:hover {
  background: rgba(255,255,255,0.45);
  transform: translateY(-2px);
}

.btn-score:active {
  transform: scale(0.95);
}

.btn-reset {
  width: 100%;
  padding: 14px;
  font-size: 16px;
  font-weight: 700;
  border: 2px solid #e0e4ee;
  border-radius: 12px;
  cursor: pointer;
  background: white;
  color: #888;
  transition: all 0.25s ease;
}

.btn-reset:hover {
  background: #fff5f5;
  border-color: #ff9999;
  color: #e53e3e;
}

/* ── Effect layer ── */
.effect-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: visible;
  z-index: 20;
}

/* 浮起數字 */
.float-label {
  position: absolute;
  bottom: 40%;
  left: 50%;
  transform: translateX(-50%);
  font-size: 2em;
  font-weight: 900;
  animation: floatUp 1.1s ease-out forwards;
  white-space: nowrap;
  user-select: none;
}
.fl-plus1 { color: #7fffb0; text-shadow: 0 2px 10px rgba(0,220,100,0.9); }
.fl-plus5 { color: #ffe44d; text-shadow: 0 2px 14px rgba(255,200,0,0.95); font-size: 2.5em; }
.fl-minus  { color: #ff6b6b; text-shadow: 0 2px 10px rgba(255,0,0,0.9); }

@keyframes floatUp {
  0%   { opacity: 1; transform: translateX(-50%) translateY(0)    scale(1); }
  20%  { opacity: 1; transform: translateX(-50%) translateY(-20px) scale(1.4); }
  100% { opacity: 0; transform: translateX(-50%) translateY(-90px) scale(0.8); }
}

/* 星星爆炸 */
.spark-dot {
  position: absolute;
  top: 50%;
  left: 50%;
  font-size: 0.9em;
  animation: sparkFly 0.85s ease-out forwards;
}
@keyframes sparkFly {
  0%   { opacity: 1; transform: translate(-50%,-50%) rotate(var(--ang)) translateY(0px) scale(1); }
  100% { opacity: 0; transform: translate(-50%,-50%) rotate(var(--ang)) translateY(-75px) scale(0.2); }
}

/* 卡片閃光 */
.card-flash-plus1::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(120, 255, 160, 0.4);
  border-radius: 20px;
  animation: flashFade 0.65s ease-out forwards;
  pointer-events: none;
}
.card-flash-plus5::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255, 230, 50, 0.45);
  border-radius: 20px;
  animation: flashFade 0.75s ease-out forwards;
  pointer-events: none;
}
.card-flash-minus {
  animation: cardShake 0.5s ease;
}
.card-flash-minus::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255, 60, 60, 0.38);
  border-radius: 20px;
  animation: flashFade 0.65s ease-out forwards;
  pointer-events: none;
}

@keyframes flashFade {
  0%   { opacity: 1; }
  100% { opacity: 0; }
}
@keyframes cardShake {
  0%,100% { transform: translateX(0) rotate(0); }
  20%      { transform: translateX(-8px) rotate(-1.5deg); }
  40%      { transform: translateX(8px)  rotate(1.5deg); }
  60%      { transform: translateX(-5px) rotate(-0.8deg); }
  80%      { transform: translateX(5px)  rotate(0.8deg); }
}
</style>
