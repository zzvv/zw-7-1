<template>
  <div class="template-center">
    <div class="tc-header">
      <div class="tc-header-inner">
        <div class="tc-logo">
          <el-icon size="28" color="#409eff"><DataBoard /></el-icon>
          <span class="tc-logo-text">DataV 可视化大屏设计器</span>
        </div>
        <div class="tc-actions">
          <el-button type="primary" size="large" @click="createBlank">
            <el-icon><DocumentAdd /></el-icon>
            新建空白画布
          </el-button>
        </div>
      </div>
    </div>

    <div class="tc-hero">
      <div class="tc-hero-title">选择模板，快速开始</div>
      <div class="tc-hero-desc">精选多场景预设大屏模板，一键套用，开箱即用</div>
    </div>

    <div class="tc-body">
      <div class="tc-category-bar">
        <div
          v-for="cat in categories"
          :key="cat.id"
          class="tc-category-item"
          :class="{ active: activeCategory === cat.id }"
          @click="activeCategory = cat.id"
        >
          <el-icon size="16"><component :is="iconMap[cat.icon]" /></el-icon>
          <span>{{ cat.name }}</span>
          <span class="tc-count">{{ getCategoryCount(cat.id) }}</span>
        </div>
      </div>

      <div class="tc-grid">
        <div
          v-for="tpl in filteredTemplates"
          :key="tpl.id"
          class="tc-card"
          @mouseenter="hoverTpl = tpl.id"
          @mouseleave="hoverTpl = ''"
        >
          <div class="tc-thumb">
            <div class="tc-thumb-canvas" :style="thumbStyle(tpl)">
              <template v-for="w in tpl.widgets" :key="w.id">
                <div
                  class="tc-thumb-widget"
                  :style="widgetStyle(w, tpl)"
                />
              </template>
            </div>
            <div class="tc-thumb-overlay" :class="{ show: hoverTpl === tpl.id }">
              <el-button type="primary" size="large" @click="useTemplate(tpl)">
                <el-icon><MagicStick /></el-icon>
                使用此模板
              </el-button>
              <el-button size="large" style="margin-top: 10px" @click="previewTemplate(tpl)">
                <el-icon><View /></el-icon>
                预览效果
              </el-button>
            </div>
            <div class="tc-category-tag">{{ getCategoryName(tpl.category) }}</div>
          </div>
          <div class="tc-card-info">
            <div class="tc-card-title">{{ tpl.name }}</div>
            <div class="tc-card-desc">{{ tpl.desc }}</div>
          </div>
        </div>
      </div>
    </div>

    <div class="tc-footer">
      <span>DataV 可视化大屏设计器 · 模板中心</span>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { templates, categories } from '../data/templates.js'
import { DataBoard, DocumentAdd, MagicStick, View, Grid, ShoppingCart, Monitor, OfficeBuilding } from '@element-plus/icons-vue'

const router = useRouter()
const activeCategory = ref('all')
const hoverTpl = ref('')

const iconMap = { Grid, ShoppingCart, Monitor, OfficeBuilding }

const filteredTemplates = computed(() => {
  if (activeCategory.value === 'all') return templates
  return templates.filter(t => t.category === activeCategory.value)
})

function getCategoryCount(id) {
  if (id === 'all') return templates.length
  return templates.filter(t => t.category === id).length
}

function getCategoryName(id) {
  const c = categories.find(c => c.id === id)
  return c ? c.name : ''
}

function thumbStyle(tpl) {
  return {
    width: tpl.canvasWidth + 'px',
    height: tpl.canvasHeight + 'px'
  }
}

function widgetStyle(w, tpl) {
  const scaleX = 320 / tpl.canvasWidth
  const scaleY = 180 / tpl.canvasHeight
  const colorMap = {
    text: 'rgba(64,158,255,0.6)',
    number: 'rgba(0,255,204,0.5)',
    'chart-line': 'rgba(64,158,255,0.35)',
    'chart-bar': 'rgba(102,204,255,0.35)',
    'chart-pie': 'rgba(204,102,255,0.35)',
    clock: 'rgba(255,204,0,0.4)',
    border: 'rgba(64,158,255,0.25)',
    rect: 'rgba(0,150,200,0.25)',
    image: 'rgba(150,150,150,0.3)'
  }
  return {
    left: (w.x * scaleX) + 'px',
    top: (w.y * scaleY) + 'px',
    width: (w.width * scaleX) + 'px',
    height: (w.height * scaleY) + 'px',
    background: colorMap[w.type] || 'rgba(100,100,100,0.3)',
    borderRadius: '2px'
  }
}

