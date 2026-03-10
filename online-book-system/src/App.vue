<template>
  <div class="booking-card">
    <header class="booking-header">
      <h1 class="booking-title">在线预约</h1>
      <p class="booking-subtitle">选择合适的时间，留下联系方式，我们会尽快与您确认。</p>
    </header>

    <form class="booking-form" @submit.prevent="handleSubmit">
      <div class="form-row">
        <div class="field">
          <label class="field-label" for="date">预约日期</label>
          <input
            id="date"
            v-model="form.date"
            type="date"
            class="field-input"
            :min="today"
            required
          />
        </div>
        <div class="field">
          <label class="field-label" for="time">预约时间</label>
          <input
            id="time"
            v-model="form.time"
            type="time"
            class="field-input"
            required
          />
        </div>
      </div>

      <div class="field">
        <label class="field-label" for="name">联系人</label>
        <input
          id="name"
          v-model="form.name"
          type="text"
          class="field-input"
          placeholder="请输入您的姓名"
          required
        />
      </div>

      <div class="field">
        <label class="field-label" for="phone">手机号</label>
        <input
          id="phone"
          v-model="form.phone"
          type="tel"
          class="field-input"
          placeholder="用于确认预约，请填写常用手机号"
          required
        />
        <p v-if="errors.phone" class="field-error">{{ errors.phone }}</p>
      </div>

      <div class="field">
        <label class="field-label" for="remark">备注</label>
        <input
          id="remark"
          v-model="form.remark"
          type="text"
          class="field-input"
          placeholder="可选：补充说明、特殊需求等"
        />
      </div>

      <div class="submit-row">
        <p class="hint">提交后请保持电话畅通，我们会尽快与您确认预约。</p>
        <button class="btn-submit" type="submit" :disabled="submitting">
          <span v-if="submitting">提交中...</span>
          <span v-else>提交预约</span>
        </button>
      </div>

      <div v-if="toast.message" :class="['toast', toast.type === 'success' ? 'toast-success' : 'toast-error']">
        {{ toast.message }}
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'

const form = reactive({
  date: '',
  time: '',
  name: '',
  phone: '',
  remark: ''
})

const errors = reactive({
  phone: ''
})

const toast = reactive({
  type: '',
  message: ''
})

const submitting = ref(false)

const today = computed(() => {
  const d = new Date()
  const m = `${d.getMonth() + 1}`.padStart(2, '0')
  const day = `${d.getDate()}`.padStart(2, '0')
  return `${d.getFullYear()}-${m}-${day}`
})

function validate() {
  errors.phone = ''
  const phoneReg = /^1[3-9]\d{9}$/
  if (!phoneReg.test(form.phone)) {
    errors.phone = '请输入有效的手机号'
    return false
  }
  return true
}

function resetForm() {
  form.date = ''
  form.time = ''
  form.name = ''
  form.phone = ''
  form.remark = ''
}

async function handleSubmit() {
  if (!validate()) return
  submitting.value = true
  toast.message = ''

  try {
    await new Promise(resolve => setTimeout(resolve, 600))
    toast.type = 'success'
    toast.message = '预约提交成功，我们会尽快与您联系确认。'
    resetForm()
  } catch (e) {
    toast.type = 'error'
    toast.message = '提交失败，请稍后重试。'
  } finally {
    submitting.value = false
  }
}
</script>
