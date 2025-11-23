<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";

const props = defineProps({
  items: { type: Array, default: () => [] },
  multiple: { type: Boolean, default: false },
  placeholder: { type: String, default: "Виберіть..." },
  renderItem: Function, // кастомний рендер
});

const emit = defineEmits(["select"]);

const open = ref(false);
const query = ref("");
const highlight = ref(0);
const selected = ref(props.multiple ? [] : null);

const filtered = computed(() =>
  props.items.filter((i) =>
    i.toLowerCase().includes(query.value.toLowerCase())
  )
);

const dropdown = ref(null);

const closeOnClickOutside = (e) => {
  if (dropdown.value && !dropdown.value.contains(e.target)) {
    open.value = false;
  }
};

onMounted(() => document.addEventListener("mousedown", closeOnClickOutside));
onBeforeUnmount(() =>
  document.removeEventListener("mousedown", closeOnClickOutside)
);

function selectItem(item) {
  if (props.multiple) {
    if (selected.value.includes(item)) {
      selected.value = selected.value.filter((i) => i !== item);
    } else {
      selected.value.push(item);
    }
    emit("select", selected.value);
  } else {
    selected.value = item;
    emit("select", item);
    open.value = false;
  }
}

function clearSelection() {
  selected.value = props.multiple ? [] : null;
  emit("select", selected.value);
}

function handleKey(e) {
  if (!open.value) return;

  if (e.key === "ArrowDown") {
    highlight.value = Math.min(highlight.value + 1, filtered.value.length - 1);
  } else if (e.key === "ArrowUp") {
    highlight.value = Math.max(highlight.value - 1, 0);
  } else if (e.key === "Enter") {
    selectItem(filtered.value[highlight.value]);
  }
}
</script>

<template>
  <div class="relative w-64" ref="dropdown" @keydown="handleKey">
    <div
      class="border p-2 rounded flex justify-between items-center bg-white cursor-pointer"
      @click="open = !open"
    >
      <span class="truncate">
        <template v-if="multiple">
          {{ selected.length ? selected.join(", ") : placeholder }}
        </template>
        <template v-else>
          {{ selected || placeholder }}
        </template>
      </span>

      <button
        v-if="selected && (multiple ? selected.length : true)"
        class="text-gray-500 hover:text-black"
        @click.stop="clearSelection"
      >
        ✕
      </button>

      <span v-else>▼</span>
    </div>

    <div
      v-if="open"
      class="absolute w-full mt-1 bg-white border rounded shadow-lg max-h-60 overflow-auto z-20"
    >
      <input
        autofocus
        v-model="query"
        class="p-2 w-full border-b outline-none"
        placeholder="Пошук..."
      />

      <div v-if="filtered.length === 0" class="p-2 text-gray-500 text-center">
        Нічого не знайдено
      </div>

      <div
        v-for="(item, i) in filtered"
        :key="item"
        @click="selectItem(item)"
        :class="[
          'p-2 cursor-pointer hover:bg-blue-100',
          i === highlight ? 'bg-blue-200' : ''
        ]"
      >
        <component
          v-if="renderItem"
          :is="renderItem"
          :item="item"
        />
        <template v-else>
          {{ item }}
        </template>
      </div>
    </div>
  </div>
</template>
