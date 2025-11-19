<script setup>
import { ref } from 'vue'

const props = defineProps({
  title: {
    type: String,
    required: true
  }
})

const isExpanded = ref(false)

const toggle = () => {
  isExpanded.value = !isExpanded.value
}
</script>

<template>
  <div class="accordion">
    <div class="accordion-header">
      <h3 class="accordion-title">{{ title }}</h3>
      <button 
        class="accordion-toggle"
        @click="toggle"
        :aria-expanded="isExpanded"
        :aria-label="isExpanded ? 'Collapse accordion' : 'Expand accordion'"
      >
        <img 
          src="../assets/icons/chevron-up.svg" 
          alt="" 
          class="chevron-icon"
          :class="{ 'chevron-expanded': isExpanded }"
        />
      </button>
    </div>
    <div 
      class="accordion-content"
      :class="{ 'accordion-content-expanded': isExpanded }"
    >
      <div class="accordion-content-inner">
        <slot></slot>
      </div>
    </div>
  </div>
</template>

<style scoped>
.accordion-header {
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 16px 20px;
  gap: 16px;
}

.accordion-title {
  color: var(--color-text-primary);
  font-family: "Open Sans", Monaco, monospace;
  font-size: 16px;
  font-style: normal;
  font-weight: 700;
  line-height: 120%;
  letter-spacing: -0.2px;
  margin: 0;
  flex: 1;
  padding-bottom: 8px;
}

.accordion-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.accordion-toggle:hover {
  opacity: 0.8;
}

.chevron-icon {
  width: 16px;
  height: 16px;
  transition: transform 0.3s ease;
  transform: rotate(0deg);
}

.chevron-icon.chevron-expanded {
  transform: rotate(180deg);
}

/* use grid template rows to animate the accordion regarding the content height*/
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  overflow: hidden;
  transition: grid-template-rows 0.3s ease-in-out;
}

.accordion-content-expanded {
  grid-template-rows: 1fr;
}

.accordion-content-inner {
  min-height: 0;
  margin-top: 16px;
}

/* alternative solution for the accordion using max-height */

/* 
.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease-in-out;
}

.accordion-content-expanded {
  max-height: 500px;
}

.accordion-content-inner {
  margin-top: 16px;
} 
*/
</style>

