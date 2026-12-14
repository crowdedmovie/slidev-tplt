<script setup>
import { computed, ref } from 'vue'

const price = 12
const rent = 180
const capacity = 24
const threshold = rent / price
const tickets = ref(10)
const revenue = computed(() => tickets.value * price)
const balance = computed(() => revenue.value - rent)
const status = computed(() => {
  if (balance.value < 0) return { text: 'Déficit', color: 'deck-critical' }
  if (balance.value === 0) return { text: 'Équilibre', color: 'deck-warning' }
  return { text: 'Bénéfice', color: 'deck-success' }
})
</script>

<template>
  <div class="deck-panel rounded-xl p-6">
    <div class="flex items-center justify-between">
      <div>
        <div class="font-semibold">{{ tickets }} {{ tickets === 1 ? 'billet' : 'billets' }} × {{ price }} € = {{ revenue }} €</div>
        <div class="text-base">Location de la salle · {{ rent }} €</div>
      </div>
      <output class="text-right font-semibold" :class="status.color">
        <div class="text-3xl">{{ balance > 0 ? '+' : '' }}{{ balance }} €</div>
        {{ status.text }}
      </output>
    </div>
    <div class="relative mt-5 mb-9 h-3 rounded-full" style="background: color-mix(in srgb, currentColor 14%, transparent)" aria-hidden="true">
      <div class="h-full rounded-full bg-current" :class="status.color"
        :style="{ width: tickets / capacity * 100 + '%' }" />
      <div class="absolute -top-1.5 flex flex-col items-center -translate-x-1/2" :style="{ left: threshold / capacity * 100 + '%' }">
        <span class="h-6 w-0.5 bg-current" />
        <span class="text-sm">Seuil · {{ threshold }}</span>
      </div>
    </div>
    <label class="flex items-center gap-4 text-base">
      Billets vendus
      <input v-model.number="tickets" type="range" min="0" :max="capacity"
        class="min-w-0 flex-1" style="accent-color: var(--deck-accent)" @keydown.left.stop @keydown.right.stop @keydown.up.stop @keydown.down.stop />
      <span class="tabular-nums">{{ tickets }} / {{ capacity }}</span>
    </label>
  </div>
</template>
