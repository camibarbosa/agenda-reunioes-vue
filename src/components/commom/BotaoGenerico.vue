<template>
  <q-btn :label="label" :color="color" :type="type" :disable="disabled" :rounded="$q.platform.is.mobile"
    :loading="loading" :icon="icon" :flat="flat" :round="round" :dense="dense" :size="size">
    <q-badge v-if="quantidade" flat color="brown" outlined rounded floating>{{ quantidade }}</q-badge>
  </q-btn>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar'
const $q = useQuasar()
defineProps(['label', 'color', 'type', 'disabled', 'loading', 'quantidade', 'icon', 'flat', 'round', 'dense', 'size'])
</script>