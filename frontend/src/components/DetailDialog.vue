<template>
  <el-dialog
    :model-value="visible"
    :title="title"
    :width="width + 'px'"
    :close-on-click-modal="true"
    @update:model-value="onVisibleChange"
    @close="onClose"
    custom-class="detail-dialog"
  >
    <div class="detail-content" v-html="renderedContent"></div>
    <div v-if="params && params.length" class="detail-params">
      <div class="params-title">传递参数</div>
      <div class="params-list">
        <div v-for="(p, i) in params" :key="i" class="param-item">
          <span class="param-key">{{ p.key }}</span>
          <span class="param-eq">=</span>
          <span class="param-value">{{ p.value }}</span>
        </div>
      </div>
    </div>
    <template #footer>
      <el-button @click="onClose">关闭</el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  visible: Boolean,
  title: { type: String, default: '详情' },
  width: { type: Number, default: 600 },
  content: { type: String, default: '' },
  params: { type: Array, default: () => [] },
  context: { type: Object, default: () => ({}) }
})

const emit = defineEmits(['update:visible', 'close'])

function renderTemplate(tpl, ctx) {
  if (!tpl) return ''
  return tpl.replace(/\{\{\s*(\w+)\s*\}\}/g, (_, key) => {
    return ctx[key] !== undefined ? ctx[key] : ''
  })
}

const renderedContent = computed(() => renderTemplate(props.content, props.context))

function onVisibleChange(val) {
  emit('update:visible', val)
}

function onClose() {
  emit('close')
  emit('update:visible', false)
}
</script>

<style scoped>
.detail-content {
  color: #ccddee;
  line-height: 1.8;
  font-size: 14px;
  white-space: pre-wrap;
  word-break: break-all;
}
.detail-params {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #2a3b4d;
}
.params-title {
  font-size: 12px;
  color: #8899aa;
  margin-bottom: 8px;
}
.params-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.param-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  background: #0a111a;
  border-radius: 4px;
  font-size: 13px;
}
.param-key {
  color: #409eff;
  font-weight: bold;
  min-width: 80px;
}
.param-eq {
  color: #8899aa;
}
.param-value {
  color: #ccddee;
  flex: 1;
}
</style>

<style>
.detail-dialog .el-dialog {
  background: #141e2e;
  border: 1px solid #2a3b4d;
}
.detail-dialog .el-dialog__header {
  border-bottom: 1px solid #2a3b4d;
  padding: 14px 20px;
}
.detail-dialog .el-dialog__title {
  color: #ccddee;
  font-size: 15px;
}
.detail-dialog .el-dialog__body {
  padding: 20px;
  color: #ccddee;
}
.detail-dialog .el-dialog__footer {
  border-top: 1px solid #2a3b4d;
  padding: 12px 20px;
}
</style>
