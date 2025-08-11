<template>
  <div>
    <p>Welome</p>
    <Logo :is-link="isLink" />
    <ul>
      <li><NuxtLink to="/">Home</NuxtLink></li>
      <li><NuxtLink to="/test">Test</NuxtLink></li>
    </ul>
  </div>
</template>

<script lang="ts" setup>
defineOptions({
  name: "Header",
});
const isLink = computed(() => {
  const route = useRoute();
  if (route.name === "index") {
    return false;
  }
  return true;
});
</script>
