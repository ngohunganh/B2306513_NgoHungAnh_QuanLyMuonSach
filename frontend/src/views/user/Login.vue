<template>
  <div class="login-wrapper min-vh-100 d-flex flex-column justify-content-center align-items-center py-4 px-3 position-relative overflow-hidden">
    <!-- Subtle ambient circles -->
    <div class="ambient-circle ambient-1"></div>
    <div class="ambient-circle ambient-2"></div>

    <div class="w-100 mx-auto position-relative z-1" style="max-width: 980px;">
      <!-- Main Split Card -->
      <div class="card border-0 shadow-lg rounded-5 overflow-hidden bg-white">
        <div class="row g-0">
          
          <!-- Left Column: Login Form -->
          <div class="col-lg-7 p-4 p-sm-5 d-flex flex-column justify-content-between text-start">
            <!-- Form Body -->
            <div class="my-auto">
              <div class="mb-4">
                <span class="badge bg-warm-subtle text-accent rounded-pill px-3 py-1 fw-bold mb-2 d-inline-block" style="font-size: 11px;">
                  LibVie Portal
                </span>
                <h2 class="fw-black text-dark mb-1 fs-3">Chào mừng trở lại</h2>
                <p class="text-muted small mb-0">Vui lòng chọn vai trò và đăng nhập để tiếp tục sử dụng hệ thống.</p>
              </div>

              <!-- Role Switcher -->
              <div class="role-switcher p-1 rounded-4 mb-4 d-grid" style="grid-template-columns: 1fr 1fr; gap: 6px;">
                <button type="button"
                  class="btn role-btn py-2 px-3 rounded-3 border-0 fw-bold d-flex align-items-center justify-content-center gap-2"
                  :class="role === 'user' ? 'active' : ''"
                  @click="role = 'user'">
                  <i class="bi bi-person-fill fs-6"></i>
                  <span>Độc giả</span>
                </button>
                <button type="button"
                  class="btn role-btn py-2 px-3 rounded-3 border-0 fw-bold d-flex align-items-center justify-content-center gap-2"
                  :class="role === 'admin' ? 'active' : ''"
                  @click="role = 'admin'">
                  <i class="bi bi-shield-lock-fill fs-6"></i>
                  <span>Quản trị viên</span>
                </button>
              </div>

              <!-- Form -->
              <form @submit.prevent="handleLogin" class="d-flex flex-column gap-3">
                <!-- Phone Input -->
                <div>
                  <label class="form-label text-dark fw-semibold small mb-1">Số điện thoại <span class="text-danger">*</span></label>
                  <div class="input-group custom-input-group rounded-3 overflow-hidden">
                    <span class="input-group-text border-0 bg-transparent text-muted ps-3">
                      <i class="bi bi-telephone-fill"></i>
                    </span>
                    <input type="text"
                      class="form-control border-0 bg-transparent py-2 fs-6 shadow-none"
                      v-model="dienThoai"
                      placeholder="Nhập số điện thoại đăng ký"
                      required>
                  </div>
                </div>

                <!-- Password Input -->
                <div>
                  <label class="form-label text-dark fw-semibold small mb-1">Mật khẩu <span class="text-danger">*</span></label>
                  <div class="input-group custom-input-group rounded-3 overflow-hidden">
                    <span class="input-group-text border-0 bg-transparent text-muted ps-3">
                      <i class="bi bi-lock-fill"></i>
                    </span>
                    <input :type="showPassword ? 'text' : 'password'"
                      class="form-control border-0 bg-transparent py-2 fs-6 shadow-none"
                      v-model="password"
                      placeholder="Nhập mật khẩu"
                      required>
                    <button type="button"
                      class="input-group-text border-0 bg-transparent text-muted pe-3 cursor-pointer"
                      @click="showPassword = !showPassword"
                      :title="showPassword ? 'Ẩn mật khẩu' : 'Hiện mật khẩu'">
                      <i class="bi" :class="showPassword ? 'bi-eye-slash-fill' : 'bi-eye-fill'"></i>
                    </button>
                  </div>
                </div>

                <!-- Submit Button -->
                <button type="submit"
                  class="btn btn-accent-gradient btn-lg rounded-3 fw-bold shadow-sm d-flex align-items-center justify-content-center gap-2 py-3 mt-2 text-white"
                  :disabled="isLoading">
                  <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status"></span>
                  <i v-else class="bi bi-box-arrow-in-right fs-5"></i>
                  <span>{{ isLoading ? 'Đang xác thực...' : 'ĐĂNG NHẬP' }}</span>
                </button>
              </form>
            </div>

            <!-- Bottom Redirect -->
            <div class="text-center mt-4 pt-3 border-top" v-if="role === 'user'">
              <span class="text-muted small">Bạn chưa có tài khoản độc giả? </span>
              <router-link to="/register" class="fw-bold text-accent small text-decoration-none ms-1">
                Đăng ký ngay <i class="bi bi-arrow-right"></i>
              </router-link>
            </div>

            <div class="text-center mt-4 pt-3 border-top" v-else>
              <span class="text-muted small">Đang ở chế độ quản trị thư viện. </span>
              <button type="button" @click="role = 'user'" class="btn btn-link btn-sm p-0 fw-bold text-accent text-decoration-none ms-1">
                Chuyển sang Độc giả
              </button>
            </div>
          </div>

          <!-- Right Column: Visual Brand Panel -->
          <div class="col-lg-5 bg-warm-banner text-white p-4 p-lg-5 d-none d-lg-flex flex-column justify-content-between position-relative overflow-hidden">
            <div class="banner-pattern"></div>

            <div class="position-relative z-1 text-start">
              <!-- Favicon-style Brand Logo -->
              <div class="brand-logo-box d-inline-flex align-items-center justify-content-center rounded-4 mb-4 shadow">
                <i class="bi bi-book-half text-white fs-2"></i>
              </div>

              <h3 class="fw-black text-white mb-2">Thư Viện Online</h3>
              <p class="small text-white-85 mb-4" style="line-height: 1.65;">
                Hệ thống tra cứu và mượn trả sách trực tuyến nhanh chóng, tiện lợi dành cho độc giả và thủ thư.
              </p>

              <!-- Quick Feature Highlights -->
              <div class="d-flex flex-column gap-2 mt-2">
                <div class="feature-pill d-flex align-items-center gap-2 p-2 px-3 rounded-3">
                  <i class="bi bi-check-circle-fill text-warning"></i>
                  <span class="small fw-medium">Tra cứu hàng ngàn đầu sách 24/7</span>
                </div>
                <div class="feature-pill d-flex align-items-center gap-2 p-2 px-3 rounded-3">
                  <i class="bi bi-check-circle-fill text-warning"></i>
                  <span class="small fw-medium">Đặt mượn & gia hạn trực tuyến dễ dàng</span>
                </div>
                <div class="feature-pill d-flex align-items-center gap-2 p-2 px-3 rounded-3">
                  <i class="bi bi-check-circle-fill text-warning"></i>
                  <span class="small fw-medium">Theo dõi lịch sử & hạn trả minh bạch</span>
                </div>
              </div>
            </div>

            <!-- Quote Footer -->
            <div class="position-relative z-1 bg-black bg-opacity-25 border border-white border-opacity-10 p-3 rounded-4 text-start mt-4">
              <p class="small fst-italic text-white-85 m-0" style="line-height: 1.6;">
                <i class="bi bi-quote fs-5 me-1"></i>
                "Một cuốn sách hay có thể thay đổi suy nghĩ, một thư viện tốt có thể thay đổi cuộc đời."
              </p>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import Swal from 'sweetalert2';
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../../store/auth.store';

