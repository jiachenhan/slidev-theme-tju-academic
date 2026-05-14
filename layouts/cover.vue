<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import logoUrl from '../public/tju-logo.png'
import decoUrl from '../public/tju-cover-left.png'

const { $frontmatter, $slidev } = useSlideContext()

// 第一张 slide 的自定义字段被解析为全局 configs，不在 $frontmatter 里
// 所以要从 $slidev.configs 读取，并以 $frontmatter 里的值优先（供非首张 slide 复用此 layout 时）
const cfg = $slidev.configs as Record<string, any>
const fm  = $frontmatter as Record<string, any>

const title = (fm.title ?? cfg.title ?? '') as string

const rawInline = fm.inline ?? cfg.inline
const inlineItems: string[] = rawInline
  ? (Array.isArray(rawInline) ? rawInline : [String(rawInline)])
  : []

const rawLines = fm.lines ?? cfg.lines
const lineItems: string[] = rawLines
  ? (Array.isArray(rawLines) ? rawLines : [String(rawLines)])
  : []
</script>

<template>
  <div class="tju-cover">
    <img :src="decoUrl" class="deco" alt="" />
    <div class="watermark">實事求是</div>
    <img :src="logoUrl" class="logo" alt="TJU" />

    <div class="title-wrap">
      <h1 class="main-title">{{ title }}</h1>
    </div>

    <!-- 信息区 -->
    <div v-if="inlineItems.length || lineItems.length" class="info-block">
      <div v-if="inlineItems.length" class="info-row">
        <span
          v-for="(item, i) in inlineItems"
          :key="i"
          :class="i === 0 ? 'info-underline' : 'info-sep'"
        >{{ item }}</span>
      </div>
      <div v-for="(line, i) in lineItems" :key="i" class="info-row">{{ line }}</div>
    </div>

    <div v-else class="info-block">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.tju-cover {
  position: relative;
  width: 100%;
  height: 100%;
  background: #fff;
  overflow: hidden;
  font-family: var(--tju-font);
}

.deco {
  position: absolute;
  left: 0; top: 0;
  height: 100%;
  width: auto;
  object-fit: cover;
}

.watermark {
  position: absolute;
  left: 7.3%;
  top: 27%;
  writing-mode: vertical-rl;
  text-orientation: upright;
  font-size: 2.1rem;
  font-weight: bold;
  letter-spacing: 0.3em;
  color: var(--tju-text-muted);
  line-height: 1;
}

.logo {
  position: absolute;
  right: 2.5%; top: 6%;
  height: 9.5%;
  width: auto;
  object-fit: contain;
}

.title-wrap {
  position: absolute;
  left: 26%; right: 3%; top: 26%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.main-title {
  margin: 0;
  font-size: 2rem;
  font-weight: bold;
  text-align: center;
  line-height: 1.5;
  background: linear-gradient(210deg,
    var(--tju-blue-dark)  0%,
    var(--tju-blue-mid)   50%,
    var(--tju-blue-light) 100%
  );
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.info-block {
  position: absolute;
  left: 26%; right: 3%; top: 52%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.55em;
}

.info-row {
  font-size: 1.05rem;
  font-weight: bold;
  color: var(--tju-text);
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.6em;
}

.info-underline {
  text-decoration: underline;
  text-underline-offset: 0.2em;
}

.info-sep {
  position: relative;
  padding-left: 1.2em;
}
.info-sep::before {
  content: '|';
  position: absolute;
  left: 0;
  color: #ccc;
}

.info-venue {
  color: var(--tju-blue-dark);
}
</style>
