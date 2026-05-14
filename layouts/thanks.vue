<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import logoUrl from '../public/tju-logo.png'
import bgUrl   from '../public/tju-thanks-bg.png'
const { $frontmatter } = useSlideContext()
const fm = $frontmatter as Record<string, any>
const mainText   = (fm.main ?? '感谢各位老师批评指正！') as string
const subText    = (fm.sub  ?? '') as string
const personName = (fm.name ?? fm.presenter ?? '') as string
</script>

<template>
  <div class="tju-thanks">
    <img :src="bgUrl"   class="bg"   alt="" />
    <img :src="logoUrl" class="logo" alt="TJU" />
    <div class="thanks-center">
      <div class="thanks-main">{{ mainText }}</div>
      <div v-if="subText"    class="thanks-sub">{{ subText }}</div>
      <div v-if="personName" class="thanks-name">答辩人：{{ personName }}</div>
    </div>
  </div>
</template>

<style scoped>
.tju-thanks {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  font-family: var(--tju-font);
}

.bg {
  position: absolute;
  left: 0;
  top: 15%;
  width: 100%;
  height: 73%;
  object-fit: cover;
  object-position: center top;
}


/* 两条细竖线，深蓝色，向下渐变透明 */
.tju-thanks::before {
  content: '';
  position: absolute;
  top: 0;
  left: 6.5%;
  width: 2px;
  height: 18%;
  background: linear-gradient(180deg, var(--tju-blue-dark) 0%, rgba(20,83,151,0) 100%);
  z-index: 2;
}

.tju-thanks::after {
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

.thanks-center {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1em;
  z-index: 2;
}

.thanks-main {
  font-size: 2.2rem;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 1px 8px rgba(0,0,0,0.3);
}

.thanks-sub {
  font-size: 1.2rem;
  font-weight: bold;
  color: rgba(255,255,255,0.9);
}

.thanks-name {
  font-size: 1.1rem;
  color: rgba(255,255,255,0.85);
}
</style>
