<!-- One comparison (/sessions/:sid/comparisons/:cid): summary, shared / only-A / only-B, energy verdict. -->
<script setup lang="ts">
import Chip from 'primevue/chip'
import Message from 'primevue/message'
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import { useLabels } from '@/composables/useLabels'
import { useWorkspaceContext } from '@/composables/workspaceContext'
import { formatDate, formatTime } from '@/lib/format'
import { noEstimateText, verdictText } from '@/lib/sustainability'
import { useProvidersStore } from '@/stores/providers'
import { useWorkspaceStore } from '@/stores/workspace'

import AiNotice from './AiNotice.vue'
import FailedNotice from './FailedNotice.vue'
import InputCard from './InputCard.vue'
import ResultHeader from './ResultHeader.vue'

const route = useRoute()
const router = useRouter()
const ws = useWorkspaceStore()
const providers = useProvidersStore()
const labels = useLabels()
const context = useWorkspaceContext()

const comparison = computed(
  () => ws.comparisons.find((c) => c.comparison_id === String(route.params.cid)) ?? null,
)

const meta = computed(() => {
  const c = comparison.value
  if (!c) return ''
  return `${providers.fullLabel(c.provider, c.model)} · ${formatDate(c.created_at)}, ${formatTime(c.created_at)}`
})

const sameDocumentNote = computed(() => {
  const c = comparison.value
  if (!c?.same_document) return null
  const [a, b] = c.inputs
  const models = [a, b]
    .map((i) => (i?.provider && i.model ? providers.shortLabel(i.provider, i.model) : '?'))
    .join(' vs ')
  return `Both analyses are of ${a?.document_name ?? 'the same document'} (${models}). This compares the models, not the content.`
})

const rows = computed(() => {
  const p = comparison.value?.payload
  if (!p) return []
  return [
    {
      label: 'Keywords',
      cells: [p.shared_keywords, p.keywords_only_a, p.keywords_only_b],
      chips: true,
    },
    { label: 'Topics', cells: [p.shared_topics, p.topics_only_a, p.topics_only_b], chips: false },
  ]
})

function confirmDelete(): void {
  const c = comparison.value
  if (!c) return
  context.confirmDelete({
    title: 'Delete this comparison?',
    intro: `${labels.comparisonTitle(c)}. The input analyses stay.`,
    subject: 'this comparison',
    action: async () => {
      await ws.deleteComparison(c.comparison_id)
      await router.push({ name: 'workspace' })
    },
  })
}
</script>

<template>
  <div v-if="comparison" class="stack">
    <ResultHeader
      :title="labels.comparisonTitle(comparison)"
      :status="comparison.status"
      :meta="meta"
      @delete="confirmDelete"
    />

    <div class="inputs">
      <InputCard v-for="input in comparison.inputs" :key="input.label" :input="input" />
    </div>
    <Message v-if="sameDocumentNote" severity="info">{{ sameDocumentNote }}</Message>

    <FailedNotice
      v-if="comparison.status === 'failed'"
      :id="comparison.comparison_id"
      kind="comparison"
      :error="comparison.error"
      :failure-kind="comparison.failure_kind"
    />
    <Message v-if="comparison.status === 'partial'" severity="warn">
      Partial result: {{ comparison.error }}
    </Message>

    <template v-if="comparison.payload">
      <section class="section">
        <h3 class="h2">Summary</h3>
        <p class="prose">{{ comparison.payload.summary }}</p>
      </section>

      <div class="card matrix">
        <div class="hd" />
        <div class="hd">Shared</div>
        <div class="hd">Only in A</div>
        <div class="hd">Only in B</div>
        <template v-for="row in rows" :key="row.label">
          <div class="rl">{{ row.label }}</div>
          <div v-for="(cell, i) in row.cells" :key="i">
            <div v-if="row.chips" class="chips">
              <Chip v-for="k in cell" :key="k" :label="k" />
            </div>
            <ul v-else class="plain">
              <li v-for="t in cell" :key="t">{{ t }}</li>
            </ul>
            <span v-if="cell.length === 0" class="meta">None</span>
          </div>
        </template>
      </div>
      <AiNotice
        :model="providers.fullLabel(comparison.provider, comparison.model)"
        kind="comparison"
      />
    </template>

    <div class="card sunk verdict">
      <i class="pi pi-bolt" />
      <div class="section">
        <span class="sm strong">{{ verdictText(comparison.sustainability) }}</span>
        <span class="meta">
          From the two analyses' stored estimates; the comparison call itself is not counted.
          {{ noEstimateText(comparison.sustainability.no_estimate_inputs) }}
        </span>
      </div>
    </div>
  </div>

  <div v-else-if="!ws.loading" class="stack">
    <RouterLink :to="{ name: 'workspace' }">← Back to results</RouterLink>
    <Message severity="warn">This comparison does not exist any more.</Message>
  </div>
</template>

<style scoped>
.inputs {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
.matrix {
  display: grid;
  grid-template-columns: 112px repeat(3, minmax(0, 1fr));
}
.matrix > div {
  padding: 12px 16px;
  border-top: 1px solid var(--line);
}
.matrix > .hd {
  border-top: 0;
  padding-top: 8px;
  padding-bottom: 8px;
  font-size: 12px;
  line-height: 16px;
  color: var(--text-3);
}
.matrix > .rl {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-2);
}
.plain {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
}
.verdict {
  padding: 12px 16px;
  display: flex;
  gap: 12px;
  align-items: flex-start;
}
.verdict .pi {
  margin-top: 3px;
  color: var(--text-2);
}
</style>
