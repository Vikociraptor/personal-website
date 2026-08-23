<template>
  <div class="photo-placeholder" :style="{ width, height }">
    <img :src="cameraIcon" alt="" class="icon" />
    <p v-if="label" class="caption">{{ label }}</p>
  </div>
</template>

<script setup lang="ts">
import cameraIcon from '../assets/icons/camera.svg'

withDefaults(
  defineProps<{
    width?: string
    height?: string
    label?: string
  }>(),
  {
    width: '100%',
    height: '150px',
    label: '',
  }
)
</script>

<style scoped>
.photo-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: var(--sds-space-100);
  border-radius: 10px;
  border: 1.5px dashed var(--sds-color-border-positive);
  background: #f6f8f6;
  flex-shrink: 0;
  transition: border-color 0.25s ease, background 0.25s ease, transform 0.25s ease;
}

.photo-placeholder:hover {
  border-color: var(--sds-color-bg-positive);
  background: var(--sds-color-positive-tint);
  transform: translateY(-2px);
}

.icon {
  width: 26px;
  height: 26px;
  opacity: 0.85;
}

.caption {
  margin: 0;
  font-size: 11px;
  line-height: 1.3;
  text-align: center;
  color: var(--text-placeholder);
  width: 80%;
}
</style>
