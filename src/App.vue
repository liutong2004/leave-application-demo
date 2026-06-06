<!-- 
  开发说明：
  - 本组件由 Vue3 + Tailwind CSS 开发
  - 表单部分：手写 v-model 绑定和校验逻辑
  - 状态管理：借助 AI 工具生成了步骤条样式，我已理解并调试
  - 业务流程：请假提交 → 待审批 → 已通过（演示用，未接入后端）
-->
<template>
  <div class="min-h-screen bg-gray-100 py-8">
    <div class="max-w-2xl mx-auto">
      <h1 class="text-2xl font-bold text-gray-800 mb-6">请假申请</h1>
      
      <!-- 表单卡片 -->
      <div class="bg-white rounded-lg shadow-md p-6 mb-6">
        <h2 class="text-lg font-semibold text-gray-700 mb-4">填写请假信息</h2>
        
        <!-- 这里放表单 -->
        <form @submit.prevent="submitForm">
  <!-- 请假类型 -->
  <div class="mb-4">
    <label class="block text-gray-700 font-medium mb-2">请假类型</label>
    <select v-model="formData.leaveType" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
      <option value="年假">年假</option>
      <option value="病假">病假</option>
      <option value="事假">事假</option>
    </select>
  </div>
  
  <!-- 开始时间 -->
  <div class="mb-4">
    <label class="block text-gray-700 font-medium mb-2">开始时间</label>
    <input type="date" v-model="formData.startDate" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
  </div>
  
  <!-- 结束时间 -->
  <div class="mb-4">
    <label class="block text-gray-700 font-medium mb-2">结束时间</label>
    <input type="date" v-model="formData.endDate" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
  </div>
  
  <!-- 请假事由 -->
  <div class="mb-4">
    <label class="block text-gray-700 font-medium mb-2">请假事由</label>
    <textarea rows="3" v-model="formData.reason" placeholder="请填写请假事由..." class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
  </div>
  
  <!-- 提交按钮 -->
  <button type="submit" class="w-full bg-blue-600 text-white font-semibold py-2 rounded-lg hover:bg-blue-700 transition">提交申请</button>
</form>
        
      </div>
      
      <!-- 流程状态卡片 -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-lg font-semibold text-gray-700 mb-4">审批状态</h2>
        
        <!-- 这里放状态显示 -->
        <div class="flex items-center justify-between">
  <div>
    <p class="text-sm text-gray-500">当前状态</p >
    <p :class="['text-xl font-semibold mt-1', statusInfo.color]">{{ statusInfo.text }}</p >
  </div>
  
  <!-- 流程步骤条 -->
  <div class="flex space-x-2">
    <div class="text-center">
      <div :class="['w-8 h-8 rounded-full flex items-center justify-center text-sm', status.value === 'pending' ? 'bg-blue-600 text-white' : 'bg-green-500 text-white']">1</div>
      <p class="text-xs text-gray-500 mt-1">填写</p >
    </div>
    <div class="w-8 pt-3 text-gray-400">→</div>
    <div class="text-center">
      <div :class="['w-8 h-8 rounded-full flex items-center justify-center text-sm', status.value === 'submitted' ? 'bg-blue-600 text-white' : status.value === 'approved' ? 'bg-green-500 text-white' : 'bg-gray-200 text-gray-500']">2</div>
      <p class="text-xs text-gray-500 mt-1">审批</p >
    </div>
    <div class="w-8 pt-3 text-gray-400">→</div>
    <div class="text-center">
      <div :class="['w-8 h-8 rounded-full flex items-center justify-center text-sm', status.value === 'approved' ? 'bg-green-500 text-white' : 'bg-gray-200 text-gray-500']">3</div>
      <p class="text-xs text-gray-500 mt-1">完成</p >
    </div>
  </div>
</div>

<!-- 已通过的额外提示 -->
<div v-if="status.value === 'approved'" class="mt-4 p-3 bg-green-50 text-green-700 rounded-lg text-sm">
  ✅ 申请已通过，请按审批结果安排休息时间
</div>
        
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue'

// 表单数据
const formData = reactive({
  leaveType: '年假',
  startDate: '',
  endDate: '',
  reason: ''
})

// 审批状态：pending（待提交）、submitted（待审批）、approved（已通过）
const status = reactive({
  value: 'pending'
})

// 提交表单
const submitForm = () => {
  // 简单校验
  if (!formData.startDate || !formData.endDate || !formData.reason) {
    alert('请完整填写所有字段')
    return
  }
  
  if (formData.startDate > formData.endDate) {
    alert('开始时间不能晚于结束时间')
    return
  }
  
  // 提交后状态改为“待审批”
  status.value = 'submitted'
  alert('请假申请已提交！')
}

// 用 computed 显示当前状态的文字和样式（稍后用在状态卡片里）
const statusInfo = computed(() => {
  switch(status.value) {
    case 'pending':
      return { text: '未提交', color: 'text-gray-500', bg: 'bg-gray-100' }
    case 'submitted':
      return { text: '待审批', color: 'text-yellow-600', bg: 'bg-yellow-50' }
    case 'approved':
      return { text: '已通过', color: 'text-green-600', bg: 'bg-green-50' }
    default:
      return { text: '未知', color: 'text-gray-500', bg: 'bg-gray-100' }
  }
})
</script>
// 这里写逻辑
