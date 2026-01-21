<template>
  <div class="container-fluid py-4 bg-light min-vh-100 font-sans">
    <h2 class="text-center fw-bold mb-4" style="color: #0d686d;">EZ WORK | TEMPLATE QUẢN LÝ ỨNG TUYỂN</h2>

    <div class="row mb-5 justify-content-center">
      <div class="col-md-6 bg-white p-4 rounded shadow-sm border">
        <h5 class="fw-bold text-uppercase mb-4 text-info">Tổng quan quá trình ứng tuyển</h5>
        <div v-for="stat in summaryStats" :key="stat.label" class="mb-3">
          <div class="d-flex align-items-center mb-1">
            <span class="me-2">{{ stat.icon }}</span>
            <span class="fw-bold text-primary me-3 fs-5" style="min-width: 30px;">{{ stat.value }}</span>
            <span class="small fw-bold text-secondary flex-grow-1">{{ stat.label }}</span>
          </div>
          <div class="progress" style="height: 12px;">
            <div class="progress-bar transition-all" 
                 :class="stat.color"
                 :style="{ width: (stat.value / totalJobs * 100) + '%' }"></div>
          </div>
        </div>
      </div>
    </div>

    <div class="card border-0 shadow-sm">
      <div class="table-responsive">
        <table class="table table-bordered align-middle text-center mb-0" style="font-size: 0.8rem;">
          <thead class="text-white" style="background-color: #4a90a4;">
            <tr>
              <th>STT</th>
              <th>Công ty</th>
              <th>Vị trí Công việc</th>
              <th>Chấm điểm (/10)</th>
              <th>Ghi chú</th>
              <th>Thời hạn ứng tuyển</th>
              <th>Hành động</th>
              <th>Liên hệ</th>
              <th style="background-color: #3b7383;">Tìm hiểu công việc</th>
              <th style="background-color: #3b7383;">Chuẩn bị CV?</th>
              <th style="background-color: #3b7383;">Đã nộp CV</th>
              <th style="background-color: #3b7383;">Phỏng vấn V1</th>
              <th style="background-color: #3b7383;">Phỏng vấn V2</th>
              <th style="background-color: #3b7383;">Thư mời</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(app, index) in applications" :key="app.id">
              <td>{{ index + 1 }}</td>
              <td class="fw-bold">{{ app.company }}</td>
              <td class="fw-bold">{{ app.position }}</td>
              <td :style="{ backgroundColor: getScoreBg(app.score) }">{{ app.score }}</td>
              <td><input v-model="app.note" class="form-control form-control-sm border-0 bg-transparent text-center"></td>
              <td>{{ app.deadline }}</td>
              <td class="small">{{ app.action }}</td>
              <td>{{ app.contact }}</td>
              
              <td v-for="(val, key) in app.status" :key="key" class="p-1">
                <select v-model="app.status[key]" 
                        class="form-select form-select-sm fw-bold border-0"
                        :class="getStatusClass(app.status[key])">
                  <option value="Chưa làm">Chưa làm</option>
                  <option value="Đang làm">Đang làm</option>
                  <option value="Đã xong">Đã xong</option>
                </select>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Khởi tạo dữ liệu với đầy đủ các trường như trong ảnh
const applications = ref([
  { 
    id: 1, company: 'Công ty A', position: 'Chuyên viên Marketing', score: 7, 
    note: '', deadline: '2/19/2026', action: 'Trả lời thư mời làm việc', actionDeadline: '', contact: 'Phòng Nhân sự',
    status: {
      research: 'Đã xong', // Tìm hiểu công việc
      prepareCV: 'Đã xong', // Chuẩn bị CV
      applied: 'Đã xong', // Đã nộp CV
      interview1: 'Đã xong', // Phỏng vấn vòng 1
      interview2: 'Đã xong', // Phỏng vấn vòng 2
      offer: 'Đã xong' // Thư mời làm việc
    }
  },
  { 
    id: 2, company: 'Công ty B', position: 'Chuyên viên Truyền thông', score: 8, 
    note: '', deadline: '2/19/2026', action: 'Chuẩn bị phỏng vấn', actionDeadline: '', contact: 'Giám đốc Truyền thông',
    status: {
      research: 'Đã xong', prepareCV: 'Đã xong', applied: 'Đã xong',
      interview1: 'Chưa làm', interview2: 'Chưa làm', offer: 'Chưa làm'
    }
  },
  // Thêm các dữ liệu mẫu khác ở đây...
]);

// Logic thống kê tự động cập nhật
const totalJobs = computed(() => applications.value.length);

const summaryStats = computed(() => [
  { 
    label: 'Số công việc đang cân nhắc', 
    value: applications.value.length, 
    icon: '🔍', color: 'bg-primary' 
  },
  { 
    label: 'Số công việc đã tìm hiểu', 
    value: applications.value.filter(a => a.status.research === 'Đã xong').length, 
    icon: '🔎', color: 'bg-info' 
  },
  { 
    label: 'Số công việc đã nộp CV/ Thư giới thiệu', 
    value: applications.value.filter(a => a.status.applied === 'Đã xong').length, 
    icon: '📄', color: 'bg-success' 
  },
  { 
    label: 'Số công việc đã phỏng vấn', 
    value: applications.value.filter(a => a.status.interview1 === 'Đã xong').length, 
    icon: '💻', color: 'bg-warning' 
  },
  { 
    label: 'Số công việc nhận được lời mời làm việc', 
    value: applications.value.filter(a => a.status.offer === 'Đã xong').length, 
    icon: '✅', color: 'bg-success' 
  }
]);

// Hàm xử lý màu sắc cho Select
const getStatusClass = (status) => {
  if (status === 'Đã xong') return 'bg-success text-white';
  if (status === 'Đang làm') return 'bg-warning text-dark';
  return 'bg-secondary text-white opacity-50';
};

// Hàm xử lý màu cho cột Điểm
const getScoreBg = (score) => {
  if (score >= 9) return '#a2cfbb'; // Xanh đậm
  if (score >= 8) return '#c5e0d1'; // Xanh vừa
  return '#fce4bc'; // Vàng nhạt
};
</script>

<style scoped>
/* Hiệu ứng mượt mà khi thanh progress thay đổi */
.transition-all {
  transition: width 0.5s ease-in-out;
}

/* Tùy chỉnh select để giống nút trong ảnh */
.form-select {
  border-radius: 20px;
  text-align: center;
  padding-right: 1rem;
  background-position: right 0.3rem center;
}

/* Table header text vertical align */
th {
  vertical-align: middle;
  border-color: #ffffff33 !important;
}
</style>