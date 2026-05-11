<script setup lang="ts">
const router = useRouter();
const { t } = useI18n();
useHead({
  title: () => t("not-found"),
});
</script>

<template>
  <main class="px-4 py-10 text-center text-teal-700 dark:text-gray-200">
    <div class="text-4xl">
      <ICarbonWarning class="inline-block" />
    </div>
    <RouterView />
    <div>
      <button class="btn text-sm m-3 mt-8" @click="router.back()">
        {{ t("button.back") }}
      </button>
    </div>
  </main>
</template>
