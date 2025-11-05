<template>
  <div class="row">
    <div class="col-lg-12 col-md-12">
      <!-- Thanh cảnh báo -->
      <div
        class="alert alert-warning text-center fw-bold overflow-hidden position-relative"
        role="alert"
        style="height: 40px; padding-top: 10px"
      >
        <div class="moving-text position-absolute w-100">
          🎉 Giảm giá đặc biệt mừng năm mới! Mua sắm ngay để nhận ưu đãi! 🎉
        </div>
      </div>
      <div
        id="carouselExampleControlsNoTouching"
        class="carousel slide"
        data-bs-touch="false"
        data-bs-ride="carousel"
        data-bs-interval="3000"
      >
        <div class="carousel-inner">
          <div class="carousel-item active">
            <img
              src="https://cdnv2.tgdd.vn/mwg-static/tgdd/Banner/8f/04/8f0489b955b6830ca76cf81d88c637b1.png"
              class="d-block w-100"
              alt="..."
            />
          </div>
          <div class="carousel-item">
            <img
              src="https://cdnv2.tgdd.vn/mwg-static/tgdd/Banner/e9/72/e97258857dd1a20dbc78830d2c2c331c.jpg"
              class="d-block w-100"
              alt="..."
            />
          </div>
          <div class="carousel-item">
            <img
              src="https://cdnv2.tgdd.vn/mwg-static/tgdd/Banner/05/5b/055b9ec5647886f88b0b64f14b1b5971.png"
              class="d-block w-100"
              alt="..."
            />
          </div>
        </div>
        <button
          class="carousel-control-prev"
          type="button"
          data-bs-target="#carouselExampleControlsNoTouching"
          data-bs-slide="prev"
        >
          <span class="carousel-control-prev-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Previous</span>
        </button>
        <button
          class="carousel-control-next"
          type="button"
          data-bs-target="#carouselExampleControlsNoTouching"
          data-bs-slide="next"
        >
          <span class="carousel-control-next-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Next</span>
        </button>
      </div>
    </div>
  </div>

  <div class="container-fluid mt-3">
    <div class="row row-cols-2 row-cols-md-3 row-cols-lg-4 mt-4">
      <div
        class="col-md-3 col-sm-6 col-6 mb-4"
        v-for="(product, index) in list_products"
        :key="index"
      >
        <div
          class="card product-card shadow-sm border-0 rounded animate__animated animate__fadeIn"
        >
          <!-- Ribbon giảm giá -->
          <div class="ribbon">Giảm 10%</div>
          <div class="card-body text-center">
            <img
              :src="product.images"
              loading="lazy"
              alt=""
              class="img-fluid rounded product-image"
            />
            <h5 class="mt-3">{{ product.title }}</h5>
            <p
              v-if="product.old_price"
              class="text-muted text-decoration-line-through"
            >
              {{ formatVND(product.old_price) }}
            </p>
            <p class="text-danger fw-bold">
              Giá: {{ formatVND(product.price) }}
            </p>
            <button class="btn btn-primary btn-buy">Mua ngay</button>
          </div>
        </div>
      </div>
    </div>
    <!-- Thêm Chat Box -->
    <div class="row mt-5">
      <div class="col-lg-12">
        <ChatBox />
      </div>
    </div>
  </div>

  <div class="news-section bg-white py-4">
    <div class="container">
      <div class="section-title text-center mb-4">
        <h2>Tin tức mới nhất</h2>
      </div>

      <div class="row row-cols-1 row-cols-md-3 g-4">
        <div class="col" v-for="(news, index) in news_list" :key="index">
          <div class="card h-100 d-flex flex-column">
            <div class="ratio" style="--bs-aspect-ratio: 100%">
              <img
                :src="news.img"
                class="card-img-top"
                :alt="news.title"
                style="object-fit: cover"
              />
            </div>
            <div class="card-body d-flex flex-column">
              <h5 class="card-title text-center">{{ news.title }}</h5>
              <p class="card-text flex-grow-1">{{ news.desc }}</p>
              <small class="text-muted">{{ news.date }}</small>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import ChatBox from "../../chat/ChatBox.vue";

