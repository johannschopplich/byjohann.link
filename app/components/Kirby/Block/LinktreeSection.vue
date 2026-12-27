<script setup lang="ts">
import type { KirbyBlock } from 'kirby-types'
import airmail from '~/assets/icons/airmail.svg?raw'
import github from '~/assets/icons/github.svg?raw'
import instagram from '~/assets/icons/instagram.svg?raw'
import kirbyTools from '~/assets/icons/kirby-tools.svg?raw'
import linkedin from '~/assets/icons/linkedin.svg?raw'
import website from '~/assets/icons/website.svg?raw'
import x from '~/assets/icons/x.svg?raw'
import youtube from '~/assets/icons/youtube.svg?raw'

const props = defineProps<{
  block: KirbyBlock<
    'linktree-section',
    {
      links: {
        title: string
        link: string
      }[]
    }
  >
}>()

const ICONS: Record<string, string> = {
  'https://johann.schopplich.com': website,
  'https://github.com': github,
  'https://www.linkedin.com': linkedin,
  'https://www.instagram.com': instagram,
  'https://www.youtube.com': youtube,
  'https://x.com': x,
  'https://kirby.tools': kirbyTools,
  'mailto:': airmail,
}

const linksWithIcons = props.block.content.links.map((item) => {
  const urlPrefix = Object.keys(ICONS).find((key) => item.link.startsWith(key))

  return { ...item, icon: urlPrefix && ICONS[urlPrefix] }
})
</script>

<template>
  <ul
    role="list"
    class="linktree-section not-prose mt-$gap space-y-$gap"
    style="--gap: calc(2 * var(--un-prose-space-y))"
  >
    <li v-for="(item, index) in linksWithIcons" :key="index">
      <a
        :href="item.link"
        class="halftone-bg py-1.5 decoration-[length:var(--un-decoration-thickness)] underline-offset-[var(--un-decoration-offset)] inline-flex w-full items-center justify-center -my-0.5 focus-visible:outline-2 focus-visible:outline-current focus-visible:outline-offset-2 focus-visible:outline hover:underline hover:decoration-primary-500 active:translate-y-[1px] dark:[--un-halftone-color:var(--colors-stone-400)] hover:[--un-halftone-color:var(--un-color-primary-600)] dark:hover:decoration-primary-400 dark:hover:[--un-halftone-color:var(--un-color-primary-400)]"
      >
        <!-- The shadows cut the shape of the icon out of the dots, as wide as around the text. -->
        <span
          v-if="item.icon"
          aria-hidden="true"
          class="grid w-6.5 [filter:drop-shadow(2px_0_var(--un-color-background))_drop-shadow(-2px_0_var(--un-color-background))_drop-shadow(0_2px_var(--un-color-background))_drop-shadow(0_-2px_var(--un-color-background))] inset-y-0 left-3.25 place-content-center absolute"
          v-html="item.icon"
        />
        <span>{{ item.title }}</span>
      </a>
    </li>
  </ul>
</template>
