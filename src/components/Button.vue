<script setup>
import { computed } from "vue";

const props = defineProps({
  label: String,
  color: { type: String, default: "primary" },
  size: { type: String, default: "md" },
  icon: { type: [String, Object, Function], default: null },
});

const emit = defineEmits(["click"]);

const COLORS = {
  primary: "bg-blue-600 hover:bg-blue-700 text-white",
  red: "bg-red-600 hover:bg-red-700 text-white",
  green: "bg-green-600 hover:bg-green-700 text-white",
  gray: "bg-gray-200 hover:bg-gray-300 text-black",
};

const SIZES = {
  sm: "px-3 py-1 text-sm",
  md: "px-4 py-2 text-base",
  lg: "px-6 py-3 text-lg",
};

const classes = computed(() => {
  return `${COLORS[props.color]} ${SIZES[props.size]} flex gap-2 items-center rounded-md transition`;
});
</script>

<template>
  <button :class="classes" @click="emit('click')">
    <span v-if="icon" class="w-5 h-5" v-html="icon"></span>
    {{ label }}
  </button>
</template>
