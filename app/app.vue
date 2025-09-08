<template>
  <div>
    <NuxtWelcome />
    <div style="margin: 20px; text-align: center;">
      <button 
        @click="configureApp"
        style="
          background-color: #007bff;
          color: white;
          border: none;
          padding: 12px 24px;
          border-radius: 6px;
          cursor: pointer;
          font-size: 16px;
          transition: background-color 0.3s;
        "
        @mouseover="$event.target.style.backgroundColor='#0056b3'"
        @mouseout="$event.target.style.backgroundColor='#007bff'"
      >
        Cấu hình ứng dụng
      </button>
    </div>
  </div>
</template>

<script setup>
const configureApp = async () => {
  // Chỉ chạy trên client-side
  if (process.client) {
    const { configUIApp } = await import('x-app-sdk');
    
    const config = {
      title: 'Tên ứng dụng',
      showHeader: true,
      backgroundColor: '#ffffff'
    };

    try {
      const response = await configUIApp(config);
      console.log('Cấu hình thành công:', response);
    } catch (error) {
      console.error('Lỗi cấu hình:', error);
    }
  }
};
</script>
