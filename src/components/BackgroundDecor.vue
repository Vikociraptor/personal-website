<template>
  <div class="bg-decor" aria-hidden="true">
    <div class="wash" />

    <div class="blob blob--a" />
    <div class="blob blob--b" />
    <div class="blob blob--c" />
    <div class="blob blob--d" />

    <svg class="contours" viewBox="0 0 1440 900" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
      <path
        v-for="(d, i) in contourPaths"
        :key="i"
        :d="d"
        fill="none"
        stroke="#02542d"
        :stroke-opacity="0.05 + i * 0.006"
        stroke-width="1.5"
      />
    </svg>

    <div class="drift" v-for="n in 10" :key="n" :class="`drift--${n}`" />
  </div>
</template>

<script setup lang="ts">
// Gentle stacked contour lines, reminiscent of a topographic map / hillside —
// a nod to the rover-team and climbing/hiking threads running through the page.
const contourPaths = Array.from({ length: 7 }, (_, i) => {
  const baseY = 560 + i * 46
  const amp = 26 + i * 4
  return `M-100,${baseY} C 220,${baseY - amp} 460,${baseY + amp} 760,${baseY} S 1300,${baseY - amp} 1540,${baseY}`
})
</script>

<style scoped>
.bg-decor {
  position: fixed;
  inset: 0;
  z-index: -1;
  overflow: hidden;
  pointer-events: none;
}

.wash {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, #ffffff 0%, #fbfdfb 38%, #f3faf5 72%, #eef8f1 100%);
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(70px);
  opacity: 0.35;
  will-change: transform;
}

.blob--a {
  width: 560px;
  height: 560px;
  left: -160px;
  top: -120px;
  background: radial-gradient(circle at 30% 30%, #b7ecd0, transparent 70%);
  animation: drift-a 26s ease-in-out infinite;
}

.blob--b {
  width: 480px;
  height: 480px;
  right: -140px;
  top: 8%;
  background: radial-gradient(circle at 60% 40%, #cdeedd, transparent 70%);
  animation: drift-b 32s ease-in-out infinite;
}

.blob--c {
  width: 620px;
  height: 620px;
  left: 8%;
  top: 46%;
  background: radial-gradient(circle at 50% 50%, #fbf2df, transparent 72%);
  opacity: 0.4;
  animation: drift-c 30s ease-in-out infinite;
}

.blob--d {
  width: 520px;
  height: 520px;
  right: -100px;
  bottom: -10%;
  background: radial-gradient(circle at 40% 60%, #bfe9d4, transparent 70%);
  animation: drift-a 34s ease-in-out infinite reverse;
}

@keyframes drift-a {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(40px, 30px) scale(1.06); }
}
@keyframes drift-b {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(-30px, 40px) scale(1.04); }
}
@keyframes drift-c {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(20px, -30px) scale(1.05); }
}

.contours {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 60%;
  min-height: 500px;
}

.drift {
  position: absolute;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #14ae5c;
  opacity: 0.18;
  animation: float-up linear infinite;
}
.drift--1 { left: 6%; animation-duration: 22s; animation-delay: -2s; }
.drift--2 { left: 18%; animation-duration: 28s; animation-delay: -9s; width: 4px; height: 4px; }
.drift--3 { left: 32%; animation-duration: 24s; animation-delay: -4s; }
.drift--4 { left: 47%; animation-duration: 30s; animation-delay: -14s; width: 6px; height: 6px; }
.drift--5 { left: 61%; animation-duration: 26s; animation-delay: -6s; }
.drift--6 { left: 74%; animation-duration: 32s; animation-delay: -18s; width: 4px; height: 4px; }
.drift--7 { left: 85%; animation-duration: 23s; animation-delay: -11s; }
.drift--8 { left: 93%; animation-duration: 27s; animation-delay: -3s; width: 5px; height: 5px; }
.drift--9 { left: 40%; animation-duration: 33s; animation-delay: -20s; width: 3px; height: 3px; }
.drift--10 { left: 68%; animation-duration: 21s; animation-delay: -8s; }

@keyframes float-up {
  0% { transform: translateY(110vh) translateX(0); opacity: 0; }
  8% { opacity: 0.22; }
  92% { opacity: 0.18; }
  100% { transform: translateY(-10vh) translateX(18px); opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .blob, .drift {
    animation: none !important;
  }
}
</style>
