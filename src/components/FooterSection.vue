<template>
  <footer class="bg-gray-900 text-gray-300 pt-16 pb-8">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        <!-- Company Info -->
        <div class="space-y-4">
          <div class="flex items-center space-x-3">
            <div class="w-10 h-10 bg-gradient-to-br from-blue-600 to-cyan-500 rounded-lg flex items-center justify-center">
              <span class="text-white font-bold">BD</span>
            </div>
            <span class="text-xl font-bold text-white">Black Diamond</span>
          </div>
          <p class="text-sm leading-relaxed">
            黑鑽金融科技致力於結合 AI 與量化投資，為投資者提供精準、互動式的投資分析平台。
          </p>
          <div class="flex space-x-4">
            <a href="#" class="w-10 h-10 rounded-full bg-gray-800 hover:bg-blue-600 flex items-center justify-center transition-colors">
              <span class="text-sm">YT</span>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-gray-800 hover:bg-blue-600 flex items-center justify-center transition-colors">
              <span class="text-sm">LI</span>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-gray-800 hover:bg-blue-600 flex items-center justify-center transition-colors">
              <span class="text-sm">FB</span>
            </a>
          </div>
        </div>

        <!-- Products -->
        <div>
          <h3 class="text-white font-semibold text-lg mb-4">產品服務</h3>
          <ul class="space-y-2">
            <li><router-link to="/products" class="hover:text-blue-400 transition-colors">QuantGems</router-link></li>
            <li><router-link to="/products" class="hover:text-blue-400 transition-colors">Return Insight</router-link></li>
            <li><router-link to="/products" class="hover:text-blue-400 transition-colors">ProfitViz</router-link></li>
            <li><router-link to="/research" class="hover:text-blue-400 transition-colors">技術研究</router-link></li>
          </ul>
        </div>

        <!-- Company -->
        <div>
          <h3 class="text-white font-semibold text-lg mb-4">關於我們</h3>
          <ul class="space-y-2">
            <li><router-link to="/about" class="hover:text-blue-400 transition-colors">公司簡介</router-link></li>
            <li><router-link to="/careers" class="hover:text-blue-400 transition-colors">加入我們</router-link></li>
            <li><router-link to="/insights" class="hover:text-blue-400 transition-colors">投資者學院</router-link></li>
            <li><router-link to="/contact" class="hover:text-blue-400 transition-colors">聯絡我們</router-link></li>
          </ul>
        </div>

        <!-- Support -->
        <div>
          <h3 class="text-white font-semibold text-lg mb-4">客戶支援</h3>
          <ul class="space-y-2">
            <li><router-link to="/support" class="hover:text-blue-400 transition-colors">常見問題</router-link></li>
            <li><router-link to="/support" class="hover:text-blue-400 transition-colors">使用教學</router-link></li>
            <li><router-link to="/support" class="hover:text-blue-400 transition-colors">技術支援</router-link></li>
            <li><a href="#" class="hover:text-blue-400 transition-colors">API 文件</a></li>
          </ul>
        </div>
      </div>

      <!-- Legal -->
      <div class="border-t border-gray-800 pt-8">
        <div class="flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0">
          <div class="text-sm text-gray-400 text-center md:text-left">
            © 2024 Black Diamond FinTech. All rights reserved.
          </div>
          <div class="flex flex-wrap justify-center md:justify-end gap-4 text-sm">
            <a href="#" class="hover:text-blue-400 transition-colors">隱私權政策</a>
            <span class="text-gray-600">|</span>
            <a href="#" class="hover:text-blue-400 transition-colors">使用條款</a>
            <span class="text-gray-600">|</span>
            <a href="#" class="hover:text-blue-400 transition-colors">風險揭露</a>
            <span class="text-gray-600">|</span>
            <a href="#" class="hover:text-blue-400 transition-colors">免責聲明</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
</script>
