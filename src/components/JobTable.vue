<template>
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
            <th>Hành động tiếp theo</th>
            <th style="width: 100px;">Thao tác</th> <!-- New Column -->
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
            
            <!-- Actions Column -->
             <td>
              <button class="btn btn-sm btn-outline-primary me-1 border-0" @click="$emit('edit', app)" title="Sửa">
                <i class="bi bi-pencil-square"></i> Sửa
              </button>
              <button class="btn btn-sm btn-outline-danger border-0" @click="$emit('delete', app.id)" title="Xóa">
                <i class="bi bi-trash"></i>
              </button>
            </td>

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
          <tr v-if="applications.length === 0">
             <td colspan="15" class="text-center py-4 text-muted">
                ưa có dữ liệu. Hãy thêm công việc mới!
             </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
defineProps({
  applications: {
    type: Array,
    required: true
  }
});

defineEmits(['edit', 'delete']);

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
/* Tùy chỉnh select để giống nút trong ảnh */
.form-select {
  border-radius: 20px;
  text-align: center;
  padding-right: 1rem;
  background-position: right 0.3rem center;
  font-size: 0.75rem; 
  cursor: pointer;
}

/* Table header text vertical align */
th {
  vertical-align: middle;
  border-color: #ffffff33 !important;
  white-space: nowrap;
}

td {
    vertical-align: middle;
}
</style>
