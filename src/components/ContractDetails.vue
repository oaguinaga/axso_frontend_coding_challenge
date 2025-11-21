<script setup>
defineProps({
  details: {
    type: Array,
    required: true
  }
});
</script>

<template>
  <div class="contract-details">
    <div 
      v-for="(detail, index) in details" 
      :key="index"
      class="detail-row"
    >
      <span class="detail-label">{{ detail.label }}</span>
      <span 
        class="detail-value"
        :class="{ 'detail-value-with-icon': detail.icon }"
      >
        <span class="detail-text" :title="detail.value">
          {{ detail.value }}
        </span>
        <img 
          v-if="detail.icon"
          :src="detail.icon" 
          :alt="detail.iconAlt" 
          class="flag-icon"
        />
      </span>
    </div>
  </div>
</template>

<style scoped>
.contract-details {
  background: var(--color-surface);
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  padding: 8px 12px;
}

.detail-row {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
  overflow: hidden;
}

.detail-label {
  color: var(--color-text-primary);
  font-family: var(--font-family-sans);
  font-size: 14px;
  font-weight: 700;
  line-height: 24px;
  letter-spacing: -0.14px;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

.detail-value {
  color: var(--color-text-primary);
  font-family: var(--font-family-sans);
  font-size: 14px;
  font-weight: 400;
  line-height: 24px;
  letter-spacing: -0.14px;
  min-width: 0;
  overflow: hidden;
}

.detail-value-with-icon {
  display: flex;
  align-items: center;
  gap: 8px;
}

.detail-text {
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  min-width: 0;
}

.flag-icon {
  width: 20px;
  height: 15px;
  flex-shrink: 0;
  object-fit: cover;
}

</style>

