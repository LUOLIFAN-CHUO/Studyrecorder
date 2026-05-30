<script setup>
import { ref } from 'vue'

// 每日专注格言列表 (English)
const mottos = ref([
  "Focus is the foundation of success.",
  "Every minute counts. Make it matter.",
  "Stay consistent, stay focused.",
  "Time waits for no one. Start now.",
  "Excellence is doing ordinary things extraordinarily well.",
  "Focus is a muscle. The more you train it, the stronger it gets."
])

// 随机选择一个格言
const randomMotto = ref(mottos.value[Math.floor(Math.random() * mottos.value.length)])
</script>

<template>
  <div class="lx-card motto-card">
    <div class="card-tag">DAILY INSPIRATION</div>
    <div class="motto-content">
      <div class="motto-text">"{{ randomMotto }}"</div>
      <div class="motto-icon">💡</div>
    </div>
  </div>
</template>

<style scoped>
.motto-card {
  /* 与其他卡片一致的 Bento 风格 */
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 1);
  border-radius: 1.5rem;
  padding: 1.5rem;
  box-shadow: var(--shadow);
  position: relative;
  transition: transform 0.3s ease;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.lx-card:hover { transform: translateY(-2px); }

.card-tag { 
  font-size: 0.65rem; 
  font-weight: 700; 
  color: var(--primary); 
  letter-spacing: 1px; 
  margin-bottom: 0.5rem; 
  opacity: 0.7; 
}

.motto-content {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.motto-text {
  font-size: 1.05rem;
  font-weight: 600;
  font-style: italic; /* 英文名言用斜体更有质感 */
  color: var(--text-muted);
  line-height: 1.4;
  flex: 1;
}

.motto-icon {
  font-size: 2.8rem;nvp
  opacity: 0.9;
}
</style>