<template>
  <span class="tag-chip"><slot /></span>
</template>

<style scoped>
.tag-chip {
  display: inline-flex;
  align-items: center;
  padding: 6px 12px;
  border-radius: 999px;
  background: #1a1a1a;
  color: #fff;
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
  transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), background 0.2s ease;
}

.tag-chip:hover {
  transform: translateY(-2px) scale(1.04);
  background: var(--sds-color-border-positive);
}
</style>
