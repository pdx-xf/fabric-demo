<script setup lang="ts">
import SvgUploader from './components/SvgUploader.vue'
</script>

<template>
  <div id="app">
    <main class="app-main">
      <SvgUploader />
    </main>
  </div>
</template>

<style scoped>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background-color: #f8f9fa;
}

@media (max-width: 768px) {
  .app-main {
    padding: 24px 16px;
  }
}
</style>
