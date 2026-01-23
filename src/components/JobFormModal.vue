<template>
  <div v-if="visible" class="modal fade show" tabindex="-1" style="display: block; background-color: rgba(0,0,0,0.5);" aria-modal="true" role="dialog">
    <div class="modal-dialog modal-lg">
      <div class="modal-content">
        <div class="modal-header bg-light">
          <h5 class="modal-title fw-bold text-primary">
            {{ isEditing ? 'Cập nhật công việc' : 'Thêm công việc mới' }}
          </h5>
          <button type="button" class="btn-close" @click="$emit('close')"></button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="save">
            <div class="row g-3">
              <!-- Basic Info -->
              <div class="col-md-6">
                <label class="form-label fw-bold">Tên công ty <span class="text-danger">*</span></label>
                <input v-model="form.company" type="text" class="form-control" required placeholder="VD: Google">
              </div>
              <div class="col-md-6">
                <label class="form-label fw-bold">Vị trí <span class="text-danger">*</span></label>
                <input v-model="form.position" type="text" class="form-control" required placeholder="VD: Senior Dev">
              </div>
              
              <div class="col-md-4">
                <label class="form-label fw-bold">Điểm đánh giá (1-10)</label>
                <input v-model.number="form.score" type="number" min="0" max="10" class="form-control">
              </div>
              <div class="col-md-4">
                <label class="form-label fw-bold">Thời hạn</label>
                <input v-model="form.deadline" type="text" class="form-control" placeholder="dd/mm/yyyy">
              </div>
               <div class="col-md-4">
                <label class="form-label fw-bold">Liên hệ</label>
                <input v-model="form.contact" type="text" class="form-control" placeholder="Email/SĐT">
              </div>

              <div class="col-12">
                <label class="form-label fw-bold">Hành động tiếp theo</label>
                <input v-model="form.action" type="text" class="form-control" placeholder="VD: Chuẩn bị CV">
              </div>
               <div class="col-12">
                <label class="form-label fw-bold">Ghi chú</label>
                <textarea v-model="form.note" class="form-control" rows="2"></textarea>
              </div>

              <!-- Status Info -->
              <div class="col-12 mt-4">
                <h6 class="fw-bold text-info border-bottom pb-2">Trạng thái ứng tuyển</h6>
                <div class="row g-2">
                    <div v-for="(label, key) in statusLabels" :key="key" class="col-md-4">
                        <label class="form-label small mb-1">{{ label }}</label>
                        <select v-model="form.status[key]" class="form-select form-select-sm">
                             <option value="Chưa làm">Chưa làm</option>
                            <option value="Đang làm">Đang làm</option>
                            <option value="Đã xong">Đã xong</option>
                        </select>
                    </div>
                </div>
              </div>
            </div>
          </form>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-secondary" @click="$emit('close')">Hủy</button>
          <button type="button" class="btn btn-primary" @click="save">
            {{ isEditing ? 'Lưu thay đổi' : 'Thêm mới' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed, reactive } from 'vue';

const props = defineProps({
  visible: Boolean,
  editingJob: Object
});

const emit = defineEmits(['save', 'close']);

const statusLabels = {
  research: 'Tìm hiểu công việc',
  prepareCV: 'Chuẩn bị CV',
  applied: 'Đã nộp CV',
  interview1: 'Phỏng vấn V1',
  interview2: 'Phỏng vấn V2',
  offer: 'Thư mời làm việc'
};

const defaultForm = {
  company: '',
  position: '',
  score: 0,
  deadline: '',
  note: '',
  action: '',
  contact: '',
  status: {
    research: 'Chưa làm',
    prepareCV: 'Chưa làm',
    applied: 'Chưa làm',
    interview1: 'Chưa làm',
    interview2: 'Chưa làm',
    offer: 'Chưa làm'
  }
};

const form = ref(JSON.parse(JSON.stringify(defaultForm)));

const isEditing = computed(() => !!props.editingJob);

watch(() => props.visible, (newVal) => {
  if (newVal) {
    if (props.editingJob) {
      // Clone deep to avoid direct mutation of prop reference
      form.value = JSON.parse(JSON.stringify(props.editingJob));
    } else {
      form.value = JSON.parse(JSON.stringify(defaultForm));
      // Set default deadline to today? Or leave empty. Leave empty as per current design.
    }
  }
});

const save = () => {
    // Validate
    if (!form.value.company || !form.value.position) {
        alert('Vui lòng nhập Tên công ty và Vị trí');
        return;
    }
    emit('save', form.value);
    emit('close');
};
</script>
