<template>
  <div class="max-w-7xl mx-auto flex flex-col flex-1 justify-center min-h-0 overflow-y-auto gap-2">
    <div class="bg-white p-3 border border-gray-200 rounded-lg relative">
      <!-- Tạo link thành công -->
      <div
        v-if="showSuccessScreen"
        class="absolute inset-0 bg-white z-10 p-6 flex items-center justify-center rounded-lg"
      >
        <div class="max-w-7xl w-full bg-white flex justify-center items-center">
          <div
            class="flex flex-col md:flex-row items-center justify-center w-full space-y-6 md:space-y-0 md:space-x-12"
          >
            <div class="w-full lg:w-3/5 flex flex-col items-center text-center">
              <div class="mb-4">
                <svg
                  class="w-16 h-16 text-green-500"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                  />
                </svg>
              </div>

              <h3 class="text-2xl font-bold text-gray-800 mb-2">Tạo link chia sẻ thành công</h3>

              <p
                class="text-sm text-gray-600 mb-8 leading-relaxed text-center px-0 w-full lg:w-[600px] mx-auto"
              >
                Vui lòng sao chép link dưới đây để gửi đến khách hàng và được ghi nhận doanh số khi
                phát sinh đơn hàng với sản phẩm bạn phụ trách bán.
              </p>

              <div class="w-full lg:w-[570px] mx-auto px-4 lg:px-0">
                <div
                  class="w-full h-[34px] flex items-center relative border border-gray-300 bg-gray-100 rounded-lg p-3 text-sm mb-4"
                >
                  <input
                    type="text"
                    :value="createdLink"
                    readonly
                    class="w-3/5 bg-transparent truncate focus:outline-none"
                  />
                  <button
                    @click="copyLink(createdLink)"
                    class="absolute right-3 text-green-600 hover:text-green-700 focus:outline-none flex-shrink-0"
                    title="Sao chép link"
                  >
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-5 w-5"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2V9a2 2 0 00-2-2h-8a2 2 0 00-2 2v9a2 2 0 002 2z"
                      />
                    </svg>
                  </button>
                </div>
              </div>

              <button
                @click="openShareMenu({ url: createdLink })"
                class="w-full md:w-auto px-6 py-2 bg-green-500 text-white font-semibold rounded-lg hover:bg-green-600 transition-colors shadow-md"
              >
                Chia sẻ
              </button>
              <button
                @click="createNewLink"
                class="mt-2 text-sm text-green-600 hover:text-green-700 transition-colors"
              >
                Tạo link chia sẻ mới
              </button>
            </div>

            <div
              class="w-full lg:w-2/5 flex-shrink-0 flex flex-col items-center justify-center space-y-2"
            >
              <QrcodeVue
                :value="createdLink"
                :size="192"
                level="H"
                class="w-48 h-48"
                alt="Mã QR Code"
              />
              <a
                href="#"
                class="text-sm text-green-600 mt-2 hover:text-green-700 flex items-center"
              >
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
      </div>
      <!-- Tạo link chia sẻ -->
      <div class="flex flex-col lg:flex-row justify-between space-y-6 lg:space-y-0 lg:space-x-8">
        <div class="w-full lg:w-3/5 bg-white">
          <h2 class="text-xl font-semibold text-gray-800 mb-1">Tạo link chia sẻ</h2>
          <p class="text-sm text-gray-500">
            Link chia sẻ được tự động gán mã nhân viên để ghi nhận doanh số khi có đơn hàng.
          </p>

          <div class="space-y-4">
            <div class="space-y-1">
              <label for="link_type" class="text-sm font-medium text-gray-700"
                >Link bài viết/trang <span class="text-red-500">*</span></label
              >
              <input
                type="text"
                id="link_type"
                v-model="form.originalUrl"
                placeholder="Vui lòng dán link bài viết/landing page... mà bạn muốn chia sẻ tại đây"
                class="w-full h-[34px] border border-gray-300 rounded-md shadow-sm p-2 text-sm focus:ring-blue-500 focus:border-blue-500"
              />
            </div>

            <div class="space-y-1">
              <label for="title" class="text-sm font-medium text-gray-700"
                >Tiêu đề bài viết <span class="text-red-500">*</span></label
              >
              <input
                type="text"
                id="title"
                v-model="form.title"
                placeholder="Tiêu đề"
                class="w-full h-[34px] border border-gray-300 rounded-md shadow-sm p-2 text-sm focus:ring-blue-500 focus:border-blue-500"
              />
            </div>

            <div class="space-y-1">
              <label for="employee_id" class="text-sm font-medium text-gray-700"
                >Mã nhân viên (Được tự động gán vào link chia sẻ để ghi nhận doanh số)</label
              >
              <input
                type="text"
                id="employee_id"
                value="9-1170"
                disabled
                class="w-full h-[34px] border border-gray-300 bg-gray-50 rounded-md shadow-sm p-2 text-sm text-gray-600"
              />
            </div>

            <div class="pb-1">
              <div class="flex justify-center">
                <button
                  @click="createShareLink"
                  class="w-full md:w-auto px-6 py-2 bg-green-500 text-white font-semibold rounded-lg hover:bg-green-600 transition-colors shadow-md"
                >
                  Tạo link chia sẻ
                </button>
              </div>
            </div>
          </div>
        </div>

        <div
          class="hidden lg:flex w-full lg:w-2/5 flex-shrink-0 justify-center items-center relative"
        >
          <img
            src="@/assets/images/pngcommunity.png"
            alt="Hình ảnh minh họa cho việc tạo link chia sẻ"
            class="w-full h-auto max-h-80 object-contain"
          />
        </div>
      </div>
    </div>

    <!-- Danh sách link đã tạo -->
    <div class="bg-white p-3 border border-gray-200 rounded-lg flex flex-col flex-1 min-h-0">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Chọn nhanh link chia sẻ</h2>

      <div class="flex border border-gray-200 rounded-lg mb-4 h-[34px] w-fit">
        <button
          class="px-4 py-1 rounded-lg bg-[#E6F4EA] text-[#34B057] font-semibold transition-colors text-sm"
        >
          Link đã tạo
        </button>
        <button class="px-4 py-1 border-transparent text-gray-600">Landing page</button>
        <button class="px-4 py-1 border-transparent text-gray-600">Bài viết mới nhất</button>
        <button class="px-4 py-1 border-transparent text-gray-600">
          Bài viết được đọc nhiều nhất
        </button>
      </div>

      <div class="flex flex-col md:flex-row items-center space-y-3 md:space-y-0 md:space-x-4 mb-4">
        <div class="flex items-center justify-between space-x-3">
          <div class="relative flex-1">
            <input
              type="text"
              placeholder="Tìm kiếm theo nội dung bài chia sẻ"
              class="w-80 h-[34px] border border-gray-300 rounded-md shadow-sm pl-10 pr-3 py-2 text-sm focus:ring-blue-500 focus:border-blue-500"
            />
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-4 w-4 absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="2"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              />
            </svg>
          </div>
        </div>

        <div class="relative">
          <input
            type="text"
            value="1/1/2025 - 31/12/2025"
            readonly
            class="border rounded-md pl-4 pr-8 py-1.5 text-sm cursor-pointer w-[206px] border-gray-300 focus:ring-green-500 focus:border-green-500 bg-white"
            style="min-height: 34px"
          />
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-3 w-3 absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 cursor-pointer"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </div>
      </div>

      <div class="space-y-0 flex-1 min-h-0 border border-gray-200 rounded-lg">
        <div
          v-for="link in links"
          :key="link.id"
          class="flex items-center justify-between py-3 border-b border-gray-200 px-4 last:border-b-0"
        >
          <!-- Phần hình ảnh + nội dung -->
          <div class="flex space-x-4 flex-1 items-center min-w-0">
            <img
              :src="
                link.image ||
                'https://www.meinvoice.vn/wp-content/uploads/2024/11/thanh-toan-bang-tien-mat.png'
              "
              class="flex-shrink-0 w-32 h-[70px] rounded-lg object-cover border border-gray-200"
            />
            <div class="flex-1 min-w-0">
              <p class="text-sm font-semibold text-gray-800 break-words mb-0.5">{{ link.title }}</p>
              <p class="text-xs text-blue-600 hover:underline mb-1 truncate">{{ link.url }}</p>
              <p class="text-xs text-gray-500 break-words">{{ link.description }}</p>
            </div>
          </div>

          <!-- Phần 2 nút bên phải -->
          <div class="flex items-center space-x-3 ml-4">
            <!-- Nút Sao chép -->
            <button
              @click.stop="copyLink(link.url)"
              class="flex items-center space-x-1.5 h-9 px-4 py-2 bg-green-600 text-white text-sm font-medium rounded-lg hover:bg-green-700 transition-colors shadow-sm"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-4 w-4"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2V9a2 2 0 00-2-2h-8a2 2 0 00-2 2v9a2 2 0 002 2z"
                />
              </svg>
              <span>Sao chép</span>
            </button>

            <!-- Nút chia sẻ -->
            <button
              @click.stop="openShareMenu(link)"
              class="flex items-center justify-center w-9 h-9 bg-[#E6F4EA] rounded-lg hover:bg-gray-50 transition-colors"
            >
              <span class="icon-share"></span>
            </button>
            <!-- Nút xóa -->
            <button
              @click.stop="openShareMenu(link)"
              class="flex items-center justify-center w-9 h-9 bg-white border-[2px] border-gray-150 text-gray-600 rounded-lg hover:bg-gray-50 transition-colors"
            >
              <span class="icon-delete"></span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- PopupShare -->
    <PopupShare
      :is-open="showShareModal"
      :shared-link="selectedLink.url"
      @close="closeShareModal"
    />
  </div>
