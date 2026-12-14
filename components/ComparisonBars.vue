<script setup>
import { computed } from 'vue'

const props = defineProps({
  rows: { type: Array, required: true },
  unit: { type: String, default: '' },
})

// Both series share the same zero and maximum, including when all values are zero.
const maximum = computed(() => Math.max(...props.rows.flatMap(row => [row.before, row.after])) || 1)
</script>

<template>
  <div class="grid grid-cols-[auto_auto_1fr_auto] items-center gap-x-5 gap-y-1 tabular-nums">
    <template v-for="(row, index) in rows" :key="row.label">
      <div v-if="index" class="col-span-4 h-3" aria-hidden="true" />
      <strong class="row-span-2 text-xl mr-4">{{ row.label }}</strong>
      <template v-for="(label, key) in { before: 'Avant', after: 'Après' }" :key="key">
        <span class="text-base">{{ label }}</span>
        <div>
          <div class="h-3 rounded-sm bg-current" :class="key === 'before' ? 'opacity-40' : 'deck-accent-text'"
            :style="{ width: row[key] / maximum * 100 + '%' }" />
        </div>
        <span class="text-right">{{ row[key] }} {{ unit }}</span>
      </template>
    </template>
  </div>
</template>
