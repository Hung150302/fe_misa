<template>
  <div class="flex flex-col h-full p-3 bg-white overflow-hidden">
    <div class="flex flex-col flex-shrink-0">
      <h2 class="text-xl font-bold text-gray-800 flex items-center space-x-2">
        <span>Hiệu quả chia sẻ</span>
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
            d="M4 4v5h.582m15.356 2A8.001 8.001 0 0012 4.002a8.001 8.001 0 00-7.818 5.64M15 15v2h2.582m-15.356-2A8.001 8.001 0 0012 19.998a8.001 8.001 0 007.818-5.64"
          />
        </svg>
      </h2>

      <div class="flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="relative">
            <input
              type="text"
              placeholder="Tìm kiếm theo tiêu đề"
              class="border rounded-md pl-3 pr-10 py-1.5 text-sm w-60 border-gray-300"
              style="min-height: 34px"
            />
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-4 w-4 absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400"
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
        <div
          class="flex items-center gap-3 px-4 py-1.5 bg-[#E6F4EA] text-[#34B057] rounded-lg font-medium"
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
              d="M4 4v5h.582m15.356 2A8.001 8.001 0 0012 4.002a8.001 8.001 0 00-7.818 5.64M15 15v2h2.582m-15.356-2A8.001 8.001 0 0012 19.998a8.001 8.001 0 007.818-5.64"
            />
          </svg>
          <span class="text-sm">Đồng bộ dữ liệu từ CRM</span>
        </div>
      </div>
    </div>

    <div class="flex-1 flex flex-col min-h-0 mt-4">
      <div
        class="flex-1 overflow-auto border border-gray-200 rounded-t-lg border-b-0 overflow-x-auto bg-white"
      >
        <table class="w-full divide-y divide-gray-200 border-collapse">
          <thead class="bg-gray-50 sticky top-0 z-20 shadow-sm border-b border-gray-200">
            <tr>
              <th
                v-for="(col, index) in columns"
                :key="col.key"
                :style="{ width: col.width }"
                class="px-2 py-2 text-xs font-medium text-gray-500 uppercase tracking-wider border-r border-gray-200"
                :class="{
                  'text-center': col.align === 'center',
                  'text-left': col.align === 'left',
                  'px-4': index === 0 || index === 2,
                  'pl-4 pr-10': index === 1,
                }"
                style="white-space: nowrap"
              >
                <div
                  class="flex items-center space-x-1"
                  :class="col.align === 'center' ? 'justify-center' : ''"
                >
                  <span class="truncate">{{ col.title }}</span>
                  <svg
                    v-if="col.sortable"
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-3 w-3 text-gray-400"
                    viewBox="0 0 20 20"
                    fill="currentColor"
                  >
                    <path
                      d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z"
                    />
                  </svg>
                </div>
              </th>
            </tr>
          </thead>

          <!-- BODY BẢNG -->
          <tbody class="bg-white divide-y divide-gray-200">
            <tr v-for="item in data" :key="item.id" class="hover:bg-gray-50">
              <td
                v-for="(col, index) in columns"
                :key="col.key"
                class="px-2 py-2 whitespace-nowrap text-sm text-gray-800 border-r border-gray-200"
                :class="{
                  'text-center': col.align === 'center',
                  'text-left': col.align === 'left',
                  'px-4': index === 0 || index === 2,
                  'pl-4 pr-10': index === 1,
                }"
              >
                <!-- Link chia sẻ -->
                <template v-if="col.key === 'LinkChiaSe'">
                  <div class="flex items-center space-x-1">
                    <a
                      :href="item.LinkChiaSe"
                      target="_blank"
                      class="text-blue-600 hover:text-blue-800 text-xs truncate max-w-[150px]"
                    >
                      {{ item.LinkChiaSe }}
                    </a>
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-[#34B057] cursor-pointer"
                      viewBox="0 0 20 20"
                      fill="currentColor"
                    >
                      <path
                        d="M15 8a3 3 0 10-2.977-2.977l-4.787 2.416A3.001 3.001 0 1010.283 15h2.516a3 3 0 100-2H10.283l-4.787-2.416A3 3 0 1015 8z"
                      />
                    </svg>
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-[#34B057] cursor-pointer"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m-2 3h-4M7 13h4"
                      />
                    </svg>
                  </div>
                </template>

                <!-- Lượt xem -->
                <template v-else-if="col.key === 'LuotXem'">
                  <div class="flex items-center justify-center space-x-1 font-semibold">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-gray-500"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
                      />
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"
                      />
                    </svg>
                    <span>{{ item[col.key] }}</span>
                  </div>
                </template>

                <!-- Các cột có icon và click xem chi tiết -->
                <template
                  v-else-if="
                    [
                      'TiemNang',
                      'CoHoi',
                      'DH_TrucTiep',
                      'DH_TT_ChuaTT',
                      'DH_SauCS',
                      'DH_SCS_ChuaTT',
                    ].includes(col.key)
                  "
                >
                  <div
                    class="flex items-center justify-center space-x-1 text-gray-800 cursor-pointer"
                    @click="showDetail(item, col.key)"
                  >
                    <svg
                      v-if="col.key === 'TiemNang'"
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-blue-500"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"
                      />
                    </svg>
                    <svg
                      v-else-if="col.key === 'CoHoi'"
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-yellow-600"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8v8m0-8H9m3 0h3m-3 8h3m-3 0v4m-4 5h14a2 2 0 002-2V7a2 2 0 00-2-2H4a2 2 0 00-2 2v12a2 2 0 002 2z"
                      />
                    </svg>
                    <svg
                      v-else
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 text-gray-500"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"
                      />
                    </svg>
                    <span>{{ item[col.key] }}</span>
                  </div>
                </template>

                <!-- Các cột còn lại -->
                <template v-else>
                  {{ item[col.key] }}
                </template>
              </td>
            </tr>

            <!-- DÒNG TỔNG - sticky bottom -->
            <tr class="bg-gray-100 font-semibold border-t-2 border-gray-300 sticky bottom-0 z-10">
              <td class="px-4 py-3 text-sm text-gray-800 border-r border-gray-200 text-left">
                Tổng
              </td>
              <td :colspan="2" class="border-r border-gray-200"></td>
              <td
                v-for="(col, index) in totalColumns"
                :key="col.key"
                class="px-2 py-3 text-sm text-gray-800 border-r border-gray-200"
                :class="{
                  'text-center': col.align === 'center',
                  'px-4': index === totalColumns.length - 1,
                }"
              >
                <div
                  class="flex items-center"
                  :class="col.align === 'center' ? 'justify-center' : ''"
                >
                  <template v-if="col.key === 'LuotXem'">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-4 w-4 mr-1 text-gray-500"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                      stroke-width="2"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
                      />
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"
                      />
                    </svg>
                    <span>{{ total[col.key] }}</span>
                  </template>
                  <template v-else>
                    <span>{{ total[col.key] }}</span>
                  </template>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- FOOTER: Tổng số bản ghi + Phân trang -->
    <div
      class="flex justify-between items-center px-6 py-4 h-12 flex-shrink-0 border border-gray-200 rounded-b-lg bg-white"
    >
      <div class="flex items-center space-x-2">
        <div class="text-sm text-gray-600">
          Tổng số: <strong>{{ data.length }} link chia sẻ</strong>
        </div>
      </div>

      <div class="flex items-center space-x-2">
        <select
          class="border rounded-md px-2 py-1 text-sm appearance-none cursor-pointer border-gray-300 h-7 w-16 text-center"
        >
          <option>10</option>
          <option>20</option>
        </select>

        <div class="text-sm text-gray-600">Từ 1 đến {{ data.length }}</div>

        <button
          class="text-gray-500 border rounded-md p-1 hover:bg-gray-100 transition-colors w-7 h-7 flex items-center justify-center"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-4 w-4"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>

        <button
          class="text-gray-500 border rounded-md p-1 hover:bg-gray-100 transition-colors w-7 h-7 flex items-center justify-center"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-4 w-4"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const columns = ref([
  { title: 'Ngày tạo', key: 'NgayTao', width: '90px', align: 'left' },
  { title: 'Tiêu đề', key: 'TieuDe', width: '220px', align: 'left', sortable: true },
  { title: 'Link chia sẻ', key: 'LinkChiaSe', width: '180px', align: 'left' },
  { title: 'Lượt xem', key: 'LuotXem', width: '90px', align: 'center', sortable: true },
  { title: 'Tiềm năng', key: 'TiemNang', width: '90px', align: 'center' },
  { title: 'Cơ hội', key: 'CoHoi', width: '90px', align: 'center' },
  { title: 'ĐH trực tiếp', key: 'DH_TrucTiep', width: '90px', align: 'center' },
  { title: 'ĐH TT chưa thanh toán', key: 'DH_TT_ChuaTT', width: '100px', align: 'center' },
  { title: 'ĐH sau chăm sóc', key: 'DH_SauCS', width: '100px', align: 'center' },
  { title: 'ĐH SCS chưa thanh toán', key: 'DH_SCS_ChuaTT', width: '100px', align: 'center' },
  { title: 'Doanh số', key: 'DoanhSo', width: '100px', align: 'center' },
])

