<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import logoUrl from '../public/tju-logo.png'
const { $frontmatter, $slidev } = useSlideContext()
const title = ($frontmatter.title ?? ($slidev.configs as any).title ?? '') as string
</script>

<template>
  <div class="tju-content">
    <img :src="logoUrl" class="logo" alt="TJU" />
    <div class="slide-title">{{ title }}</div>
    <div class="content-area">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.tju-content {
  position: relative;
  width: 100%;
  height: 100%;
  background: #fff;
  overflow: hidden;
  font-family: var(--tju-font);
}

/* 两条细竖线，颜色与标题一致，向下渐变透明 */
.tju-content::before {
  content: '';
  position: absolute;
  top: 0;
  left: 6.5%;
  width: 2px;
  height: 18%;
  background: linear-gradient(180deg, var(--tju-blue-dark) 0%, rgba(20,83,151,0) 100%);
  z-index: 2;
}

.tju-content::after {
  content: '';
  position: absolute;
  top: 0;
  left: 8.2%;
  width: 2px;
  height: 9%;
  background: linear-gradient(180deg, var(--tju-blue-dark) 0%, rgba(20,83,151,0) 100%);
  z-index: 2;
}

.logo {
  position: absolute;
  right: 2.5%; top: 6%;
  height: 9.5%;
  width: auto;
  object-fit: contain;
}

.slide-title {
  position: absolute;
  left: 12%; top: 9%; right: 20%;
  font-size: 1.6rem;
  font-weight: bold;
  color: var(--tju-blue-dark);
  line-height: 1.3;
}

.content-area {
  position: absolute;
  left: 7%; right: 7%;
  top: 20%; bottom: 5%;
  overflow: hidden;
}
</style>
