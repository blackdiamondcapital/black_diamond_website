<script setup lang="ts">
import { ref } from 'vue'

const products = [
  {
    id: 'quantgems',
    name: 'QuantGems',
    title: 'AI 選股引擎',
    description: '運用機器學習挖掘市場alpha，智能篩選投資標的，發現潛在獲利機會。',
    icon: '💎',
    features: ['AI 驅動選股', '多因子分析', '實時市場洞察']
  },
  {
    id: 'return-insight',
    name: 'Return Insight',
    title: '回測與績效分析',
    description: '全方位回測引擎，精準評估策略表現，優化投資組合配置。',
    icon: '📊',
    features: ['歷史回測', '風險評估', '績效歸因']
  },
  {
    id: 'profitviz',
    name: 'Black Diamond ProfitViz',
    title: '互動視覺化儀表板',
    description: '直觀呈現投資數據，互動式圖表讓複雜分析變得簡單有趣。',
    icon: '📈',
    features: ['實時視覺化', '自定義儀表板', '數據互動']
  }
]

const coreValues = [
  {
    title: 'AI 驅動的量化模型',
    description: '結合最新機器學習技術，構建精準的投資預測模型',
    icon: '🤖'
  },
  {
    title: '全球股票回測與選股',
    description: '覆蓋全球主要市場，提供完整的歷史數據回測',
    icon: '🌍'
  },
  {
    title: '互動式可視化介面',
    description: '創新的使用者體驗，讓投資分析既專業又有趣',
    icon: '✨'
  }
]

