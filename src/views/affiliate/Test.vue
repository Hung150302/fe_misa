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

    <MsTable />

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
import MsTable from '@/components/MsTable.vue'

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
