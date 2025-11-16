<template>
  <div class="article-detail-page">
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <router-link to="/insights" class="text-blue-600 hover:text-blue-700 flex items-center mb-8">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
            </svg>
            返回文章列表
          </router-link>

          <article>
            <div class="text-7xl text-center mb-6">📚</div>
            <h1 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6 text-center">
              文章詳細內容
            </h1>
            <div class="flex justify-center items-center gap-4 text-gray-600 mb-12">
              <span class="bg-blue-100 text-blue-600 px-4 py-1 rounded-full font-medium">
                量化投資
              </span>
              <span>2024-11-10</span>
              <span>8 分鐘閱讀</span>
            </div>

            <div class="prose prose-lg max-w-none">
              <p class="lead text-xl text-gray-700 mb-8">
                這裡顯示文章的詳細內容。您可以根據文章 ID 動態載入對應的內容。
              </p>
              
              <p>
                文章內容段落...
              </p>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()
const articleId = route.params.id
</script>
