<template>
  <div class="careers-page">
    <!-- Hero -->
    <section class="bg-gradient-to-br from-orange-600 to-pink-600 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">加入我們</h1>
          <p class="text-xl md:text-2xl opacity-90">
            與頂尖團隊一起重塑金融科技的未來
          </p>
        </div>
      </div>
    </section>

    <!-- Culture -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="section-title">黑鑽文化與價值觀</h2>
            <p class="section-subtitle">我們相信的事</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="card text-center">
              <div class="text-6xl mb-4">🚀</div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">創新驅動</h3>
              <p class="text-gray-600">
                鼓勵嘗試新技術，不怕失敗，持續實驗與優化
              </p>
            </div>

            <div class="card text-center">
              <div class="text-6xl mb-4">📊</div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">數據導向</h3>
              <p class="text-gray-600">
                用數據說話，基於證據做決策，追求可量化的成果
              </p>
            </div>

            <div class="card text-center">
              <div class="text-6xl mb-4">🤝</div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">扁平協作</h3>
              <p class="text-gray-600">
                反對官僚，重視每個人的意見，快速決策與執行
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Open Positions -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="max-w-6xl mx-auto">
          <h2 class="section-title text-center mb-16">目前職缺</h2>

          <div class="space-y-6">
            <div v-for="job in jobs" :key="job.id" class="card hover:scale-[1.02] transition-transform cursor-pointer">
              <div class="flex flex-col md:flex-row md:items-center md:justify-between">
                <div class="flex-1 mb-4 md:mb-0">
                  <div class="flex items-center gap-3 mb-2">
                    <h3 class="text-2xl font-bold text-gray-900">{{ job.title }}</h3>
                    <span class="bg-blue-100 text-blue-600 px-3 py-1 rounded-full text-sm font-medium">
                      {{ job.type }}
                    </span>
                  </div>
                  <div class="flex flex-wrap gap-4 text-gray-600 text-sm">
                    <span class="flex items-center">
                      <svg class="w-4 h-4 mr-1" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd"/>
                      </svg>
                      {{ job.location }}
                    </span>
                    <span class="flex items-center">
                      <svg class="w-4 h-4 mr-1" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M6 6V5a3 3 0 013-3h2a3 3 0 013 3v1h2a2 2 0 012 2v3.57A22.952 22.952 0 0110 13a22.95 22.95 0 01-8-1.43V8a2 2 0 012-2h2zm2-1a1 1 0 011-1h2a1 1 0 011 1v1H8V5zm1 5a1 1 0 011-1h.01a1 1 0 110 2H10a1 1 0 01-1-1z" clip-rule="evenodd"/>
                        <path d="M2 13.692V16a2 2 0 002 2h12a2 2 0 002-2v-2.308A24.974 24.974 0 0110 15c-2.796 0-5.487-.46-8-1.308z"/>
                      </svg>
                      {{ job.department }}
                    </span>
                  </div>
                  <p class="text-gray-600 mt-3">{{ job.description }}</p>
                </div>
                <div class="mt-4 md:mt-0">
                  <button class="btn-primary whitespace-nowrap">
                    查看詳情
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Application -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="section-title text-center mb-8">應徵方式</h2>
          <p class="text-center text-gray-600 mb-12 text-lg">
            將您的履歷與作品集寄至我們的招募信箱
          </p>

          <div class="card bg-gradient-to-br from-blue-50 to-purple-50 text-center">
            <div class="text-5xl mb-4">📧</div>
            <h3 class="text-2xl font-bold text-gray-900 mb-3">hr@blackdiamond.com</h3>
            <p class="text-gray-600 mb-6">
              請在主旨註明應徵職位，並附上履歷、作品集（如適用）及簡短的自我介紹
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
              <a href="mailto:hr@blackdiamond.com" class="btn-primary">
                發送應徵信
              </a>
              <router-link to="/contact" class="btn-secondary">
                了解更多
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Benefits -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-4">
        <div class="max-w-6xl mx-auto">
          <h2 class="section-title text-center mb-16">福利待遇</h2>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="card text-center">
              <div class="text-4xl mb-3">💰</div>
              <h3 class="font-bold text-gray-900 mb-2">具競爭力薪資</h3>
              <p class="text-sm text-gray-600">依能力與經驗提供市場水準薪資</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">📈</div>
              <h3 class="font-bold text-gray-900 mb-2">股票選擇權</h3>
              <p class="text-sm text-gray-600">共享公司成長的果實</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">🏖️</div>
              <h3 class="font-bold text-gray-900 mb-2">彈性工時</h3>
              <p class="text-sm text-gray-600">自主管理時間，遠端工作</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">📚</div>
              <h3 class="font-bold text-gray-900 mb-2">學習成長</h3>
              <p class="text-sm text-gray-600">補助課程、書籍與研討會</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">🏥</div>
              <h3 class="font-bold text-gray-900 mb-2">健康保險</h3>
              <p class="text-sm text-gray-600">完整的醫療保險與團保</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">☕</div>
              <h3 class="font-bold text-gray-900 mb-2">舒適環境</h3>
              <p class="text-sm text-gray-600">零食、咖啡無限供應</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">🎮</div>
              <h3 class="font-bold text-gray-900 mb-2">團隊活動</h3>
              <p class="text-sm text-gray-600">定期聚餐、團建活動</p>
            </div>

            <div class="card text-center">
              <div class="text-4xl mb-3">💻</div>
              <h3 class="font-bold text-gray-900 mb-2">頂級設備</h3>
              <p class="text-sm text-gray-600">Mac / PC 自選，雙螢幕配置</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const jobs = [
  {
    id: 1,
    title: '資深全端工程師',
    type: '全職',
    location: '台北 / 遠端',
    department: '工程部',
    description: '負責開發與維護量化投資平台，包含前後端功能開發、API 設計與系統優化。'
  },
  {
    id: 2,
    title: '量化研究員',
    type: '全職',
    location: '台北',
    department: '研究部',
    description: '開發與優化量化策略，進行回測驗證，研究新的投資因子與模型。'
  },
  {
    id: 3,
    title: '機器學習工程師',
    type: '全職',
    location: '台北 / 遠端',
    department: '研究部',
    description: '運用機器學習技術優化選股模型，開發預測模型與風險控管系統。'
  },
  {
    id: 4,
    title: '產品經理',
    type: '全職',
    location: '台北',
    department: '產品部',
    description: '規劃產品功能與發展方向，協調團隊資源，確保產品符合用戶需求。'
  },
  {
    id: 5,
    title: '數據工程師',
    type: '全職',
    location: '台北 / 遠端',
    department: '工程部',
    description: '建立與維護資料管道，確保資料品質，優化資料處理效能。'
  }
]
</script>
