<template>
  <div class="container-fluid py-4 bg-light min-vh-100 font-sans">
    <div class="d-flex justify-content-between align-items-center mb-4">
       <h2 class="fw-bold m-0" style="color: #0d686d;">EZ WORK | TRACKER</h2>
       <button class="btn btn-primary fw-bold shadow-sm" @click="openAddModal">
         <i class="bi bi-plus-lg"></i> + Thêm Công Việc
       </button>
    </div>
    
    <JobStats :applications="applications" />

    <JobTable 
      :applications="applications" 
      @edit="openEditModal" 
      @delete="confirmDelete" 
    />

    <JobFormModal 
      :visible="showModal" 
      :editingJob="currentJob" 
      @save="handleSave" 
      @close="showModal = false" 
    />
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import JobStats from './components/JobStats.vue';
import JobTable from './components/JobTable.vue';
import JobFormModal from './components/JobFormModal.vue';

const applications = ref([]);
const showModal = ref(false);
const currentJob = ref(null);

// Dữ liệu mẫu ban đầu
const sampleData = [
  { 
    id: 1, company: 'Công ty A', position: 'Chuyên viên Marketing', score: 7, 
    note: '', deadline: '2/19/2026', action: 'Trả lời thư mời làm việc', contact: 'Phòng Nhân sự',
    status: {
      research: 'Đã xong', prepareCV: 'Đã xong', applied: 'Đã xong',
      interview1: 'Đã xong', interview2: 'Đã xong', offer: 'Đã xong'
    }
  },
  { 
    id: 2, company: 'Công ty B', position: 'Chuyên viên Truyền thông', score: 8, 
    note: '', deadline: '2/19/2026', action: 'Chuẩn bị phỏng vấn', contact: 'Giám đốc Truyền thông',
    status: {
      research: 'Đã xong', prepareCV: 'Đã xong', applied: 'Đã xong',
      interview1: 'Chưa làm', interview2: 'Chưa làm', offer: 'Chưa làm'
    }
  }
];

// Load settings from localStorage
onMounted(() => {
  const saved = localStorage.getItem('job_tracker_data');
  if (saved) {
    try {
      applications.value = JSON.parse(saved);
    } catch (e) {
      console.error('Lỗi đọc data, fallback về mẫu', e);
      applications.value = sampleData;
    }
  } else {
    applications.value = sampleData;
  }
});

// Auto save whenever applications changes
watch(applications, (newVal) => {
  localStorage.setItem('job_tracker_data', JSON.stringify(newVal));
}, { deep: true });

const openAddModal = () => {
  currentJob.value = null; // New job mode
  showModal.value = true;
};

const openEditModal = (job) => {
  currentJob.value = job; // Edit mode
  showModal.value = true;
};

const handleSave = (jobData) => {
  if (currentJob.value) {
    // Update existing
    const index = applications.value.findIndex(a => a.id === currentJob.value.id);
    if (index !== -1) {
      // Keep ID, update rest
      applications.value[index] = { ...jobData, id: currentJob.value.id };
    }
  } else {
    // Add new (generate ID)
    const newId = applications.value.length > 0 ? Math.max(...applications.value.map(a => a.id)) + 1 : 1;
    applications.value.push({ ...jobData, id: newId });
  }
  showModal.value = false;
};

const confirmDelete = (jobId) => {
  if (confirm('Bạn có chắc chắn muốn xóa công việc này?')) {
    applications.value = applications.value.filter(a => a.id !== jobId);
  }
};
</script>

<style>
/* Global styles can stay here or in style.css */
</style>