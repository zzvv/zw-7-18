<template>
  <div class="interaction-panel">
    <div class="prop-group">
      <div class="prop-label">点击交互</div>
      <div class="prop-row">
        <el-switch v-model="enabled" @change="onEnabledChange" />
        <span class="prop-key" style="width:auto;margin-left:8px">启用点击交互</span>
      </div>
    </div>

    <template v-if="enabled">
      <div class="prop-group">
        <div class="prop-label">交互动作列表</div>
        <div v-for="(action, index) in actions" :key="index" class="action-item">
          <div class="action-header">
            <span class="action-title">动作 {{ index + 1 }}</span>
            <div class="action-ops">
              <el-button size="small" text @click="moveUp(index)" :disabled="index === 0">
                <el-icon><ArrowUp /></el-icon>
              </el-button>
              <el-button size="small" text @click="moveDown(index)" :disabled="index === actions.length - 1">
                <el-icon><ArrowDown /></el-icon>
              </el-button>
              <el-button size="small" text type="danger" @click="removeAction(index)">
                <el-icon><Delete /></el-icon>
              </el-button>
            </div>
          </div>

          <div class="prop-row">
            <span class="prop-key">类型</span>
            <el-select v-model="action.type" size="small" style="flex:1" @change="onActionTypeChange(action)">
              <el-option label="弹出详情面板" value="dialog" />
              <el-option label="跳转页面" value="navigate" />
            </el-select>
          </div>

          <div class="condition-block">
            <div class="condition-label">
              <span>执行条件</span>
              <el-switch v-model="action.enableCondition" size="small" />
            </div>
            <template v-if="action.enableCondition">
              <div class="prop-row">
                <span class="prop-key">字段</span>
                <el-input v-model="action.condition.field" size="small" style="flex:1" placeholder="如: value, name" />
              </div>
              <div class="prop-row">
                <span class="prop-key">操作</span>
                <el-select v-model="action.condition.operator" size="small" style="flex:1">
                  <el-option label="等于" value="==" />
                  <el-option label="不等于" value="!=" />
                  <el-option label="大于" value=">" />
                  <el-option label="小于" value="<" />
                  <el-option label="大于等于" value=">=" />
                  <el-option label="小于等于" value="<=" />
                  <el-option label="包含" value="contains" />
                </el-select>
              </div>
              <div class="prop-row">
                <span class="prop-key">值</span>
                <el-input v-model="action.condition.value" size="small" style="flex:1" placeholder="条件值" />
              </div>
            </template>
          </div>

          <template v-if="action.type === 'dialog'">
            <div class="prop-row">
              <span class="prop-key">标题</span>
              <el-input v-model="action.dialogTitle" size="small" style="flex:1" placeholder="详情面板标题" />
            </div>
            <div class="prop-row">
              <span class="prop-key">宽度</span>
              <el-input-number v-model="action.dialogWidth" size="small" :min="200" :max="2000" style="flex:1" />
            </div>
            <div class="prop-row">
              <span class="prop-key">内容</span>
            </div>
            <div class="prop-row">
              <el-input
                v-model="action.dialogContent"
                type="textarea"
                :rows="4"
                placeholder="支持模板变量，如: 名称: {{name}}, 数值: {{value}}"
                style="width:100%"
              />
            </div>
          </template>

          <template v-if="action.type === 'navigate'">
            <div class="prop-row">
              <span class="prop-key">URL</span>
              <el-input v-model="action.url" size="small" style="flex:1" placeholder="跳转地址，支持变量如 /detail?id={{id}}" />
            </div>
            <div class="prop-row">
              <span class="prop-key">方式</span>
              <el-radio-group v-model="action.target" size="small">
                <el-radio-button label="_self">当前页</el-radio-button>
                <el-radio-button label="_blank">新窗口</el-radio-button>
              </el-radio-group>
            </div>
          </template>

          <div class="params-block">
            <div class="params-label">
              <span>传递参数</span>
              <el-button size="small" text @click="addParam(action)">
                <el-icon><Plus /></el-icon> 添加
              </el-button>
            </div>
            <div v-for="(p, pIndex) in action.params" :key="pIndex" class="param-row">
              <el-input v-model="p.key" size="small" placeholder="参数名" style="width:40%" />
              <span class="eq">=</span>
              <el-input v-model="p.value" size="small" placeholder="值或变量(如{{value}})" style="flex:1" />
              <el-button size="small" text type="danger" @click="removeParam(action, pIndex)">
                <el-icon><Close /></el-icon>
              </el-button>
            </div>
            <div v-if="!action.params.length" class="empty-tip">暂无参数</div>
          </div>
        </div>

        <div class="add-action">
          <el-button size="small" @click="addAction">
            <el-icon><Plus /></el-icon> 添加动作
          </el-button>
        </div>
      </div>
    </template>
  </div>
