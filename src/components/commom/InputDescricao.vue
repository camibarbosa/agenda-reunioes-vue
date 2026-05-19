<template>
    <q-input v-bind="$attrs" :modelValue="modelValue" :label="label" outlined type="textarea" autogrow
        :rounded="$q.platform.is.mobile" :dense="dense ?? $q.platform.is.mobile" :readonly="readonly" :disable="disable"
        :rules="rules" maxlength="500" counter lazy-rules @update:modelValue="atualizar" />
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { useQuasar } from 'quasar';

const props = withDefaults(
    defineProps<{
        modelValue?: string;
        label?: string;
        required?: boolean;
        dense?: boolean;
        readonly?: boolean;
        disable?: boolean;
    }>(),
    {
        modelValue: '',
        label: '',
        required: false,
        dense: false,
        readonly: false,
        disable: false,
    },
);

const $q = useQuasar();

const emit = defineEmits(['update:modelValue']);

const rules = computed(() => [
    (val: string) => {
        if (!val) {
            return !props.required || `${props.label} é obrigatório`;
        }
        return true;
    },
]);

const atualizar = (valor: string | number | null) => {
    emit('update:modelValue', valor === null ? '' : String(valor));
};
</script>
