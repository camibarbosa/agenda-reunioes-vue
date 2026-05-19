<template>
    <div >
        <q-card class="q-pa-md q-mb-lg" :style="{ minWidth: $q.platform.is.mobile ? '95vw' : '40vw' }"
            :class="{ 'full-width': $q.platform.is.mobile }">
            <q-input v-model="titulo" label="Título" required :dense="true" />

            <q-input v-model="data" type="date" label="Data" required :dense="true" />

            <q-input v-model="horario" type="time" label="Horário" required :dense="true" />

            <q-input v-model="sala" label="Sala" required :dense="true" />

            <q-input v-model="participantes" type="number" label="Participantes" required :dense="true" />

            <BotaoGenerico class="q-mt-md" label="Adicionar reunião" color="positive"  @click="adicionarReuniao" />
        </q-card>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import type { Reuniao } from 'src/models/interfaces/reuniao'
import BotaoGenerico from 'src/components/commom/BotaoGenerico.vue'

const titulo = ref('')
const data = ref('')
const horario = ref('')
const sala = ref('')
const participantes = ref('')

const rows = ref<Reuniao[]>([])
const router = useRouter()

function adicionarReuniao() {
    rows.value.push({
        titulo: titulo.value,
        data: data.value,
        horario: horario.value,
        sala: sala.value,
        participantes: participantes.value
    })

    router.push('/')
}
</script>