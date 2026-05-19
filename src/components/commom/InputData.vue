<template>
  <q-input v-bind="$attrs" :modelValue="modelValue" :label="label" outlined :rounded="$q.platform.is.mobile"
    :dense="dense ?? $q.platform.is.mobile" :readonly="readonly" :disable="disable" :rules="rules" :required="required"
    mask="##/##/####" lazy-rules @update:modelValue="atualizar">
    <template #prepend>
      <q-icon v-if="readonly || disable" name="event" color="primary" />
      <q-icon v-else name="event" class="cursor-pointer" color="primary">
        <q-popup-proxy cover transition-show="scale" transition-hide="scale">
          <q-date :modelValue="modelValue" mask="DD/MM/YYYY" today-btn :options="opcoesData"
            :navigation-min-year-month="anoMesMinimo" :navigation-max-year-month="anoMesMaximo"
            @update:modelValue="atualizarData">
            <div class="row items-center justify-end">
              <q-btn v-close-popup label="Fechar" color="primary" flat />
            </div>
          </q-date>
        </q-popup-proxy>
      </q-icon>
    </template>
  </q-input>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar';
import { computed } from 'vue';

const props = withDefaults(defineProps<{
  modelValue?: string | number | null | undefined;
  label?: string | undefined;
  readonly?: boolean | undefined;
  disable?: boolean | undefined;
  required?: boolean | undefined;
  dense?: boolean | undefined;
  min?: string | undefined;
  max?: string | undefined;
}>(), {
  modelValue: '',
  label: '',
  readonly: false,
  disable: false,
  required: false,
});

const $q = useQuasar();
const emit = defineEmits(['modelValue', 'update:modelValue']);

const regexData = /^(0[1-9]|[12][0-9]|3[01])\/(0[1-9]|1[012])\/[12][0-9]{3}$/;

const dataValida = (valor?: string) => Boolean(valor && regexData.test(valor));
const normalizarData = (valor: string) => valor.split('/').reverse().join('/');

const formatarAnoMesNavegacao = (valor?: string) => {
  if (!dataValida(valor)) {
    return undefined;
  }

  const [, mes, ano] = valor!.split('/');
  return `${ano}/${mes}`;
};

const anoMesMinimo = computed(() => formatarAnoMesNavegacao(props.min));
const anoMesMaximo = computed(() => formatarAnoMesNavegacao(props.max));

const rules = computed(() => [
  (val: string) => {
    if (!val) {
      return !props.required || `${props.label} é obrigatório`;
    }

    if (!dataValida(val)) {
      return 'Data em formato inválido!';
    }

    if (props.min && dataValida(props.min) && normalizarData(val) < normalizarData(props.min)) {
      return `Data deve ser no mínimo ${props.min}`;
    }

    if (props.max && dataValida(props.max) && normalizarData(val) > normalizarData(props.max)) {
      return `Data deve ser no máximo ${props.max}`;
    }

    return true;
  },
]);

const atualizar = (valor: string | number | null) => {
  emit('update:modelValue', valor);
};

const atualizarData = (valor: string) => {
  if (valor) {
    emit('update:modelValue', valor);
  }
};

const opcoesData = (data: string) => {
  const atendeMinimo = !props.min || !dataValida(props.min) || data >= normalizarData(props.min);
  const atendeMaximo = !props.max || !dataValida(props.max) || data <= normalizarData(props.max);

  return atendeMinimo && atendeMaximo;
};
</script>
