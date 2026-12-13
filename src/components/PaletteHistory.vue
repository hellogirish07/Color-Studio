<script setup>
import { History as HistoryIcon, Redo2, Undo2 } from "lucide-vue-next";
import "./css/PaletteHistory.css";

defineProps({
  history: {
    type: Array,
    required: true,
  },
  historyIndex: {
    type: Number,
    required: true,
  },
});

const emit = defineEmits(["undo", "redo", "restore"]);
</script>

<template>
  <div class="history-toolbar">
    <div class="history-actions">
      <button
        @click="emit('undo')"
        :disabled="historyIndex <= 0"
        title="Undo"
      >
        <Undo2 :size="17" />
        Undo
      </button>

      <button
        @click="emit('redo')"
        :disabled="historyIndex >= history.length - 1"
        title="Redo"
      >
        <Redo2 :size="17" />
        Redo
      </button>
    </div>

    <span>{{ historyIndex + 1 }} / {{ history.length }} palettes</span>
  </div>

  <section class="history-section">
    <h3>
      <HistoryIcon :size="18" />
      Palette History
    </h3>

    <div class="history-list">
      <button
        v-for="(snapshot, index) in history"
        :key="index"
        class="history-item"
        :class="{ active: historyIndex === index }"
        @click="emit('restore', index)"
        :title="`Palette ${index + 1}`"
      >
        <div class="history-colors">
          <span
            v-for="(color, colorIndex) in snapshot.colors"
            :key="colorIndex"
            :style="{ backgroundColor: color }"
          ></span>
        </div>

        <small>Palette {{ index + 1 }}</small>
      </button>
    </div>
  </section>
</template>
