<template>
  <div>
    <RenderCacheable :cache-key="cacheKey"><Header /></RenderCacheable>
    <Header />
    <slot />
  </div>
</template>

<script setup lang="ts">
const cacheKey = computed(() => {
  const route = useRoute();
  return route.name;
});
</script>
