<script setup>
import { ref, watch, computed } from 'vue'
import * as echarts from 'echarts'

// 🌟 接收来自父组件的真实专注记录
const props = defineProps({
  logs: {
    type: Array,
    default: () => []
  }
})

const showModal = ref(false)

// 存储用户手动为科目设定的分类（如 linux -> 运维），存入本地防止刷新丢失
const categoryMap = ref(JSON.parse(localStorage.getItem('lx_skill_categories')) || {})

// 🌟 核心逻辑：自动合并同类项并计算 XP
const processedData = computed(() => {
  const stats = {}
  
  // 1. 遍历所有真实记录，按科目名称累加分钟数
  props.logs.forEach(log => {
    const name = log.subject || '未命名'
    stats[name] = (stats[name] || 0) + log.duration_minutes
  })
  
  // 2. 转换为图表格式
  return Object.keys(stats).map(name => ({
    name: name,
    value: stats[name], // XP 就是总分钟数
    category: categoryMap.value[name] || '未分类'
  })).sort((a, b) => b.value - a.value) // 按经验值从高到低排序
})

// 保存分类设置
const handleCategoryChange = (name, newCat) => {
  categoryMap.value[name] = newCat
  localStorage.setItem('lx_skill_categories', JSON.stringify(categoryMap.value))
  updateChart() // 实时刷新图表
}

let chartInstance = null

const updateChart = () => {
  const chartDom = document.getElementById('skill-chart')
  if (!chartDom) return
  if (!chartInstance) chartInstance = echarts.init(chartDom)

  const option = {
    tooltip: {
      trigger: 'axis',
      formatter: '{b}: {c} XP (分钟)'
    },
    grid: { left: '3%', right: '10%', bottom: '3%', top: '5%', containLabel: true },
    xAxis: { 
      type: 'value', 
      name: 'XP',
      splitLine: { lineStyle: { type: 'dashed' } }
    },
    yAxis: {
      type: 'category',
      data: processedData.value.map(d => d.name),
      axisLabel: {
        formatter: (val, idx) => {
          const cat = processedData.value[idx].category
          return `{cat|${cat}}\n{name|${val}}`
        },
        rich: {
          cat: { color: '#94a3b8', fontSize: 10, align: 'right' },
          name: { color: '#1e293b', fontWeight: 'bold', fontSize: 13, lineHeight: 20 }
        }
      }
    },
    series: [{
      type: 'bar',
      data: processedData.value.map(d => d.value),
      itemStyle: {
        color: new echarts.graphic.LinearGradient(1, 0, 0, 0, [
          { offset: 0, color: '#6366f1' },
          { offset: 1, color: '#ec4899' }
        ]),
        borderRadius: [0, 10, 10, 0]
      },
      label: { show: true, position: 'right', formatter: '{c} XP' }
    }]
  }
  chartInstance.setOption(option)
}

const openModal = () => {
  showModal.value = true
  setTimeout(updateChart, 100)
}
</script>

<template>
  <div class="lx-card skill-trigger" @click="openModal">
    <div class="card-tag">GROWTH</div>
    <h3>Skill Tree</h3>
    <p>点击查看技能等级 🌳</p>
  </div>

  <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
    <div class="modal-content">
      <div class="modal-header">
        <h2>🌳 技能成长树</h2>
        <button @click="showModal = false">✕</button>
      </div>

      <div class="modal-body">
        <div class="side-panel">
          <h4>专注科目分类</h4>
          <p class="hint">经验值已根据你的专注时间自动同步。</p>
          <div class="skill-items-list">
            <div v-for="skill in processedData" :key="skill.name" class="skill-config-item">
              <div class="info">
                <span class="name">{{ skill.name }}</span>
                <span class="xp">Lv.{{ Math.floor(skill.value / 25) + 1 }}</span>
              </div>
              <input 
                :value="categoryMap[skill.name]" 
                @input="e => handleCategoryChange(skill.name, e.target.value)"
                placeholder="设置分类" 
              />
            </div>
          </div>
        </div>

        <div class="chart-panel">
          <div id="skill-chart" style="width: 100%; height: 400px;"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.skill-trigger { cursor: pointer; text-align: center; transition: transform 0.2s; }
.skill-trigger:hover { transform: scale(1.02); border-color: var(--primary); }
.skill-trigger h3 { margin: 10px 0 5px; background: linear-gradient(to right, #6366f1, #ec4899); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); backdrop-filter: blur(4px); display: flex; align-items: center; justify-content: center; z-index: 1000; }
.modal-content { background: white; width: 900px; max-width: 90vw; border-radius: 20px; padding: 30px; box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
.modal-header { display: flex; justify-content: space-between; margin-bottom: 20px; }
.modal-header button { background: none; border: none; font-size: 20px; cursor: pointer; color: #94a3b8; }

.modal-body { display: grid; grid-template-columns: 300px 1fr; gap: 30px; }
.side-panel { background: #f8fafc; padding: 20px; border-radius: 15px; }
.hint { font-size: 12px; color: #64748b; margin-bottom: 20px; }

.skill-items-list { max-height: 300px; overflow-y: auto; }
.skill-config-item { background: white; padding: 12px; border-radius: 10px; margin-bottom: 10px; border: 1px solid #e2e8f0; }
.skill-config-item .info { display: flex; justify-content: space-between; margin-bottom: 8px; }
.skill-config-item .name { font-weight: bold; }
.skill-config-item .xp { color: #6366f1; font-size: 12px; font-weight: bold; }
.skill-config-item input { width: 100%; padding: 5px 8px; border: 1px solid #cbd5e1; border-radius: 4px; font-size: 12px; }

.chart-panel { background: #fff; display: flex; align-items: center; }

@media (max-width: 768px) {
  .modal-body { grid-template-columns: 1fr; }
}
</style>