</template>

<script setup>
import { computed, watch } from 'vue'
import { ArrowUp, ArrowDown, Delete, Plus, Close } from '@element-plus/icons-vue'

const props = defineProps({ widget: Object })
const emit = defineEmits(['update'])

function defaultAction() {
  return {
    type: 'dialog',
    enableCondition: false,
    condition: { field: '', operator: '==', value: '' },
    dialogTitle: '详情',
    dialogWidth: 600,
    dialogContent: '',
    url: '',
    target: '_blank',
    params: []
  }
}

const interactions = computed({
  get: () => props.widget?.props?.interactions || { enabled: false, actions: [] },
  set: (val) => emit('update', { interactions: val })
})

const enabled = computed({
  get: () => interactions.value.enabled,
  set: (val) => {
    interactions.value = { ...interactions.value, enabled: val }
  }
})

const actions = computed({
  get: () => interactions.value.actions || [],
  set: (val) => {
    interactions.value = { ...interactions.value, actions: val }
  }
})

function onEnabledChange(val) {
  if (val && !actions.value.length) {
    actions.value = [defaultAction()]
  }
}

function onActionTypeChange() {
  emitChange()
}

function addAction() {
  actions.value = [...actions.value, defaultAction()]
}

function removeAction(index) {
  const list = [...actions.value]
  list.splice(index, 1)
  actions.value = list
}

function moveUp(index) {
  if (index === 0) return
  const list = [...actions.value]
  const [item] = list.splice(index, 1)
  list.splice(index - 1, 0, item)
  actions.value = list
}

function moveDown(index) {
  if (index === actions.value.length - 1) return
  const list = [...actions.value]
  const [item] = list.splice(index, 1)
  list.splice(index + 1, 0, item)
  actions.value = list
}

function addParam(action) {
  action.params = [...(action.params || []), { key: '', value: '' }]
  emitChange()
}

function removeParam(action, index) {
  const list = [...(action.params || [])]
  list.splice(index, 1)
  action.params = list
  emitChange()
}

function emitChange() {
  interactions.value = { ...interactions.value, actions: [...actions.value] }
}

watch([enabled, actions], () => {
  emit('update', { interactions: { enabled: enabled.value, actions: actions.value } })
}, { deep: true })
</script>

<style scoped>
.interaction-panel { padding-bottom: 12px; }
.action-item {
  background: #0f1926;
  border: 1px solid #2a3b4d;
  border-radius: 4px;
  padding: 10px;
  margin-bottom: 10px;
}
.action-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #2a3b4d;
}
.action-title {
  font-size: 12px;
  color: #ccddee;
  font-weight: bold;
}
.action-ops { display: flex; gap: 4px; }
.condition-block {
  margin-top: 8px;
  padding: 8px;
  background: #0a111a;
  border-radius: 4px;
}
.condition-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-size: 11px;
  color: #8899aa;
}
.params-block {
  margin-top: 8px;
  padding: 8px;
  background: #0a111a;
  border-radius: 4px;
}
.params-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-size: 11px;
  color: #8899aa;
}
.param-row {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 6px;
}
.param-row .eq { color: #8899aa; font-size: 12px; }
.empty-tip {
  text-align: center;
  padding: 8px;
  color: #556677;
  font-size: 12px;
}
.add-action {
  text-align: center;
  padding: 8px 0;
}
</style>
