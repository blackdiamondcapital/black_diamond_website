<template>
  <div class="insights-page">
    <!-- Hero -->
    <section class="bg-gradient-to-br from-indigo-600 to-purple-600 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">投資者學院</h1>
          <p class="text-xl md:text-2xl opacity-90">
            量化投資知識分享，助您成為更專業的投資者
          </p>
        </div>
      </div>
    </section>

    <!-- Categories -->
    <section class="py-12 bg-white border-b">
      <div class="container mx-auto px-4">
        <div class="flex flex-wrap gap-3 justify-center">
          <button 
            v-for="category in categories" 
            :key="category"
            @click="selectedCategory = category"
            :class="[
              'px-6 py-2 rounded-full font-medium transition-colors',
              selectedCategory === category 
                ? 'bg-blue-600 text-white' 
                : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
            ]"
          >
            {{ category }}
          </button>
        </div>
      </div>
    </section>

    <!-- Articles Grid -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-7xl mx-auto">
          <div v-for="article in filteredArticles" :key="article.id"
               class="card group cursor-pointer hover:scale-105 transition-transform">
            <div class="aspect-video bg-gradient-to-br from-blue-400 to-purple-500 rounded-lg mb-4 flex items-center justify-center text-white text-4xl">
              {{ article.icon }}
            </div>
            <div class="flex items-center gap-2 text-sm text-gray-500 mb-3">
              <span class="bg-blue-100 text-blue-600 px-3 py-1 rounded-full font-medium">
                {{ article.category }}
              </span>
              <span>{{ article.date }}</span>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3 group-hover:text-blue-600 transition-colors">
              {{ article.title }}
            </h3>
            <p class="text-gray-600 mb-4 line-clamp-3">
              {{ article.excerpt }}
            </p>
            <div class="flex items-center justify-between">
              <div class="flex items-center text-sm text-gray-500">
                <svg class="w-4 h-4 mr-1" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-12a1 1 0 10-2 0v4a1 1 0 00.293.707l2.828 2.829a1 1 0 101.415-1.415L11 9.586V6z" clip-rule="evenodd"/>
                </svg>
                {{ article.readTime }} 分鐘閱讀
              </div>
              <router-link :to="`/insights/${article.id}`"
                          class="text-blue-600 font-semibold hover:text-blue-700 flex items-center">
                閱讀全文
                <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                </svg>
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Newsletter -->
    <section class="py-20 bg-gradient-to-r from-blue-600 to-purple-600 text-white">
      <div class="container mx-auto px-4 text-center">
        <h2 class="text-4xl font-bold mb-4">訂閱電子報</h2>
        <p class="text-xl mb-8 opacity-90">定期接收最新投資研究與市場觀點</p>
        <div class="max-w-md mx-auto flex gap-3">
          <input 
            type="email" 
            placeholder="輸入您的 Email"
            class="flex-1 px-6 py-3 rounded-lg text-gray-900 focus:outline-none focus:ring-2 focus:ring-white"
          />
          <button class="bg-white text-blue-600 px-8 py-3 rounded-lg font-semibold hover:bg-gray-100 transition-colors">
            訂閱
          </button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const selectedCategory = ref('全部')

const categories = [
  '全部',
  '量化投資入門',
  'AI 與金融',
  '產品教學',
  '市場觀點',
  '策略分享'
]

const articles = [
  {
    id: 1,
    title: '量化投資入門：從零開始理解因子投資',
    excerpt: '因子投資是量化策略的核心概念之一。本文將帶您了解什麼是因子、如何選擇因子，以及如何構建因子組合策略...',
    category: '量化投資入門',
    date: '2024-11-10',
    readTime: 8,
    icon: '📚'
  },
  {
    id: 2,
    title: 'AI 如何改變投資決策：機器學習在選股中的應用',
    excerpt: '傳統的選股方法依賴人工分析，而機器學習能夠處理海量數據並發現隱藏的模式。本文探討如何運用 AI 提升選股效率...',
    category: 'AI 與金融',
    date: '2024-11-08',
    readTime: 10,
    icon: '🤖'
  },
  {
    id: 3,
    title: 'QuantGems 快速入門指南',
    excerpt: '5 分鐘學會使用 QuantGems 進行 AI 選股。從登入到完成第一次策略回測，詳細步驟說明...',
    category: '產品教學',
    date: '2024-11-05',
    readTime: 5,
    icon: '💎'
  },
  {
    id: 4,
    title: '2024 Q4 市場展望：科技股還能繼續漲嗎？',
    excerpt: '分析當前市場環境，結合量化指標探討科技股後市走勢。數據顯示...',
    category: '市場觀點',
    date: '2024-11-01',
    readTime: 12,
    icon: '📈'
  },
  {
    id: 5,
    title: '動量策略詳解：如何捕捉趨勢的力量',
    excerpt: '動量效應是市場中最穩健的異常現象之一。本文深入探討動量策略的原理、實現方法以及風險控管...',
    category: '策略分享',
    date: '2024-10-28',
    readTime: 15,
    icon: '🚀'
  },
  {
    id: 6,
    title: '回測陷阱：如何避免過度擬合',
    excerpt: '回測是驗證策略的重要工具，但過度擬合會導致實盤表現不佳。本文分享避免過度擬合的實用技巧...',
    category: '量化投資入門',
    date: '2024-10-25',
    readTime: 9,
    icon: '⚠️'
  }
]

const filteredArticles = computed(() => {
  if (selectedCategory.value === '全部') {
    return articles
  }
  return articles.filter(article => article.category === selectedCategory.value)
})
</script>

<style scoped>
.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
