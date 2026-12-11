<!-- Compare (2 analyses) or Synthesise (2–5, one per document) the ticked analyses with a chosen model. -->
<script setup lang="ts">
import Button from 'primevue/button'
import Dialog from 'primevue/dialog'
import Message from 'primevue/message'
import { computed, ref, watch } from 'vue'

import { ApiError } from '@/api/client'
import type { AnalysisResultOut } from '@/api/types'
import { useLabels } from '@/composables/useLabels'
import { errorText } from '@/lib/messages'
import { useApiKeysStore } from '@/stores/apikeys'
import { useProvidersStore } from '@/stores/providers'
import { useWorkspaceStore } from '@/stores/workspace'

import ModelPicker, { type ModelChoice } from './ModelPicker.vue'

const visible = defineModel<boolean>('visible', { required: true })
const props = defineProps<{
  kind: 'comparison' | 'synthesis'
  /** The ticked analyses, in tick order (A, B for a comparison). */
  inputs: AnalysisResultOut[]
}>()
const emit = defineEmits<{ submitted: [] }>()

const ws = useWorkspaceStore()
const providers = useProvidersStore()
const keys = useApiKeysStore()
const labels = useLabels()

const choice = ref<ModelChoice | null>(null)
const busy = ref(false)
const error = ref<ApiError | null>(null)

watch(visible, (open) => {
  if (open) error.value = null
})

const isComparison = computed(() => props.kind === 'comparison')
const header = computed(() =>
  isComparison.value ? 'Compare 2 analyses' : `Synthesise ${props.inputs.length} analyses`,
)
const sameDocument = computed(
  () => isComparison.value && props.inputs[0]?.document_id === props.inputs[1]?.document_id,
)

function key(index: number): string {
  return isComparison.value ? (index === 0 ? 'A' : 'B') : String(index + 1)
}

async function run(): Promise<void> {
  if (!choice.value) return
  busy.value = true
  error.value = null
  const ids = props.inputs.map((a) => a.analysis_id)
  try {
    if (isComparison.value) await ws.compare(ids, choice.value.provider, choice.value.model)
    else await ws.synthesise(ids, choice.value.provider, choice.value.model)
    emit('submitted')
    visible.value = false
  } catch (e) {
    error.value = e instanceof ApiError ? e : new ApiError(0, 'unknown', errorText(e))
    if (error.value.code === 'missing_api_key') await keys.load().catch(() => undefined)
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <Dialog v-model:visible="visible" modal :header="header" class="aity-dialog" :draggable="false">
    <div class="dialog-body">
      <div class="section">
        <div v-for="(a, i) in inputs" :key="a.analysis_id" class="pick">
          <span class="key">{{ key(i) }}</span>
          <span class="clamp-1 strong">{{ labels.documentName(a.document_id) }}</span>
          <span class="spacer" />
          <span class="meta">{{ providers.shortLabel(a.provider, a.model) }}</span>
        </div>
      </div>
      <Message v-if="sameDocument" severity="info" size="small">
        Same document — this compares the models, not the content
      </Message>
      <ModelPicker v-model="choice" sends="analyses" />
      <p v-if="!isComparison" class="meta">
        Only ok analyses, at most one per document, 2–5 in total
      </p>
      <!-- missing_api_key: the model picker shows the warning once the key list is re-read -->
      <Message v-if="error && error.code !== 'missing_api_key'" severity="error" size="small">
        {{ errorText(error) }}
      </Message>
      <div class="dialog-actions">
        <Button label="Cancel" severity="secondary" variant="outlined" @click="visible = false" />
        <Button
          :label="isComparison ? 'Run comparison' : 'Run synthesis'"
          :loading="busy"
          :disabled="!choice"
          @click="run"
        />
      </div>
    </div>
  </Dialog>
</template>
