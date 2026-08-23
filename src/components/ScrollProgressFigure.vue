<template>
  <div class="progress-figure" role="img" :aria-label="`Scroll progress: ${Math.round(progress)}%`">
    <svg viewBox="0 0 72 140" width="72" height="140">
      <path d="M2,136 Q36,10 70,136 Z" fill="#14AE5C" />

      <g :style="{ transform: `translate(${hx}px, ${hy}px)` }" class="figure">
        <g class="flag" :style="{ opacity: flagOpacity }">
          <line x1="0" y1="-4" x2="0" y2="-16" stroke="#1A1A1A" stroke-width="1.5" />
          <path d="M0,-16 l10,4 l-10,4 z" fill="#1A1A1A" />
        </g>
        <circle cx="0" cy="0" r="4" fill="#1A1A1A" />
        <path
          d="M0,4 L0,14 M-5,9 L5,9 M0,14 L-4,22 M0,14 L4,22"
          stroke="#1A1A1A"
          stroke-width="2"
          stroke-linecap="round"
          fill="none"
        />
      </g>
    </svg>
    <span class="pct">{{ Math.round(progress) }}%</span>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ progress: number }>()

// Piecewise-linear interpolation between the three keyframes validated in the
// Figma component (0% / 50% / 100% variants) so the figure climbs continuously.
const keyframes = [
  { p: 0, x: 10, y: 88 },
  { p: 50, x: 23, y: 60 },
  { p: 100, x: 36, y: 51 },
]

function interpolate(progress: number) {
  const p = Math.min(100, Math.max(0, progress))
  let a = keyframes[0]
  let b = keyframes[keyframes.length - 1]
  for (let i = 0; i < keyframes.length - 1; i++) {
    if (p >= keyframes[i].p && p <= keyframes[i + 1].p) {
      a = keyframes[i]
      b = keyframes[i + 1]
      break
    }
  }
  const span = b.p - a.p || 1
  const t = (p - a.p) / span
  return { x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t }
}

const hx = computed(() => interpolate(props.progress).x)
const hy = computed(() => interpolate(props.progress).y)
const flagOpacity = computed(() => Math.min(1, Math.max(0, (props.progress - 85) / 15)))
</script>

<style scoped>
.progress-figure {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 40;
  display: flex;
  flex-direction: column;
  align-items: center;
  filter: drop-shadow(0 6px 14px rgba(2, 84, 45, 0.18));
  pointer-events: none;
}

.figure {
  transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}

.flag {
  transition: opacity 0.4s ease;
}

.pct {
  font-family: var(--font-sans);
  font-size: 11px;
  font-weight: 600;
  color: var(--sds-color-border-positive);
  background: #ffffffcc;
  padding: 1px 6px;
  border-radius: 999px;
  margin-top: -4px;
}

@media (max-width: 640px) {
  .progress-figure {
    transform: scale(0.8);
    transform-origin: bottom right;
  }
}
</style>
