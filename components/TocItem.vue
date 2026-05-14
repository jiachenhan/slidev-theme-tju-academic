<script setup lang="ts">
const props = defineProps<{
  n: string
  text: string
  active?: boolean
}>()
</script>

<template>
  <div class="toc-item" :class="{ active: props.active, dim: !props.active }">
    <div class="num">{{ props.n }}</div>
    <div class="text">{{ props.text }}</div>
    <div class="line-wrap">
      <div class="line" />
      <div class="dot" />
    </div>
  </div>
</template>

<style scoped>
.toc-item {
  display: grid;
  grid-template-columns: 3.4rem 1fr;
  grid-template-rows: auto auto;
  column-gap: 1.9em;
  row-gap: 0.1em;
  transition: opacity 0.2s;
}

.toc-item.dim   { opacity: 0.35; }
.toc-item.active { opacity: 1; }

/* 序号：第1列第1行，与文字基线对齐 */
.num {
  grid-column: 1;
  grid-row: 1;
  font-size: 2.5rem;
  font-weight: 900;
  line-height: 1;
  color: #145397;
  align-self: baseline;
}

.toc-item.dim .num { color: #aaa; }

/* 文字：第2列第1行 */
.text {
  grid-column: 2;
  grid-row: 1;
  font-size: 1.5rem;
  font-weight: bold;
  color: #145397;
  white-space: nowrap;
  align-self: baseline;
}

/* 虚线行：第2列第2行（序号下方留空，虚线只在文字下方） */
.line-wrap {
  grid-column: 2;
  grid-row: 2;
  display: flex;
  align-items: center;
}

.line {
  flex: 0.8;
  height: 1.5px;
  background-image: repeating-linear-gradient(
    to right,
    #b0b0b0 0px, #b0b0b0 3px,
    transparent 3px, transparent 5px
  );
}

.dot {
  width: 0.3rem;
  height: 0.3rem;
  border-radius: 50%;
  background: #b0b0b0;
  flex-shrink: 0;
  margin-left: 0.3em;
}
</style>
