<template>
  <div class="contact-page">
    <!-- Hero -->
    <section class="bg-gradient-to-br from-cyan-600 to-blue-600 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">聯絡我們</h1>
          <p class="text-xl md:text-2xl opacity-90">
            歡迎與我們交流，我們期待聽到您的聲音
          </p>
        </div>
      </div>
    </section>

    <!-- Contact Form & Info -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="max-w-6xl mx-auto grid lg:grid-cols-2 gap-12">
          <!-- Contact Form -->
          <div class="card">
            <h2 class="text-3xl font-bold text-gray-900 mb-6">立即聯繫</h2>
            <form @submit.prevent="handleSubmit" class="space-y-6">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">
                  姓名 *
                </label>
                <input 
                  v-model="form.name"
                  type="text" 
                  required
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="請輸入您的姓名"
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">
                  Email *
                </label>
                <input 
                  v-model="form.email"
                  type="email" 
                  required
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="your@email.com"
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">
                  公司 / 單位
                </label>
                <input 
                  v-model="form.company"
                  type="text"
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="請輸入公司名稱（選填）"
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">
                  需求類型 *
                </label>
                <select 
                  v-model="form.type"
                  required
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                >
                  <option value="">請選擇</option>
                  <option value="product">產品諮詢</option>
                  <option value="demo">預約 Demo</option>
                  <option value="partnership">商業合作</option>
                  <option value="media">媒體採訪</option>
                  <option value="support">技術支援</option>
                  <option value="other">其他</option>
                </select>
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">
                  留言內容 *
                </label>
                <textarea 
                  v-model="form.message"
                  required
                  rows="5"
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none"
                  placeholder="請描述您的需求或問題"
                ></textarea>
              </div>

              <button type="submit" class="btn-primary w-full">
                送出訊息
              </button>
            </form>
          </div>

          <!-- Contact Info -->
          <div class="space-y-6">
            <div class="card">
              <h3 class="text-2xl font-bold text-gray-900 mb-6">聯絡資訊</h3>
              
              <div class="space-y-6">
                <div class="flex items-start">
                  <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                    <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                    </svg>
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 mb-1">Email</h4>
                    <p class="text-gray-600">contact@blackdiamond.com</p>
                    <p class="text-gray-600">support@blackdiamond.com</p>
                  </div>
                </div>

                <div class="flex items-start">
                  <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                    <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                    </svg>
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 mb-1">電話</h4>
                    <p class="text-gray-600">+886-2-XXXX-XXXX</p>
                    <p class="text-sm text-gray-500">週一至週五 9:00-18:00</p>
                  </div>
                </div>

                <div class="flex items-start">
                  <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                    <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                    </svg>
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 mb-1">地址</h4>
                    <p class="text-gray-600">台北市信義區<br/>（詳細地址待公布）</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="card bg-gradient-to-br from-blue-50 to-purple-50">
              <h3 class="text-xl font-bold text-gray-900 mb-4">社群媒體</h3>
              <p class="text-gray-600 mb-6">關注我們的社群，獲取最新動態與資訊</p>
              <div class="flex gap-4">
                <a href="#" class="w-12 h-12 bg-white rounded-lg flex items-center justify-center hover:bg-blue-600 hover:text-white transition-colors">
                  <span class="font-semibold">YT</span>
                </a>
                <a href="#" class="w-12 h-12 bg-white rounded-lg flex items-center justify-center hover:bg-blue-600 hover:text-white transition-colors">
                  <span class="font-semibold">LI</span>
                </a>
                <a href="#" class="w-12 h-12 bg-white rounded-lg flex items-center justify-center hover:bg-blue-600 hover:text-white transition-colors">
                  <span class="font-semibold">FB</span>
                </a>
                <a href="#" class="w-12 h-12 bg-white rounded-lg flex items-center justify-center hover:bg-blue-600 hover:text-white transition-colors">
                  <span class="font-semibold">M</span>
                </a>
              </div>
            </div>

            <div class="card">
              <h3 class="text-xl font-bold text-gray-900 mb-3">營業時間</h3>
              <div class="space-y-2 text-gray-600">
                <div class="flex justify-between">
                  <span>週一 - 週五</span>
                  <span class="font-medium">09:00 - 18:00</span>
                </div>
                <div class="flex justify-between">
                  <span>週末與國定假日</span>
                  <span class="font-medium">休息</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  company: '',
  type: '',
  message: ''
})

const handleSubmit = () => {
  // Handle form submission
  alert('感謝您的訊息！我們會盡快與您聯繫。')
  // Reset form
  form.value = {
    name: '',
    email: '',
    company: '',
    type: '',
    message: ''
  }
}
</script>
