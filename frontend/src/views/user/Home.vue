<template>
  <div class="home-page pb-4">
    <!-- HERO BANNER -->
    <section class="hero-section rounded-5 p-4 p-md-5 text-white shadow-lg overflow-hidden position-relative mb-4">
      <!-- Ambient Animated Blobs -->
      <div class="position-absolute rounded-circle animate-blob" style="width: 300px; height: 300px; background: rgba(234, 88, 12, 0.22); filter: blur(80px); right: -50px; top: -50px; z-index: 1;"></div>
      <div class="position-absolute rounded-circle animate-blob-delay" style="width: 420px; height: 420px; background: rgba(220, 38, 38, 0.16); filter: blur(100px); left: -100px; bottom: -100px; z-index: 1;"></div>

      <div class="row align-items-center g-4 position-relative" style="z-index: 2;">
        <!-- Left Content -->
        <div class="col-12 col-lg-7 text-start">
          <span v-if="authStore.isAuthenticated" class="badge bg-accent-subtle text-orange-light border border-accent-subtle rounded-pill px-3 py-2 mb-3 d-inline-flex align-items-center gap-2">
            <span class="spinner-grow spinner-grow-sm text-orange-light" style="width: 8px; height: 8px;" role="status"></span>
            Chào mừng trở lại, {{ authStore.user?.ten || authStore.user?.hoTenNV }}! 👋
          </span>
          <span v-else class="badge bg-accent-gradient rounded-pill px-3 py-2 mb-3 d-inline-flex align-items-center gap-2 text-white">
            <i class="bi bi-stars"></i> Thư Viện Thế Hệ Mới
          </span>

          <h1 class="display-5 fw-black text-white mb-3 tracking-tight">
            KHÁM PHÁ KHO TÀNG <span class="text-warm-highlight">TRI THỨC VÔ TẬN</span>
          </h1>
          <p class="text-light opacity-75 mb-4" style="max-width: 540px; font-size: 15px; line-height: 1.65;">
            Tra cứu và mượn hàng ngàn đầu sách trực tuyến 24/7. Trải nghiệm học tập và nghiên cứu dễ dàng hơn bao giờ hết cùng thư viện số của chúng tôi.
          </p>

          <!-- Quick Search Bar -->
          <form @submit.prevent="handleQuickSearch" class="quick-search-box p-2 rounded-pill d-flex align-items-center mb-4" style="max-width: 520px;">
            <i class="bi bi-search text-white-50 ms-3 me-2"></i>
            <input
              type="text"
              v-model="quickSearch"
              class="form-control bg-transparent border-0 text-white shadow-none py-1"
              style="font-size: 14px;"
              placeholder="Tìm nhanh tên sách, tác giả..."
            >
            <button type="submit" class="btn btn-accent-gradient rounded-pill px-4 py-2 fw-bold text-white flex-shrink-0" style="font-size: 13px;">
              Tìm Sách
            </button>
          </form>

          <!-- CTA Actions -->
          <div class="d-flex flex-wrap gap-3">
            <button @click="goToCatalog" class="btn btn-light text-accent rounded-pill px-4 py-2 fw-bold shadow-sm d-inline-flex align-items-center gap-2" style="font-size: 13px;">
              <span>Xem Toàn Bộ Tủ Sách</span>
              <i class="bi bi-arrow-right"></i>
            </button>
            <router-link v-if="authStore.isAuthenticated" to="/history" class="btn btn-outline-light rounded-pill px-4 py-2 fw-bold d-inline-flex align-items-center gap-2" style="font-size: 13px;">
              <i class="bi bi-clock-history"></i>
              <span>Lịch sử mượn</span>
            </router-link>
          </div>
        </div>

        <!-- Right Visual Card -->
        <div class="col-12 col-lg-5 d-none d-md-flex align-items-center justify-content-center">
          <div class="animate-floating w-100 d-flex justify-content-center">
            <div class="banner-glass-card rounded-5 p-4 shadow-lg text-center text-white" @mousemove="handleMouseMove">
              <div class="card-glow-effect"></div>
              <div class="icon-wrapper rounded-4 shadow-lg d-flex align-items-center justify-content-center mx-auto mb-3 text-white">
                <i class="bi bi-book-half fs-2"></i>
              </div>
              <h4 class="fw-bold tracking-wider mb-0 card-title-text">LibVie</h4>
              <span class="card-subtitle-text mt-1 d-block">ĐỌC SÁCH TIỆN LỢI</span>
              <hr class="card-divider my-3">
              <div class="row g-2 small card-stats-container">
                <div class="col-6 text-center border-end border-white border-opacity-10">
                  <span class="d-block fw-bold stat-value">24/7</span>
                  <span class="stat-label">Mở cửa</span>
                </div>
                <div class="col-6 text-center">
                  <span class="d-block fw-bold stat-value">Miễn phí</span>
                  <span class="stat-label">Thành viên</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- COMPACT READER BENEFITS STRIP -->
    <section class="mb-5">
      <div class="row g-4">
        <div class="col-12 col-md-4">
          <div class="benefit-card h-100 shadow-sm rounded-4 p-4 bg-white d-flex align-items-center gap-3 hover-lift text-start">
            <div class="benefit-icon rounded-4 bg-accent-light text-accent d-flex align-items-center justify-content-center flex-shrink-0">
              <i class="bi bi-clock-fill fs-4"></i>
            </div>
            <div>
              <h6 class="fw-bold text-dark mb-1" style="font-size: 15px;">Truy Cập 24/7</h6>
              <p class="text-muted mb-0" style="font-size: 13px; line-height: 1.5;">Tra cứu và gửi yêu cầu mượn sách mọi lúc, mọi nơi trên mọi thiết bị.</p>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-4">
          <div class="benefit-card h-100 shadow-sm rounded-4 p-4 bg-white d-flex align-items-center gap-3 hover-lift text-start">
            <div class="benefit-icon rounded-4 bg-crimson-light text-crimson d-flex align-items-center justify-content-center flex-shrink-0">
              <i class="bi bi-bookmark-star-fill fs-4"></i>
            </div>
            <div>
              <h6 class="fw-bold text-dark mb-1" style="font-size: 15px;">Quản Lý Trực Quan</h6>
              <p class="text-muted mb-0" style="font-size: 13px; line-height: 1.5;">Theo dõi trạng thái phiếu mượn, hạn trả và gia hạn trực tuyến dễ dàng.</p>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-4">
          <div class="benefit-card h-100 shadow-sm rounded-4 p-4 bg-white d-flex align-items-center gap-3 hover-lift text-start">
            <div class="benefit-icon rounded-4 bg-amber-light text-amber d-flex align-items-center justify-content-center flex-shrink-0">
              <i class="bi bi-shield-fill-check fs-4"></i>
            </div>
            <div>
              <h6 class="fw-bold text-dark mb-1" style="font-size: 15px;">Đa Dạng Đầu Sách</h6>
              <p class="text-muted mb-0" style="font-size: 13px; line-height: 1.5;">Kho tài liệu phong phú từ nhiều nhà xuất bản uy tín, cập nhật liên tục.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- RECENT BOOKS SECTION -->
    <section class="mb-4">
      <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-4 pb-2 border-bottom">
        <div class="text-start">
          <span class="text-uppercase fw-bold text-accent d-block mb-1" style="font-size: 11px; letter-spacing: 0.08em;">Mới cập nhật</span>
          <h4 class="fw-bold text-dark mb-0 d-flex align-items-center gap-2" style="font-size: 22px;">
            Các Sách Mới Trong Thư Viện
          </h4>
        </div>
        <router-link to="/books" class="btn btn-outline-accent btn-sm rounded-pill px-3 py-2 fw-bold d-inline-flex align-items-center gap-2">
          <span>Xem tất cả</span>
          <i class="bi bi-arrow-right"></i>
        </router-link>
      </div>

      <div v-if="isLoading" class="text-center py-5 bg-white rounded-4 shadow-sm">
        <div class="spinner-border text-accent" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="mt-3 text-muted small fw-semibold mb-0">Đang tải dữ liệu thư viện...</p>
      </div>

      <div v-else-if="recentBooks.length === 0" class="text-center py-5 text-muted small border border-dashed rounded-4 bg-white">
        Chưa có sách nào khả dụng trong hệ thống.
      </div>

      <div v-else class="row row-cols-2 row-cols-sm-3 row-cols-md-4 row-cols-lg-5 g-3 g-md-4">
        <div v-for="book in recentBooks" :key="book._id" class="col">
          <div class="card h-100 border-0 shadow-sm rounded-4 overflow-hidden position-relative hover-lift cursor-pointer bg-white book-item-card" @click="$router.push(`/books/${book._id}`)">
            <!-- Book Cover Frame -->
            <div class="d-flex align-items-center justify-content-center p-3 bg-light position-relative text-center overflow-hidden" style="height: 215px;">
              <img :src="getImageUrl(book.hinhAnh)" class="img-fluid rounded shadow-sm hover-zoom" :alt="book.tenSach" @error="handleImageError" style="height: 100%; object-fit: contain; transition: transform 0.3s ease;">
              
              <!-- Hover Overlay -->
              <div class="book-card-overlay position-absolute top-0 start-0 w-100 h-100 d-flex align-items-center justify-content-center" style="background: rgba(28, 25, 23, 0.65); opacity: 0; transition: opacity 0.3s ease;">
                <span class="btn btn-light btn-sm rounded-pill fw-bold text-accent px-3 py-2 shadow d-flex align-items-center gap-2" style="font-size: 11px;">
                  <i class="bi bi-eye-fill"></i> Chi Tiết
                </span>
              </div>

              <!-- Status badge -->
              <div class="position-absolute" style="top: 10px; right: 10px; z-index: 10;">
                <span v-if="book.soQuyenHienTai > 0" class="badge bg-success-subtle text-success border border-success-subtle px-2 py-1 rounded-pill shadow-sm" style="font-size: 10px;">
                  Còn sách
                </span>
                <span v-else class="badge bg-danger-subtle text-danger border border-danger-subtle px-2 py-1 rounded-pill shadow-sm" style="font-size: 10px;">
                  Hết sách
                </span>
              </div>
            </div>

            <!-- Info Details -->
            <div class="card-body p-3 text-start d-flex flex-column justify-content-between">
              <div>
                <h6 class="card-title fw-bold text-dark mb-1 text-truncate hover-text-accent" :title="book.tenSach" style="font-size: 13.5px;">{{ book.tenSach }}</h6>
                <div class="text-muted small mb-2 text-truncate" style="font-size: 11.5px;">
                  <i class="bi bi-pen me-1"></i>{{ book.tacGia }}
                </div>
              </div>
              <div class="pt-2 border-top d-flex align-items-center justify-content-between">
                <span class="badge fw-bold px-2 py-1 rounded-2" style="background-color: rgba(234, 88, 12, 0.1); color: #ea580c; font-size: 11px;">
                  {{ formatPrice(book.donGia) }}đ
                </span>
                <span class="small text-muted" style="font-size: 11px;">{{ book.namXuatBan }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../../store/auth.store';
import api from '../../services/api';

const router = useRouter();
const authStore = useAuthStore();

const recentBooks = ref([]);
const isLoading = ref(true);
const quickSearch = ref('');

const fetchRecentBooks = async () => {
    isLoading.value = true;
    try {
        const res = await api.get('/books', { params: { limit: 5 } });
        const allBooks = res.data?.data?.books || res.data?.data || res.data || [];
        recentBooks.value = Array.isArray(allBooks) ? allBooks.slice(0, 5) : [];
    } catch (error) {
        console.error("Lỗi Home:", error);
        recentBooks.value = [];
    } finally {
        isLoading.value = false;
    }
};

const formatPrice = (val) => {
    if (!val) return '0';
    return val.toLocaleString('vi-VN');
};

const goToCatalog = () => {
    router.push('/books');
};

const handleQuickSearch = () => {
    const q = quickSearch.value.trim();
    router.push({
        path: '/books',
        query: q ? { search: q } : {}
    });
};

const defaultImage = 'data:image/svg+xml;charset=UTF-8,%3Csvg%20width%3D%2250%22%20height%3D%2270%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%2050%2070%22%20preserveAspectRatio%3D%22none%22%3E%3Crect%20width%3D%2250%22%20height%3D%2270%22%20fill%3D%22%23f5f5f4%22%2F%3E%3Ctext%20text-anchor%3D%22middle%22%20x%3D%2225%22%20y%3D%2238%22%20style%3D%22fill%3A%23a8a29e%3Bfont-weight%3Abold%3Bfont-size%3A10px%3Bfont-family%3AArial%2CHelvetica%2Csans-serif%22%3ENo%20Image%3C%2Ftext%3E%3C%2Fsvg%3E';

const getImageUrl = (path) => {
    if (!path) return defaultImage;
    if (path.startsWith('http') || path.startsWith('data:')) return path;
    const baseUrl = 'http://localhost:3000';
    return path.startsWith('/') ? `${baseUrl}${path}` : `${baseUrl}/${path}`;
};

const handleImageError = (e) => {
    e.target.src = defaultImage;
    e.target.onerror = null; 
};

const handleMouseMove = (e) => {
    const card = e.currentTarget;
    const rect = card.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    card.style.setProperty('--mouse-x', `${x}px`);
    card.style.setProperty('--mouse-y', `${y}px`);
};

onMounted(() => {
    fetchRecentBooks();
});
</script>

<style scoped>
.fw-black {
  font-weight: 900;
}
.cursor-pointer {
  cursor: pointer;
}

.text-accent {
  color: #ea580c !important;
}
.hover-text-accent:hover {
  color: #ea580c !important;
}
.text-orange-light {
  color: #fdba74 !important;
}
.text-warm-highlight {
  background: linear-gradient(135deg, #fb923c 0%, #f87171 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.bg-accent-subtle {
  background-color: rgba(234, 88, 12, 0.16) !important;
}
.border-accent-subtle {
  border-color: rgba(251, 146, 60, 0.35) !important;
}

.bg-accent-gradient,
.btn-accent-gradient {
  background: linear-gradient(135deg, #dc2626 0%, #ea580c 100%);
  border: none;
  color: #ffffff;
}
.btn-accent-gradient:hover {
  background: linear-gradient(135deg, #b91c1c 0%, #c2410c 100%);
  color: #ffffff;
}

.btn-outline-accent {
  color: #ea580c;
  border: 1px solid rgba(234, 88, 12, 0.4);
  background-color: #ffffff;
  transition: all 0.2s ease;
}
.btn-outline-accent:hover {
  background-color: #ea580c;
  border-color: #ea580c;
  color: #ffffff;
}

.hero-section {
  background: linear-gradient(135deg, #1c1917 0%, #292524 58%, #431407 100%);
}

.quick-search-box {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.16);
  backdrop-filter: blur(10px);
  transition: border-color 0.2s ease, background-color 0.2s ease;
}
.quick-search-box:focus-within {
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(251, 146, 60, 0.6);
}
.quick-search-box input::placeholder {
  color: rgba(255, 255, 255, 0.55);
}

.benefit-card {
  border: 1px solid #e7e5e4;
}
.benefit-icon {
  width: 54px;
  height: 54px;
}
.bg-accent-light {
  background-color: rgba(234, 88, 12, 0.1);
}
.bg-crimson-light {
  background-color: rgba(220, 38, 38, 0.1);
}
.text-crimson {
  color: #dc2626;
}
.bg-amber-light {
  background-color: rgba(245, 158, 11, 0.12);
}
.text-amber {
  color: #d97706;
}

.book-item-card:hover .book-card-overlay {
  opacity: 1 !important;
}
.book-item-card:hover .hover-zoom {
  transform: scale(1.05) rotate(1deg);
}

.banner-glass-card {
  width: 265px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25),
              inset 0 1px 1px rgba(255, 255, 255, 0.1);
}
.banner-glass-card:hover {
  transform: translateY(-6px) scale(1.03);
  border-color: rgba(234, 88, 12, 0.45);
  box-shadow: 0 20px 40px rgba(220, 38, 38, 0.28);
}

.card-glow-effect {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: rgba(234, 88, 12, 0.14);
  opacity: 0;
  transition: opacity 0.4s ease;
  pointer-events: none;
  z-index: 0;
}
.banner-glass-card:hover .card-glow-effect {
  opacity: 1;
}

.icon-wrapper {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #dc2626 0%, #f97316 100%);
  border: 1px solid rgba(255, 255, 255, 0.2);
  z-index: 2;
  position: relative;
}

.card-title-text {
  font-size: 1.25rem;
  letter-spacing: 0.05em;
  z-index: 2;
  position: relative;
}
.card-subtitle-text {
  color: #fb923c !important;
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 0.15em;
  z-index: 2;
  position: relative;
}
.card-divider {
  border-color: rgba(255, 255, 255, 0.12) !important;
  z-index: 2;
  position: relative;
}
.card-stats-container {
  z-index: 2;
  position: relative;
}
.stat-value {
  color: #ffffff;
  font-size: 12px;
}
.stat-label {
  color: rgba(255, 255, 255, 0.65);
  font-size: 10px;
}
</style>