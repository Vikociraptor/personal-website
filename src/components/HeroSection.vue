<template>
  <section id="info" class="hero">
    <div class="avatar" v-reveal>VG</div>
    <h1 class="name" v-reveal="60">Hi, I'm Vika</h1>
    <div class="accent" v-reveal="100" />
    <p class="role" v-reveal="140">Software Engineering Graduate (soon to be)</p>
    <p class="bio" v-reveal="180">
      I'm a team-oriented Software Engineer passionate about making a positive impact. Always eager to learn and
      grow, with hands-on experience in collaborative projects and a drive to solve real-world problems. Excited to
      contribute my technical skills, creativity, and teamwork in a challenging, dynamic environment!
    </p>
    <div class="passions" v-reveal="220">
      <TagChip v-for="p in passions" :key="p">{{ p }}</TagChip>
    </div>
    <button class="cta" v-reveal="260" @click="scrollToSocials">Get in touch</button>
  </section>
</template>

<script setup lang="ts">
import TagChip from './TagChip.vue'
import { vReveal } from '../directives/reveal'

const passions = ['🐸 Frogs', '🌱 Terrariums', '⛺ Camping', '🍵 Tea', '🧗 Climbing', '🏸 Badminton', '🎿 Skiing', '🎨 Painting']

function scrollToSocials() {
  document.getElementById('socials')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<style scoped>
.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--sds-space-600);
  padding: var(--sds-space-1200) var(--sds-space-1600);
  text-align: center;
}

.avatar {
  width: 64px;
  height: 64px;
  border-radius: 14px;
  background: #1a1a1a;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 20px;
  letter-spacing: 0.02em;
}

.name {
  margin: 0;
  font-size: 24px;
  font-weight: 600;
  letter-spacing: -0.48px;
  line-height: 1.2;
  color: var(--text-heading);
}

.accent {
  width: 56px;
  height: 4px;
  border-radius: 2px;
  background: var(--sds-color-bg-positive);
}

.role {
  margin: 0;
  font-size: 18px;
  font-weight: 500;
  color: var(--text-role);
}

.bio {
  margin: 0;
  max-width: 640px;
  font-size: 16px;
  line-height: 1.55;
  color: var(--text-body);
}

.passions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  max-width: 720px;
}

.cta {
  font: inherit;
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  background: #1a1a1a;
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s ease;
}

.cta:hover {
  background: var(--sds-color-border-positive);
  transform: translateY(-2px);
  box-shadow: var(--shadow-card-hover);
}
</style>
