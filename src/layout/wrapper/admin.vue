<template>
  <div class="wrapper">
    <div class="row">
      <div class="d-flex vh-100">
        <!-- Sidebar -->
        <div class="sidebar col-lg-2 col-md-12 d-flex flex-column p-3">
          <!-- Logo -->
          <h4 class="brand d-flex align-items-center mb-4">
            <span class="logo-text fw-bold ms-2 fa-solid fa-cart-shopping fa-bounce"> SHOP CS403</span>
          </h4>

          <nav class="nav flex-column">
            <!-- Nhóm Dashboard + Thống kê -->
            <li class="nav-item dropdown">
              <a
                class="nav-link dropdown-toggle"
                href="#"
                data-bs-toggle="collapse"
                data-bs-target="#collapseThongKe"
                role="button"
                aria-expanded="false"
              >
                <i class="fa-solid fa-chart-simple me-2"></i> Thống kê
              </a>
              <ul class="collapse ms-3" id="collapseThongKe">
                <li>
                  <router-link class="nav-link sub-item" to="/admin/dashboard">
                    <i class="fa-solid fa-coins me-2"></i> Doanh thu
                  </router-link>
                </li>
                <li>
                  <router-link class="nav-link sub-item" to="/admin/thong-ke">
                    <i class="fa-solid fa-user-group me-2"></i> Khách hàng
                  </router-link>
                </li>
              </ul>
            </li>

            <!-- Các mục khác -->
            <router-link class="nav-link" to="/admin/products">
              <i class="fa-solid fa-box-open me-2"></i> Sản phẩm
            </router-link>

            <router-link class="nav-link" to="/admin/account">
              <i class="fa-solid fa-user-lock me-2"></i> Admin Account
            </router-link>

            <router-link class="nav-link" to="/admin/user-account">
              <i class="fa-solid fa-users me-2"></i> User Account
            </router-link>

            <router-link class="nav-link" to="/admin/orders">
              <i class="fa-solid fa-truck-fast me-2"></i> Đơn hàng
            </router-link>

            <router-link class="nav-link" to="/admin/voucher">
              <i class="fa-solid fa-ticket me-2"></i> Mã giảm giá
            </router-link>

            <router-link class="nav-link" to="/admin/addproduct">
              <i class="fa-solid fa-plus me-2"></i> Thêm sản phẩm
            </router-link>
          </nav>

          <button class="btn btn-outline-danger mt-auto mb-5" @click="Logout">
            <i class="fa-solid fa-right-from-bracket me-2"></i> Đăng xuất
          </button>
        </div>

        <!-- Main content -->
        <div class="col-lg-10 col-md-12 main-content">
          <router-view></router-view>
        </div>
      </div>
    </div>

    <footer class="page-footer">
      <p class="mb-0">© 2025 Nhóm 4 - CS403S.</p>
    </footer>
  </div>
</template>

<script>
import axios from "axios";

export default {
  methods: {
    Logout() {
      console.log("Bắt đầu logout...");
      axios
        .post(
          "http://127.0.0.1:8000/api/admin/logout",
          {},
          {
            headers: {
              Authorization: "Bearer " + localStorage.getItem("admin_login"),
            },
          }
        )
        .then((res) => {
          console.log("Response từ server:", res.data);
          if (res.data.status) {
            this.$toast.success("Đăng xuất thành công!");
            localStorage.removeItem("admin_login");
            localStorage.removeItem("admin_data");
            this.$router.push("/admin/dang-nhap");
          } else {
            this.$toast.error("Đăng xuất thất bại!");
          }
        })
        .catch((err) => {
          console.error("Lỗi:", err);
          this.$toast.error("Có lỗi xảy ra, vui lòng thử lại!");
        });
    },
  },
};
</script>

<style scoped>
/* === Sidebar === */
.sidebar {
  background: #fff7f0;
  border-right: 1px solid #ffd7b3;
  min-height: 100vh;
}

/* Logo */
.logo-icon {
  color: #ff7f00;
  font-size: 26px;
}

.logo-text {
  color: #ff7f00;
  font-size: 20px;
}

/* Brand spacing */
.brand {
  display: flex;
  align-items: center;
}

/* Link styles */
.sidebar .nav-link {
  color: #333;
  padding: 10px 15px;
  margin: 4px 0;
  border-radius: 8px;
  transition: all 0.2s ease;
  font-size: 15px;
  text-decoration: none;
}

/* Hover + active */
.sidebar .nav-link:hover,
.router-link-active {
  background: #ff7f00;
  color: white !important;
}

/* Sub-items trong thống kê */
.sub-item {
  font-size: 14px;
  padding-left: 30px !important;
}

.sidebar .nav-link i {
  width: 20px;
  text-align: center;
}

/* Main content */
.main-content {
  padding: 20px;
  background: #fff;
}

/* Footer */
.page-footer {
  text-align: center;
  padding: 10px;
  background: #ff7f00;
  color: white;
  font-weight: 500;
}
</style>
