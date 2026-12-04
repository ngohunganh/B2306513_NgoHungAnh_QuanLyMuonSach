<template>
  <div class="d-flex flex-column gap-4">
    
    <!-- Top Header & Date Filter Toolbar -->
    <div class="card border-0 shadow-xs rounded-4 bg-white">
      <div class="card-body p-3 p-md-4">
        <div class="d-flex flex-column flex-xl-row align-items-xl-center justify-content-between gap-3">
          
          <!-- Title -->
          <div class="d-flex align-items-center gap-3">
            <div class="rounded-4 d-flex align-items-center justify-content-center text-white shadow-sm flex-shrink-0" style="width: 46px; height: 46px; background: linear-gradient(135deg, #dc2626, #f97316);">
              <i class="bi bi-speedometer2 fs-4"></i>
            </div>
            <div>
              <h5 class="fw-bold mb-0 text-stone-900">Tổng Quan Hoạt Động Thư Viện</h5>
              <span class="text-stone-500" style="font-size: 12.5px;">Theo dõi biến động độc giả, kho sách và lượt mượn trả theo thời gian</span>
            </div>
          </div>

          <!-- Filter Controls -->
          <div class="d-flex flex-wrap align-items-center gap-2">
            <!-- Quick Range Presets -->
            <div class="btn-group btn-group-sm rounded-pill p-1 bg-stone-100 border border-stone-200 me-1" role="group">
              <button
                v-for="days in [7, 30, 90]"
                :key="days"
                type="button"
                class="btn btn-sm rounded-pill px-2.5 fw-semibold border-0"
                :class="activePreset === days ? 'preset-active text-white shadow-2xs' : 'text-stone-600 bg-transparent'"
                @click="applyPresetDays(days)">
                {{ days }} ngày
              </button>
            </div>

            <!-- Custom Date Range -->
            <div class="d-flex flex-wrap align-items-center gap-2">
              <div class="input-group input-group-sm" style="width: 162px;">
                <span class="input-group-text bg-stone-50 text-stone-500 border-stone-200">Từ</span>
                <input type="date" class="form-control bg-white border-stone-200 text-stone-800 fw-medium" v-model="filter.fromDate" @change="activePreset = null">
              </div>

              <span class="text-stone-400 fw-bold d-none d-sm-inline">→</span>

              <div class="input-group input-group-sm" style="width: 162px;">
                <span class="input-group-text bg-stone-50 text-stone-500 border-stone-200">Đến</span>
                <input type="date" class="form-control bg-white border-stone-200 text-stone-800 fw-medium" v-model="filter.toDate" @change="activePreset = null">
              </div>

              <button class="btn btn-sm px-3 py-1.5 fw-bold d-inline-flex align-items-center gap-1.5 shadow-xs text-white rounded-pill btn-filter-gradient" @click="fetchStats" :disabled="isLoading">
                <span v-if="isLoading" class="spinner-border spinner-border-sm"></span>
                <i v-else class="bi bi-funnel-fill"></i>
                <span>Lọc</span>
              </button>

              <button class="btn btn-light btn-sm text-stone-600 border border-stone-200 fw-medium rounded-pill px-2.5 py-1.5" @click="resetFilter" title="Đặt lại về 90 ngày gần đây">
                <i class="bi bi-arrow-counterclockwise"></i>
              </button>
            </div>
          </div>

        </div>
      </div>
    </div>

    <!-- Stat Cards Row -->
    <div class="row g-3" v-if="!isLoading">
      
      <!-- Total Readers -->
      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card stat-card border-0 shadow-xs rounded-4 bg-white h-100 position-relative overflow-hidden cursor-pointer" style="border-left: 4px solid #ea580c !important;" @click="$router.push('/admin/readers')">
          <div class="card-body p-4 d-flex flex-column justify-content-between">
            <div class="d-flex align-items-start justify-content-between gap-2">
              <div>
                <span class="text-stone-500 fw-bold text-uppercase tracking-wider" style="font-size: 11px;">Tổng Độc Giả</span>
                <h2 class="fw-bold mb-0 text-stone-900 mt-1">{{ stats.tongDocGia }}</h2>
              </div>
              <div class="rounded-3 d-flex align-items-center justify-content-center flex-shrink-0" style="width: 48px; height: 48px; background-color: #fff7ed; color: #ea580c;">
                <i class="bi bi-people-fill fs-4"></i>
              </div>
            </div>
            <div class="d-flex align-items-center justify-content-between mt-3 pt-2 border-top border-stone-100">
              <span class="small fw-medium" style="font-size: 12px; color: #ea580c;">
                <i class="bi bi-person-check-fill me-1"></i>Thành viên đăng ký
              </span>
              <i class="bi bi-arrow-up-right text-stone-400 small"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Books in Stock -->
      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card stat-card border-0 shadow-xs rounded-4 bg-white h-100 position-relative overflow-hidden cursor-pointer" style="border-left: 4px solid #dc2626 !important;" @click="$router.push('/admin/books')">
          <div class="card-body p-4 d-flex flex-column justify-content-between">
            <div class="d-flex align-items-start justify-content-between gap-2">
              <div>
                <span class="text-stone-500 fw-bold text-uppercase tracking-wider" style="font-size: 11px;">Sách Trong Kho</span>
                <h2 class="fw-bold mb-0 text-stone-900 mt-1">{{ stats.tongSach }}</h2>
              </div>
              <div class="rounded-3 d-flex align-items-center justify-content-center flex-shrink-0" style="width: 48px; height: 48px; background-color: #fef2f2; color: #dc2626;">
                <i class="bi bi-book-fill fs-4"></i>
              </div>
            </div>
            <div class="d-flex align-items-center justify-content-between mt-3 pt-2 border-top border-stone-100">
              <span class="small fw-medium" style="font-size: 12px; color: #dc2626;">
                <i class="bi bi-journal-check me-1"></i>Bản sách sẵn sàng
              </span>
              <i class="bi bi-arrow-up-right text-stone-400 small"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Borrows -->
      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card stat-card border-0 shadow-xs rounded-4 bg-white h-100 position-relative overflow-hidden cursor-pointer" style="border-left: 4px solid #f59e0b !important;" @click="$router.push('/admin/borrows')">
          <div class="card-body p-4 d-flex flex-column justify-content-between">
            <div class="d-flex align-items-start justify-content-between gap-2">
              <div>
                <span class="text-stone-500 fw-bold text-uppercase tracking-wider" style="font-size: 11px;">Lượt Mượn (Kỳ Này)</span>
                <h2 class="fw-bold mb-0 text-stone-900 mt-1">{{ stats.soLuotMuon }}</h2>
              </div>
              <div class="rounded-3 d-flex align-items-center justify-content-center flex-shrink-0" style="width: 48px; height: 48px; background-color: #fffbeb; color: #d97706;">
                <i class="bi bi-bookmark-star-fill fs-4"></i>
              </div>
            </div>
            <div class="d-flex align-items-center justify-content-between mt-3 pt-2 border-top border-stone-100">
              <span class="small fw-medium" style="font-size: 12px; color: #d97706;">
                <i class="bi bi-arrow-repeat me-1"></i>Phiếu lưu hành
              </span>
              <i class="bi bi-arrow-up-right text-stone-400 small"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Fine Revenue -->
      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card stat-card border-0 shadow-sm rounded-4 text-white h-100 position-relative overflow-hidden cursor-pointer" style="background: linear-gradient(135deg, #991b1b 0%, #c2410c 100%);" @click="$router.push('/admin/borrows')">
          <div class="card-body p-4 d-flex flex-column justify-content-between">
            <div class="d-flex align-items-start justify-content-between gap-2">
              <div>
                <span class="text-white-50 fw-bold text-uppercase tracking-wider" style="font-size: 11px;">Doanh Thu Phạt Trễ</span>
                <h3 class="fw-bold mb-0 text-white mt-1">{{ formatCurrency(stats.tongDoanhThu) }}</h3>
              </div>
              <div class="rounded-3 d-flex align-items-center justify-content-center flex-shrink-0" style="width: 48px; height: 48px; background: rgba(255, 255, 255, 0.14); color: #ffffff;">
                <i class="bi bi-cash-stack fs-4"></i>
              </div>
            </div>
            <div class="d-flex align-items-center justify-content-between mt-3 pt-2 border-top border-white border-opacity-15">
              <span class="small fw-medium" style="font-size: 12px; color: #fed7aa;">
                <i class="bi bi-shield-check me-1"></i>Tổng thu phí trễ hạn
              </span>
              <i class="bi bi-arrow-up-right text-white-50 small"></i>
            </div>
          </div>
        </div>
      </div>

    </div>

    <!-- Main Analytics Grid -->
    <div class="row g-4" v-if="!isLoading">
      
      <!-- Borrow Trend Chart -->
      <div class="col-12 col-xl-7">
        <div class="card border-0 shadow-xs rounded-4 bg-white h-100">
          <div class="card-header bg-white border-bottom py-3 px-4 d-flex flex-wrap align-items-center justify-content-between gap-2">
            <div class="d-flex align-items-center gap-2.5">
              <div class="rounded-2 d-flex align-items-center justify-content-center" style="width: 32px; height: 32px; background-color: #fff7ed; color: #ea580c;">
                <i class="bi bi-bar-chart-line-fill"></i>
              </div>
              <div>
                <h6 class="fw-bold mb-0 text-stone-800">Biểu Đồ Lượt Mượn Theo Ngày</h6>
                <span class="text-stone-400" style="font-size: 11px;">{{ filter.fromDate }} đến {{ filter.toDate }}</span>
              </div>
            </div>
            <span class="badge rounded-pill px-3 py-1.5 fw-semibold" style="background-color: #fff7ed; color: #ea580c; font-size: 11px;">
              Tổng: {{ stats.soLuotMuon }} lượt
            </span>
          </div>
          <div class="card-body p-4 d-flex flex-column justify-content-center">
            <div v-if="chartData.labels?.length > 0" style="height: 310px; position: relative;">
              <Bar :data="chartData" :options="chartOptions" />
            </div>
            <div v-else class="text-center text-stone-400 py-5 my-2 border border-dashed rounded-4 bg-stone-50">
              <i class="bi bi-calendar-x fs-1 d-block mb-2 text-stone-300"></i>
              <div class="fw-medium text-stone-600 small">Không có dữ liệu mượn sách phát sinh</div>
              <span style="font-size: 12px;">Thử mở rộng khoảng thời gian lọc ở phía trên</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Top 5 Hot Books Ranking -->
      <div class="col-12 col-xl-5">
        <div class="card border-0 shadow-xs rounded-4 bg-white h-100">
          <div class="card-header bg-white border-bottom py-3 px-4 d-flex align-items-center justify-content-between">
            <div class="d-flex align-items-center gap-2.5">
              <div class="rounded-2 d-flex align-items-center justify-content-center" style="width: 32px; height: 32px; background-color: #fef2f2; color: #dc2626;">
                <i class="bi bi-fire"></i>
              </div>
              <div>
                <h6 class="fw-bold mb-0 text-stone-800">Top 5 Sách Được Mượn Nhiều</h6>
                <span class="text-stone-400" style="font-size: 11px;">Xếp hạng theo số lượt lưu hành</span>
              </div>
            </div>
            <router-link to="/admin/books" class="btn btn-sm rounded-pill px-3 py-1 fw-bold" style="background-color: #fff7ed; color: #ea580c; font-size: 12px;">
              Kho sách <i class="bi bi-arrow-right ms-1"></i>
            </router-link>
          </div>

          <div class="card-body p-3 p-md-4 d-flex flex-column justify-content-center">
            <div v-if="stats.topSach && stats.topSach.length > 0" class="d-flex flex-column gap-3">
              <div
                v-for="(sach, index) in stats.topSach"
                :key="sach._id"
                class="top-book-item p-3 rounded-3 border border-stone-100 bg-stone-50">
                <div class="d-flex align-items-center justify-content-between gap-2 mb-2">
                  <div class="d-flex align-items-center gap-2.5 min-w-0">
                    <span
                      class="badge rounded-circle d-inline-flex align-items-center justify-content-center fw-bold flex-shrink-0 shadow-2xs"
                      :class="getRankBadgeClass(index)"
                      style="width: 28px; height: 28px;">
                      {{ index + 1 }}
                    </span>
                    <div class="min-w-0">
                      <div class="fw-bold text-stone-800 text-truncate" :title="sach.tenSach" style="font-size: 13.5px;">
                        {{ sach.tenSach }}
                      </div>
                      <div class="text-stone-500 text-truncate" style="font-size: 11.5px;">
                        <i class="bi bi-pen me-1"></i>{{ sach.tacGia || 'Chưa cập nhật' }}
                      </div>
                    </div>
                  </div>

                  <span class="badge rounded-pill px-2.5 py-1.5 fw-bold font-mono flex-shrink-0" style="background-color: #fff7ed; color: #c2410c; border: 1px solid #fed7aa; font-size: 11.5px;">
                    {{ sach.luotMuon }} lượt
                  </span>
                </div>

                <!-- Relative Popularity Progress Bar -->
                <div class="progress rounded-pill" style="height: 6px; background-color: #e7e5e4;">
                  <div
                    class="progress-bar rounded-pill"
                    role="progressbar"
                    :style="{ width: getBorrowPercent(sach.luotMuon) + '%', background: index === 0 ? 'linear-gradient(90deg, #dc2626, #f97316)' : '#ea580c' }">
                  </div>
                </div>
              </div>
            </div>

            <div v-else class="text-center text-stone-400 py-5 border border-dashed rounded-4 bg-stone-50">
              <i class="bi bi-journal-x fs-1 d-block mb-2 text-stone-300"></i>
              Chưa có dữ liệu thống kê top sách.
            </div>
          </div>
        </div>
      </div>

    </div>

    <!-- Loading Overlay -->
    <div v-if="isLoading" class="card border-0 shadow-xs p-5 text-center my-4 bg-white rounded-4">
      <div class="spinner-border mx-auto mb-3" style="width: 2.5rem; height: 2.5rem; color: #ea580c;" role="status"></div>
      <h6 class="fw-semibold text-stone-700 m-0">Đang tổng hợp dữ liệu thống kê...</h6>
    </div>

  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue';
import api from '../../services/api';

import { Bar } from 'vue-chartjs';
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js';
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale);

