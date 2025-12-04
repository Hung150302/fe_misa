<!-- src/components/Layout/AppSidebar.vue -->
<template>
  <aside class="w-53 bg-white border-r rounded-lg shadow-sm border-gray-200 flex flex-col">
    <nav class="flex-1 px-4 py-4 space-y-1">
      <!-- Item thường -->
      <div
        class="flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 rounded-lg cursor-pointer transition"
      >
        <i class="fas fa-shopping-bag w-5"></i>
        <span class="text-sm font-medium">Hỗ trợ mua mới</span>
      </div>
      <div
        class="flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 rounded-lg cursor-pointer transition"
      >
        <i class="fas fa-headset w-5"></i>
        <span class="text-sm font-medium">Hỗ trợ chuyển đổi</span>
      </div>

      <div
        class="flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 rounded-lg cursor-pointer transition"
      >
        <i class="fas fa-search-dollar w-5"></i>
        <span class="text-sm font-medium">Tra cứu đơn hàng</span>
      </div>

      <div
        class="flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 rounded-lg cursor-pointer transition"
      >
        <i class="fas fa-gift w-5"></i>
        <span class="text-sm font-medium">Tra cứu ưu đãi</span>
      </div>

      <!-- Item đang active (Liên kết bán hàng) -->
      <div
        class="flex items-center gap-3 px-4 py-3 bg-[#E6F4EA] text-[#34B057] rounded-lg font-medium"
      >
        <i class="fas fa-link w-5 text-[#34B057]"></i>
        <span class="text-sm">Liên kết bán hàng</span>
      </div>

      <!-- Item cuối -->
      <div
        class="flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 rounded-lg cursor-pointer transition"
      >
        <i class="fas fa-file-alt w-5"></i>
        <span class="text-sm font-medium">Tạo dữ liệu demo</span>
      </div>
    </nav>
  </aside>
</template>

<script setup></script>

<style scoped>
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css');
</style>
