<script setup lang="ts">
const appConfig = useAppConfig()
const gaId = appConfig.googleAnalyticsId
const route = useRoute()

const isWidePage = computed(() => route.path === '/bandingkan' || route.path === '/compare')

if (gaId) {
  useHead({
    script: [
      { src: `https://www.googletagmanager.com/gtag/js?id=${gaId}`, async: true },
      {
        innerHTML: `window.dataLayer=window.dataLayer||[];function gtag(){dataLayer.push(arguments)}gtag('js',new Date());gtag('config','${gaId}');`,
        type: 'text/javascript',
      },
    ],
  })
}

useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'Organization',
        name: 'CukupGak',
        url: 'https://faisalaffan.github.io',
        description: 'Kalkulator kelayakan gaji di Malang. Estimasi apakah gajimu cukup untuk biaya hidup.',
      }),
    },
  ],
})
</script>

<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-950 transition-colors">
    <AppNavbar />

    <main class="py-8 px-4">
      <div :class="isWidePage ? 'max-w-6xl' : 'max-w-2xl'" class="mx-auto transition-all duration-300 ease-in-out">
        <NuxtPage />
      </div>
    </main>

    <footer class="border-t border-gray-200/80 dark:border-gray-800/80 py-12 px-4">
      <div class="max-w-4xl mx-auto">
        <p class="text-center text-sm text-gray-500 dark:text-gray-400 mb-6">
          Dibuat oleh <a href="https://mishbahul.dev" class="text-gray-900 dark:text-gray-100 hover:underline" target="_blank" rel="noopener">Mishbahul Khofid</a>
        </p>
        <div class="grid grid-cols-2 gap-4 mx-auto" style="max-width: 400px;">
          <NuxtLink to="/disclaimer" class="group block text-center text-sm text-gray-500 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-100 transition-colors">
            <span class="hidden md:inline">Disclaimer</span>
            <svg class="w-4 h-4 inline-block align-middle transition-transform duration-200 group-hover:translate-x-1" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7" />
            </svg>
          </NuxtLink>
          <NuxtLink to="/privacy" class="group block text-center text-sm text-gray-500 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-100 transition-colors">
            <span class="hidden md:inline">Privasi</span>
            <svg class="w-4 h-4 inline-block align-middle transition-transform duration-200 group-hover:translate-x-1" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7" />
            </svg>
          </NuxtLink>
        </div>
        <p class="text-center text-xs text-gray-400 dark:text-gray-600 mt-8">
          Data estimasi 2026–2025
        </p>
      </div>
    </footer>
  </div>
</template>