const stats = ref({ tongDocGia: 0, tongSach: 0, soLuotMuon: 0, tongDoanhThu: 0, topSach: [], chartData: [] });
const isLoading = ref(true);
const activePreset = ref(90);

const today = new Date();
const lastMonth = new Date();
lastMonth.setDate(today.getDate() - 90);

const filter = ref({
  fromDate: lastMonth.toISOString().split('T')[0],
  toDate: today.toISOString().split('T')[0]
});

const maxBorrows = computed(() => {
  if (!stats.value.topSach || stats.value.topSach.length === 0) return 1;
  return Math.max(...stats.value.topSach.map(s => s.luotMuon || 0), 1);
});

const getBorrowPercent = (count) => {
  return Math.max(8, Math.round(((count || 0) / maxBorrows.value) * 100));
};

const chartData = ref({ labels: [], datasets: [] });
const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      backgroundColor: '#1c1917',
      titleColor: '#fafaf9',
      bodyColor: '#fed7aa',
      padding: 10,
      cornerRadius: 8
    }
  },
  scales: { 
    y: { 
      beginAtZero: true, 
      ticks: { stepSize: 1, color: '#78716c' },
      grid: { color: '#f5f5f4' }
    },
    x: {
      ticks: { color: '#78716c', maxRotation: 45, minRotation: 0 },
      grid: { display: false }
    }
  }
});