function createBlank() {
  sessionStorage.removeItem('datav_template')
  router.push('/editor')
}

function useTemplate(tpl) {
  const data = JSON.stringify({
    canvasWidth: tpl.canvasWidth,
    canvasHeight: tpl.canvasHeight,
    widgets: tpl.widgets
  })
  sessionStorage.setItem('datav_template', data)
  router.push('/editor')
}

function previewTemplate(tpl) {
  const data = JSON.stringify({
    canvasWidth: tpl.canvasWidth,
    canvasHeight: tpl.canvasHeight,
    widgets: tpl.widgets
  })
  localStorage.setItem('datav_preview', data)
  window.open('/preview', '_blank')
}
</script>

<style scoped>
.template-center {
  min-height: 100vh;
  background: linear-gradient(180deg, #0d1b2a 0%, #132238 50%, #0d1b2a 100%);
  color: #e0e0e0;
  display: flex;
  flex-direction: column;
}

.tc-header {
  background: rgba(27, 40, 56, 0.8);
  border-bottom: 1px solid #2a3b4d;
  backdrop-filter: blur(10px);
  position: sticky;
  top: 0;
  z-index: 100;
}

.tc-header-inner {
  max-width: 1400px;
  margin: 0 auto;
  padding: 14px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tc-logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.tc-logo-text {
  font-size: 18px;
  font-weight: bold;
  background: linear-gradient(90deg, #409eff, #00ffcc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.tc-hero {
  text-align: center;
  padding: 50px 24px 30px;
}

.tc-hero-title {
  font-size: 32px;
  font-weight: bold;
  color: #fff;
  margin-bottom: 12px;
}

.tc-hero-desc {
  font-size: 15px;
  color: #8899aa;
}

.tc-body {
  flex: 1;
  max-width: 1400px;
  width: 100%;
  margin: 0 auto;
  padding: 0 24px 40px;
}

.tc-category-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 28px;
  flex-wrap: wrap;
}

.tc-category-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 18px;
  background: #1b2838;
  border: 1px solid #2a3b4d;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  color: #aabbcc;
  transition: all 0.2s;
}

.tc-category-item:hover {
  border-color: #409eff;
  color: #fff;
}

.tc-category-item.active {
  background: linear-gradient(90deg, rgba(64,158,255,0.2), rgba(0,255,204,0.15));
  border-color: #409eff;
  color: #409eff;
}

.tc-count {
  background: rgba(255,255,255,0.08);
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 12px;
}

.tc-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 24px;
}

.tc-card {
  background: #141e2e;
  border: 1px solid #2a3b4d;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s;
}

.tc-card:hover {
  border-color: #409eff;
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(64,158,255,0.15);
}

.tc-thumb {
  position: relative;
  height: 200px;
  background: #0a111a;
  overflow: hidden;
  border-bottom: 1px solid #2a3b4d;
}

.tc-thumb-canvas {
  position: absolute;
  transform-origin: top left;
  transform: scale(0.1667);
  top: 0;
  left: 0;
}

.tc-thumb-widget {
  position: absolute;
  border: 1px solid rgba(64,158,255,0.4);
}

.tc-thumb-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.75);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.25s;
}

.tc-thumb-overlay.show {
  opacity: 1;
}

.tc-category-tag {
  position: absolute;
  top: 10px;
  left: 10px;
  background: rgba(64,158,255,0.25);
  color: #409eff;
  padding: 3px 10px;
  border-radius: 4px;
  font-size: 12px;
  border: 1px solid rgba(64,158,255,0.4);
}

.tc-card-info {
  padding: 16px 18px;
}

.tc-card-title {
  font-size: 16px;
  font-weight: bold;
  color: #fff;
  margin-bottom: 6px;
}

.tc-card-desc {
  font-size: 13px;
  color: #8899aa;
  line-height: 1.5;
}

.tc-footer {
  text-align: center;
  padding: 24px;
  font-size: 12px;
  color: #556677;
  border-top: 1px solid #1f2d3e;
}
</style>
