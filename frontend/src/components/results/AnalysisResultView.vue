<!-- One analysis in the centre (/sessions/:sid/analyses/:aid): summary, keywords, topics, figures. -->
<script setup lang="ts">
import Chip from 'primevue/chip'
import Message from 'primevue/message'
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import { useLabels } from '@/composables/useLabels'
import { useWorkspaceContext } from '@/composables/workspaceContext'
import { resultsBuiltOn } from '@/lib/cascade'
import {
  formatCo2e,
  formatDuration,
  formatEnergy,
  formatNumber,
  formatTimeRange,
} from '@/lib/format'
import type { Stat } from '@/lib/results'
import { useProvidersStore } from '@/stores/providers'
import { useWorkspaceStore } from '@/stores/workspace'

import AiNotice from './AiNotice.vue'
import FailedNotice from './FailedNotice.vue'
import ResultHeader from './ResultHeader.vue'
import StatsPanel from './StatsPanel.vue'

const route = useRoute()
const router = useRouter()
const ws = useWorkspaceStore()
const providers = useProvidersStore()
const labels = useLabels()
const context = useWorkspaceContext()

const analysis = computed(() => ws.analysesById.get(String(route.params.aid)) ?? null)
const document = computed(() =>
  analysis.value ? ws.documentsById.get(analysis.value.document_id) : undefined,
)

const inactive = computed(
  () =>
    !!analysis.value && providers.isInactiveModel(analysis.value.provider, analysis.value.model),
)

const meta = computed(() => {
  const a = analysis.value
  if (!a) return ''
  return `${providers.fullLabel(a.provider, a.model)} · ${formatTimeRange(a.created_at, a.finished_at)}`
})

const stats = computed<Stat[]>(() => {
  const a = analysis.value
  if (!a) return []
  const s = a.sustainability
  const usage = a.token_usage
  const rows: Stat[] = [
    { label: 'Energy', value: formatEnergy(s.energy_kwh) ?? '—' },
    { label: 'CO₂e', value: formatCo2e(s.co2e_kg) ?? '—' },
  ]
  if (usage)
    rows.push({
      label: 'Tokens',
      value: `${formatNumber(usage.prompt_tokens ?? 0)} in · ${formatNumber(usage.output_tokens ?? 0)} out`,
      small: true,
    })
  rows.push({ label: 'Time', value: formatDuration(s.latency_seconds), small: true })
  const words = document.value?.word_count
  if (a.used_words !== null)
    rows.push({
      label: 'Words used',
      value: words
        ? `${formatNumber(a.used_words)} of ${formatNumber(words)}`
        : formatNumber(a.used_words),
      small: true,
    })
  return rows
})

function confirmDelete(): void {
  const a = analysis.value
  if (!a) return
  const dependants = resultsBuiltOn([a.analysis_id], ws.comparisons, ws.syntheses)
  context.confirmDelete({
    title: 'Delete this analysis?',
    intro: `Analysis of ${labels.documentName(a.document_id)} (${providers.shortLabel(a.provider, a.model)}).`,
    dependants: dependants.map(labels.dependantLine),
    subject: 'this analysis',
    action: async () => {
      await ws.deleteAnalysis(a.analysis_id)
      await router.push({ name: 'workspace' })
    },
  })
}
</script>

<template>
  <div v-if="analysis" class="stack">
    <ResultHeader
      :title="labels.analysisTitle(analysis, false)"
      :status="analysis.status"
      :meta="meta"
      @delete="confirmDelete"
    />

    <Message v-if="inactive" severity="info">
      Made with an inactive AITY Built-in model ({{ analysis.model }}) — view only. A new analysis
      of this document uses the active model.
    </Message>
    <Message v-if="analysis.truncation_warning" severity="warn">
      {{ analysis.truncation_warning }}
    </Message>
    <FailedNotice
      v-if="analysis.status === 'failed'"
      :id="analysis.analysis_id"
      kind="analysis"
      :error="analysis.error"
      :failure-kind="analysis.failure_kind"
      :view-only="inactive"
    />
    <Message v-if="analysis.status === 'partial'" severity="warn">
      Partial result: {{ analysis.error }}. It can be read but not compared or synthesised.
    </Message>

    <template v-if="analysis.payload">
      <section class="section">
        <h3 class="h2">Summary</h3>
        <p class="prose">{{ analysis.payload.summary }}</p>
      </section>
      <section class="section">
        <h3 class="h2">Keywords</h3>
        <div class="chips">
          <Chip v-for="k in analysis.payload.keywords" :key="k" :label="k" />
        </div>
      </section>
      <section class="section">
        <h3 class="h2">Topics</h3>
        <ul class="topics">
          <li v-for="t in analysis.payload.topics" :key="t.label">
            <span class="strong">{{ t.label }}</span> — <span class="t2">{{ t.description }}</span>
          </li>
        </ul>
      </section>
      <AiNotice :model="providers.fullLabel(analysis.provider, analysis.model)" kind="analysis" />
    </template>

    <StatsPanel :stats="stats" :source="analysis.sustainability.estimation_source" />
  </div>

  <div v-else-if="!ws.loading" class="stack">
    <RouterLink :to="{ name: 'workspace' }">← Back to results</RouterLink>
    <Message severity="warn">This analysis does not exist any more.</Message>
  </div>
</template>

<style scoped>
.topics {
  padding-left: 18px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 14px;
  line-height: 22px;
  max-width: 720px;
}
</style>