const router = useRouter();
const authStore = useAuthStore();

const dienThoai = ref('');
const password = ref('');
const role = ref('user');
const isLoading = ref(false);
const showPassword = ref(false);

const handleLogin = async () => {
    isLoading.value = true;
    try {
        await authStore.login({
            dienThoai: dienThoai.value,
            password: password.value,
            role: role.value
        });
        
        if (authStore.isAdmin) {
            router.push('/admin');
        } else {
            router.push('/');
        }
        
        Swal.fire({
            icon: 'success',
            title: 'Đăng nhập thành công',
            text: `Chào mừng ${authStore.user?.ten || 'bạn'} quay trở lại!`,
            timer: 1500,
            showConfirmButton: false
        });
    } catch (error) {
        const errorMsg = error.response?.data?.message || 'Số điện thoại hoặc mật khẩu không chính xác';
        Swal.fire({
            title: 'Đăng nhập thất bại',
            text: errorMsg,
            icon: null,
            confirmButtonColor: '#ea580c'
        });
    } finally {
        isLoading.value = false;
    }
};
</script>

<style scoped>
.login-wrapper {
  background-color: #fafaf9;
}

.ambient-circle {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
  filter: blur(90px);
}
.ambient-1 {
  width: 340px;
  height: 340px;
  background: rgba(234, 88, 12, 0.1);
  top: -80px;
  right: 8%;
}
.ambient-2 {
  width: 380px;
  height: 380px;
  background: rgba(220, 38, 38, 0.08);
  bottom: -100px;
  left: 5%;
}

.fw-black {
  font-weight: 800;
}
.cursor-pointer {
  cursor: pointer;
}

.text-accent {
  color: #ea580c !important;
}
.bg-warm-subtle {
  background-color: rgba(234, 88, 12, 0.1) !important;
}
.text-white-85 {
  color: rgba(255, 255, 255, 0.88);
}

.role-switcher {
  background-color: #f5f5f4;
  border: 1px solid #e7e5e4;
}
.role-btn {
  color: #57534e;
  background: transparent;
  transition: all 0.2s ease;
}
.role-btn:hover:not(.active) {
  color: #1c1917;
  background-color: rgba(255, 255, 255, 0.6);
}
.role-btn.active {
  background: linear-gradient(135deg, #dc2626 0%, #ea580c 100%);
  color: #ffffff;
  box-shadow: 0 4px 12px rgba(220, 38, 38, 0.25);
}

.custom-input-group {
  background-color: #fafaf9;
  border: 1px solid #e7e5e4;
  transition: all 0.2s ease;
}
.custom-input-group:focus-within {
  background-color: #ffffff;
  border-color: #ea580c;
  box-shadow: 0 0 0 3px rgba(234, 88, 12, 0.15);
}

.btn-accent-gradient {
  background: linear-gradient(135deg, #dc2626 0%, #ea580c 100%);
  border: none;
  color: #ffffff;
  transition: all 0.25s ease;
}
.btn-accent-gradient:hover:not(:disabled) {
  background: linear-gradient(135deg, #b91c1c 0%, #c2410c 100%);
  transform: translateY(-1px);
  box-shadow: 0 8px 20px rgba(220, 38, 38, 0.3) !important;
}

.bg-warm-banner {
  background: linear-gradient(155deg, #1c1917 0%, #7c2d12 52%, #dc2626 100%);
}
.banner-pattern {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px);
  background-size: 20px 20px;
  opacity: 0.45;
  pointer-events: none;
}

.brand-logo-box {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #dc2626 0%, #f97316 100%);
  border: 1px solid rgba(255, 255, 255, 0.25);
}

.feature-pill {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.14);
  backdrop-filter: blur(6px);
}
</style>