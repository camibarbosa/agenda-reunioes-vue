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

            <div class="q-pa-md row items-start q-gutter-md">
                <q-card class="my-card bg-secondary text-white">
                    <q-card-section>
                        <div class="text-h6">Our Changing Planet</div>
                        <div class="text-subtitle2">by John Doe</div>
                    </q-card-section>

                    <q-card-section>
                        
                    </q-card-section>

                    <q-separator dark />

                    <q-card-actions>
                        <q-btn flat>Editar</q-btn>
                        <q-btn flat>Excluir</q-btn>
                    </q-card-actions>
                </q-card>
            </div>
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
        name: 'descricao',
        label: 'Descrição',
        field: 'descricao',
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
