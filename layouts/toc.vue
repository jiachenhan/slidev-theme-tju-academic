<script setup lang="ts">
import logoUrl    from '../public/tju-logo.png'
import leftBgUrl  from '../public/tju-toc-left.png'
</script>

<template>
  <div class="tju-toc">
    <!-- 左侧蓝色背景图：L=11.49% W=21.56% H=100% -->
    <img :src="leftBgUrl" class="left-bg" alt="" />

    <!-- "汇报提纲"：正向竖排（upright），#CBCED1，sz=3600 spc=600 -->
    <div class="panel-title">汇报提纲</div>

    <!-- logo：L=77.65% T=6.08% -->
    <img :src="logoUrl" class="logo" alt="TJU" />

    <!-- 条目区：数字起始 L=39.71% -->
    <div class="toc-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.tju-toc {
  position: relative;
  width: 100%;
  height: 100%;
  background: #fff;
  overflow: hidden;
  font-family: var(--tju-font);
}

/* 两条细竖线：叠在蓝色背景图上，浅蓝色，末端渐变透明 */
.tju-toc::before {
  content: '';
  position: absolute;
  top: 0;
  left: 14.5%;
  width: 2px;
  height: 36%;
  background: linear-gradient(180deg, rgba(160,210,240,0.9) 0%, rgba(160,210,240,0) 100%);
  z-index: 2;
}

.tju-toc::after {
  content: '';
  position: absolute;
  top: 0;
  left: 16.5%;
  width: 2px;
  height: 16%;
  background: linear-gradient(180deg, rgba(160,210,240,0.9) 0%, rgba(160,210,240,0) 100%);
  z-index: 2;
}

/* 左侧背景图 */
.left-bg {
  position: absolute;
  left: 11.49%;
  top: 0;
  width: 21.56%;
  height: 100%;
  object-fit: fill;
}

/* "汇报提纲"：writing-mode vertical-rl + upright = 每个字正向从上到下 */
.panel-title {
  position: absolute;
  left: 22.27%;
  top: 30%;
  transform: translateX(-50%);
  font-size: 2.1rem;
  font-weight: bold;
  letter-spacing: 0.3em;
  color: #CBCED1;
  writing-mode: vertical-rl;
  text-orientation: upright;
  line-height: 1;
}

/* logo */
.logo {
  position: absolute;
  right: 2.5%;
  top: 6%;
  height: 9.5%;
  width: auto;
  object-fit: contain;
}

/* 条目区 */
.toc-body {
  position: absolute;
  left: 39.71%;
  right: 2%;
  top: 18%;
  bottom: 5%;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
}
</style>
