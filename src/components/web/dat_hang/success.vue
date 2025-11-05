<template>
    <div class="container text-center mt-5">
      <div class="card shadow-lg p-4">
        <i class="fa-solid fa-circle-check text-success" style="font-size: 50px;"></i>
        <h2 class="mt-3 text-success">Đặt Hàng Thành Công!</h2>
        <p class="mt-2">Cảm ơn bạn đã mua hàng. Chúng tôi sẽ sớm giao hàng đến bạn.</p>
        <router-link to="/" class="btn btn-primary mt-3">Về Trang Chủ</router-link>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    name: "OrderSuccessPage"
  };
  </script>
  
  <style>
  .container {
    max-width: 600px;
    margin: auto;
  }
  .card {
    border-radius: 10px;
  }
  </style>
  