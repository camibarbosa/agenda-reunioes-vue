<template>
    <q-header elevated :height-hint="56">
        <q-toolbar>
            <q-btn v-show="(q.platform.is.desktop || q.platform.is.mobile && telaHorizontal)" flat dense round
                icon="menu" aria-label="Menu" @click="toggleLeftDrawer" />
            <q-toolbar-title class="text-center non-selectable">
                Agenda de Reuniões
            </q-toolbar-title>
            <div v-if="q.platform.is.desktop" class="non-selectable">Crea-RJ</div>
        </q-toolbar>
    </q-header>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar'
import { computed } from 'vue'

const q = useQuasar();
const emit = defineEmits(['toggleLeftDrawer'])

const toggleLeftDrawer = () => { emit('toggleLeftDrawer') }
const telaHorizontal = computed(() => q.screen.width > q.screen.height)

</script>