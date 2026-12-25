<script setup>
import { ref, watchEffect, onBeforeUnmount } from 'vue'
import content from './content.json'
import SiteHeader from './components/SiteHeader.vue'
import { lang, pick } from './lang.js'

const copiedId = ref(null)
let copyTimer = null

watchEffect(() => {
  document.title = pick(content.pageTitle)
})

onBeforeUnmount(() => {
  if (copyTimer) clearTimeout(copyTimer)
})

function fallbackCopy(text) {
  const textarea = document.createElement('textarea')
  textarea.value = text
  textarea.setAttribute('readonly', '')
  textarea.style.position = 'fixed'
  textarea.style.opacity = '0'
  textarea.style.pointerEvents = 'none'
  document.body.appendChild(textarea)
  textarea.select()
  let ok = false
  try {
    ok = document.execCommand('copy')
  } catch {
    ok = false
  }
  document.body.removeChild(textarea)
  return ok
}

async function copyChannelValue(channel) {
  let ok = false
  try {
    if (navigator.clipboard?.writeText) {
      await navigator.clipboard.writeText(channel.value)
      ok = true
    } else {
      ok = fallbackCopy(channel.value)
    }
  } catch {
    ok = fallbackCopy(channel.value)
  }

  if (ok) {
    copiedId.value = channel.id
    if (copyTimer) clearTimeout(copyTimer)
    copyTimer = setTimeout(() => {
      if (copiedId.value === channel.id) copiedId.value = null
    }, 2200)
  }
}
</script>

<template>
  <SiteHeader />
  <main class="shell">
    <header class="pt-[4vw] pb-[3vw] max-w-read reveal">
      <p class="eyebrow">{{ pick(content.eyebrow) }}</p>
      <h1
        class="font-display font-bold m-0"
        :class="lang === 'zh'
          ? 'text-[clamp(2.2rem,5.8vw,4.4rem)] leading-[1.14] tracking-tight'
          : 'text-[clamp(2.25rem,6.4vw,4.9rem)] leading-[0.96] tracking-tightest'"
      >
        {{ pick(content.headline[0]) }}<br>
        <em class="not-italic text-accent">{{ pick(content.headline[1]) }}</em>
      </h1>
      <p class="lede">{{ pick(content.intro) }}</p>
    </header>

    <!-- Structured Contact Channels -->
    <section aria-labelledby="channels-heading" class="reveal">
      <div class="flex items-center justify-between border-b border-line pb-3">
        <h2 id="channels-heading" class="font-mono text-[0.72rem] uppercase tracking-[0.08em] text-muted m-0">
          {{ pick(content.ui.channelsHeading) }}
        </h2>
        <span class="font-mono text-[0.68rem] text-muted">0{{ content.channels.length }}</span>
      </div>

      <div class="divide-y divide-line border-b border-line">
        <article
          v-for="channel in content.channels"
          :key="channel.id"
          class="py-6 flex flex-col md:flex-row md:items-center md:justify-between gap-4"
        >
          <div class="min-w-0 max-w-xl">
            <div class="flex flex-wrap items-center gap-2.5 mb-2">
              <span class="card-index">{{ channel.index }}</span>
              <span class="font-mono text-[0.66rem] uppercase tracking-[0.08em] px-2 py-0.5 border border-line rounded-sm text-acid bg-panel">
                {{ pick(channel.tag) }}
              </span>
              <span class="font-mono text-[0.74rem] text-muted">
                {{ pick(channel.label) }}
              </span>
            </div>
            <p class="m-0 text-sm text-muted leading-relaxed">
              {{ pick(channel.note) }}
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-2.5 md:justify-end shrink-0 min-w-0">
            <a
              :href="channel.href"
              :target="channel.external ? '_blank' : undefined"
              :rel="channel.external ? 'noopener noreferrer' : undefined"
              class="font-display font-medium text-[1.15rem] md:text-[1.28rem] text-ink hover:text-accent transition-colors duration-200 break-all"
            >
              {{ channel.value }}
              <span class="font-mono text-[0.82rem] ml-1 text-accent">↗</span>
            </a>

            <button
              v-if="channel.copyable"
              type="button"
              @click="copyChannelValue(channel)"
              :data-copy-id="channel.id"
              :aria-label="`${pick(content.ui.copy)} ${channel.value}`"
              class="font-mono text-[0.7rem] uppercase tracking-[0.06em] px-2.5 py-1.5 border rounded-sm transition-colors duration-200"
              :class="copiedId === channel.id
                ? 'border-acid text-acid bg-panel'
                : 'border-line text-muted hover:border-accent hover:text-accent bg-panel'"
            >
              {{ copiedId === channel.id ? pick(content.ui.copied) : pick(content.ui.copy) }}
            </button>
          </div>
        </article>
      </div>
    </section>

    <!-- Formal Availability & Dual-Track Focus Summary Card -->
    <section aria-labelledby="availability-heading" class="mt-10 delay-1">
      <div class="bg-panel border border-line rounded-sm p-6 md:p-8">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-5 border-b border-line">
          <h2 id="availability-heading" class="font-mono text-[0.74rem] uppercase tracking-[0.08em] text-acid m-0">
            {{ pick(content.availability.eyebrow) }}
          </h2>
          <span class="inline-flex items-center self-start sm:self-auto font-mono text-[0.68rem] uppercase tracking-[0.06em] px-2.5 py-1 border border-acid/60 text-acid rounded-sm">
            {{ pick(content.availability.status) }}
          </span>
        </div>

        <dl class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 py-5 border-b border-line m-0">
          <div v-for="item in content.availability.meta" :key="item.label.en" class="min-w-0">
            <dt class="font-mono text-[0.66rem] uppercase tracking-[0.08em] text-muted mb-1">
              {{ pick(item.label) }}
            </dt>
            <dd class="m-0 text-sm font-semibold text-ink leading-snug break-words">
              {{ pick(item.value) }}
            </dd>
          </div>
        </dl>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 pt-6">
          <div
            v-for="track in content.availability.tracks"
            :key="track.id"
            class="border border-line rounded-sm p-5 bg-bg/40 flex flex-col justify-between gap-4 min-w-0"
          >
            <div>
              <p class="font-mono text-[0.66rem] uppercase tracking-[0.08em] text-accent m-0 mb-2">
                {{ pick(track.tag) }}
              </p>
              <h3 class="font-display font-medium text-lg text-ink m-0 mb-2">
                {{ pick(track.title) }}
              </h3>
              <p class="text-sm text-muted leading-relaxed m-0">
                {{ pick(track.description) }}
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-3 pt-1">
              <a
                :href="track.ctaHref"
                class="font-mono text-[0.72rem] uppercase tracking-[0.06em] px-3 py-1.5 border border-accent text-accent rounded-sm hover:bg-accent hover:text-bg transition-colors duration-200"
              >
                {{ pick(track.ctaLabel) }} →
              </a>
              <a
                :href="track.secondaryHref"
                class="font-mono text-[0.72rem] uppercase tracking-[0.06em] text-muted hover:text-ink transition-colors duration-200"
              >
                {{ pick(track.secondaryLabel) }} ↗
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>
