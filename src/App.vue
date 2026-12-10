<template>
  <div class="cesium">
    <div class="cesium-container" id="cesiumMap"></div>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { Viewer } from 'cesium'

onMounted(() => {
  const viewer: Viewer = new Viewer('cesiumMap')
  console.log('👉 ~ onMounted ~ viewer:', viewer)
})
</script>

<style lang="scss" scoped>
.cesium {
  position: relative;
  height: 100%;
  width: 100%;
  display: flex;
}
.cesium-container {
  position: relative;
  height: calc(100vh - 64px);
  width: 100%;
  :deep(.cesium-viewer-bottom) {
    display: none;
  }
}
</style>
