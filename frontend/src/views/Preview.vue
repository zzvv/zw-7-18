<template>
  <div class="preview-page">
    <div class="preview-canvas" :style="canvasStyle">
      <template v-for="w in data.widgets" :key="w.id">
        <component
          :is="getComponent(w.type)"
          v-if="w.visible"
          v-bind="buildWidgetProps(w)"
          @chart-click="(p) => onChartClick(w, p)"
          :style="{ position: 'absolute', left: w.x + 'px', top: w.y + 'px', width: w.width + 'px', height: w.height + 'px', zIndex: w.zIndex, transform: `rotate(${w.rotate}deg)` }"
        />
      </template>
    </div>
    <div class="preview-back">
      <el-button type="primary" @click="$router.push('/')">返回编辑器</el-button>
    </div>
    <DetailDialog
      v-model:visible="dialogVisible"
      :title="dialogConfig.title"
      :width="dialogConfig.width"
      :content="dialogConfig.content"
      :params="dialogConfig.params"
      :context="dialogConfig.context"
    />
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import TextWidget from '../components/widgets/TextWidget.vue'
import ImageWidget from '../components/widgets/ImageWidget.vue'
import RectWidget from '../components/widgets/RectWidget.vue'
import ChartWidget from '../components/widgets/ChartWidget.vue'
import NumberWidget from '../components/widgets/NumberWidget.vue'
import ClockWidget from '../components/widgets/ClockWidget.vue'
import BorderWidget from '../components/widgets/BorderWidget.vue'
import DetailDialog from '../components/DetailDialog.vue'

const data = ref({ canvasWidth: 1920, canvasHeight: 1080, widgets: [] })
const canvasStyle = ref({})
const dialogVisible = ref(false)
const dialogConfig = reactive({
  title: '详情',
  width: 600,
  content: '',
  params: [],
  context: {}
})

const compMap = { text: TextWidget, image: ImageWidget, rect: RectWidget, 'chart-line': ChartWidget, 'chart-bar': ChartWidget, 'chart-pie': ChartWidget, number: NumberWidget, clock: ClockWidget, border: BorderWidget }

function getComponent(type) { return compMap[type] || RectWidget }

function buildWidgetProps(w) {
  const props = { ...(w.props || {}) }
  if (w.type.startsWith('chart-')) {
    props.interactive = true
  }
  return props
}

function fitScale() {
  const sw = window.innerWidth / data.value.canvasWidth
  const sh = window.innerHeight / data.value.canvasHeight
  const s = Math.min(sw, sh) * 0.98
  canvasStyle.value = {
    width: data.value.canvasWidth + 'px',
    height: data.value.canvasHeight + 'px',
    transform: `scale(${s})`,
    transformOrigin: 'center center'
  }
}

function renderTemplate(tpl, ctx) {
  if (!tpl) return ''
  return String(tpl).replace(/\{\{\s*(\w+)\s*\}\}/g, (_, key) => {
    return ctx[key] !== undefined ? ctx[key] : ''
  })
}

function evaluateCondition(condition, ctx) {
  if (!condition || !condition.field) return true
  const fieldValue = ctx[condition.field]
  const condValue = condition.value
  const operator = condition.operator
  switch (operator) {
    case '==':
      return String(fieldValue) === String(condValue)
    case '!=':
      return String(fieldValue) !== String(condValue)
    case '>':
      return Number(fieldValue) > Number(condValue)
    case '<':
      return Number(fieldValue) < Number(condValue)
    case '>=':
      return Number(fieldValue) >= Number(condValue)
    case '<=':
      return Number(fieldValue) <= Number(condValue)
    case 'contains':
      return String(fieldValue).includes(String(condValue))
    default:
      return true
  }
}

function resolveParams(params, ctx) {
  if (!params || !params.length) return []
  return params
    .filter(p => p.key)
    .map(p => ({
      key: p.key,
      value: renderTemplate(p.value, ctx)
    }))
}

function buildParamsObject(params) {
  const obj = {}
  params.forEach(p => { obj[p.key] = p.value })
  return obj
}

function onChartClick(widget, payload) {
  const interactions = widget.props?.interactions
  if (!interactions || !interactions.enabled || !interactions.actions) return

  const ctx = { ...payload }
  const actions = interactions.actions

  for (const action of actions) {
    if (action.enableCondition && !evaluateCondition(action.condition, ctx)) {
      continue
    }

    const resolvedParams = resolveParams(action.params || [], ctx)
    const fullCtx = { ...ctx, ...buildParamsObject(resolvedParams) }

    if (action.type === 'dialog') {
      dialogConfig.title = renderTemplate(action.dialogTitle || '详情', fullCtx)
      dialogConfig.width = action.dialogWidth || 600
      dialogConfig.content = action.dialogContent || ''
      dialogConfig.params = resolvedParams
      dialogConfig.context = fullCtx
      dialogVisible.value = true
    } else if (action.type === 'navigate') {
      const url = renderTemplate(action.url || '', fullCtx)
      if (!url) continue
      const target = action.target || '_blank'
      if (resolvedParams.length) {
        const sep = url.includes('?') ? '&' : '?'
        const qs = resolvedParams.map(p => encodeURIComponent(p.key) + '=' + encodeURIComponent(p.value)).join('&')
        window.open(url + sep + qs, target)
      } else {
        window.open(url, target)
      }
    }
  }
}

onMounted(() => {
  try {
    const saved = localStorage.getItem('datav_preview')
    if (saved) data.value = JSON.parse(saved)
  } catch (e) {}
  fitScale()
  window.addEventListener('resize', fitScale)
})
</script>

<style scoped>
.preview-page { width: 100vw; height: 100vh; background: #0a111a; display: flex; align-items: center; justify-content: center; position: relative; overflow: hidden; }
.preview-canvas { position: relative; background: #0d1b2a; box-shadow: 0 0 40px rgba(0,0,0,0.6); }
.preview-back { position: absolute; top: 16px; right: 16px; z-index: 100; }
</style>