const formatCurrency = (val) => {
  return new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(val || 0);
};

const getRankBadgeClass = (index) => {
  if (index === 0) return 'rank-top-1 text-white';
  if (index === 1) return 'bg-amber-500 text-white';
  if (index === 2) return 'bg-stone-500 text-white';
  return 'bg-white text-dark border';
};

const applyPresetDays = (days) => {
  activePreset.value = days;
  const end = new Date();
  const start = new Date();
  start.setDate(end.getDate() - days);
  filter.value = {
    fromDate: start.toISOString().split('T')[0],
    toDate: end.toISOString().split('T')[0]
  };
  fetchStats();
};

const resetFilter = () => {
  applyPresetDays(90);
};

const fetchStats = async () => {
  isLoading.value = true;
  try {
    let query = '';
    if (filter.value.fromDate && filter.value.toDate) {
      query = `?fromDate=${filter.value.fromDate}&toDate=${filter.value.toDate}`;
    }

    const response = await api.get(`/stats${query}`);
    const responseData = response.data?.success ? response.data.data : (response.data?.data || response.data);

    stats.value = {
      tongDocGia: responseData?.tongDocGia || 0,
      tongSach: responseData?.tongSach || 0,
      soLuotMuon: responseData?.soLuotMuon || 0,
      tongDoanhThu: responseData?.tongDoanhThu || 0,
      topSach: responseData?.topSach || [],
      chartData: responseData?.chartData || []
    };

    if (stats.value.chartData && stats.value.chartData.length > 0) {
      const startDateStr = filter.value.fromDate || stats.value.chartData[0]._id;
      const endDateStr = filter.value.toDate || new Date().toISOString().split('T')[0];
      
      const startDate = new Date(startDateStr);
      const endDate = new Date(endDateStr);
      
      const allDates = [];
      const dataMap = {};
      
      stats.value.chartData.forEach(item => {
        dataMap[item._id] = item.count;
      });

      for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
        const dateStr = d.toISOString().split('T')[0];
        allDates.push(dateStr);
      }
      
      chartData.value = {
        labels: allDates,
        datasets: [{
          label: 'Số lượt mượn',
          backgroundColor: '#ea580c',
          hoverBackgroundColor: '#dc2626',
          borderRadius: 6,
          data: allDates.map(date => dataMap[date] || 0)
        }]
      };
    } else {
      chartData.value = { labels: [], datasets: [] };
    }
  } catch (error) {
    console.error("Lỗi lấy thống kê:", error);
    stats.value = { tongDocGia: 0, tongSach: 0, soLuotMuon: 0, tongDoanhThu: 0, topSach: [], chartData: [] };
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchStats();
});
</script>

