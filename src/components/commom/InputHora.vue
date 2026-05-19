<template>
    <q-input v-bind="$attrs" :modelValue="modelValue" :label="label" outlined :rounded="$q.platform.is.mobile"
        :dense="dense ?? $q.platform.is.mobile" :readonly="readonly" :disable="disable" :rules="rules"
        :required="required" mask="##:##" lazy-rules @update:modelValue="atualizar">
        <template #prepend>
            <q-icon v-if="readonly || disable" name="schedule" color="primary" />

            <q-icon v-else name="schedule" class="cursor-pointer" color="primary">
                <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                    <q-time :modelValue="modelValue" format24h @update:modelValue="atualizarHora">
                        <div class="row items-center justify-end">
                            <q-btn v-close-popup label="Fechar" color="primary" flat />
                        </div>
                    </q-time>
                </q-popup-proxy>
            </q-icon>
        </template>
    </q-input>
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

const regexHora =
    /^([01][0-9]|2[0-3]):([0-5][0-9])$/;

const horaValida = (valor?: string) =>
    Boolean(valor && regexHora.test(valor));

const rules = computed(() => [
    (val: string) => {

        if (!val) {
            return !props.required ||
                `${props.label} é obrigatório`;
        }

        if (!horaValida(val)) {
            return 'Hora inválida';
        }

        return true;
    }
]);

const atualizar = (
    valor: string | number | null
) => {
    emit('update:modelValue', valor);
};

const atualizarHora = (
    valor: string | null
) => {
    emit('update:modelValue', valor);
};
</script>