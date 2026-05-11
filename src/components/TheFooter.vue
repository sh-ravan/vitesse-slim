<script setup lang="ts">
import { availableLocales, loadLanguageAsync } from "~/modules/i18n";

const { t, locale } = useI18n();

async function toggleLocales() {
  // change to some real logic
  const locales = availableLocales;
  const newLocale = locales[(locales.indexOf(locale.value) + 1) % locales.length];
  await loadLanguageAsync(newLocale);
  locale.value = newLocale;
}
</script>

<template>
  <nav class="flex gap-4 mt-6 justify-center text-xl">
    <RouterLink class="icon-btn" to="/" :title="t('button.home')">
      <ICarbonCampsite />
    </RouterLink>

    <button class="icon-btn" :title="t('button.toggle_dark')" @click="toggleDark()">
      <ICarbonSun class="dark:hidden" />
      <ICarbonMoon class="hidden dark:inline-block" />
    </button>

    <a class="icon-btn" :title="t('button.toggle_langs')" @click="toggleLocales()">
      <ICarbonLanguage />
    </a>

    <RouterLink class="icon-btn" to="/about" :title="t('button.about')" data-test-id="about">
      <ICarbonDicomOverlay />
    </RouterLink>

    <a
      class="icon-btn"
      rel="noreferrer"
      href="https://github.com/antfu/vitesse"
      target="_blank"
      title="GitHub"
    >
      <ICarbonLogoGithub />
    </a>
  </nav>
</template>
