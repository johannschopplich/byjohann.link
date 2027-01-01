<script setup lang="ts">
import type { KirbyBlock } from 'kirby-types'
import finanzfluss from '~/assets/icons/finanzfluss.svg?raw'

const props = defineProps<{
  block: KirbyBlock<'text'>
}>()

// Inline, so that `brand-icon.css` can animate it on hover.
const icon = finanzfluss.trim().replace('<svg', '<svg aria-hidden="true"')
const text = props.block.content.text.replace(
  /<a [^>]*href="https:\/\/www\.finanzfluss\.de[^>]*>/g,
  (openingTag) => openingTag + icon,
)
</script>

<template>
  <div class="prose" v-html="text" />
</template>
