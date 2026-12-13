
<script setup>
import { Lock, Unlock, Copy, Pencil } from "lucide-vue-next";
import "./css/ColorCard.css";

defineProps({
  color: String,
  locked: Boolean
});

const emit = defineEmits(["toggle-lock", "copy", "edit"]);
</script>

<template>
  <div class="color-card">
    <div class="color-preview" :style="{ backgroundColor: color }">
      <div class="color-actions">
        <button
          @click="emit('copy')"
          :aria-label="`Copy color ${color}`"
          :title="`Copy ${color}`"
        >
          <Copy :size="16" />
        </button>

        <button
          @click="emit('edit')"
          :aria-label="`Edit color ${color}`"
          :title="`Edit ${color}`"
        >
          <Pencil :size="16" />
        </button>

        <button
          @click="emit('toggle-lock')"
          :aria-label="`${locked ? 'Unlock' : 'Lock'} color ${color}`"
          :title="`${locked ? 'Unlock' : 'Lock'} ${color}`"
        >
          <Lock v-if="locked" :size="16" />
          <Unlock v-else :size="16" />
        </button>
      </div>
    </div>

    <div class="color-info">
      <h2>{{ color }}</h2>
    </div>
  </div>
</template>
