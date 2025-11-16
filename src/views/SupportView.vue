<template>
  <div class="support-page">
    <!-- Hero -->
    <section class="bg-gradient-to-br from-green-600 to-teal-500 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">客戶服務與支援</h1>
          <p class="text-xl md:text-2xl opacity-90">
            我們隨時為您提供協助
          </p>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="section-title text-center mb-16">常見問題</h2>
          
          <div class="space-y-4">
            <div v-for="(faq, index) in faqs" :key="index" class="card">
              <button 
                @click="toggleFaq(index)"
                class="w-full flex justify-between items-center text-left"
              >
                <h3 class="text-lg font-semibold text-gray-900">{{ faq.question }}</h3>
                <svg 
                  class="w-6 h-6 text-blue-600 transition-transform"
                  :class="{ 'rotate-180': openFaqIndex === index }"
                  fill="none" 
                  stroke="currentColor" 
                  viewBox="0 0 24 24"
                >
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <transition
                enter-active-class="transition duration-200 ease-out"
                enter-from-class="opacity-0 -translate-y-2"
                enter-to-class="opacity-100 translate-y-0"
                leave-active-class="transition duration-150 ease-in"
                leave-from-class="opacity-100 translate-y-0"
                leave-to-class="opacity-0 -translate-y-2"
              >
                <div v-if="openFaqIndex === index" class="mt-4 text-gray-600">
                  {{ faq.answer }}
                </div>
              </transition>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Quick Start -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="max-w-6xl mx-auto">
          <h2 class="section-title text-center mb-16">快速入門指南</h2>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="card text-center">
              <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4 text-3xl">
                1️⃣
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">註冊帳號</h3>
              <p class="text-gray-600">
                填寫基本資訊，幾分鐘內完成註冊流程
              </p>
            </div>
            
            <div class="card text-center">
              <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4 text-3xl">
                2️⃣
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">選擇方案</h3>
              <p class="text-gray-600">
                選擇適合您的訂閱方案，開始使用產品
              </p>
            </div>
            
            <div class="card text-center">
              <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mx-auto mb-4 text-3xl">
                3️⃣
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">開始分析</h3>
              <p class="text-gray-600">
                使用我們的工具進行投資分析與回測
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Support -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="section-title text-center mb-8">需要協助？</h2>
          <p class="text-center text-gray-600 mb-12 text-lg">
            無法找到答案？我們的技術支援團隊隨時為您服務
          </p>
          
          <div class="grid md:grid-cols-3 gap-6">
            <div class="card text-center">
              <div class="text-4xl mb-4">📧</div>
              <h3 class="font-bold text-gray-900 mb-2">Email 支援</h3>
              <p class="text-sm text-gray-600 mb-4">support@blackdiamond.com</p>
              <p class="text-xs text-gray-500">24 小時內回覆</p>
            </div>
            
            <div class="card text-center">
              <div class="text-4xl mb-4">💬</div>
              <h3 class="font-bold text-gray-900 mb-2">線上客服</h3>
              <button class="text-blue-600 hover:text-blue-700 font-semibold text-sm">
                開始對話
              </button>
              <p class="text-xs text-gray-500 mt-2">週一至週五 9:00-18:00</p>
            </div>
            
            <div class="card text-center">
              <div class="text-4xl mb-4">📚</div>
              <h3 class="font-bold text-gray-900 mb-2">技術文件</h3>
              <a href="#" class="text-blue-600 hover:text-blue-700 font-semibold text-sm">
                查看文件
              </a>
              <p class="text-xs text-gray-500 mt-2">完整 API 與操作說明</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const openFaqIndex = ref<number | null>(null)

const toggleFaq = (index: number) => {
  openFaqIndex.value = openFaqIndex.value === index ? null : index
}

const faqs = [
  {
    question: '如何開始使用黑鑽平台？',
    answer: '註冊帳號後，選擇適合的訂閱方案即可開始使用。我們提供免費試用期，讓您充分體驗平台功能。'
  },
  {
    question: '支援哪些市場的數據？',
    answer: '我們目前支援全球主要股票市場，包括美股、港股、台股等，並持續擴充數據覆蓋範圍。'
  },
  {
    question: '資料更新頻率如何？',
    answer: '我們的數據每日更新，部分即時數據會在交易時段持續更新，確保您獲得最新的市場資訊。'
  },
  {
    question: '可以取消訂閱嗎？',
    answer: '可以，您可以隨時在帳戶設定中取消訂閱。取消後，您仍可使用服務至當期結束。'
  },
  {
    question: '如何確保數據安全？',
    answer: '我們採用業界標準的加密技術，並遵守嚴格的資料保護政策，確保您的數據安全。'
  },
  {
    question: '提供 API 串接嗎？',
    answer: '是的，我們提供完整的 API 文件，支援企業用戶進行系統整合。詳情請聯繫我們的商務團隊。'
  }
]
</script>
