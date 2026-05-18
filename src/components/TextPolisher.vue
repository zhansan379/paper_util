<script setup>
import { computed, onMounted, ref } from 'vue'

const inputText = ref('')
const outputText = ref('')
const apiKey = ref('')
const modelName = ref('Pro/zai-org/GLM-4.7')
const systemPrompt = ref('你是一个有用的助手，专门用来修改和优化用户提供的文本。请保留原意，改进表述。')
const isLoading = ref(false)
const showSettings = ref(false)
const diffResult = ref([])
const error = ref('')
const successMessage = ref('')

// 分段相关
const segments = ref([]) // {text, index, optimizedText}
const selected = ref(new Set())
const segmentMode = ref('symbol') // 'symbol' | 'fixed'
const symbolList = ref('。！？；\n')
const fixedSize = ref(200)
const batchProgress = ref({ total: 0, done: 0 })
const concurrentLimit = ref(3)
const rpmLimit = ref(500)
const tpmLimit = ref(2000000)
const usageEvents = ref([]) // {ts, tokens}
const rateWindowMs = 60 * 1000

const DEFAULT_MODEL = 'Pro/zai-org/GLM-4.7'
const DEFAULT_PROMPT = '你是一个有用的助手，专门用来修改和优化用户提供的文本。请保留原意，改进表述。'

const currentRpm = computed(() => {
  const now = Date.now()
  return usageEvents.value.filter(item => now - item.ts <= rateWindowMs).length
})

const currentTpm = computed(() => {
  const now = Date.now()
  return usageEvents.value
    .filter(item => now - item.ts <= rateWindowMs)
    .reduce((sum, item) => sum + item.tokens, 0)
})

onMounted(() => {
  const cachedApiKey = localStorage.getItem('api_key')
  const cachedModel = localStorage.getItem('model_name')
  const cachedSystemPrompt = localStorage.getItem('system_prompt')

  if (cachedApiKey) apiKey.value = cachedApiKey
  if (cachedModel) modelName.value = cachedModel
  if (cachedSystemPrompt) systemPrompt.value = cachedSystemPrompt
})

const saveSettings = () => {
  localStorage.setItem('api_key', apiKey.value)
  localStorage.setItem('model_name', modelName.value)
  localStorage.setItem('system_prompt', systemPrompt.value)
  successMessage.value = '设置已保存'
  window.setTimeout(() => {
    successMessage.value = ''
  }, 2000)
}

const clearCache = () => {
  if (!window.confirm('确定要清理所有缓存吗？')) return

  localStorage.removeItem('api_key')
  localStorage.removeItem('model_name')
  localStorage.removeItem('system_prompt')
  apiKey.value = ''
  modelName.value = DEFAULT_MODEL
  systemPrompt.value = DEFAULT_PROMPT
  successMessage.value = '缓存已清理'
  window.setTimeout(() => {
    successMessage.value = ''
  }, 2000)
}

// 分段逻辑：按符号或固定大小
const segmentText = () => {
  const text = inputText.value || ''
  segments.value = []
  selected.value = new Set()

  if (!text) return

  if (segmentMode.value === 'fixed') {
    const size = Math.max(20, Number(fixedSize.value) || 200)
    let idx = 0
    for (let i = 0; i < text.length; i += size) {
      const chunk = text.slice(i, i + size)
      if (chunk.trim().length > 0) {
        segments.value.push({ text: chunk, index: idx++, optimizedText: '' })
      }
    }
  } else {
    // 按符号分割，同时保留分隔符
    const seps = symbolList.value.split('').filter(Boolean)
    let buffer = ''
    let idx = 0
    for (let i = 0; i < text.length; i++) {
      const ch = text[i]
      buffer += ch
      if (seps.includes(ch)) {
        if (buffer.trim().length > 0) {
          segments.value.push({ text: buffer, index: idx++, optimizedText: '' })
        }
        buffer = ''
      }
    }
    if (buffer.trim().length > 0) {
      segments.value.push({ text: buffer, index: idx++, optimizedText: '' })
    }
  }
}

