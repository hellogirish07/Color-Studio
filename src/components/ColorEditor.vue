<script setup>
import { computed, ref } from "vue";
import { Check, X } from "lucide-vue-next";
import "./css/ColorEditor.css";

const props = defineProps({
  color: {
    type: String,
    required: true,
  },
});

const emit = defineEmits(["apply", "cancel"]);

function hexToHsl(hex) {
  const red = parseInt(hex.slice(1, 3), 16) / 255;
  const green = parseInt(hex.slice(3, 5), 16) / 255;
  const blue = parseInt(hex.slice(5, 7), 16) / 255;

  const max = Math.max(red, green, blue);
  const min = Math.min(red, green, blue);
  const delta = max - min;
  const lightness = (max + min) / 2;
  let hue = 0;
  let saturation = 0;

  if (delta !== 0) {
    saturation =
      lightness > 0.5
        ? delta / (2 - max - min)
        : delta / (max + min);

    switch (max) {
      case red:
        hue = (green - blue) / delta + (green < blue ? 6 : 0);
        break;
      case green:
        hue = (blue - red) / delta + 2;
        break;
      default:
        hue = (red - green) / delta + 4;
    }

    hue *= 60;
  }

  return {
    hue: Math.round(hue),
    saturation: Math.round(saturation * 100),
    lightness: Math.round(lightness * 100),
  };
}

const initialHsl = hexToHsl(props.color);
const hue = ref(initialHsl.hue);
const saturation = ref(initialHsl.saturation);
const lightness = ref(initialHsl.lightness);

const previewColor = computed(
  () => `hsl(${hue.value} ${saturation.value}% ${lightness.value}%)`,
);

function applyChanges() {
  emit("apply", {
    hue: hue.value,
    saturation: saturation.value,
    lightness: lightness.value,
    unchanged:
      hue.value === initialHsl.hue &&
      saturation.value === initialHsl.saturation &&
      lightness.value === initialHsl.lightness,
  });
}
</script>

<template>
  <div
    class="color-editor-overlay"
    @click.self="emit('cancel')"
  >
    <section
      class="color-editor-dialog"
      role="dialog"
      aria-modal="true"
      aria-labelledby="color-editor-title"
    >
      <header class="color-editor-header">
        <div>
          <h2 id="color-editor-title">Edit Color</h2>
          <p>Adjust hue, saturation, and lightness.</p>
        </div>

        <button
          class="color-editor-close"
          @click="emit('cancel')"
          aria-label="Cancel color editing"
          title="Cancel"
        >
          <X :size="18" />
        </button>
      </header>

      <div
        class="color-editor-preview"
        :style="{ backgroundColor: previewColor }"
        aria-live="polite"
      >
        <span>{{ previewColor }}</span>
      </div>

      <div class="color-editor-controls">
        <div class="color-editor-control hue-control">
          <label for="color-editor-hue">
            Hue <output>{{ hue }}°</output>
          </label>
          <input
            id="color-editor-hue"
            v-model.number="hue"
            type="range"
            min="0"
            max="360"
            step="1"
            aria-label="Hue"
          />
        </div>

        <div class="color-editor-control saturation-control">
          <label for="color-editor-saturation">
            Saturation <output>{{ saturation }}%</output>
          </label>
          <input
            id="color-editor-saturation"
            v-model.number="saturation"
            type="range"
            min="0"
            max="100"
            step="1"
            :style="{ '--editor-hue': `${hue}`, '--editor-lightness': `${lightness}%` }"
            aria-label="Saturation"
          />
        </div>

        <div class="color-editor-control lightness-control">
          <label for="color-editor-lightness">
            Brightness (Lightness) <output>{{ lightness }}%</output>
          </label>
          <input
            id="color-editor-lightness"
            v-model.number="lightness"
            type="range"
            min="0"
            max="100"
            step="1"
            :style="{ '--editor-hue': `${hue}`, '--editor-saturation': `${saturation}%` }"
            aria-label="Brightness (Lightness)"
          />
        </div>
      </div>

      <footer class="color-editor-actions">
        <button class="color-editor-cancel" @click="emit('cancel')">
          Cancel
        </button>
        <button class="color-editor-apply" @click="applyChanges">
          <Check :size="16" />
          Apply
        </button>
      </footer>
    </section>
  </div>
</template>
