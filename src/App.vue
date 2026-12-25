<script setup>
import { ref, watchEffect, onBeforeUnmount } from 'vue'
import content from './content.json'
import SiteHeader from './components/SiteHeader.vue'
import { pick } from './lang.js'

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
  try { ok = document.execCommand('copy') } catch { ok = false }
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
    <header class="pb-6 border-b border-line reveal">
      <h1 class="font-display font-semibold text-[1.95rem] sm:text-[2.2rem] leading-tight tracking-tight text-ink m-0">
        {{ pick(content.heading) }}
      </h1>
      <p class="lede mt-2.5 mb-0 max-w-2xl">
        {{ pick(content.intro) }}
      </p>
    </header>

    <div class="mt-8 grid gap-8 lg:grid-cols-[1.35fr_0.95fr] items-start delay-1">
      <!-- Left: Direct Contact Channels -->
      <section aria-labelledby="channels-heading">
        <h2 id="channels-heading" class="font-display font-semibold text-[1.15rem] text-ink m-0 mb-4">
          {{ pick(content.ui.channelsHeading) }}
        </h2>

        <div class="rounded-lg border border-line divide-y divide-line bg-bg">
          <article
            v-for="channel in content.channels"
            :key="channel.id"
            class="p-5 flex flex-col gap-3"
          >
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-2 min-w-0">
                <span class="px-2 py-0.5 rounded bg-accentSoft text-accent font-mono text-[0.7rem] font-medium">
                  {{ pick(channel.tag) }}
                </span>
                <span class="text-[0.84rem] font-medium text-muted">
                  {{ pick(channel.label) }}
                </span>
              </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-3">
              <a
                :href="channel.href"
                :target="channel.external ? '_blank' : undefined"
                :rel="channel.external ? 'noopener noreferrer' : undefined"
                class="font-mono text-[0.98rem] font-medium text-ink hover:text-accent transition-colors break-all"
              >
                {{ channel.value }}
              </a>

              <div class="flex items-center gap-2 shrink-0">
                <button
                  v-if="channel.copyable"
                  type="button"
                  @click="copyChannelValue(channel)"
                  :data-copy-id="channel.id"
                  class="px-2.5 py-1 rounded-md border text-[0.78rem] font-medium transition-colors"
                  :class="copiedId === channel.id
                    ? 'border-accent bg-accentSoft text-accent'
                    : 'border-line bg-panel text-muted hover:text-ink hover:border-accent/60'"
                >
                  {{ copiedId === channel.id ? pick(content.ui.copied) : pick(content.ui.copy) }}
                </button>
                <a
                  :href="channel.href"
                  :target="channel.external ? '_blank' : undefined"
                  :rel="channel.external ? 'noopener noreferrer' : undefined"
                  class="px-2.5 py-1 rounded-md border border-line bg-panel text-[0.78rem] font-medium text-accent hover:border-accent transition-colors"
                >
                  {{ channel.external ? pick(content.ui.openExternal) : pick(content.ui.sendEmail) }}
                </a>
              </div>
            </div>

            <p class="m-0 text-[0.86rem] text-muted leading-relaxed">
              {{ pick(channel.note) }}
            </p>
          </article>
        </div>
      </section>

      <!-- Right: Availability & Academic / Recruiting Context -->
      <aside aria-labelledby="availability-heading" class="rounded-lg border border-line bg-panel/75 p-5 sm:p-6 space-y-5">
        <div>
          <span class="inline-block px-2.5 py-1 rounded-full bg-accentSoft text-accent text-[0.75rem] font-medium mb-3">
            {{ pick(content.availability.status) }}
          </span>
          <h2 id="availability-heading" class="font-display font-semibold text-[1.12rem] text-ink m-0">
            {{ pick(content.availability.heading) }}
          </h2>
        </div>

        <dl class="m-0 space-y-3 pt-3 border-t border-line">
          <div v-for="item in content.availability.meta" :key="item.label.en" class="min-w-0">
            <dt class="text-[0.74rem] font-mono uppercase tracking-[0.04em] text-muted">
              {{ pick(item.label) }}
            </dt>
            <dd class="m-0 mt-0.5 text-[0.88rem] font-medium text-ink leading-snug">
              {{ pick(item.value) }}
            </dd>
          </div>
        </dl>

        <div class="space-y-3 pt-4 border-t border-line">
          <div
            v-for="track in content.availability.tracks"
            :key="track.id"
            class="rounded-md border border-line bg-bg p-4"
          >
            <h3 class="font-display font-semibold text-[0.96rem] text-ink m-0">
              {{ pick(track.title) }}
            </h3>
            <p class="text-[0.84rem] text-muted leading-relaxed mt-1.5 mb-2.5">
              {{ pick(track.description) }}
            </p>
            <a
              :href="track.ctaHref"
              class="inline-flex items-center gap-1 text-[0.82rem] font-medium text-accent hover:underline underline-offset-4"
            >
              <span>{{ pick(track.ctaLabel) }}</span>
              <span aria-hidden="true">→</span>
            </a>
          </div>
        </div>
      </aside>
    </div>
  </main>
</template>
