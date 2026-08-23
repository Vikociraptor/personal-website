<template>
  <BackgroundDecor />
  <div class="page">
    <NavBar />
    <HeroSection />
    <div class="divider" />
    <SocialsSection />
    <div class="divider" />
    <WorkSection />
    <div class="divider" />
    <HobbiesSection />
    <div class="divider" />
    <FooterSection />
  </div>
  <ScrollProgressFigure :progress="scrollProgress" />
</template>

<script setup lang="ts">
import BackgroundDecor from './components/BackgroundDecor.vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import SocialsSection from './components/SocialsSection.vue'
import WorkSection from './components/WorkSection.vue'
import HobbiesSection from './components/HobbiesSection.vue'
import FooterSection from './components/FooterSection.vue'
import ScrollProgressFigure from './components/ScrollProgressFigure.vue'
import { useScrollProgress } from './composables/useScrollProgress'

const scrollProgress = useScrollProgress()
</script>

<style scoped>
.page {
  max-width: 1440px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
}

.divider {
  height: 1px;
  width: 100%;
  background: var(--sds-color-border-default);
}
</style>
