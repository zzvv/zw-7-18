<template>
  <v-chart ref="chartRef" class="chart-widget" :option="option" autoresize @click="onChartClick" />
</template>

<script setup>
import { computed, ref, onMounted, watch } from 'vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, BarChart, PieChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, LegendComponent, TitleComponent } from 'echarts/components'
import VChart from 'vue-echarts'

use([CanvasRenderer, LineChart, BarChart, PieChart, GridComponent, TooltipComponent, LegendComponent, TitleComponent])

const props = defineProps({
  title: String,
  type: { type: String, default: 'line' },
  interactions: { type: Object, default: null },
  interactive: { type: Boolean, default: true }
})

const emit = defineEmits(['chart-click'])

const chartRef = ref(null)

const categories = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
const seriesData = [120, 200, 150, 80, 70, 110, 130]
const pieData = [
  { value: 1048, name: 'A' },
  { value: 735, name: 'B' },
  { value: 580, name: 'C' },
  { value: 484, name: 'D' },
  { value: 300, name: 'E' }
]

const option = computed(() => {
  const base = {
    backgroundColor: 'transparent',
    title: { text: props.title, left: 'center', textStyle: { color: '#ccddee', fontSize: 14 } },
    tooltip: { trigger: 'axis' },
    grid: { top: 40, left: 40, right: 20, bottom: 30 },
    xAxis: { type: 'category', data: categories, axisLine: { lineStyle: { color: '#445566' } }, axisLabel: { color: '#8899aa' } },
    yAxis: { type: 'value', splitLine: { lineStyle: { color: '#223344' } }, axisLabel: { color: '#8899aa' } },
    series: []
  }
  if (props.type === 'pie') {
    return {
      backgroundColor: 'transparent',
      title: { text: props.title, left: 'center', textStyle: { color: '#ccddee', fontSize: 14 } },
      tooltip: { trigger: 'item' },
      legend: { bottom: 0, textStyle: { color: '#8899aa' } },
      series: [{ type: 'pie', radius: ['40%', '70%'], data: pieData, label: { color: '#ccddee' } }]
    }
  }
  base.series = [
    { type: props.type, data: seriesData, smooth: true, itemStyle: { color: '#409eff' }, areaStyle: props.type === 'line' ? { opacity: 0.2, color: '#409eff' } : undefined }
  ]
  return base
})

function onChartClick(params) {
  if (!props.interactive) return
  const payload = buildPayload(params)
  emit('chart-click', payload)
}

function buildPayload(params) {
  if (props.type === 'pie') {
    const item = pieData[params.dataIndex] || {}
    return {
      name: item.name || params.name,
      value: item.value ?? params.value,
      dataIndex: params.dataIndex,
      seriesType: params.seriesType,
      raw: params
    }
  }
  return {
    name: categories[params.dataIndex] || params.name,
    value: seriesData[params.dataIndex] ?? params.value,
    dataIndex: params.dataIndex,
    seriesType: params.seriesType,
    raw: params
  }
}

onMounted(() => {
  if (chartRef.value && chartRef.value.getEchartsInstance) {
    const instance = chartRef.value.getEchartsInstance()
    instance.on('click', onChartClick)
  }
})
</script>

<style scoped>
.chart-widget { width: 100%; height: 100%; }
</style>