export default {
  components: {
    ChatBox,
  },
  data() {
    return {
      list_products: [],
      news_list: [
        {
          img: "https://cdnv2.tgdd.vn/mwg-static/tgdd/Products/Images/42/342679/iphone-17-pro-max-cam-5-638947383188256961-750x500.jpg",
          title: "IPhone 17 Series",
          desc: "Siêu phẩm iPhone 17 với camera cải tiến và hiệu năng vượt trội, mang đến trải nghiệm người dùng đỉnh cao.",
          date: "28/02/2025",
        },
        {
          img: "https://cafefcdn.com/203337114487263232/2022/1/13/-1642085539868127292683.jpg",
          title: "ROG Flow Z13",
          desc: "Laptop ROG Flow Z13 với thiết kế 2 trong 1 độc đáo, hiệu năng mạnh mẽ và khả năng chơi game đỉnh cao.",
          date: "28/02/2025",
        },
        {
          img: "https://d2lfcsub12kx0l.cloudfront.net/tw/article/img/202306/2023062104472178852_ExtraLargeSize-640x640.jpg",
          title: "Galaxy Tab S9 Series",
          desc: "Máy tính bảng Galaxy Tab S9 Series với màn hình sắc nét, hiệu năng mạnh mẽ và trải nghiệm giải trí tuyệt vời.",
          date: "28/02/2025",
        },
      ],
    };
  },
  mounted() {
    this.loadData();
    this.$nextTick(() => {
      const myCarousel = document.querySelector(
        "#carouselExampleControlsNoTouching"
      );
      if (myCarousel) {
        const carousel = new bootstrap.Carousel(myCarousel, {
          interval: 5000, // 5 giây
          ride: "carousel", // tự động chạy
          pause: false, // không dừng khi rê chuột
          touch: false, // tắt vuốt
        });
      }
    });
  },
  methods: {
    formatVND(number) {
      return new Intl.NumberFormat("vi-VI", {
        style: "currency",
        currency: "VND",
      }).format(number);
    },
    loadData() {
      axios
        .get("http://127.0.0.1:8000/api/customer/danh-muc/data")
        .then((res) => {
          this.list_products = res.data.data;
        })
        .catch((error) => {
          console.error("Lỗi khi tải dữ liệu sản phẩm:", error);
        });
    },
  },
};
</script>

<style>
.moving-text {
  white-space: nowrap;
  animation: moveText 15s linear infinite;
}

@keyframes moveText {
  0% {
    transform: translateX(100%);
  }

  100% {
    transform: translateX(-100%);
  }
}

.product-card {
  transition: transform 0.3s, box-shadow 0.3s;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.product-card:hover {
  transform: scale(1.05);
  box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.1);
}

.product-card .card-body {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  justify-content: space-between;
  height: 100%;
}

.product-image {
  width: 120px;
  height: 120px;
  object-fit: cover;
  transition: transform 0.3s ease-in-out;
}

.product-image:hover {
  transform: scale(1.1);
}

.btn-buy {
  background: #ff5722;
  border: none;
  transition: background 0.3s;
}

.btn-buy:hover {
  background: #e64a19;
}

.btn-buy:active {
  transform: scale(0.95);
}

.animate__fadeIn {
  animation: fadeIn 0.8s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.section-title h2 {
  font-size: 24px;
  font-weight: bold;
  color: #333;
}

.news-item:hover {
  transform: translateY(-5px);
}

.news-content a:hover {
  color: #ff5722;
}

/* Ribbon chính */
.ribbon {
  position: absolute;
  top: 12px;
  left: -8px;
  background: linear-gradient(45deg, #ff416c, #ff4b2b);
  /* Màu gradient */
  color: #fff;
  padding: 6px 20px;
  font-size: 14px;
  font-weight: bold;
  text-transform: uppercase;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.15);
  /* Hiệu ứng đổ bóng */
  transform: rotate(-20deg);
  /* Xoay nhẹ ribbon */
  border-radius: 4px;
  z-index: 10;
}

/* Biến thể Ribbon kiểu đánh dấu góc */
.ribbon-corner {
  width: 70px;
  height: 70px;
  position: absolute;
  top: -5px;
  left: -5px;
  background: #ff9800;
  color: #fff;
  text-align: center;
  line-height: 70px;
  font-size: 16px;
  font-weight: bold;
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0 50%);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .btn-group {
    display: block;
    width: 100%;
  }

  .btn-group .btn {
    width: 100%;
    text-align: left;
  }

  .product-image {
    width: 100%;
    height: auto;
  }
}
</style>
