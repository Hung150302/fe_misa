<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center"
    @click.self="closeModal"
  >
    <div class="bg-white rounded-xl shadow-2xl w-full max-w-sm mx-4 p-6 relative" @click.stop>
      <button @click="closeModal" class="absolute top-4 right-4 text-gray-400 hover:text-gray-700">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>

      <h3 class="text-xl font-semibold text-gray-800 mb-6 text-center">Chia sẻ link</h3>

      <div class="flex justify-around mb-8">
        <div class="text-center cursor-pointer">
          <a
            :href="'https://zalo.me/share?url=' + sharedLink"
            target="_blank"
            class="inline-block p-3 rounded-full text-white"
            style="background-color: #0066ff"
          >
            <span class="icon-zalo text-3xl"></span>
          </a>
          <p class="text-xs text-gray-600 mt-1">Zalo</p>
        </div>
        <div class="text-center cursor-pointer">
          <a
            :href="'https://www.facebook.com/sharer/sharer.php?u=' + sharedLink"
            target="_blank"
            class="inline-block p-3 rounded-full bg-blue-600 text-white"
          >
            <span class="icon-facebook text-3xl"></span>
          </a>
          <p class="text-xs text-gray-600 mt-1">Facebook</p>
        </div>
        <div class="text-center cursor-pointer">
          <a href="#" class="inline-block p-3 rounded-full bg-black text-white">
            <span class="icon-threads text-3xl"></span>
          </a>
          <p class="text-xs text-gray-600 mt-1">Threads</p>
        </div>
        <div class="text-center cursor-pointer">
          <a
            :href="'https://twitter.com/intent/tweet?url=' + sharedLink"
            target="_blank"
            class="inline-block p-3 rounded-full bg-black text-white"
          >
            <span class="icon-x text-3xl"></span>
          </a>
          <p class="text-xs text-gray-600 mt-1">X</p>
        </div>
        <div class="text-center cursor-pointer">
          <a
            :href="'mailto:?subject=Link chia sẻ&body=Đây là link chia sẻ của tôi: ' + sharedLink"
            class="inline-block p-3 rounded-full bg-gray-100 border border-gray-300 text-gray-600"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-8 w-8"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="1.5"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8m-2 4v7a2 2 0 01-2 2H5a2 2 0 01-2-2v-7"
              />
            </svg>
          </a>
          <p class="text-xs text-gray-600 mt-1">Email</p>
        </div>
      </div>

      <div
        class="w-full flex items-center relative border border-gray-300 bg-gray-100 rounded-lg p-3 text-sm mb-4"
      >
        <input
          type="text"
          :value="sharedLink"
          readonly
          class="w-3/5 bg-transparent truncate focus:outline-none"
        />
        <button
          @click="copyLink"
          class="absolute right-3 text-green-600 hover:text-green-700 focus:outline-none flex-shrink-0"
          title="Sao chép link"
        >
          Sao chép
        </button>
      </div>

      <div class="flex flex-col items-center">
        <QrcodeVue
          :value="sharedLink"
          :size="200"
          level="H"
          class="w-52 h-52 p-4 border border-gray-200 rounded-lg"
          alt="Mã QR Code"
        />
        <a href="#" class="text-sm text-green-600 mt-4 hover:text-green-700 flex items-center">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-4 w-4 mr-1"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"
            />
          </svg>
          Tải xuống
        </a>
      </div>
    </div>
  </div>
</template>

<script>
import QrcodeVue from 'qrcode.vue'

export default {
  components: {
    QrcodeVue,
  },
  props: {
    // Trạng thái hiển thị modal, nhận từ component cha
    isOpen: {
      type: Boolean,
      required: true,
    },
    // Link cần chia sẻ, nhận từ component cha
    sharedLink: {
      type: String,
      required: true,
    },
  },
  methods: {
    closeModal() {
      // Gửi event lên component cha để đóng modal
      this.$emit('close')
    },
    copyLink() {
      navigator.clipboard
        .writeText(this.sharedLink)
        .then(() => {
          alert('Đã sao chép link thành công!')
        })
        .catch(() => {
          alert('Không thể sao chép link')
        })
    },
  },
}
</script>

<style scoped>
/* Có thể giữ lại hoặc import style icon ở đây nếu cần */
</style>