const scrollToProducts = () => {
  const element = document.getElementById('products-section')
  element?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="home-page">
    <!-- Hero Section -->
    <section class="relative bg-gradient-to-br from-blue-50 via-white to-cyan-50 py-20 md:py-32 overflow-hidden">
      <div class="absolute inset-0 bg-grid-pattern opacity-5"></div>
      <div class="container mx-auto px-4 relative z-10">
        <div class="max-w-5xl mx-auto text-center">
          <div class="inline-block mb-6 px-6 py-2 bg-blue-100 rounded-full text-blue-600 font-semibold text-sm">
            智能投資，精準決策
          </div>
          <h1 class="text-5xl md:text-7xl font-bold text-gray-900 mb-6 leading-tight">
            用 <span class="bg-gradient-to-r from-blue-600 to-cyan-500 bg-clip-text text-transparent">AI 精準</span>
            <br>重塑你的投資世界
          </h1>
          <p class="text-xl md:text-2xl text-gray-600 mb-10 max-w-3xl mx-auto leading-relaxed">
            黑鑽金融科技結合量化投資與人工智慧，打造互動式投資分析平台，讓投資決策更精準、更有趣
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <button @click="scrollToProducts" class="btn-primary text-lg">
              立即體驗模擬回測
            </button>
            <router-link to="/contact" class="btn-secondary text-lg">
              預約產品介紹
            </router-link>
          </div>
          
          <!-- Stats -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 mt-16">
            <div class="text-center">
              <div class="text-4xl font-bold text-blue-600">10+</div>
              <div class="text-gray-600 mt-2">年歷史數據</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-blue-600">1000+</div>
              <div class="text-gray-600 mt-2">全球股票</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-blue-600">50+</div>
              <div class="text-gray-600 mt-2">量化因子</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-blue-600">24/7</div>
              <div class="text-gray-600 mt-2">即時更新</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Values -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="section-title">三大核心優勢</h2>
          <p class="section-subtitle">結合科技與金融專業，提供全方位投資解決方案</p>
        </div>
        <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <div v-for="value in coreValues" :key="value.title" 
               class="card text-center hover:scale-105 transition-transform duration-300">
            <div class="text-6xl mb-6">{{ value.icon }}</div>
            <h3 class="text-2xl font-bold text-gray-900 mb-4">{{ value.title }}</h3>
            <p class="text-gray-600 leading-relaxed">{{ value.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Products Section -->
    <section id="products-section" class="py-20 bg-gradient-to-br from-gray-50 to-blue-50">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="section-title">核心產品</h2>
          <p class="section-subtitle">為不同需求量身打造的專業投資工具</p>
        </div>
        <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <div v-for="product in products" :key="product.id" 
               class="card group cursor-pointer">
            <div class="text-5xl mb-4">{{ product.icon }}</div>
            <div class="text-sm text-blue-600 font-semibold mb-2">{{ product.name }}</div>
            <h3 class="text-2xl font-bold text-gray-900 mb-3">{{ product.title }}</h3>
            <p class="text-gray-600 mb-6">{{ product.description }}</p>
            <ul class="space-y-2 mb-6">
              <li v-for="feature in product.features" :key="feature" 
                  class="flex items-center text-sm text-gray-600">
                <svg class="w-5 h-5 text-green-500 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                {{ feature }}
              </li>
            </ul>
            <router-link :to="`/products/${product.id}`" 
                        class="inline-flex items-center text-blue-600 font-semibold group-hover:text-blue-700">
              了解更多
              <svg class="w-4 h-4 ml-2 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
              </svg>
            </router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- Technology Section -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <div class="text-center mb-12">
            <h2 class="section-title">技術實力</h2>
            <p class="section-subtitle">頂尖技術驅動，確保分析精準可靠</p>
          </div>
          <div class="grid md:grid-cols-2 gap-6">
            <div class="flex items-start space-x-4 p-6 bg-gray-50 rounded-xl">
              <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">🧠</span>
              </div>
              <div>
                <h3 class="font-bold text-lg text-gray-900 mb-2">機器學習模型</h3>
                <p class="text-gray-600 text-sm">運用深度學習與時間序列分析，預測市場趨勢</p>
              </div>
            </div>
            <div class="flex items-start space-x-4 p-6 bg-gray-50 rounded-xl">
              <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">🛡️</span>
              </div>
              <div>
                <h3 class="font-bold text-lg text-gray-900 mb-2">風險控管</h3>
                <p class="text-gray-600 text-sm">完整的風險指標監控，保護投資組合</p>
              </div>
            </div>
            <div class="flex items-start space-x-4 p-6 bg-gray-50 rounded-xl">
              <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">⚡</span>
              </div>
              <div>
                <h3 class="font-bold text-lg text-gray-900 mb-2">高效能運算</h3>
                <p class="text-gray-600 text-sm">雲端架構支援，快速處理大量數據</p>
              </div>
            </div>
            <div class="flex items-start space-x-4 p-6 bg-gray-50 rounded-xl">
              <div class="w-12 h-12 bg-orange-100 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">📡</span>
              </div>
              <div>
                <h3 class="font-bold text-lg text-gray-900 mb-2">即時數據</h3>
                <p class="text-gray-600 text-sm">與主要數據源連接，確保資訊即時更新</p>
              </div>
            </div>
          </div>
          <div class="text-center mt-10">
            <router-link to="/research" class="btn-secondary">
              深入了解技術架構
            </router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-20 bg-gradient-to-r from-blue-600 to-cyan-500 text-white">
      <div class="container mx-auto px-4 text-center">
        <h2 class="text-4xl md:text-5xl font-bold mb-6">準備開始您的智能投資之旅？</h2>
        <p class="text-xl mb-10 opacity-90 max-w-2xl mx-auto">
          立即體驗黑鑽平台，感受 AI 量化投資的魅力
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <router-link to="/contact" class="bg-white text-blue-600 px-8 py-4 rounded-lg font-semibold hover:bg-gray-100 transition-colors text-lg">
            預約產品演示
          </router-link>
          <router-link to="/insights" class="border-2 border-white text-white px-8 py-4 rounded-lg font-semibold hover:bg-white/10 transition-colors text-lg">
            探索投資者學院
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.bg-grid-pattern {
  background-image: 
    linear-gradient(to right, #e5e7eb 1px, transparent 1px),
    linear-gradient(to bottom, #e5e7eb 1px, transparent 1px);
  background-size: 40px 40px;
}
</style>
