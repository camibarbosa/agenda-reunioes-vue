<template>
    <div class="q-pa-md">
        <q-table title="Reuniões Agendadas" :rows="rows" :columns="columns" row-key="titulo" :filter="filter" grid>
            <template v-slot:top-right>
                <q-input borderless dense debounce="300" v-model="filter" placeholder="Pesquisar">
                    <template v-slot:append>
                        <q-icon name="search" />
                    </template>
                </q-input>
            </template>
        </q-table>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { QTableColumn } from 'quasar'
import type { Reuniao } from 'src/models/interfaces/reuniao'

const filter = ref('')

const columns: QTableColumn[] = [
    {
        name: 'titulo',
        label: 'Título',
        field: 'titulo',
        align: 'left'
    },
    {
        name: 'data',
        label: 'Data',
        field: 'data',
        align: 'center'
    },
    {
        name: 'horario',
        label: 'Horário',
        field: 'horario',
        align: 'center'
    },
    {
        name: 'sala',
        label: 'Sala',
        field: 'sala',
        align: 'center'
    },
        {
        name: 'participantes',
        label: 'Participantes',
        field: 'participantes',
        align: 'center'
    }
]

const rows = ref<Reuniao[]>([])
</script>

<style lang="sass">
.grid-style-transition
  transition: transform .28s, background-color .28s
</style>