// 文本分词用于diff
const tokenizeText = (text) => {
  if (!text) return []
  const matcher = /[^\s。，！？；：,.!?;:()（）【】\[\]“”"'‘’]+|[\s]+|[。，！？；：,.!?;:()（）【】\[\]“”"'‘’]/g
  const matches = text.match(matcher)
  return matches || [text]
}

const buildDiff = (original, modified) => {
  const originalTokens = tokenizeText(original)
  const modifiedTokens = tokenizeText(modified)
  const rows = originalTokens.length
  const cols = modifiedTokens.length
  const dp = Array.from({ length: rows + 1 }, () => Array(cols + 1).fill(0))

  for (let i = 1; i <= rows; i++) {
    for (let j = 1; j <= cols; j++) {
      if (originalTokens[i - 1] === modifiedTokens[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1])
      }
    }
  }

  const diff = []
  let i = rows
  let j = cols

  while (i > 0 || j > 0) {
    if (i > 0 && j > 0 && originalTokens[i - 1] === modifiedTokens[j - 1]) {
      diff.unshift({ type: 'same', text: originalTokens[i - 1] })
      i--
      j--
    } else if (j > 0 && (i === 0 || dp[i][j - 1] >= dp[i - 1][j])) {
      diff.unshift({ type: 'added', text: modifiedTokens[j - 1] })
      j--
    } else if (i > 0) {
      diff.unshift({ type: 'removed', text: originalTokens[i - 1] })
      i--
    }
  }

  const merged = []
  for (const item of diff) {
    const last = merged[merged.length - 1]
    if (last && last.type === item.type) {
      last.text += item.text
    } else {
      merged.push({ ...item })
    }
  }

  return merged
}

const rebuildOutput = () => {
  let reconstructed = ''
  for (const s of segments.value) {
    reconstructed += (s.optimizedText && s.optimizedText.length > 0) ? s.optimizedText : s.text
  }
  outputText.value = reconstructed
  if (outputText.value) {
    diffResult.value = buildDiff(inputText.value, outputText.value)
  }
}

// 单个段落调用API
const callAPIForSegment = async (text) => {
  const resp = await fetch('https://api.siliconflow.cn/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${apiKey.value}`,
    },
    body: JSON.stringify({
      model: modelName.value,
      messages: [
        { role: 'system', content: systemPrompt.value },
        { role: 'user', content: text },
      ],
    }),
  })

  const data = await resp.json()
  if (!resp.ok) throw new Error(data?.error?.message || `API 错误: ${resp.status}`)
  return {
    content: data?.choices?.[0]?.message?.content || '',
    totalTokens: data?.usage?.total_tokens || 0,
  }
}

// 批量优化所选分段
const optimizeSelected = async () => {
  if (!apiKey.value.trim()) {
    error.value = '请输入API_KEY'
    return
  }
  const sel = Array.from(selected.value)
  if (!sel.length) {
    error.value = '请先选择要优化的分段'
    return
  }

  isLoading.value = true
  error.value = ''
  batchProgress.value = { total: sel.length, done: 0 }

  const recordUsage = (tokens) => {
    if (!tokens) return
    usageEvents.value.push({ ts: Date.now(), tokens })
  }

  const limit = Math.max(1, Number(concurrentLimit.value) || 1)
  let cursor = 0
  let done = 0

  const worker = async () => {
    while (cursor < sel.length) {
      const idx = sel[cursor]
      cursor += 1
      const seg = segments.value.find(s => s.index === idx)
      if (!seg) {
        done += 1
        batchProgress.value.done = done
        continue
      }

      try {
        const result = await callAPIForSegment(seg.text)
        seg.optimizedText = result.content
        recordUsage(result.totalTokens)
      } catch (e) {
        seg.optimizedText = seg.text
      }

      done += 1
      batchProgress.value.done = done
      rebuildOutput()
    }
  }

  try {
    await Promise.all(Array.from({ length: Math.min(limit, sel.length) }, worker))

    rebuildOutput()
    successMessage.value = '批量优化完成'
    window.setTimeout(() => { successMessage.value = '' }, 2000)
  } catch (err) {
    error.value = `错误: ${err?.message || '批量优化失败'}`
  } finally {
    isLoading.value = false
    batchProgress.value = { total: 0, done: 0 }
  }
}

const copyOutput = async () => {
  if (!outputText.value) return
  await navigator.clipboard.writeText(outputText.value)
  successMessage.value = '已复制到剪贴板'
  window.setTimeout(() => {
    successMessage.value = ''
  }, 2000)
}

const clearAll = () => {
  inputText.value = ''
  outputText.value = ''
  diffResult.value = []
  segments.value = []
  selected.value = new Set()
  error.value = ''
}

const selectAllSegments = () => {
  const next = new Set()
  segments.value.forEach(seg => next.add(seg.index))
  selected.value = next
}

const clearSelection = () => {
  selected.value = new Set()
}

const toggleSelection = (index, checked) => {
  const next = new Set(selected.value)
  if (checked) next.add(index)
  else next.delete(index)
  selected.value = next
}

const copySegment = async (text) => {
  if (!text) return
  await navigator.clipboard.writeText(text)
  successMessage.value = '已复制该段'
  window.setTimeout(() => {
    successMessage.value = ''
  }, 1200)
}

const modalVisible = ref(false)
const modalSegment = ref(null)

const openSegmentModal = (seg) => {
  modalSegment.value = seg
  modalVisible.value = true
}

const closeSegmentModal = () => {
  modalVisible.value = false
  modalSegment.value = null
}
</script>

