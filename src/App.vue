<script setup>
import TheHeader from './layouts/TheHeader.vue'
import TheSidebar from './layouts/TheSidebar.vue'
import Affiliate from './views/Affiliate.vue'
import { RouterView } from 'vue-router'
</script>

<template>
  <div class="container h-screen flex flex-col bg-[#f2f2f2]">
    <the-header></the-header>

    <div class="main flex flex-row flex-1 p-3 gap-3 min-h-0">
      <the-sidebar></the-sidebar>

      <Affiliate />
    </div>
  </div>
</template>

<style scoped>
/* Không cần thiết lập style nếu đã dùng Tailwind, nhưng có thể thêm nếu cần cố định chiều rộng sidebar */
/* .the-sidebar {
    width: 200px; 
    flex-shrink: 0;
} */
</style>