</template>

<script>
// 1. IMPORT COMPONENT QRCODEVUE
import QrcodeVue from 'qrcode.vue'
import PopupShare from '@/views/affiliate/PopupShare.vue'
export default {
  // 2. ĐĂNG KÝ COMPONENT
  components: {
    QrcodeVue,
    PopupShare,
  },
  data() {
    return {
      showSuccessScreen: false,
      createdLink: '',
      showShareModal: false,
      selectedLink: { url: '' },
      form: {
        originalUrl: '',
        title: '',
      },
      links: [
        {
          id: 1,
          title: 'Quy định về hóa đơn từ 5 triệu trở lên phải thanh toán không dùng tiền mặt',
          url: 'https://amis.misa.vn/a/B-1170/25314/51249/quy-dinh-thanh-toan-khong-dung-tien-mat/',
          description: 'Căn cứ theo Luật thuế GTGT 2024 và Nghị định 181/2025/NĐ-CP...',
          image: 'https://www.meinvoice.vn/wp-content/uploads/2024/11/thanh-toan-bang-tien-mat.png',
        },
        {
          id: 2,
          title: 'Giải pháp chữ ký số là gì? Tính pháp lý và ứng dụng',
          url: 'https://share.misa.vn/a/B-1170/17198/1846/chu-ky-so-va-xa-la/',
          description: 'Tổng quan về chữ ký số và ứng dụng thực tế.',
        },
      ],
    }
  },
  methods: {
    createShareLink() {
      // Kiểm tra bắt buộc nhập
      if (!this.form.originalUrl.trim() || !this.form.title.trim()) {
        alert('Vui lòng nhập đầy đủ Link và Tiêu đề!')
        return
      }

      // Tạo link rút gọn (giả lập – thực tế sẽ gọi API)
      const newId = this.links.length + 1
      const shortCode = Math.random().toString(36).substring(2, 8).toUpperCase()
      this.createdLink = `https://share.misa.vn/a/B-1170/${newId}/${shortCode}/${this.slugify(this.form.title)}`

      // Thêm vào danh sách links
      this.links.unshift({
        id: newId,
        title: this.form.title,
        url: this.createdLink,
        description: 'Link vừa tạo lúc ' + new Date().toLocaleString('vi-VN'),
        image: 'https://www.meinvoice.vn/wp-content/uploads/2024/11/thanh-toan-bang-tien-mat.png',
      })

      // Hiển thị màn hình thành công
      this.showSuccessScreen = true

      // Reset form
      this.form = { originalUrl: '', title: '' }
    },

    createNewLink() {
      this.showSuccessScreen = false
    },

    openShareMenu(link) {
      this.selectedLink = link
      this.showShareModal = true
    },

    closeShareModal() {
      this.showShareModal = false
    },
    // Hàm hỗ trợ tạo slug (tùy chọn)
    slugify(text) {
      return text
        .toLowerCase()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/đ/g, 'd')
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/(^-|-$)+/g, '')
    },

    copyLink(url) {
      navigator.clipboard
        .writeText(url)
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
@import '@/assets/styles/icons.css';
</style>
