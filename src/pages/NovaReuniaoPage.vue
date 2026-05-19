<template>
    <div>
        <q-card class="q-pa-md q-mb-lg" :style="{ minWidth: $q.platform.is.mobile ? '95vw' : '40vw' }"
            :class="{ 'full-width': $q.platform.is.mobile }">
            <InputTitulo v-model="titulo" label="Título" required :dense="true" />

            <InputDescricao v-model="descricao" label="Descrição" required :dense="true" />

            <InputData v-model="data" label="Data" required :dense="true" />

            <InputHora v-model="horario" label="Horário" required :dense="true" />

            <InputSala v-model="sala" label="Sala" required :dense="true" />

            <InputParticipantes v-model="participantes" label="Participantes" required :dense="true" />

            <BotaoGenerico class="q-mt-md" label="Adicionar reunião" color="positive" @click="adicionarReuniao" />
        </q-card>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import BotaoGenerico from 'src/components/commom/BotaoGenerico.vue'
import InputData from 'src/components/commom/InputData.vue'
import InputHora from 'src/components/commom/InputHora.vue'
import InputTitulo from 'src/components/commom/InputTitulo.vue'
import InputDescricao from 'src/components/commom/InputDescricao.vue'
import InputSala from 'src/components/commom/InputSala.vue'
import InputParticipantes from 'src/components/commom/InputParticipantes.vue'

const titulo = ref('')
const data = ref('')
const horario = ref('')
const sala = ref<number | null>(null)
const participantes = ref<number[]>([])
const descricao = ref('')


const router = useRouter()

function adicionarReuniao() {

    const novaReuniao = {
        titulo: titulo.value,
        data: data.value,
        horario: horario.value,
        sala: sala.value,
        participantes: participantes.value,
        descricao: descricao.value
    }

    const reunioes =
        JSON.parse(
            localStorage.getItem('reunioes') || '[]'
        )

    reunioes.push(novaReuniao)

    localStorage.setItem(
        'reunioes',
        JSON.stringify(reunioes)
    )

    router.push('/')
}

</script>