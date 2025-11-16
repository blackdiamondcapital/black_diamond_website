<template>
  <div class="products-page">
    <!-- Hero -->
    <section class="bg-gradient-to-br from-blue-600 to-cyan-500 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">產品與方案</h1>
          <p class="text-xl md:text-2xl opacity-90">
            全方位量化投資解決方案，滿足不同層級投資需求
          </p>
        </div>
      </div>
    </section>

    <!-- Products Grid -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-7xl mx-auto">
          <div v-for="product in products" :key="product.id"
               class="card group">
            <div class="text-6xl mb-6">{{ product.icon }}</div>
            <h2 class="text-3xl font-bold text-gray-900 mb-3">{{ product.name }}</h2>
            <p class="text-lg text-gray-600 mb-6">{{ product.description }}</p>
            
            <div class="mb-6">
              <h3 class="font-semibold text-gray-900 mb-3">核心功能</h3>
              <ul class="space-y-2">
                <li v-for="feature in product.features" :key="feature"
                    class="flex items-start text-gray-600">
                  <svg class="w-5 h-5 text-green-500 mr-2 mt-0.5 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                  </svg>
                  <span>{{ feature }}</span>
                </li>
              </ul>
            </div>

            <div class="mb-6">
              <h3 class="font-semibold text-gray-900 mb-2">適合對象</h3>
              <p class="text-sm text-gray-600">{{ product.target }}</p>
            </div>

            <div class="flex gap-3">
              <router-link :to="`/products/${product.id}`" 
                          class="btn-primary flex-1 text-center">
                了解詳情
              </router-link>
              <router-link to="/contact" 
                          class="btn-secondary flex-1 text-center">
                預約 Demo
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Pricing -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="section-title">方案與合作模式</h2>
          <p class="section-subtitle">靈活的訂閱與合作方案，滿足不同規模需求</p>
        </div>

        <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <div class="card">
            <h3 class="text-2xl font-bold text-gray-900 mb-4">SaaS 訂閱</h3>
            <p class="text-gray-600 mb-6">靈活的月付或年付方案，隨時取消</p>
            <ul class="space-y-3 text-gray-600 mb-8">
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                雲端部署，即開即用
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                持續更新功能
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                技術支援
              </li>
            </ul>
            <router-link to="/contact" class="btn-secondary w-full block text-center">
              聯絡洽詢
            </router-link>
          </div>

          <div class="card border-2 border-blue-500 relative">
            <div class="absolute top-0 right-0 bg-blue-500 text-white px-4 py-1 rounded-bl-lg rounded-tr-lg text-sm font-semibold">
              推薦
            </div>
            <h3 class="text-2xl font-bold text-gray-900 mb-4">企業合作</h3>
            <p class="text-gray-600 mb-6">針對券商、投信、財富管理的專業方案</p>
            <ul class="space-y-3 text-gray-600 mb-8">
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                白標解決方案
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                API 整合服務
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                專屬技術團隊
              </li>
            </ul>
            <router-link to="/contact" class="btn-primary w-full block text-center">
              洽談合作
            </router-link>
          </div>

          <div class="card">
            <h3 class="text-2xl font-bold text-gray-900 mb-4">客製開發</h3>
            <p class="text-gray-600 mb-6">量身打造專屬的量化投資系統</p>
            <ul class="space-y-3 text-gray-600 mb-8">
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                完全客製化功能
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                私有雲部署
              </li>
              <li class="flex items-center">
                <svg class="w-5 h-5 text-blue-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
                長期技術支援
              </li>
            </ul>
            <router-link to="/contact" class="btn-secondary w-full block text-center">
              需求諮詢
            </router-link>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const products = [
  {
    id: 'quantgems',
    name: 'QuantGems',
    icon: '💎',
    description: 'AI 選股引擎',
    features: [
      '多因子選股模型',
      '即時市場掃描',
      '機器學習優化',
      '歷史績效驗證',
      '自定義策略組合'
    ],
    target: '專業投資人、自營商、基金經理人'
  },
  {
    id: 'return-insight',
    name: 'Return Insight',
    icon: '📊',
    description: '回測與績效分析',
    features: [
      '高精度歷史回測',
      '風險指標分析',
      '績效歸因報告',
      '情境模擬測試',
      '投資組合優化'
    ],
    target: '量化團隊、投資研究部門、資產管理公司'
  },
  {
    id: 'profitviz',
    name: 'Black Diamond ProfitViz',
    icon: '📈',
    description: '互動視覺化儀表板',
    features: [
      '實時數據視覺化',
      '可自訂儀表板',
      '多維度數據分析',
      '移動端支援',
      '報表自動生成'
    ],
    target: '投資顧問、財富管理、個人投資者'
  }
]
</script>
