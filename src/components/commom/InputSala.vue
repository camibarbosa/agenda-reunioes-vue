<template>
    <q-select v-bind="$attrs" :modelValue="modelValue" :options="options" :label="label" outlined
        :rounded="$q.platform.is.mobile" :dense="dense ?? $q.platform.is.mobile" :readonly="readonly" :disable="disable"
        :rules="rules" emit-value map-options lazy-rules @update:modelValue="atualizar" />
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useQuasar } from 'quasar'

const props = withDefaults(
defineProps<{
 modelValue?: number | null
 label?: string
 options?: Array<{ label: string; value: number }>
 required?: boolean
 readonly?: boolean
 disable?: boolean
 dense?: boolean
}>(),
{
 modelValue:null,
 options:()=>[]
})

const $q = useQuasar()

const emit = defineEmits([
    'update:modelValue'
])

const rules = computed(() => [
    (val: number | null) => {

        if (!val) {
            return !props.required ||
                `${props.label} é obrigatório`
        }
        return true
    }
])

const atualizar = (valor: number | null) => {

    emit(
        'update:modelValue',
        valor
    )

}
</script>