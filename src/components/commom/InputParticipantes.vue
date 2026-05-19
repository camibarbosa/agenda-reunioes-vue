<template>
    <q-select v-bind="$attrs" :modelValue="modelValue" :options="options" :label="label" outlined multiple use-chips
        use-input emit-value map-options :rounded="$q.platform.is.mobile" :rules="rules"
        @update:modelValue="atualizar" />
</template>

<script setup lang="ts">
import { computed } from 'vue';

const props = withDefaults(
    defineProps<{
        modelValue?: number[]
        label?: string
        options?: Array<{ label: string; value: number }>
        required?: boolean
    }>(),
    {
        modelValue: () => [],
        options: () => []
    })

const emit = defineEmits([
    'update:modelValue'
])

const rules = computed(() => [
    (val: number[]) => {

        if (
            props.required &&
            (!val || val.length === 0)
        ) {
            return 'Selecione participantes'
        }

        return true

    }
])

const atualizar = (
    valor: number[]
) => {

    emit(
        'update:modelValue',
        valor
    )

}
</script>