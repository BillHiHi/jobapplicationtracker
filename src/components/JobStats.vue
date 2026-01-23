<template>
  <div class="row mb-5 justify-content-center">
    <div class="col-md-6 bg-white p-4 rounded shadow-sm border">
      <h5 class="fw-bold text-uppercase mb-4 text-info">Tổng quan quá trình ứng tuyển</h5>
      <div v-for="stat in stats" :key="stat.label" class="mb-3">
        <div class="d-flex align-items-center mb-1">
          <span class="me-2">{{ stat.icon }}</span>
          <span class="fw-bold text-primary me-3 fs-5" style="min-width: 30px;">{{ stat.value }}</span>
          <span class="small fw-bold text-secondary flex-grow-1">{{ stat.label }}</span>
        </div>
        <div class="progress" style="height: 12px;">
          <div class="progress-bar transition-all" 
               :class="stat.color"
               :style="{ width: (totalJobs > 0 ? (stat.value / totalJobs * 100) : 0) + '%' }"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  applications: {
    type: Array,
    required: true
  }
});

const totalJobs = computed(() => props.applications.length);

const stats = computed(() => [
  { 
    label: 'Số công việc đang cân nhắc', 
    value: props.applications.length, 
    icon: '🔍', color: 'bg-primary' 
  },
  { 
    label: 'Số công việc đã tìm hiểu', 
    value: props.applications.filter(a => a.status.research === 'Đã xong').length, 
    icon: '🔎', color: 'bg-info' 
  },
  { 
    label: 'Số công việc đã nộp CV/ Thư giới thiệu', 
    value: props.applications.filter(a => a.status.applied === 'Đã xong').length, 
    icon: '📄', color: 'bg-success' 
  },
  { 
    label: 'Số công việc đã phỏng vấn', 
    value: props.applications.filter(a => a.status.interview1 === 'Đã xong').length, 
    icon: '💻', color: 'bg-warning' 
  },
  { 
    label: 'Số công việc nhận được lời mời làm việc', 
    value: props.applications.filter(a => a.status.offer === 'Đã xong').length, 
    icon: '✅', color: 'bg-success' 
  }
]);
</script>

<style scoped>
.transition-all {
  transition: width 0.5s ease-in-out;
}
</style>
