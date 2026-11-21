<template>
  <Transition name="metadata">
    <div v-if="show" class="overlay" @click.self="$emit('close')">
      <div class="metadata-panel">
        <button class="back" type="button" @click="$emit('close')">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M15 18l-6-6 6-6" />
          </svg>
        </button>

        <svg class="document-icon" viewBox="0 0 64 64" fill="none">
          <rect x="13" y="7" width="38" height="50" rx="5" fill="var(--surface)" stroke="var(--text)" stroke-width="3" />
          <path d="M21 21h22M21 29h22M21 37h15" stroke="var(--text)" stroke-width="3" stroke-linecap="round" />
          <circle cx="45" cy="46" r="10" fill="var(--accent)" />
          <path d="M45 39v14M38 46h14M40 41l10 10M50 41L40 51" stroke="var(--surface)" stroke-width="1.5" />
        </svg>

        <div class="file-info">
          <div class="file-name">Untitled.md</div>
          <div class="file-path">/Users/example/Documents/Untitled.md</div>
        </div>

        <div class="encryption">
          <span>Encryption</span>
          <button class="secondary" type="button">False</button>
        </div>
      </div>
    </div>
  </Transition>
</template>

<script setup>
defineProps({
  show: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['close'])
</script>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  z-index: 900;
  background: color-mix(in srgb, var(--bg) 35%, transparent);
  backdrop-filter: blur(12px);
}

.metadata-panel {
  position: absolute;
  top: 40px;
  right: 144px;
  width: min(380px, calc(100vw - 32px));
  min-height: 280px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 52px 28px 24px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--surface);
  box-shadow: var(--shadow-heavy);
}

.metadata-enter-active,
.metadata-leave-active,
.metadata-enter-active .metadata-panel,
.metadata-leave-active .metadata-panel {
  transition:
    opacity var(--normal) ease,
    transform var(--normal) ease;
}

.metadata-enter-from,
.metadata-leave-to {
  opacity: 0;
}

.metadata-enter-from .metadata-panel,
.metadata-leave-to .metadata-panel {
  transform: translateY(-8px) scale(0.96);
  transform-origin: top right;
}

.back {
  position: absolute;
  top: 16px;
  left: 16px;
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: var(--text);
}

.back:hover {
  background: var(--hover);
  opacity: 1;
}

.back svg {
  width: 20px;
  height: 20px;
}

.document-icon {
  width: 64px;
  height: 64px;
  margin-bottom: 14px;
}

.file-info {
  width: 100%;
  text-align: center;
}

.file-name,
.file-path {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.file-name {
  font-size: 20px;
  font-weight: 700;
}

.file-path {
  margin-top: 6px;
  color: var(--text-secondary);
  font-size: 13px;
}

.encryption {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 22px;
  border-top: 1px solid var(--border);
  font-size: 14px;
  font-weight: 600;
}

.encryption button {
  min-width: 76px;
  font-size: 13px;
}

@media (max-width: 420px) {
  .metadata-panel {
    right: 16px;
  }
}
</style>

<!--
Back Button
A Document Icon (always be a universe well-looked document icon, file type doesn't matter)
File Name (如果太长则尾部省略)
File Path (如果太长则尾部省略)
File Encryption (a button showing true or false, later i'll add some functions)
an blurring overlay that covers whole page (you can consider adding an Overlay.vue file to 实现复用)
-->
