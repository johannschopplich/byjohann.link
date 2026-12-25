<script setup lang="ts">
import type { KirbyBlock } from 'kirby-types'
import type { Component } from 'vue'
import {
  KirbyBlockHeading,
  KirbyBlockImage,
  KirbyBlockLine,
  KirbyBlockLinktreeSection,
  KirbyBlockList,
  KirbyBlockQuote,
  KirbyBlockText,
} from '#components'

defineProps<{
  blocks: KirbyBlock[]
}>()

const blockComponents: Record<string, Component> = {
  heading: KirbyBlockHeading,
  image: KirbyBlockImage,
  line: KirbyBlockLine,
  list: KirbyBlockList,
  quote: KirbyBlockQuote,
  text: KirbyBlockText,
  'linktree-section': KirbyBlockLinktreeSection,
}
</script>

<template>
  <div class="prose text-center" style="--un-prose-space-y: 0.5rem">
    <template v-for="(block, index) in blocks" :key="index">
      <component :is="blockComponents[block.type]" :block="block" />
    </template>
  </div>
</template>
