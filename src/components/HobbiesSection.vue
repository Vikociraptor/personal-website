<template>
  <section id="hobbies" class="hobbies">
    <h2 class="heading" v-reveal>Outside of code</h2>
    <div class="gallery">
      <div v-for="(hobby, i) in hobbies" :key="hobby" class="hobby-card" v-reveal="i * 50">
        <PhotoPlaceholder height="150px" />
        <p class="hobby-label">{{ hobby }}</p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import PhotoPlaceholder from './PhotoPlaceholder.vue'
import { vReveal } from '../directives/reveal'

const hobbies = [
  'Painting',
  'Climbing',
  'Badminton',
  'Skiing & Snowboarding',
  'Camping',
  'Tea',
  'Frogs',
  'Terrariums & Plants',
]
</script>

<style scoped>
.hobbies {
  display: flex;
  flex-direction: column;
  gap: var(--sds-space-600);
  padding: var(--sds-space-1200) var(--sds-space-1600);
}

.heading {
  margin: 0;
  font-size: 24px;
  font-weight: 600;
  letter-spacing: -0.48px;
  color: var(--text-heading);
}

.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: var(--sds-space-200) var(--sds-space-200);
  row-gap: 20px;
}

.hobby-card {
  width: 190px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--sds-space-100);
}

.hobby-label {
  margin: 0;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-heading);
}
</style>
