<template>
  <nav class="navbar">
    <p class="logo">Victoria Gelbak</p>
    <div class="links" ref="linksEl">
      <a
        v-for="link in links"
        :key="link.id"
        :href="`#${link.id}`"
        class="nav-link"
        :class="{ active: activeId === link.id }"
        :ref="(el) => setLinkRef(link.id, el as HTMLElement | null)"
        @click.prevent="scrollToSection(link.id)"
      >
        {{ link.label }}
      </a>
      <span class="underline" :style="underlineStyle" />
    </div>
  </nav>
</template>

<script setup lang="ts">
import { nextTick, onMounted, onUnmounted, reactive, ref, watch } from 'vue'

const links = [
  { id: 'info', label: 'Info' },
  { id: 'socials', label: 'Socials' },
  { id: 'work', label: 'Work' },
  { id: 'hobbies', label: 'Hobbies' },
]

const activeId = ref('info')
const linksEl = ref<HTMLElement | null>(null)
const linkRefs = new Map<string, HTMLElement>()
const underlineStyle = reactive({ left: '0px', width: '0px', opacity: 0 })

function setLinkRef(id: string, el: HTMLElement | null) {
  if (el) linkRefs.set(id, el)
}

function updateUnderline() {
  const el = linkRefs.get(activeId.value)
  const container = linksEl.value
  if (!el || !container) return
  const containerRect = container.getBoundingClientRect()
  const rect = el.getBoundingClientRect()
  underlineStyle.left = `${rect.left - containerRect.left}px`
  underlineStyle.width = `${rect.width}px`
  underlineStyle.opacity = 1
}

function scrollToSection(id: string) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

let observer: IntersectionObserver | null = null

onMounted(async () => {
  await nextTick()
  updateUnderline()
  window.addEventListener('resize', updateUnderline)

  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          const id = entry.target.id
          if (id) activeId.value = id
        }
      }
    },
    { rootMargin: '-40% 0px -50% 0px', threshold: 0 }
  )
  for (const link of links) {
    const section = document.getElementById(link.id)
    if (section) observer.observe(section)
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', updateUnderline)
  observer?.disconnect()
})

watch(activeId, async () => {
  await nextTick()
  updateUnderline()
})
</script>

<style scoped>
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--sds-space-400) var(--sds-space-1600);
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(10px) saturate(140%);
  -webkit-backdrop-filter: blur(10px) saturate(140%);
  position: sticky;
  top: 0;
  z-index: 50;
  border-bottom: 1px solid var(--sds-color-border-default);
}

.logo {
  margin: 0;
  font-weight: 700;
  font-size: 18px;
  color: var(--text-heading);
}

.links {
  position: relative;
  display: flex;
  gap: var(--sds-space-400);
}

.nav-link {
  font-size: 14px;
  color: #595959;
  text-decoration: none;
  padding-bottom: 6px;
  transition: color 0.2s ease;
}

.nav-link:hover,
.nav-link.active {
  color: var(--text-heading);
}

.underline {
  position: absolute;
  bottom: 0;
  height: 2px;
  background: var(--sds-color-bg-positive);
  border-radius: 2px;
  transition: left 0.3s cubic-bezier(0.22, 1, 0.36, 1), width 0.3s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
}
</style>
