<template>
  <div class="lv-logo">
    <component v-bind="attrs" :is="is">LOGO</component>
  </div>
</template>

<script lang="ts" setup>
import { NuxtLink } from "#components";

const props = defineProps({
  isLink: {
    type: Boolean,
    default: false,
  },
});

const is = computed(() => {
  return props.isLink ? NuxtLink : "span";
});

const attrs = computed(() => {
  return props.isLink ? { to: "/" } : {};
});
</script>

<style scoped>
span {
  color: aqua;
}
a {
  color: blueviolet;
}
</style>
