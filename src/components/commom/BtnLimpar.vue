<template>
  <div>
    <q-btn label="Limpar" @click="limpar()" icon="fas fa-eraser" outlined no-wrap :rounded="q.platform.is.mobile"
      class="full-width" />
  </div>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar'

const q = useQuasar()

const emits = defineEmits(['click'])

const limpar = () => {
  emits('click')
}
</script>
