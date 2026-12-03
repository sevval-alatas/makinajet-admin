<template>
  <div class="mj-logo-box" :class="{ 'mj-logo-box--sm': size === 'sm' }">
    <img :src="appLogoUrl" alt="Makinem Burada" class="mj-logo-img" />
  </div>
</template>

<script setup>
import appLogoUrl from '@/assets/logo.png'

defineProps({
  size: {
    type: String,
    default: 'md'
  }
})
</script>

<style scoped lang="scss">
.mj-logo-box {
  display: inline-flex;
  align-items: center;
  user-select: none;
  padding: 4px 6px;

  &--sm .mj-logo-img {
    height: 38px;
  }
}

.mj-logo-img {
  height: 56px;
  width: auto;
  max-width: 100%;
  display: block;
  object-fit: contain;
}
</style>
