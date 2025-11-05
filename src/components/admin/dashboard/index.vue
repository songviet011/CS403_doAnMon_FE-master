<template>
  <div ref="pdfContent">
    <!-- Thống kê -->
    <div class="row row-cols-1 row-cols-md-2 row-cols-xl-4 mt-5">
      <!-- Total Orders -->
      <div class="col">
        <div class="card radius-10 border-start border-0 border-3 border-info">
          <div class="card-body d-flex align-items-center">
            <div>
              <p class="mb-0 text-secondary">Total Orders</p>
              <h4 class="my-1 text-info">{{ list_dashboard.totalOrders }}</h4>
            </div>
            <div class="widgets-icons-2 rounded-circle bg-gradient-scooter text-white ms-auto">
              <i class="bx bxs-cart"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Total Revenue -->
      <div class="col">
        <div class="card radius-10 border-start border-0 border-3 border-danger">
          <div class="card-body d-flex align-items-center">
            <div>
              <p class="mb-0 text-secondary">Total Revenue</p>
              <h4 class="my-1 text-danger">{{ formatMoney(list_dashboard.totalRevenue) }}</h4>
            </div>
            <div class="widgets-icons-2 rounded-circle bg-gradient-bloody text-white ms-auto">
              <i class="bx bxs-wallet"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Bounce Rate -->
      <div class="col">
        <div class="card radius-10 border-start border-0 border-3 border-success">
          <div class="card-body d-flex align-items-center">
            <div>
              <p class="mb-0 text-secondary">Bounce Rate</p>
              <h4 class="my-1 text-success">{{ list_dashboard.bounceRate }}%</h4>
            </div>
            <div class="widgets-icons-2 rounded-circle bg-gradient-ohhappiness text-white ms-auto">
              <i class="bx bxs-bar-chart-alt-2"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- Total Customers -->
      <div class="col">
        <div class="card radius-10 border-start border-0 border-3 border-warning">
          <div class="card-body d-flex align-items-center">
            <div>
              <p class="mb-0 text-secondary">Total Customers</p>
              <h4 class="my-1 text-warning">{{ list_dashboard.totalCustomers }}</h4>
            </div>
            <div class="widgets-icons-2 rounded-circle bg-gradient-blooker text-white ms-auto">
              <i class="bx bxs-group"></i>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Download PDF -->
    <div class="text-end mt-3">
      <button class="btn btn-primary" @click="downloadPDF">
        <i class="fa-solid fa-download"></i> Download PDF
      </button>
    </div>

    <!-- Chart -->
    <div class="card radius-10 mt-4">
      <div class="card-body">
        <div class="chart-container-1">
          <canvas id="chart1"></canvas>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import { jsPDF } from "jspdf";
import html2canvas from "html2canvas";
import { Chart, registerables } from "chart.js";

Chart.register(...registerables);

export default {
  data() {
    return {
      list_dashboard: {
        totalOrders: 0,
        totalRevenue: 0,
        totalCustomers: 0,
        bounceRate: 0,
        sales: []
      },
      chart: null,
    };
  },
  mounted() {
    this.loadData();
  },
  methods: {
    async loadData() {
      try {
        const res = await axios.get("http://127.0.0.1:8000/api/admin/dashboard/data");
        this.list_dashboard = res.data.data;
        this.$nextTick(() => this.renderChart()); // đảm bảo DOM có canvas rồi mới vẽ
      } catch (err) {
        console.error("Lỗi khi tải dashboard:", err);
      }
    },

    renderChart() {
      const ctx = document.getElementById("chart1");
      if (!ctx) return;

      if (this.chart) this.chart.destroy();

      this.chart = new Chart(ctx.getContext("2d"), {
        type: "bar",
        data: {
          labels: this.list_dashboard.sales.map(s => s.ngay),
          datasets: [
            {
              type: "bar",
              label: "Số đơn hàng",
              data: this.list_dashboard.sales.map(s => s.so_don),
              backgroundColor: "rgba(20,171,239,0.6)",
              borderColor: "#14abef",
              borderWidth: 1,
              borderRadius: 6,
              yAxisID: "y",
            },
            {
              type: "line",
              label: "Doanh thu (VND)",
              data: this.list_dashboard.sales.map(s => s.tong_tien),
              borderColor: "#ff6b6b",
              backgroundColor: "rgba(255,107,107,0.2)",
              borderWidth: 3,
              tension: 0.3,
              fill: true,
              yAxisID: "y1",
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: "index", intersect: false },
          plugins: {
            legend: { position: "top" },
            tooltip: {
              callbacks: {
                label: (ctx) => {
                  if (ctx.dataset.label.includes("Doanh thu")) {
                    return this.formatMoney(ctx.raw);
                  }
                  return `${ctx.raw} đơn`;
                }
              }
            }
          },
          scales: {
            x: {
              grid: { drawBorder: false, color: "rgba(0,0,0,0.05)" },
            },
            y: {
              beginAtZero: true,
              title: { display: true, text: "Số đơn hàng" },
              grid: { color: "rgba(0,0,0,0.05)" },
            },
            y1: {
              beginAtZero: true,
              position: "right",
              title: { display: true, text: "Doanh thu (VND)" },
              grid: { drawOnChartArea: false },
              ticks: { callback: v => this.formatMoney(v) }
            }
          }
        }
      });
    },

    async downloadPDF() {
      const doc = new jsPDF("p", "mm", "a4");
      const pdfContent = this.$refs.pdfContent;

      const canvas = await html2canvas(pdfContent, { scale: 2 });
      const imgData = canvas.toDataURL("image/png");
      const imgWidth = 210; // A4 width
      const pageHeight = 297; // A4 height
      const imgHeight = (canvas.height * imgWidth) / canvas.width;

      let heightLeft = imgHeight;
      let position = 0;

      // Trang đầu
      doc.addImage(imgData, "PNG", 0, position, imgWidth, imgHeight);
      heightLeft -= pageHeight;

      // Nếu dài hơn 1 trang thì add thêm
      while (heightLeft > 0) {
        position = heightLeft - imgHeight;
        doc.addPage();
        doc.addImage(imgData, "PNG", 0, position, imgWidth, imgHeight);
        heightLeft -= pageHeight;
      }

      doc.save("dashboard-report.pdf");
    },

    formatMoney(v) {
      return new Intl.NumberFormat("vi-VN", { style: "currency", currency: "VND" }).format(v || 0);
    },
  },
};
</script>

<style>
.chart-container-1 {
  width: 100%;
  height: 350px; /* giữ tỷ lệ */
}
</style>
