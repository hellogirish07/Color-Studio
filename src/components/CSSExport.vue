<script setup>
import { Copy, X } from "lucide-vue-next";
import "./css/CSSExport.css";

defineProps({
  colors: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(["close", "copy"]);
</script>

<template>
  <div
    class="css-export-overlay"
    @click.self="emit('close')"
  >
    <section class="css-export" role="dialog" aria-modal="true" aria-labelledby="css-export-title">
      <div class="css-export-header">
        <div>
          <h3 id="css-export-title">CSS Variables</h3>
          <p>Copy your palette as CSS custom properties.</p>
        </div>

        <div class="css-export-actions">
          <button class="css-export-copy" @click="emit('copy')">
            <Copy :size="16" />
            Copy CSS
          </button>

          <button
            class="css-export-close"
            @click="emit('close')"
            aria-label="Close CSS export"
          >
            <X :size="18" />
          </button>
        </div>
      </div>

      <pre><code>:root {
<span
  v-for="(color, index) in colors"
  :key="index"
>  --color-{{ index + 1 }}: {{ color }};
</span>}</code></pre>
    </section>
  </div>
</template>
