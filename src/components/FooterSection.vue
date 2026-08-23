<template>
  <footer class="footer">
    <p>© {{ year }} Victoria Gelbak. Built with intention.</p>
  </footer>
</template>

<script setup lang="ts">
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--sds-space-600) var(--sds-space-1600);
}

.footer p {
  margin: 0;
  font-size: 13px;
  color: var(--text-muted);
}
</style>
