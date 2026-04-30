<template>
  <div id="app-container">
    <header class="app-header">
      <h1>互動教學工具</h1>
      <p>整合多種課堂輔助工具，提升教學效率與趣味性。</p>
    </header>

    <!-- 導覽列 -->
    <nav class="app-nav">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        class="nav-btn"
        :class="{ active: currentTab === tab.id }"
        @click="currentTab = tab.id"
      >
        <span class="nav-icon">{{ tab.icon }}</span>
        <span class="nav-name">{{ tab.name }}</span>
      </button>
    </nav>

    <main class="app-main">
      <Transition name="fade" mode="out-in">
        <div class="tool-section" :key="currentTab">
          <LotteryMachine v-if="currentTab === 'LotteryMachine'" />
          <Scoreboard v-else-if="currentTab === 'Scoreboard'" />
          <Timer v-else-if="currentTab === 'Timer'" />
          <ExamSystem v-else-if="currentTab === 'ExamSystem'" />
          <LiveQA v-else-if="currentTab === 'LiveQA'" />
        </div>
      </Transition>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Scoreboard from './components/Scoreboard.vue'
import LotteryMachine from './components/LotteryMachine.vue'
import LiveQA from './components/LiveQA.vue' // 新加入的元件
import Timer from './components/Timer.vue'
import ExamSystem from './components/ExamSystem.vue'

const currentTab = ref('LotteryMachine')
const tabs = [
  { id: 'LotteryMachine', name: '抽籤機', icon: '🎰' },
  { id: 'Scoreboard', name: '計分表', icon: '📊' },
  { id: 'Timer', name: '計時器', icon: '⏱️' },
  { id: 'ExamSystem', name: '測驗系統', icon: '📝' },
  { id: 'LiveQA', name: '即時回饋', icon: '🙋' }
]
</script>

<style>
/* 全域樣式 */
:root {
  --gradient-start: #667eea;
  --gradient-end: #764ba2;
}

body {
  font-family: 'Microsoft YaHei', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #f8f9fa;
  color: #343a40;
  margin: 0;
  padding: 20px;
}

#app-container {
  max-width: 1100px;
  margin: 0 auto;
}

.app-header {
  text-align: center;
  margin-bottom: 40px;
  padding: 20px;
  background: linear-gradient(135deg, var(--gradient-start), var(--gradient-end));
  color: white;
  border-radius: 24px;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.app-header h1 { margin: 0; font-size: 2.8em; font-weight: 900; }
.app-header p { margin: 8px 0 0; font-size: 1.1em; opacity: 0.9; }

/* 導覽列樣式 */
.app-nav {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.nav-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 24px;
  font-size: 16px;
  font-weight: 700;
  background: white;
  border: 2px solid #e9ecef;
  border-radius: 16px;
  cursor: pointer;
  color: #4a5568;
  transition: all 0.3s ease;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.03);
}

.nav-btn:hover {
  border-color: var(--gradient-start);
  color: var(--gradient-start);
  transform: translateY(-2px);
}

.nav-btn.active {
  background: linear-gradient(135deg, var(--gradient-start), var(--gradient-end));
  color: white;
  border-color: transparent;
  box-shadow: 0 6px 16px rgba(102, 126, 234, 0.3);
}

.nav-icon {
  font-size: 1.2em;
}

/* 切換動畫 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from {
  opacity: 0;
  transform: translateY(10px);
}
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.tool-section {
  background: #ffffff;
  padding: 30px;
  border-radius: 24px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.07);
  border: 1px solid #e9ecef;
}

/* 從 LotteryMachine.vue 移來的全域紙屑樣式 */
.confetti-wrapper { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 9999; overflow: hidden; }
.confetti-particle { position: absolute; top: -20px; animation: confetti-fall linear forwards; opacity: 0.9; }
@keyframes confetti-fall {
  0%   { top: -20px; transform: rotate(0deg) translateX(0); }
  80%  { opacity: 1; }
  100% { top: 110vh;  transform: rotate(720deg) translateX(30px); opacity: 0; }
}
</style>