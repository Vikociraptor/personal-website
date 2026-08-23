<template>
  <section id="work" class="work">
    <h2 class="heading" v-reveal>Experience</h2>
    <div class="experience-list">
      <div v-for="(exp, i) in experience" :key="exp.role" class="experience-item" v-reveal="i * 80">
        <PhotoPlaceholder width="96px" height="96px" :label="exp.photoLabel" />
        <div class="experience-copy">
          <p class="role">{{ exp.role }}</p>
          <p class="dates">{{ exp.dates }}</p>
          <p class="desc">{{ exp.desc }}</p>
        </div>
      </div>
    </div>

    <h2 class="heading" v-reveal>Projects</h2>
    <div class="projects-row">
      <article v-for="(proj, i) in projects" :key="proj.title" class="project-card" v-reveal="i * 80">
        <PhotoPlaceholder height="140px" :label="`Add preview — ${proj.title}`" />
        <p class="proj-title">{{ proj.title }}</p>
        <p class="proj-desc">{{ proj.desc }}</p>
        <div class="proj-tags">
          <TagChip v-for="tag in proj.tags" :key="tag">{{ tag }}</TagChip>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup lang="ts">
import PhotoPlaceholder from './PhotoPlaceholder.vue'
import TagChip from './TagChip.vue'
import { vReveal } from '../directives/reveal'

const experience = [
  {
    role: 'Software Engineering Intern — CSIRO',
    dates: 'July 2025 – July 2026',
    desc: 'Worked with scientists/researchers to build control interfaces for conducting, monitoring, and visualising experiments.',
    photoLabel: 'Add photo — CSIRO',
  },
  {
    role: 'Software Systems Lead — Australian Rover Challenge',
    dates: '2024 – Present',
    desc: 'Contribute to the software and electrical systems of an autonomous Mars rover, competing against university teams worldwide.',
    photoLabel: 'Add photo — Rover Team',
  },
  {
    role: 'STEM Outreach Educator — Women in STEM Program',
    dates: '2024 – Present',
    desc: 'Run hands-on coding/assembly workshops for high-school students, encouraging young women to explore computer science and engineering.',
    photoLabel: 'Add photo — STEM Outreach',
  },
]

const projects = [
  { title: 'Portfolio Website', desc: 'A responsive personal site built with React and Tailwind.', tags: ['React', 'Tailwind'] },
  { title: 'Task Tracker App', desc: 'A full-stack task manager with real-time sync.', tags: ['Node.js', 'PostgreSQL'] },
  { title: 'ML Image Classifier', desc: 'A CNN model classifying everyday objects from photos.', tags: ['Python', 'PyTorch'] },
]
</script>

<style scoped>
.work {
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

.experience-list {
  display: flex;
  flex-direction: column;
  gap: var(--sds-space-400);
  width: 100%;
}

.experience-item {
  display: flex;
  gap: var(--sds-space-400);
  align-items: flex-start;
}

.experience-copy {
  display: flex;
  flex-direction: column;
  gap: var(--sds-space-100);
  flex: 1;
  min-width: 0;
}

.role {
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: var(--text-heading);
}

.dates {
  margin: 0;
  font-size: 13px;
  color: var(--text-muted);
}

.desc {
  margin: 0;
  font-size: 14px;
  color: var(--text-desc);
  max-width: 560px;
}

.projects-row {
  display: flex;
  gap: var(--sds-space-600);
  width: 100%;
}

.project-card {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: var(--sds-space-200);
  padding: var(--sds-space-400);
  border: 1px solid var(--sds-color-border-default);
  border-radius: 12px;
  background: #fff;
  transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, border-color 0.25s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-card-hover);
  border-color: var(--sds-color-border-positive);
}

.proj-title {
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: var(--text-heading);
}

.proj-desc {
  margin: 0;
  font-size: 13px;
  color: var(--text-role);
}

.proj-tags {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
}

@media (max-width: 860px) {
  .projects-row {
    flex-direction: column;
  }
  .experience-item {
    flex-direction: column;
  }
}
</style>
