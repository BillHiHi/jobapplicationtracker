<template>
  <div class="kanban-board row g-4 overflow-auto pb-4" style="min-height: 60vh;">
    <!-- Columns -->
    <div 
      v-for="col in columns" 
      :key="col.id" 
      class="col-md-3 min-w-300"
      @dragover.prevent
      @drop="onDrop($event, col.id)"
    >
      <div class="kanban-column h-100 rounded-3 p-3 shadow-sm border-0 transition-all">
        <!-- Header -->
        <div class="d-flex justify-content-between align-items-center mb-3 pb-2 border-bottom" 
             :style="{ borderBottomColor: col.color + ' !important' }">
          <h6 class="fw-bold m-0 text-uppercase" :style="{ color: col.color }">
            {{ col.title }}
          </h6>
          <span class="badge rounded-pill" :style="{ backgroundColor: col.bg, color: col.color }">
            {{ getJobsByColumn(col.id).length }}
          </span>
        </div>

        <!-- Cards -->
        <div 
          v-for="job in getJobsByColumn(col.id)" 
          :key="job.id" 
          class="kanban-card p-3 mb-3 bg-white rounded-3 shadow-sm border-start border-4 cursor-grab position-relative"
          :style="{ borderLeftColor: getScoreColor(job.score) + ' !important' }"
          draggable="true"
          @dragstart="onDragStart($event, job)"
          @click="$emit('edit', job)"
        >
            <div class="d-flex justify-content-between align-items-start mb-2">
                <span class="fw-bold text-dark">{{ job.company }}</span>
                <span class="badge bg-light text-dark border">{{ job.score }}/10</span>
            </div>
            <div class="small text-muted mb-2">{{ job.position }}</div>
            
            <div class="d-flex align-items-center justify-content-between mt-3 pt-2 border-top border-light">
                 <small class="text-secondary" style="font-size: 0.75rem;">
                    <i class="bi bi-calendar"></i> {{ job.deadline || 'No Deadline' }}
                 </small>
                 <!-- Quick Delete (Hover only usually, but visible for now) -->
                 <button class="btn btn-link p-0 text-danger opacity-50 hover-opacity-100" 
                         @click.stop="$emit('delete', job.id)" 
                         title="Xóa">
                     ✕
                 </button>
            </div>
        </div>

        <!-- Empty State -->
        <div v-if="getJobsByColumn(col.id).length === 0" class="text-center py-5 text-muted small fst-italic opacity-50">
            Kéo công việc vào đây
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

const emit = defineEmits(['update-stage', 'edit', 'delete']);

const columns = [
  { id: 'prep', title: 'Cần Chuẩn Bị', color: '#6c757d', bg: '#e9ecef' },
  { id: 'applied', title: 'Đã Nộp CV', color: '#0d6efd', bg: '#cfe2ff' },
  { id: 'interview', title: 'Phỏng Vấn', color: '#ffc107', bg: '#fff3cd' }, // Text dark for yellow
  { id: 'offer', title: 'Đã Có Offer', color: '#198754', bg: '#d1e7dd' }
];

// Helper to determine stage from complex status object
const getStage = (job) => {
  if (job.status.offer === 'Đã xong') return 'offer';
  if (job.status.interview1 === 'Đã xong' || job.status.interview1 === 'Đang làm' || 
      job.status.interview2 === 'Đã xong' || job.status.interview2 === 'Đang làm') return 'interview';
  if (job.status.applied === 'Đã xong') return 'applied';
  return 'prep';
};

const getJobsByColumn = (colId) => {
  return props.applications.filter(job => getStage(job) === colId);
};

const getScoreColor = (score) => {
  if (score >= 9) return '#198754';
  if (score >= 7) return '#ffc107';
  return '#dc3545';
};

// Drag & Drop Logic
const onDragStart = (evt, job) => {
  evt.dataTransfer.dropEffect = 'move';
  evt.dataTransfer.effectAllowed = 'move';
  evt.dataTransfer.setData('jobId', job.id);
};

const onDrop = (evt, colId) => {
  const jobId = parseInt(evt.dataTransfer.getData('jobId'));
  emit('update-stage', { jobId, stage: colId });
};
</script>

<style scoped>
.kanban-column {
    background-color: #f8f9fa;
    transition: background-color 0.2s;
}
.kanban-column:hover {
    background-color: #f1f3f5;
}
.kanban-card {
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: grab;
}
.kanban-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 .5rem 1rem rgba(0,0,0,.15)!important;
}
.kanban-card:active {
    cursor: grabbing;
}
.min-w-300 {
    min-width: 280px;
}
/* Scrollbar styling for horizontal scrollboard */
.kanban-board::-webkit-scrollbar {
    height: 8px;
}
.kanban-board::-webkit-scrollbar-track {
    background: #f1f1f1; 
}
.kanban-board::-webkit-scrollbar-thumb {
    background: #c1c1c1; 
    border-radius: 4px;
}
.kanban-board::-webkit-scrollbar-thumb:hover {
    background: #a8a8a8; 
}
.hover-opacity-100:hover {
    opacity: 1 !important;
}
</style>