<template>
  <div class="text-polisher">
    <div class="header">
      <div>
        <h1>AI文本优化工具（支持分段批量优化）</h1>
        <p>分段后可选择要优化的部分，支持符号/固定大小分段策略。</p>
      </div>
      <button class="settings-btn" @click="showSettings = !showSettings">
        {{ showSettings ? '隐藏设置' : '显示设置' }}
      </button>
    </div>

    <div v-if="showSettings" class="settings-panel">
      <div class="setting-item">
        <label>API_KEY</label>
        <input v-model="apiKey" type="password" placeholder="输入你的 SiliconFlow API_KEY" class="input-field" />
      </div>

      <div class="setting-item">
        <label>模型名称</label>
        <input v-model="modelName" type="text" placeholder="例如：Pro/zai-org/GLM-4.7" class="input-field" />
      </div>

      <div class="setting-item">
        <label>系统提示词</label>
        <textarea v-model="systemPrompt" placeholder="输入系统提示词" class="textarea-field" rows="3"></textarea>
      </div>

      <div class="setting-item">
        <label>分段策略</label>
        <div style="display:flex;gap:8px;align-items:center">
          <label><input type="radio" value="symbol" v-model="segmentMode" /> 按符号</label>
          <label><input type="radio" value="fixed" v-model="segmentMode" /> 固定大小</label>
        </div>
      </div>

      <div v-if="segmentMode === 'symbol'" class="setting-item">
        <label>分隔符（逐字符填写，默认包括：。！？； 换行）</label>
        <input v-model="symbolList" type="text" class="input-field" />
      </div>

      <div v-if="segmentMode === 'fixed'" class="setting-item">
        <label>固定分段大小（字符数）</label>
        <input v-model="fixedSize" type="number" class="input-field" />
      </div>

      <div class="setting-item">
        <label>并发请求数</label>
        <input v-model="concurrentLimit" type="number" min="1" class="input-field" />
      </div>

      <div class="setting-item">
        <label>RPM 上限（requests/min）</label>
        <input v-model="rpmLimit" type="number" min="1" class="input-field" />
      </div>

      <div class="setting-item">
        <label>TPM 上限（tokens/min）</label>
        <input v-model="tpmLimit" type="number" min="1" class="input-field" />
      </div>

      <div class="button-group">
        <button class="btn btn-primary" @click="saveSettings">保存设置</button>
        <button class="btn btn-secondary" @click="segmentText">生成分段</button>
        <button class="btn btn-danger" @click="clearCache">清理缓存</button>
      </div>
    </div>

    <div v-if="successMessage" class="message success">{{ successMessage }}</div>
    <div v-if="error" class="message error">{{ error }}</div>

    <div class="container">
      <section class="section">
        <h2>输入文本</h2>
        <textarea v-model="inputText" placeholder="请输入要优化的文本..." class="textarea-large"></textarea>
        <div class="button-group">
          <button class="btn btn-success" :disabled="isLoading || !inputText.trim()" @click="segmentText">分段</button>
          <button class="btn btn-secondary" @click="clearAll">清空</button>
        </div>
      </section>

      <section class="section">
        <h2>分段列表（勾选要优化的分段）</h2>
        <div style="margin-bottom:10px;display:flex;gap:12px;flex-wrap:wrap">
          <div>当前 RPM：{{ currentRpm }} / 上限 {{ rpmLimit }}</div>
          <div>当前 TPM：{{ currentTpm }} / 上限 {{ tpmLimit }}</div>
        </div>
        <div style="margin-bottom:8px;display:flex;gap:8px">
          <button class="btn btn-primary" @click.prevent="selectAllSegments">全选</button>
          <button class="btn btn-secondary" @click.prevent="clearSelection">取消选择</button>
          <button class="btn btn-success" @click="optimizeSelected" :disabled="isLoading || segments.length===0">优化所选（批量）</button>
        </div>

        <div class="diff-view" style="max-height:360px;overflow:auto">
          <div v-if="segments.length===0">尚未生成分段，请先在输入区点击“分段”。</div>
          <div v-for="seg in segments" :key="seg.index" style="margin-bottom:8px;padding:8px;border-radius:8px;background:#fff;display:flex;gap:8px;align-items:flex-start">
            <input type="checkbox" :checked="selected.has(seg.index)" @change="(e)=> toggleSelection(seg.index, e.target.checked)" />
            <div style="flex:1;cursor:pointer" @click="openSegmentModal(seg)">
              <div style="font-size:13px;color:#374151;margin-bottom:6px">段 {{ seg.index + 1 }}</div>
              <div style="font-size:14px;color:#111827;white-space:pre-wrap">{{ seg.text }}</div>
            </div>
            <button class="btn btn-primary" @click="copySegment(seg.optimizedText && seg.optimizedText.length>0 ? seg.optimizedText : seg.text)">复制</button>
          </div>
        </div>

        <div v-if="batchProgress.total>0" style="margin-top:8px">进度：{{ batchProgress.done }} / {{ batchProgress.total }}</div>
      </section>

      <section v-if="outputText" class="section">
        <h2>对比展示（点击即可复制）</h2>
        <div class="diff-view">
          <span
            v-for="(item, index) in diffResult"
            :key="index"
            :class="[`diff-${item.type}`, 'diff-copy']"
            @click="copySegment(item.text)"
          >{{ item.text }}</span>
        </div>
      </section>

      <section v-if="outputText" class="section">
        <h2>优化结果</h2>
        <textarea v-model="outputText" readonly class="textarea-large output"></textarea>
        <div class="button-group">
          <button class="btn btn-primary" @click="copyOutput">复制结果</button>
        </div>
      </section>
    </div>

    <div v-if="modalVisible" class="modal-backdrop" @click="closeSegmentModal">
      <div class="modal" @click.stop>
        <div class="modal-header">
          <div>段 {{ (modalSegment?.index ?? 0) + 1 }} 详情</div>
          <button class="btn btn-secondary" @click="closeSegmentModal">关闭</button>
        </div>
        <div class="modal-body">
          <div class="modal-block">
            <div class="modal-title">优化前</div>
            <div class="modal-content">{{ modalSegment?.text || '' }}</div>
          </div>
          <div class="modal-block">
            <div class="modal-title">优化后</div>
            <div class="modal-content">{{ modalSegment?.optimizedText || '' }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.text-polisher {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  color: #1f2937;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid #e5e7eb;
}

.header h1 {
  margin: 0 0 6px;
  font-size: 30px;
}

.header p {
  margin: 0;
  color: #6b7280;
}

.settings-btn,
.btn {
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.settings-btn {
  padding: 10px 16px;
  background: #eef2ff;
  color: #3730a3;
  font-weight: 600;
}

.settings-panel,
.section {
  background: rgba(255, 255, 255, 0.92);
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  box-shadow: 0 8px 30px rgba(15, 23, 42, 0.06);
}

.settings-panel {
  padding: 18px;
  margin-bottom: 20px;
}

.setting-item {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;
}

.input-field,
.textarea-field,
.textarea-large {
  width: 100%;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  padding: 12px 14px;
  font-size: 14px;
}

.textarea-large {
  min-height: 280px;
  line-height: 1.75;
  white-space: pre-wrap;
}

.input-field:focus,
.textarea-field:focus,
.textarea-large:focus {
  border-color: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.14);
}

.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.section {
  padding: 18px;
}

.section h2 {
  margin: 0 0 14px;
  font-size: 18px;
}

.textarea-large.output {
  background: #f8fafc;
}

.button-group {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-top: 14px;
}

.btn {
  padding: 10px 16px;
  font-weight: 700;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background: #2563eb;
  color: #fff;
}

.btn-success {
  background: #16a34a;
  color: #fff;
}

.btn-secondary {
  background: #475569;
  color: #fff;
}

.btn-danger {
  background: #dc2626;
  color: #fff;
}

.message {
  padding: 12px 14px;
  border-radius: 12px;
  margin-bottom: 14px;
  font-weight: 600;
}

.message.success {
  background: #dcfce7;
  color: #166534;
}

.message.error {
  background: #fee2e2;
  color: #991b1b;
}

.diff-view {
  padding: 16px;
  border-radius: 14px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  line-height: 2;
  white-space: pre-wrap;
  word-break: break-word;
}

.diff-same {
  color: #111827;
}

.diff-added {
  background: #dcfce7;
  color: #166534;
  padding: 2px 6px;
  border-radius: 6px;
}

.diff-removed {
  background: #fee2e2;
  color: #991b1b;
  padding: 2px 6px;
  border-radius: 6px;
  text-decoration: line-through;
}

.diff-copy {
  cursor: pointer;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 50;
}

.modal {
  background: #ffffff;
  border-radius: 16px;
  width: min(900px, 96vw);
  max-height: 80vh;
  overflow: auto;
  box-shadow: 0 20px 60px rgba(15, 23, 42, 0.2);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #e5e7eb;
  font-weight: 700;
}

.modal-body {
  padding: 16px 20px 20px;
  display: grid;
  gap: 16px;
}

.modal-block {
  background: #f8fafc;
  border-radius: 12px;
  padding: 12px 14px;
}

.modal-title {
  font-size: 13px;
  color: #6b7280;
  margin-bottom: 8px;
}

.modal-content {
  white-space: pre-wrap;
  color: #111827;
}

@media (max-width: 1024px) {
  .container {
    grid-template-columns: 1fr;
  }

  .header {
    flex-direction: column;
  }
}
</style>