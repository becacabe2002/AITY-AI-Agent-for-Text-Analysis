<!-- One synthesis (/sessions/:sid/syntheses/:yid): text, shared keywords/topics, summed energy. -->
<script setup lang="ts">
import Chip from 'primevue/chip'
import Message from 'primevue/message'
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import { useLabels } from '@/composables/useLabels'
import { useWorkspaceContext } from '@/composables/workspaceContext'
import { formatCo2e, formatDate, formatEnergy, formatTime } from '@/lib/format'
import type { Stat } from '@/lib/results'
import { useProvidersStore } from '@/stores/providers'
import { useWorkspaceStore } from '@/stores/workspace'

import AiNotice from './AiNotice.vue'
import FailedNotice from './FailedNotice.vue'
import InputCard from './InputCard.vue'
import ResultHeader from './ResultHeader.vue'
import StatsPanel from './StatsPanel.vue'

const route = useRoute()
const router = useRouter()
const ws = useWorkspaceStore()
const providers = useProvidersStore()
const labels = useLabels()
const context = useWorkspaceContext()

const synthesis = computed(
  () => ws.syntheses.find((s) => s.synthesis_id === String(route.params.yid)) ?? null,
)

const meta = computed(() => {
  const s = synthesis.value
  if (!s) return ''
  return `${providers.fullLabel(s.provider, s.model)} · ${formatDate(s.created_at)}, ${formatTime(s.created_at)}`
})

const stats = computed<Stat[]>(() => {
  const s = synthesis.value?.sustainability
  if (!s) return []
  return [
    { label: 'Energy, sum of inputs', value: formatEnergy(s.energy_kwh) ?? '—' },
    { label: 'CO₂e, sum of inputs', value: formatCo2e(s.co2e_kg) ?? '—' },
  ]
})

const note = computed(() => {
  const s = synthesis.value?.sustainability
  if (!s) return ''
  const missing = s.no_estimate_inputs.length
  const lead =
    missing === 0
      ? ''
      : `${missing} ${missing === 1 ? 'input has' : 'inputs have'} no estimate and ${missing === 1 ? 'counts' : 'count'} as 0. `
  return `${lead}The synthesis call itself is not counted.`
})

/** The methodology chip names one source when all estimated inputs share it. */
const source = computed(() => {
  const sources = synthesis.value?.sustainability.sources ?? []
  return sources.length === 1 ? sources[0] : null
})

function confirmDelete(): void {
  const s = synthesis.value
  if (!s) return
  context.confirmDelete({
    title: 'Delete this synthesis?',
    intro: `${labels.synthesisTitle(s)}. The input analyses stay.`,
    subject: 'this synthesis',
    action: async () => {
      await ws.deleteSynthesis(s.synthesis_id)
      await router.push({ name: 'workspace' })
    },
  })
}
</script>

<template>
  <div v-if="synthesis" class="stack">
    <ResultHeader
      :title="labels.synthesisTitle(synthesis)"
      :status="synthesis.status"
      :meta="meta"
      @delete="confirmDelete"
    />

    <div class="inputs">
      <InputCard v-for="input in synthesis.inputs" :key="input.label" :input="input" show-energy />
    </div>

    <FailedNotice
      v-if="synthesis.status === 'failed'"
      :id="synthesis.synthesis_id"
      kind="synthesis"
      :error="synthesis.error"
      :failure-kind="synthesis.failure_kind"
    />
    <Message v-if="synthesis.status === 'partial'" severity="warn">
      Partial result: {{ synthesis.error }}
    </Message>

    <template v-if="synthesis.payload">
      <section class="section">
        <h3 class="h2">Synthesis</h3>
        <p class="prose">{{ synthesis.payload.synthesis }}</p>
      </section>
      <section class="section">
        <h3 class="h2">Shared keywords</h3>
        <div class="chips">
          <Chip v-for="k in synthesis.payload.shared_keywords" :key="k" :label="k" />
          <span v-if="!synthesis.payload.shared_keywords.length" class="meta">None</span>
        </div>
      </section>
      <section class="section">
        <h3 class="h2">Shared topics</h3>
        <ul class="topics">
          <li v-for="t in synthesis.payload.shared_topics" :key="t">{{ t }}</li>
        </ul>
        <span v-if="!synthesis.payload.shared_topics.length" class="meta">None</span>
      </section>
      <AiNotice
        :model="providers.fullLabel(synthesis.provider, synthesis.model)"
        kind="synthesis"
      />
    </template>

    <StatsPanel :stats="stats" :source="source" :note="note" />
  </div>

  <div v-else-if="!ws.loading" class="stack">
    <RouterLink :to="{ name: 'workspace' }">← Back to results</RouterLink>
    <Message severity="warn">This synthesis does not exist any more.</Message>
  </div>
</template>

<style scoped>
.inputs {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
}
.topics {
  padding-left: 18px;
  font-size: 14px;
  line-height: 22px;
}
</style>
