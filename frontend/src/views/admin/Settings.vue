<template>
  <div class="row justify-content-center">
    <div class="col-12 col-lg-10 col-xl-9">
      
      <div class="card border-0 shadow-xs rounded-3 bg-white overflow-hidden">
        
        <!-- Header -->
        <div class="card-header bg-slate-900 text-white py-3 px-4 d-flex align-items-center justify-content-between">
          <div class="d-flex align-items-center gap-3">
            <div
              class="rounded-3 d-flex align-items-center justify-content-center text-white flex-shrink-0 shadow-sm"
              style="width: 40px; height: 40px; background: linear-gradient(135deg, #dc2626 0%, #f97316 100%);"
            >
              <i class="bi bi-gear-fill fs-5"></i>
            </div>
            <div>
              <h5 class="fw-bold text-white mb-0 fs-6">Cài Đặt Tham Số Quy Định Thư Viện</h5>
            </div>
          </div>
        </div>
        
        <div class="card-body p-4 text-start">
          <form v-if="!isLoading" class="row g-3" @submit.prevent="saveSettings">
            <!-- Param 1: Max borrow days -->
            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-slate-50 border border-slate-200 h-100 d-flex flex-column justify-content-between">
                <div>
                  <label class="form-label fw-bold text-slate-800 mb-1 d-flex align-items-center gap-2">
                    <i class="bi bi-calendar-check animate-bounce" style="color: #ea580c;"></i>
                    <span>Thời Gian Mượn Tối Đa</span>
                  </label>
                </div>
                <div class="input-group style-input-group mt-auto">
                  <input type="number" class="form-control bg-white border-slate-200 font-mono fw-bold text-slate-800" v-model="settings.soNgayMuonToiDa" min="1">
                  <span class="input-group-text bg-slate-200 border-slate-200 text-slate-700 fw-semibold">Ngày</span>
                </div>
              </div>
            </div>

            <!-- Param 2: Max books limit -->
            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-slate-50 border border-slate-200 h-100 d-flex flex-column justify-content-between">
                <div>
                  <label class="form-label fw-bold text-slate-800 mb-1 d-flex align-items-center gap-2">
                    <i class="bi bi-book" style="color: #d97706;"></i>
                    <span>Giới Hạn Sách Mượn</span>
                  </label>
                </div>
                <div class="input-group style-input-group mt-auto">
                  <input type="number" class="form-control bg-white border-slate-200 font-mono fw-bold text-slate-800" v-model="settings.soSachMuonToiDa" min="1">
                  <span class="input-group-text bg-slate-200 border-slate-200 text-slate-700 fw-semibold">Cuốn</span>
                </div>
              </div>
            </div>

            <!-- Param 3: Fine rate per day -->
            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-slate-50 border border-slate-200 h-100 d-flex flex-column justify-content-between">
                <div>
                  <label class="form-label fw-bold text-slate-800 mb-1 d-flex align-items-center gap-2">
                    <i class="bi bi-cash-stack" style="color: #dc2626;"></i>
                    <span>Phí Phạt Trễ Hạn</span>
                  </label>
                </div>
                <div class="input-group style-input-group mt-auto">
                  <input type="number" class="form-control bg-white border-slate-200 font-mono fw-bold text-slate-800" v-model="settings.phiPhatTrenNgay" min="0" step="1000">
                  <span class="input-group-text bg-slate-200 border-slate-200 text-slate-700 fw-semibold">đ / ngày</span>
                </div>
              </div>
            </div>

          </form>

          <div v-else class="text-center py-5">
            <div class="spinner-border mx-auto mb-2" style="width: 2rem; height: 2rem; color: #ea580c;" role="status"></div>
            <div class="text-slate-400 small fw-medium">Đang tải tham số cài đặt...</div>
          </div>
        </div>

        <div class="card-footer bg-slate-50 border-top border-slate-200 py-3 px-4 d-flex justify-content-end align-items-center gap-2">
          <button class="btn btn-white border border-slate-200 text-slate-700 btn-sm fw-semibold shadow-2xs" @click="fetchSettings">
            <i class="bi bi-arrow-clockwise me-1"></i> Tải lại
          </button>
          <button class="btn btn-sm fw-bold px-3 py-1.5 text-white shadow-xs" @click="saveSettings" :disabled="isSaving" style="background: linear-gradient(135deg, #dc2626 0%, #ea580c 100%); border: none;">
            <span v-if="isSaving" class="spinner-border spinner-border-sm me-1"></span>
            <i v-else class="bi bi-check2-circle me-1"></i> Lưu Quy Định
          </button>
        </div>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import api from '../../services/api';
import notify from '../../utils/notify';
import { useNotificationStore } from '../../store/notification.store';

const notifStore = useNotificationStore();
const isSaving = ref(false);

const settings = ref({
    soNgayMuonToiDa: 14,
    phiPhatTrenNgay: 5000,
    soSachMuonToiDa: 5
});

const isLoading = ref(true);

const fetchSettings = async () => {
    isLoading.value = true;
    try {
        const response = await api.get('/settings');
        if (response.data && response.data.success) {
            if (response.data.data) {
                settings.value = response.data.data;
            }
        } else if (response.data) {
            settings.value = response.data;
        }
    } catch (error) {
        console.error("Lỗi lấy cài đặt:", error);
    } finally {
        isLoading.value = false;
    }
};

const saveSettings = async () => {
    isSaving.value = true;
    try {
        await api.post('/settings', settings.value);
        notify.toastSuccess('Đã cập nhật quy định mượn trả thành công!');
        
        notifStore.addNotification({
            title: 'Cập nhật quy định thư viện',
            message: `Quy định mới: ${settings.value.soNgayMuonToiDa} ngày mượn, phạt ${settings.value.phiPhatTrenNgay.toLocaleString()}đ/ngày, tối đa ${settings.value.soSachMuonToiDa} cuốn.`,
            type: 'system',
            icon: 'bi-gear-fill'
        });
    } catch (error) {
        console.error("Lỗi lưu cài đặt:", error);
        notify.toastError('Không thể lưu tham số quy định.');
    } finally {
        isSaving.value = false;
    }
};

onMounted(() => {
    fetchSettings();
});
</script>

<style scoped>
.bg-slate-50 { background-color: #fafaf9; }
.bg-slate-200 { background-color: #e7e5e4; }
.bg-slate-800 { background-color: #292524; }
.bg-slate-900 { background-color: #1c1917; }

.border-slate-200 { border-color: #e7e5e4 !important; }
.border-slate-700 { border-color: #44403c !important; }

.text-slate-700 { color: #44403c !important; }
.text-slate-800 { color: #292524 !important; }

.shadow-xs { box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05); }
.shadow-2xs { box-shadow: 0 1px 1px 0 rgba(0, 0, 0, 0.03); }

.font-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; }
</style>