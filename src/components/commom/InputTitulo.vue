<template>
    <q-input v-bind="$attrs" :modelValue="modelValue" :label="label" outlined :rounded="$q.platform.is.mobile"
        :dense="dense ?? $q.platform.is.mobile" :readonly="readonly" :disable="disable" :rules="rules"
        :required="required" maxlength="100" counter lazy-rules @update:modelValue="atualizar" />
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { useQuasar } from 'quasar';

const props = withDefaults(defineProps<{
    modelValue?: string;
    label?: string;
    readonly?: boolean;
    disable?: boolean;
    required?: boolean;
    dense?: boolean;
}>(), {
    modelValue: '',
    label: '',
    readonly: false,
    disable: false,
    required: false
});

const $q = useQuasar();

const emit = defineEmits([
    'update:modelValue'
]);

const rules = computed(() => [
    (val: string) => {

        if (!val) {
            return !props.required ||
                `${props.label} é obrigatório`;
        }

        if (val.length < 3) {
            return 'Digite pelo menos 3 caracteres';
        }

        return true;
    }
]);

const atualizar = (
    valor: string | number | null
) => {
    emit('update:modelValue', valor);
};
</script>