<!-- Provider/model Select grouped by provider (GET /providers) with latency, cost, privacy (what is sent to a cloud provider) and key hints. -->
<script setup lang="ts">
import Message from 'primevue/message'
import Select from 'primevue/select'
import { computed, onMounted } from 'vue'

import type { ProviderName } from '@/api/types'
import { BUILTIN_PROVIDER, latencyHint } from '@/lib/constants'
import { cloudModelHint, type SentContent } from '@/lib/notices'
import { useApiKeysStore } from '@/stores/apikeys'
import { useProvidersStore } from '@/stores/providers'

export interface ModelChoice {
  provider: ProviderName
  model: string
}

const choice = defineModel<ModelChoice | null>({ required: true })
const props = withDefaults(
  defineProps<{
    /** What a cloud call sends: the document text (Analyse) or the analyses (Compare/Synthesise). */
    sends?: SentContent
  }>(),
  { sends: 'document' },
)

const providers = useProvidersStore()
const keys = useApiKeysStore()

const SEP = '::'

const groups = computed(() =>
  providers.providers.map((p) => ({
    label: p.display_name,
    items: p.models.map((m) => ({ label: m.display_name, value: `${p.name}${SEP}${m.id}` })),
  })),
)

const selected = computed({
  get: () => (choice.value ? `${choice.value.provider}${SEP}${choice.value.model}` : null),
  set: (value: string | null) => {
    if (!value) return
    const at = value.indexOf(SEP)
    choice.value = {
      provider: value.slice(0, at) as ProviderName,
      model: value.slice(at + SEP.length),
    }
  },
})

const hint = computed(() =>
  choice.value ? latencyHint(choice.value.provider, choice.value.model) : null,
)
const isBuiltin = computed(() => choice.value?.provider === BUILTIN_PROVIDER)
const providerName = computed(() =>
  choice.value ? providers.providerLabel(choice.value.provider) : '',
)
const keyMissing = computed(
  () => !!choice.value && !isBuiltin.value && keys.loaded && !keys.keyFor(choice.value.provider),
)

onMounted(async () => {
  await providers.ensureLoaded()
  if (!choice.value) {
    const builtin = providers.provider(BUILTIN_PROVIDER)?.models[0]
    if (builtin) choice.value = { provider: BUILTIN_PROVIDER, model: builtin.id }
  }
})
</script>

<template>
  <div class="field">
    <label for="model-picker">Model</label>
    <Select
      v-model="selected"
      input-id="model-picker"
      :options="groups"
      option-group-label="label"
      option-group-children="items"
      option-label="label"
      option-value="value"
      placeholder="Choose a model"
      :loading="!providers.loaded"
      fluid
    >
      <template #value="{ value }">
        <span v-if="value && choice">{{ providers.fullLabel(choice.provider, choice.model) }}</span>
        <span v-else class="t3">Choose a model</span>
      </template>
    </Select>
    <span v-if="hint" class="help">{{ hint }}</span>
    <span v-if="choice && isBuiltin" class="help">Free · your text stays on our server</span>
    <span v-else-if="choice" class="help">{{ cloudModelHint(providerName, props.sends) }}</span>
  </div>
  <Message v-if="keyMissing" severity="warn" size="small">
    You have no {{ providerName }} key yet. Add one in
    <RouterLink :to="{ name: 'apikeys' }">API keys</RouterLink>.
  </Message>
</template>
