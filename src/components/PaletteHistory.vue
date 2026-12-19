<script setup>
import { computed, ref } from "vue";
import {
  ChevronRight,
  History as HistoryIcon,
  Redo2,
  Undo2,
  X,
} from "lucide-vue-next";
import "./css/PaletteHistory.css";

const props = defineProps({
  history: {
    type: Array,
    required: true,
  },
  historyIndex: {
    type: Number,
    required: true,
  },
});

const showAllHistory = ref(false);
const recentHistory = computed(() => props.history.slice(-4));
const recentHistoryStart = computed(
  () => props.history.length - recentHistory.value.length,
);

const emit = defineEmits(["undo", "redo", "restore"]);

function restorePalette(index) {
  emit("restore", index);
  showAllHistory.value = false;
}
</script>

<template>
  <section class="history-section">
    <div class="history-heading">
      <h3>
        <HistoryIcon :size="18" />
        Palette History
      </h3>

      <button
        class="history-view-all"
        @click="showAllHistory = true"
        :disabled="history.length === 0"
        aria-label="View all palette history"
        title="View all palette history"
      > View All
        <ChevronRight :size="18" />
      </button>
    </div>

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

    <div class="history-list">
      <button
        v-for="(snapshot, recentIndex) in recentHistory"
        :key="recentHistoryStart + recentIndex"
        class="history-item"
        :class="{ active: historyIndex === recentHistoryStart + recentIndex }"
        @click="restorePalette(recentHistoryStart + recentIndex)"
        :title="`Palette ${recentHistoryStart + recentIndex + 1}`"
      >
        <div class="history-colors">
          <span
            v-for="(color, colorIndex) in snapshot.colors"
            :key="colorIndex"
            :style="{ backgroundColor: color }"
          ></span>
        </div>

        <small>Palette {{ recentHistoryStart + recentIndex + 1 }}</small>
      </button>
    </div>
  </section>

  <Transition name="history-popup">
    <div
      v-if="showAllHistory"
      class="history-overlay"
      @click.self="showAllHistory = false"
    >
      <section
        class="history-dialog"
        role="dialog"
        aria-modal="true"
        aria-labelledby="history-dialog-title"
      >
        <header class="history-dialog-header">
          <div>
            <h2 id="history-dialog-title">Palette History</h2>
            <p>{{ history.length }} saved palettes</p>
          </div>

          <button
            class="history-dialog-close"
            @click="showAllHistory = false"
            aria-label="Close palette history"
            title="Close"
          >
            <X :size="18" />
          </button>
        </header>

        <div class="history-dialog-list">
          <button
            v-for="(snapshot, index) in history"
            :key="index"
            class="history-item"
            :class="{ active: historyIndex === index }"
            @click="restorePalette(index)"
            :title="`Restore palette ${index + 1}`"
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
    </div>
  </Transition>
</template>
