<script setup lang="ts">
import { RouterView } from 'vue-router'
import NavigationBar from './components/NavigationBar.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <NavigationBar />
    <main class="flex-grow pt-20">
      <RouterView />
    </main>
    <FooterSection />
  </div>
</template>

<style scoped>
</style>
