<template>
  <section id="socials" class="socials">
    <h2 class="heading" v-reveal>Find me online</h2>
    <div class="row" v-reveal="60">
      <a class="circle" href="#" aria-label="LinkedIn" title="Add your LinkedIn URL">
        <img :src="linkedinIcon" alt="" />
      </a>
      <a class="circle" href="#" aria-label="GitHub" title="Add your GitHub URL">
        <span class="text-icon">GH</span>
      </a>
      <a class="circle" href="mailto:" aria-label="Email" title="Add your email">
        <img :src="mailIcon" alt="" />
      </a>
      <a class="circle" href="#" aria-label="Instagram" title="Add your Instagram URL">
        <img :src="cameraIcon" alt="" />
      </a>
    </div>
  </section>
</template>

<script setup lang="ts">
import linkedinIcon from '../assets/icons/linkedin.svg'
import mailIcon from '../assets/icons/mail.svg'
import cameraIcon from '../assets/icons/camera.svg'
import { vReveal } from '../directives/reveal'
</script>

<style scoped>
.socials {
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

.row {
  display: flex;
  gap: var(--sds-space-600);
}

.circle {
  width: 56px;
  height: 56px;
  border-radius: 28px;
  border: 1.5px solid var(--sds-color-border-positive);
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s ease, background 0.2s ease;
}

.circle:hover {
  transform: translateY(-3px) scale(1.05);
  background: var(--sds-color-positive-tint);
  box-shadow: var(--shadow-card-hover);
}

.circle img {
  width: 22px;
  height: 22px;
}

.text-icon {
  font-size: 16px;
  font-weight: 700;
  color: #1a1a1a;
}
</style>
