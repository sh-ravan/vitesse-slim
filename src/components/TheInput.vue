<script setup lang="ts">
const { modelValue } = defineModels<{
  modelValue: string;
}>();
</script>

<template>
  <input
    id="input"
    v-model="modelValue"
    v-bind="$attrs"
    type="text"
    class="px-4 py-2 w-62.5 text-center bg-transparent border rounded border-gray-200 dark:border-gray-700 outline-none active:outline-none"
  />
</template>