<style scoped>
.bg-stone-50 { background-color: #fafaf9; }
.bg-stone-100 { background-color: #f5f5f4; }
.bg-stone-500 { background-color: #78716c !important; }
.bg-amber-500 { background-color: #f59e0b !important; }
.rank-top-1 { background: linear-gradient(135deg, #dc2626 0%, #f97316 100%) !important; }

.border-stone-100 { border-color: #f5f5f4 !important; }
.border-stone-200 { border-color: #e7e5e4 !important; }

.text-stone-300 { color: #d6d3d1 !important; }
.text-stone-400 { color: #a8a29e !important; }
.text-stone-500 { color: #78716c !important; }
.text-stone-600 { color: #57534e !important; }
.text-stone-700 { color: #44403c !important; }
.text-stone-800 { color: #292524 !important; }
.text-stone-900 { color: #1c1917 !important; }

.cursor-pointer { cursor: pointer; }
.shadow-xs { box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05); }
.font-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; }

.preset-active,
.btn-filter-gradient {
  background: linear-gradient(135deg, #dc2626 0%, #ea580c 100%) !important;
  border: none;
}

.stat-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.stat-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px -5px rgba(28, 25, 23, 0.08) !important;
}

.top-book-item {
  transition: background-color 0.2s ease, border-color 0.2s ease;
}
.top-book-item:hover {
  background-color: #fff7ed;
  border-color: #fed7aa !important;
}
</style>