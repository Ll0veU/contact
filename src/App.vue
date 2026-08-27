<script setup>
import content from './content.json'
import SiteHeader from './components/SiteHeader.vue'
</script>

<template>
  <SiteHeader />
  <main class="shell">
    <header class="pt-[6vw] pb-[4vw] max-w-read">
      <p class="eyebrow">Open channel</p>
      <h1 class="font-display font-bold leading-[0.9] tracking-tightest text-[clamp(3.5rem,8vw,7rem)] m-0">
        {{ content.headline[0] }}<br>
        <em class="not-italic text-accent">{{ content.headline[1] }}</em>
      </h1>
      <p class="lede">{{ content.intro }}</p>
    </header>

    <section class="contact-links border-t border-line">
      <a v-for="link in content.links" :key="link.href"
        :href="link.href"
        class="flex justify-between items-center border-b border-line py-6 group transition-colors duration-200 hover:text-accent
               max-md:block">
        <span class="font-mono text-[0.72rem] uppercase tracking-[0.08em] text-muted">{{ link.label }}</span>
        <strong class="font-display font-medium text-[1.3rem] max-md:block max-md:mt-2">{{ link.value }} ↗</strong>
      </a>
    </section>
  </main>
</template>
