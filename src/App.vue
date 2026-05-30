<script setup>
import { ref, onMounted, nextTick, watch, computed } from 'vue'
import { supabase } from './supabase'
import * as echarts from 'echarts'
import SkillTree from './components/SkillTree.vue'

// --- 逻辑部分保持不变，确保功能稳定 ---
const session = ref(null)
const email = ref('')
const password = ref('')
const isLogin = ref(true)
const loading = ref(false)
const logs = ref([])
const subject = ref('')
const duration = ref('')
const timerSubject = ref('')
const initialTime = 25 * 60
const timeLeft = ref(initialTime)
const timerRunning = ref(false)
const timerInterval = ref(null)

const formatTime = computed(() => {
  const m = Math.floor(timeLeft.value / 60)
  const s = timeLeft.value % 60
  return `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
})

onMounted(() => {
  supabase.auth.getSession().then(({ data }) => {
    session.value = data.session
    if (session.value) fetchLogs()
  })
  supabase.auth.onAuthStateChange((_event, _session) => {
    session.value = _session
    if (_session) fetchLogs()
  })
})

const fetchLogs = async () => {
  const { data, error } = await supabase
    .from('study_logs')
    .select('*')
    .order('created_at', { ascending: false })
  if (!error) logs.value = data
}

const handleAuth = async () => {
  loading.value = true
  const { error } = isLogin.value 
    ? await supabase.auth.signInWithPassword({ email: email.value, password: password.value })
    : await supabase.auth.signUp({ email: email.value, password: password.value })
  if (error) alert(error.message)
  loading.value = false
}

const saveRecord = async (sub, dur) => {
  if (!sub || dur <= 0) return
  const { error } = await supabase.from('study_logs').insert([{ 
    subject: sub, 
    duration_minutes: dur,
    user_id: session.value.user.id 
  }])
  if (error) alert('保存失败: ' + error.message)
  else {
    fetchLogs()
    subject.value = ''
    duration.value = ''
  }
}

const startTimer = () => {
  if (!timerSubject.value) return alert('请输入正在学习的科目')
  timerRunning.value = true
  timerInterval.value = setInterval(() => {
    if (timeLeft.value > 0) timeLeft.value--
    else stopTimer(true)
  }, 1000)
}

const stopTimer = (isFinished = false) => {
  clearInterval(timerInterval.value)
  timerRunning.value = false
  const elapsedSeconds = initialTime - timeLeft.value
  const elapsedMinutes = Math.ceil(elapsedSeconds / 60)
  if (elapsedMinutes > 0) {
    const confirmSave = isFinished || confirm(`已专注 ${elapsedMinutes} 分钟，要存入记录吗？`)
    if (confirmSave) saveRecord(timerSubject.value, elapsedMinutes)
  }
  timeLeft.value = initialTime
  timerSubject.value = ''
}

let chartInstance = null
const updateChart = () => {
  const chartDom = document.getElementById('main-chart')
  if (!chartDom || logs.value.length === 0) return
  if (!chartInstance) chartInstance = echarts.init(chartDom)

  const stats = logs.value.reduce((acc, log) => {
    acc[log.subject] = (acc[log.subject] || 0) + log.duration_minutes
    return acc
  }, {})

  const total = Object.values(stats).reduce((a, b) => a + b, 0)

  chartInstance.setOption({
    title: {
      text: `{a|${total}}\n{b|总分钟}`,
      left: 'center', top: 'center',
      textStyle: {
        rich: {
          a: { fontSize: 26, fontWeight: '800', color: '#1e293b' },
          b: { fontSize: 12, color: '#94a3b8', fontNormal: '400' }
        }
      }
    },
    tooltip: { 
      trigger: 'item', 
      backgroundColor: 'rgba(15, 23, 42, 0.9)',
      textStyle: { color: '#fff' },
      borderWidth: 0,
      padding: [8, 12],
      formatter: '{b}: {c} 分钟 ({d}%)' 
    },
    series: [{
      type: 'pie',
      radius: ['70%', '88%'],
      avoidLabelOverlap: false,
      itemStyle: { borderRadius: 8, borderColor: '#fff', borderWidth: 2 },
      label: { show: false },
      emphasis: { 
        label: { show: false },
        itemStyle: { shadowBlur: 10, shadowOffsetX: 0, shadowColor: 'rgba(0, 0, 0, 0.1)' }
      },
      data: Object.keys(stats).map(k => ({ name: k, value: stats[k] })),
      // 现代化高级配色
      color: ['#6366f1', '#8b5cf6', '#ec4899', '#f59e0b', '#10b981', '#f87171']
    }]
  })
}

watch(logs, () => { nextTick(() => updateChart()) }, { deep: true })
</script>

<template>
  <div class="luxury-app">
    <div class="bg-glow-1"></div>
    <div class="bg-glow-2"></div>

    <div v-if="!session" class="auth-screen">
      <div class="auth-glass-card">
        <div class="auth-header">
          <span class="icon">⏳</span>
          <h1>TimeTracker</h1>
          <p>Master your time with elegance</p>
        </div>
        <div class="auth-body">
          <input v-model="email" placeholder="Email" class="lx-input" />
          <input v-model="password" type="password" placeholder="Password" class="lx-input" />
          <button @click="handleAuth" class="lx-btn-primary" :disabled="loading">
            {{ isLogin ? 'SIGN IN' : 'CREATE ACCOUNT' }}
          </button>
          <p class="auth-footer" @click="isLogin = !isLogin">
            {{ isLogin ? "Don't have an account? Sign up" : "Already have an account? Login" }}
          </p>
        </div>
      </div>
    </div>

    <div v-else class="dashboard">
      <nav class="lx-nav">
        <div class="nav-brand">⏳ <span>TimeTracker</span> <small>PRO</small></div>
        <div class="nav-user">
          <span class="avatar"></span>
          <span class="email-tag">{{ session.user.email }}</span>
          <button @click="supabase.auth.signOut()" class="btn-exit">Logout</button>
        </div>
      </nav>

      <main class="lx-grid">
        <section class="lx-card pomodoro-hero">
          <div class="card-tag">核心专注 SESSION</div>
          <div class="timer-wrapper">
            <h2 class="timer-val">{{ formatTime }}</h2>
            <div class="timer-status">
              <span :class="{ active: timerRunning }">{{ timerRunning ? 'Deep Focus' : '准备就绪' }}</span>
            </div>
          </div>
          <input 
            v-model="timerSubject" 
            :disabled="timerRunning" 
            placeholder="专注在什么？ (e.g. 深度学习)" 
            class="timer-input"
          />
          <div class="timer-controls">
            <button v-if="!timerRunning" @click="startTimer" class="lx-btn-timer start">
              开始专注
            </button>
            <button v-else @click="stopTimer(false)" class="lx-btn-timer stop">
              终止并保存
            </button>
          </div>
        </section>

        <section class="lx-card chart-box">
          <div class="card-tag">数据分析 ANALYTICS</div>
          <h3>时间分布 Distribution</h3>
          <div id="main-chart" style="width: 100%; height: 280px;"></div>
        </section>

        <section class="lx-card quick-add">
          <div class="card-tag">快速补录 QUICK LOG</div>
          <h3>手动添加数据 Manual Entry</h3>
          <div class="quick-input">
            <input v-model="subject" placeholder="科目" />
            <input v-model="duration" type="number" placeholder="分钟" />
            <button @click="saveRecord(subject, parseInt(duration))">保存</button>
          </div>
        </section>

        <section class="lx-card history-box">
          <div class="card-tag">时间流 TIMELINE</div>
          <h3>最近活动 Recent Activity</h3>
          <div class="log-list">
            <div v-for="log in logs.slice(0, 5)" :key="log.id" class="lx-item">
              <div class="item-info">
                <strong>{{ log.subject }}</strong>
                <span>{{ log.record_date }}</span>
              </div>
              <div class="item-val">+{{ log.duration_minutes }}m</div>
            </div>
          </div>
        </section>
        <SkillTree :logs="logs" />
      </main>
    </div>
  </div>
</template>

<style>
/* --- 全局重置 --- */
:root {
  --primary: #6366f1;
  --bg: #f8fafc;
  --card-bg: rgba(255, 255, 255, 0.8);
  --text-main: #0f172a;
  --text-muted: #64748b;
  --shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

body {
  margin: 0; padding: 0;
  background-color: var(--bg);
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  color: var(--text-main);
  overflow-x: hidden;
}

/* --- 背景美化 --- */
.luxury-app { min-height: 100vh; position: relative; }
.bg-glow-1 { position: fixed; top: -10%; left: -10%; width: 40%; height: 40%; background: radial-gradient(circle, rgba(99, 102, 241, 0.05) 0%, transparent 70%); z-index: -1; }
.bg-glow-2 { position: fixed; bottom: -5%; right: -5%; width: 30%; height: 30%; background: radial-gradient(circle, rgba(236, 72, 153, 0.03) 0%, transparent 70%); z-index: -1; }

/* --- 导航栏 --- */
.lx-nav {
  padding: 1.2rem 2rem;
  display: flex; justify-content: space-between; align-items: center;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(0,0,0,0.05);
  position: sticky; top: 0; z-index: 100;
}
.nav-brand { font-size: 1.25rem; font-weight: 800; letter-spacing: -0.5px; }
.nav-brandspan { color: var(--text-main); }
.nav-brandsmall { font-size: 0.7rem; background: #e0e7ff; color: var(--primary); padding: 2px 6px; border-radius: 4px; margin-left: 5px; }
.nav-user { display: flex; align-items: center; gap: 1rem; }
.email-tag { font-size: 0.85rem; color: var(--text-muted); }
.btn-exit { background: #fee2e2; color: #ef4444; border: none; padding: 6px 12px; border-radius: 8px; cursor: pointer; font-size: 0.8rem; font-weight: 600; }

/* --- Bento 网格布局 --- */
.lx-grid {
  max-width: 1100px;
  margin: 2rem auto;
  padding: 0 1.5rem;
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  grid-template-rows: auto auto;
  gap: 1.5rem;
}

/* --- 卡片基础样式 --- */
.lx-card {
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 1);
  border-radius: 1.5rem;
  padding: 1.5rem;
  box-shadow: var(--shadow);
  position: relative;
  transition: transform 0.3s ease;
}
.lx-card:hover { transform: translateY(-2px); }
.card-tag { font-size: 0.65rem; font-weight: 700; color: var(--primary); letter-spacing: 1px; margin-bottom: 0.5rem; opacity: 0.7; }
.lx-card h3 { font-size: 1.1rem; margin: 0 0 1rem 0; font-weight: 700; }

/* --- 特殊板块样式 --- */
.pomodoro-hero { grid-row: span 2; display: flex; flex-direction: column; align-items: center; justify-content: center; background: linear-gradient(135deg, #ffffff 0%, #f9faff 100%); }
.timer-val { font-size: 5.5rem; font-weight: 900; margin: 1rem 0; color: var(--text-main); font-variant-numeric: tabular-nums; letter-spacing: -2px; }
.timer-status { margin-bottom: 2rem; }
.timer-status span { font-size: 0.9rem; color: var(--text-muted); padding: 5px 15px; border-radius: 20px; background: #f1f5f9; }
.timer-status span.active { background: #e0e7ff; color: var(--primary); font-weight: 700; }
.timer-input { width: 80%; border: none; border-bottom: 2px solid #e2e8f0; padding: 0.8rem; text-align: center; font-size: 1.1rem; margin-bottom: 2rem; outline: none; transition: border-color 0.3s; background: transparent; }
.timer-input:focus { border-color: var(--primary); }

/* ✨ 按钮高级感样式体系 ✨ */
.lx-btn-timer {
  width: 100%; /* 全宽的大按钮 */
  padding: 1.2rem;
  border-radius: 1rem;
  border: none;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.3s ease;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-size: 1.1rem;
}

.lx-btn-timer.start {
  /* 蓝紫色到品红色的渐变，活力吸引眼球 */
  background: linear-gradient(135deg, #6366f1 0%, #ec4899 100%);
  color: white;
  /* 深度的活力阴影 */
  box-shadow: 0 10px 20px -5px rgba(99, 102, 241, 0.4), 0 5px 10px -5px rgba(236, 72, 153, 0.3);
  /* 加入脉冲动画 */
  animation: pulse-border 2s infinite;
}

.lx-btn-timer.start:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 15px 30px -5px rgba(99, 102, 241, 0.5), 0 8px 15px -5px rgba(236, 72, 153, 0.4);
}

.lx-btn-timer.stop {
  background: #1e293b; /* 深 Slate 灰色 */
  color: white;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

/* 脉冲动画 */
@keyframes pulse-border {
  0% { box-shadow: 0 10px 20px -5px rgba(99, 102, 241, 0.4), 0 5px 10px -5px rgba(236, 72, 153, 0.3); }
  50% { box-shadow: 0 15px 30px -5px rgba(99, 102, 241, 0.5), 0 8px 15px -5px rgba(236, 72, 153, 0.4); }
  100% { box-shadow: 0 10px 20px -5px rgba(99, 102, 241, 0.4), 0 5px 10px -5px rgba(236, 72, 153, 0.3); }
}

.lx-btn-timer.stop:hover {
  background: #0f172a;
}

.lx-btn-timer:active {
  transform: translateY(1px);
}

.quick-input { display: flex; gap: 0.5rem; }
.quick-input input { flex: 1; border: 1px solid #e2e8f0; padding: 10px; border-radius: 10px; font-size: 0.9rem; outline: none; background: #f8fafc; color: var(--text-main); }
.quick-input button { background: var(--primary); color: white; border: none; padding: 0 15px; border-radius: 10px; cursor: pointer; font-weight: bold; }

.log-list { display: flex; flex-direction: column; gap: 0.8rem; }
.log-item { display: flex; justify-content: space-between; align-items: center; padding: 10px; border-radius: 12px; background: #f8fafc; }
.log-info { display: flex; flex-direction: column; }
.log-info strong { font-weight: 700; font-size: 0.95rem; }
.log-info span { font-size: 0.75rem; color: var(--text-muted); }
.log-value { font-weight: 800; color: var(--primary); font-size: 0.9rem; }

/* --- 登录卡片样式 --- */
.auth-screen { height: 100vh; display: flex; align-items: center; justify-content: center; position: relative; }
.auth-glass-card { background: rgba(255, 255, 255, 0.8); backdrop-filter: blur(20px); padding: 3rem; border-radius: 2rem; width: 360px; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.1); border: 1px solid white; text-align: center; }
.auth-header .icon { font-size: 2.5rem; display: block; margin-bottom: 1rem; }
.auth-header h1 { margin: 0; font-size: 1.8rem; font-weight: 900; }
.auth-header p { color: var(--text-muted); margin-bottom: 2rem; }
.lx-input { width: 100%; padding: 1rem; margin-bottom: 1rem; border: 1px solid #e2e8f0; border-radius: 12px; box-sizing: border-box; outline: none; transition: 0.3s; }
.lx-input:focus { border-color: var(--primary); box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1); }
.lx-btn-primary { width: 100%; padding: 1rem; border-radius: 12px; border: none; background: var(--primary); color: white; font-weight: bold; cursor: pointer; margin-top: 1rem; }
.auth-footer { margin-top: 1.5rem; font-size: 0.85rem; color: var(--primary); cursor: pointer; font-weight: bold; }

/* 响应式适配 */
@media (max-width: 850px) {
  .lx-grid { grid-template-columns: 1fr; }
  .pomodoro-hero { grid-row: auto; }
}
</style>