const data = ref([
  {
    id: 1,
    NgayTao: '29/08/2025',
    TieuDe: 'Quy định về hóa...',
    LinkChiaSe: 'https://amis.misa.vn/afs/B-117...',
    LuotXem: 2,
    TiemNang: 0,
    CoHoi: 0,
    DH_TrucTiep: 0,
    DH_TT_ChuaTT: 0,
    DH_SauCS: 0,
    DH_SCS_ChuaTT: 0,
    DoanhSo: 0,
  },
  {
    id: 2,
    NgayTao: '29/08/2025',
    TieuDe: 'Luật thuế giá trị g...',
    LinkChiaSe: 'https://amis.misa.vn/afs/B-117...',
    LuotXem: 1,
    TiemNang: 0,
    CoHoi: 0,
    DH_TrucTiep: 0,
    DH_TT_ChuaTT: 0,
    DH_SauCS: 0,
    DH_SCS_ChuaTT: 0,
    DoanhSo: 0,
  },
  {
    id: 3,
    NgayTao: '29/08/2025',
    TieuDe: 'Báo giá sản phẩ...',
    LinkChiaSe: 'https://share.misa.vn/afs/B-117...',
    LuotXem: 1,
    TiemNang: 0,
    CoHoi: 0,
    DH_TrucTiep: 0,
    DH_TT_ChuaTT: 0,
    DH_SauCS: 0,
    DH_SCS_ChuaTT: 0,
    DoanhSo: 0,
  },
  {
    id: 4,
    NgayTao: '13/03/2025',
    TieuDe: 'Giải pháp chữ ký...',
    LinkChiaSe: 'https://share.misa.vn/afs/B-117...',
    LuotXem: 4,
    TiemNang: 0,
    CoHoi: 0,
    DH_TrucTiep: 0,
    DH_TT_ChuaTT: 0,
    DH_SauCS: 0,
    DH_SCS_ChuaTT: 0,
    DoanhSo: 0,
  },
])

const total = computed(() => ({
  LuotXem: data.value.reduce((s, i) => s + i.LuotXem, 0),
  TiemNang: data.value.reduce((s, i) => s + i.TiemNang, 0),
  CoHoi: data.value.reduce((s, i) => s + i.CoHoi, 0),
  DH_TrucTiep: data.value.reduce((s, i) => s + i.DH_TrucTiep, 0),
  DH_TT_ChuaTT: data.value.reduce((s, i) => s + i.DH_TT_ChuaTT, 0),
  DH_SauCS: data.value.reduce((s, i) => s + i.DH_SauCS, 0),
  DH_SCS_ChuaTT: data.value.reduce((s, i) => s + i.DH_SCS_ChuaTT, 0),
  DoanhSo: data.value.reduce((s, i) => s + i.DoanhSo, 0),
}))

const totalColumns = computed(() => columns.value.slice(3))

const showDetail = (item, key) => {
  console.log(`Xem chi tiết ${key} của link ID: ${item.id}`)
}
</script>

<style scoped>
/* Nếu cần thêm style nhỏ */
tbody tr:hover {
  background-color: #f9fafb;
}
</style>
