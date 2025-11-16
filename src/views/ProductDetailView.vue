<template>
  <div class="product-detail-page">
    <section class="py-20 bg-gradient-to-br from-blue-50 to-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <div class="mb-6">
            <router-link to="/products" class="text-blue-600 hover:text-blue-700 flex items-center">
              <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
              </svg>
              返回產品列表
            </router-link>
          </div>
          <div class="text-center">
            <div class="text-7xl mb-6">💎</div>
            <h1 class="text-5xl font-bold text-gray-900 mb-4">產品詳細資訊</h1>
            <p class="text-xl text-gray-600">
              詳細的產品功能介紹與使用說明
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <div class="card mb-8">
            <h2 class="text-3xl font-bold text-gray-900 mb-4">功能特色</h2>
            <p class="text-gray-600 leading-relaxed">
              根據您選擇的產品 ID，這裡會顯示對應的詳細功能介紹、技術規格、使用案例等資訊。
            </p>
          </div>

          <div class="text-center">
            <router-link to="/contact" class="btn-primary text-lg">
              預約產品演示
            </router-link>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()
const productId = route.params.id
</script>
