<script setup lang="ts">
const { t } = useI18n();
useHead({ title: () => t("button.about") });
</script>

<template>
  <div class="text-center">
    <ICarbonDicomOverlay class="text-4xl -mb-6 m-auto" />
    <h3>{{ t("button.about") }}</h3>
  </div>
  <div class="m-auto prose prose-sm text-left">
    <p>
      <a href="https://github.com/antfu/vitesse" target="_blank" rel="noopener">Vitesse</a> is an
      opinionated
      <a href="https://github.com/vitejs/vite" target="_blank" rel="noopener">Vite</a> starter
      template made by
      <a href="https://github.com/antfu" target="_blank" rel="noopener">@antfu</a> for mocking apps
      swiftly. With <b>file-based routing</b>, <b>components auto importing</b>, I18n, PWA and uses
      <b>UnoCSS</b> for styling and icons.
    </p>
    <p>
      Check out the
      <a href="https://github.com/antfu/vitesse" target="_blank" rel="noopener">GitHub repo</a> for
      more details.
    </p>
  </div>
</template>
