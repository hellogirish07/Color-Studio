<script setup>
import { ref } from "vue";
import { ChevronDown, ChevronUp } from "lucide-vue-next";
import "./css/LivePreview.css";

const showColorMapping = ref(true);

const props = defineProps({
  colors: {
    type: Array,
    required: true,
  },
});

const colorMapping = ref({
  background: 0,
  navbar: 1,
  button: 2,
  accent: 3,
  text: 4,
});
</script>

<template>
  <section class="live-preview">
    <h2>Live Preview</h2>

    <div class="color-mapping">
      <!-- <h3>Customize Colors</h3> -->
      <div class="mapping-header">
        <h3>Customize Colors</h3>

        <button
          class="collapse-btn"
          @click="showColorMapping = !showColorMapping"
          :aria-expanded="showColorMapping"
          aria-label="Toggle color customization"
        >
          <ChevronUp v-if="showColorMapping" :size="20" />
          <ChevronDown v-else :size="20" />
        </button>
      </div>

      <div v-show="showColorMapping" class="mapping-content">
        <div
          v-for="(index, role) in colorMapping"
          :key="role"
          class="mapping-row"
        >
          <label>{{ role }}</label>
  
          <div class="mapping-options">
            <button
              v-for="(color, i) in props.colors"
              :key="i"
              class="mapping-color"
              :class="{ active: index === i }"
              :style="{ '--swatch': color }"
              :title="`Color ${i + 1}: ${color}`"
              :aria-label="`Use color ${i + 1} for ${role}`"
              :aria-pressed="index === i"
              @click="colorMapping[role] = i"
            >
              <span class="swatch"></span>
              <small>Color {{ i + 1 }}</small>
            </button>
          </div>
        </div>
      </div>
    </div>

    <div
      class="preview-page"
      :style="{
        '--c1': props.colors[colorMapping.background],
        '--c2': props.colors[colorMapping.navbar],
        '--c3': props.colors[colorMapping.button],
        '--c4': props.colors[colorMapping.accent],
        '--c5': props.colors[colorMapping.text],
      }"
    >
      <nav class="preview-navbar">
        <h3>ColorStudio</h3>
        <div>
          <a href="#">Home</a>
          <a href="#">About</a>
          <a href="#">Contact</a>
        </div>
      </nav>

      <div class="preview-hero">
        <span>DESIGN WITH COLORS</span>
        <h1>Bring Your Ideas to Life.</h1>
        <p>
          Explore beautiful color combinations and create something amazing.
        </p>
        <button>Get Started</button>
      </div>

      <div class="preview-cards">
        <article>
          <div class="card-icon">🎨</div>
          <h3>Creative Design</h3>
          <p>Build beautiful interfaces with balanced colors.</p>
        </article>

        <article>
          <div class="card-icon">✨</div>
          <h3>Fresh Ideas</h3>
          <p>Discover new combinations for your next project.</p>
        </article>

        <article>
          <div class="card-icon">🚀</div>
          <h3>Start Creating</h3>
          <p>Turn your imagination into something real.</p>
        </article>
      </div>
    </div>
  </section>
</template>
