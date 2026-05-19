<template>
  <q-page class="column items-center justify-center">
    <q-img
      src="https://portalservicos.crea-rj.org.br/images/minerva_logo_com_crea.png"
      :width="q.platform.is.mobile ? '80%' : '30%'"
      style="opacity: 0.4"
      alt="logo crea"
      lazy
    />
    <q-page-scroller class="z-top" position="bottom-right" :scroll-offset="150" :offset="[18, 18]">
      <q-btn fab icon="keyboard_arrow_up" color="primary" class="elevation-4" />
    </q-page-scroller>
  </q-page>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar';
const q = useQuasar();
</script>
