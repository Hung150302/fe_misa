<template>
  <div class="affiliate-tabs flex flex-col gap-3 flex-1 min-h-0">
    <div
      class="flex justify-center bg-white border-b rounded-lg shadow-sm border-gray-200 h-12 items-end gap-9"
    >
      <div
        @click="setActive('1')"
        :class="[
          'cursor-pointer transition duration-150 ease-in-out text-sm font-medium',
          activeKey === '1'
            ? 'text-[#34B057] font-semibold border-b-2 border-[#34B057] inline-flex'
            : 'text-gray-600 hover:text-gray-800',
        ]"
      >
        <div class="flex items-center py-3 gap-3">
          <span class="icon-share"></span>
          <span>Chia sẻ</span>
        </div>
      </div>

      <div
        @click="setActive('2')"
        :class="[
          'cursor-pointer transition duration-150 ease-in-out text-sm font-medium',
          activeKey === '2'
            ? 'text-[#34B057] font-semibold border-b-2 border-[#34B057] inline-flex'
            : 'text-gray-600 hover:text-gray-800',
        ]"
      >
        <div class="flex items-center py-3 gap-3">
          <span class="icon-performance"></span>
          <span>Hiệu quả chia sẻ</span>
        </div>
      </div>
    </div>

    <div class="tab-content flex-1 min-h-0 flex flex-col">
      <div v-if="activeKey === '1'" class="flex-1 min-h-0 overflow-auto">
        <ShareScreen />
      </div>
      <div
        v-if="activeKey === '2'"
        class="bg-white rounded-lg shadow-sm flex-1 min-h-0 overflow-hidden"
      >
        <Test />
      </div>
    </div>
  </div>
</template>

<script setup>
import PerformanceScreen from '@/views/affiliate/PerformanceScreen.vue'
import ShareScreen from '@/views/affiliate/ShareScreen.vue'
import Test from '@/views/affiliate/Test.vue'
import { ref } from 'vue'

const activeKey = ref('2')

const setActive = (key) => {
  activeKey.value = key
}

const hasIconCss = false
</script>

<style scoped>
@import '@/assets/styles/icons.css';
.text-\[\#34B057\] .icon-share,
.text-\[\#34B057\] .icon-performance {
  background-color: #34b057;
}
</style>
