<template>
  <div class="container-fluid py-4 min-vh-100 font-sans" style="background-color: #f0f2f5;">
    
    <!-- Top Bar -->
    <div class="d-flex justify-content-between align-items-center mb-4 px-2">
       <div>
         <h2 class="fw-bold m-0" style="color: #0d686d;">EZ WORK | TRACKER</h2>
         <p class="text-muted small m-0">Quản lý hành trình tìm việc hiệu quả</p>
       </div>
       
       <div class="d-flex gap-3 align-items-center">
         <!-- View Toggle -->
         <div class="btn-group shadow-sm bg-white rounded-pill p-1" role="group">
           <input type="radio" class="btn-check" name="viewmode" id="listview" :value="false" v-model="isBoardView">
           <label class="btn btn-sm rounded-pill px-3 fw-bold" :class="!isBoardView ? 'btn-primary' : 'btn-light text-muted'" for="listview">
             <i class="bi bi-list-ul"></i> Danh Sách
           </label>

           <input type="radio" class="btn-check" name="viewmode" id="boardview" :value="true" v-model="isBoardView">
           <label class="btn btn-sm rounded-pill px-3 fw-bold" :class="isBoardView ? 'btn-primary' : 'btn-light text-muted'" for="boardview">
             <i class="bi bi-kanban"></i> Kanban
           </label>
         </div>

         <button class="btn btn-success fw-bold shadow-sm rounded-pill px-4" @click="openAddModal">
           <span class="fs-5 align-middle me-1">+</span> Tạo Mới
         </button>
       </div>
    </div>
    
    <!-- Summary Stats (Always visible) -->
    <JobStats :applications="applications" />

    <!-- Main Content Area -->
    <transition name="fade" mode="out-in">
      <div v-if="!isBoardView" key="list">
        <JobTable 
          :applications="applications" 
          @edit="openEditModal" 
          @delete="confirmDelete" 
        />
      </div>
      <div v-else key="board">
        <JobKanban 
          :applications="applications" 
          @edit="openEditModal" 
          @delete="confirmDelete" 
          @update-stage="handleStageUpdate"
        />
      </div>
    </transition>

    <!-- Modal -->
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
import JobKanban from './components/JobKanban.vue';

const applications = ref([]);
const showModal = ref(false);
const currentJob = ref(null);
const isBoardView = ref(false);

// Dữ liệu mẫu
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

watch(applications, (newVal) => {
  localStorage.setItem('job_tracker_data', JSON.stringify(newVal));
}, { deep: true });

const openAddModal = () => {
  currentJob.value = null;
  showModal.value = true;
};

const openEditModal = (job) => {
  currentJob.value = job;
  showModal.value = true;
};

const handleSave = (jobData) => {
  if (currentJob.value) {
    const index = applications.value.findIndex(a => a.id === currentJob.value.id);
    if (index !== -1) {
      applications.value[index] = { ...jobData, id: currentJob.value.id };
    }
  } else {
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

// Update status based on Kanban drop
const handleStageUpdate = ({ jobId, stage }) => {
  const job = applications.value.find(j => j.id === jobId);
  if (!job) return;

  // Logic to "upgrade" status based on dropped column
  // This is a simplification. Ideally, we should set specific fields.
  const newStatus = { ...job.status };
  
  if (stage === 'prep') {
    // Reset advanced stages
    newStatus.applied = 'Chưa làm';
    newStatus.interview1 = 'Chưa làm';
    newStatus.offer = 'Chưa làm';
  } else if (stage === 'applied') {
    newStatus.research = 'Đã xong';
    newStatus.prepareCV = 'Đã xong';
    newStatus.applied = 'Đã xong';
    newStatus.interview1 = 'Chưa làm'; // Reset future
     newStatus.offer = 'Chưa làm';
  } else if (stage === 'interview') {
    newStatus.research = 'Đã xong';
    newStatus.prepareCV = 'Đã xong';
    newStatus.applied = 'Đã xong';
    newStatus.interview1 = 'Đang làm'; // Start interview
     newStatus.offer = 'Chưa làm';
  } else if (stage === 'offer') {
     newStatus.research = 'Đã xong';
    newStatus.prepareCV = 'Đã xong';
    newStatus.applied = 'Đã xong';
    newStatus.interview1 = 'Đã xong';
    newStatus.offer = 'Đã xong';
  }

  job.status = newStatus;
};
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>