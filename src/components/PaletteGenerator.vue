<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import {
  RefreshCw,
  Share2,
  Eye,
  EyeOff,
  Copy,
  Shuffle,
  Circle,
  Blend,
  Contrast,
  Triangle,
} from "lucide-vue-next";
import appLogo from "../assets/app-logo.png";

import ColorCard from "./ColorCard.vue";
import LivePreview from "./LivePreview.vue";
import PaletteHistory from "./PaletteHistory.vue";
import SharePalette from "./SharePalette.vue";
import CSSExport from "./CSSExport.vue";
import ColorEditor from "./ColorEditor.vue";

const showSharePanel = ref(false);
const showCSSExport = ref(false);

const shareUrl = computed(() => {
  const url = new URL(window.location.href);

  url.searchParams.set("colors", colors.value.join(","));
  url.searchParams.set("type", paletteType.value);

  return url.toString();
});

async function copyShareLink() {
  await navigator.clipboard.writeText(shareUrl.value);
  showToast("Share link copied!");
}

// Share the current palette via URL
function sharePalette() {
  showSharePanel.value = true;
}

function loadSharedPalette() {
  const params = new URLSearchParams(window.location.search);

  const sharedColors = params.get("colors")?.split(",");
  const sharedType = params.get("type");

  const validTypes = [
    "Random",
    "Monochrome",
    "Analogous",
    "Complementary",
    "Triadic",
  ];

  // Validate shared colors
  const isValidPalette =
    sharedColors?.length === 5 &&
    sharedColors.every((color) => /^#[0-9A-Fa-f]{6}$/.test(color));

  if (!isValidPalette) {
    return false;
  }

  colors.value = sharedColors.map((color) => color.toUpperCase());

  if (validTypes.includes(sharedType)) {
    paletteType.value = sharedType;
  }

  lockedColors.value = Array(5).fill(false);

  saveHistory();

  return true;
}

const colors = ref([]);
const lockedColors = ref([]);
const paletteType = ref("Random");
const editingColorIndex = ref(null);

const backgroundStyle = computed(() => ({
  "--palette-color-1": colors.value[0] || "#ff6b4a",
  "--palette-color-2": colors.value[1] || "#6c63ff",
  "--palette-color-3": colors.value[2] || "#96d6a5",
  "--palette-color-4": colors.value[3] || "#a8199c",
  "--palette-color-5": colors.value[4] || "#0b60ce",
}));

const history = ref([]);
const historyIndex = ref(-1);

const showPreview = ref(false);

const paletteTypes = [
  "Random",
  "Monochrome",
  "Analogous",
  "Complementary",
  "Triadic",
];

const paletteTypeIcons = {
  Random: Shuffle,
  Monochrome: Circle,
  Analogous: Blend,
  Complementary: Contrast,
  Triadic: Triangle,
};

// generate a random HEX color
function randomColor() {
  return (
    "#" +
    Math.floor(Math.random() * 16777215)
      .toString(16)
      .padStart(6, "0")
      .toUpperCase()
  );
}

// convert HSL to HEX
function hslToHex(h, s, l) {
  s /= 100;
  l /= 100;

  const k = (n) => (n + h / 30) % 12;
  const a = s * Math.min(l, 1 - l);

  const f = (n) => {
    const color = l - a * Math.max(-1, Math.min(k(n) - 3, 9 - k(n), 1));

    return Math.round(255 * color)
      .toString(16)
      .padStart(2, "0");
  };

  return `#${f(0)}${f(8)}${f(4)}`.toUpperCase();
}

// generate a color palette based on the selected harmony
function generateHarmony() {
  const baseHue = Math.floor(Math.random() * 360);

  const colors = [];

  for (let i = 0; i < 5; i++) {
    let hue = baseHue;
    let saturation = 70;
    let lightness = 50;

    switch (paletteType.value) {
      case "Monochrome":
        lightness = 20 + i * 15;
        saturation = 65;
        break;

      case "Analogous":
        hue = (baseHue + (i - 2) * 25 + 360) % 360;
        break;

      case "Complementary":
        hue = i < 3 ? baseHue : (baseHue + 180) % 360;
        lightness = 35 + (i % 3) * 15;
        break;

      case "Triadic":
        hue = (baseHue + (i % 3) * 120) % 360;
        lightness = 35 + Math.floor(i / 3) * 25;
        break;

      default:
        return Array.from({ length: 5 }, () => randomColor());
    }

    colors.push(hslToHex(hue, saturation, lightness));
  }

  return colors;
}

// generate a new palette, preserving locked colors
function generatePalette() {
  const newColors = generateHarmony();

  colors.value = newColors.map((color, index) => {
    return lockedColors.value[index] ? colors.value[index] : color;
  });

  saveHistory();
}

// let toastTimer = null;
const toastItems = ref([]);
let toastId = 0;
const toastTimers = new Map();

function showToast(message, background = colors.value[0]) {
  const id = ++toastId;

  toastItems.value.push({
    id,
    message,
    background,
  });

  const timer = setTimeout(() => {
    removeToast(id);
  }, 2500);

  toastTimers.set(id, timer);
}

function removeToast(id) {
  clearTimeout(toastTimers.get(id));
  toastTimers.delete(id);

  toastItems.value = toastItems.value.filter((toast) => toast.id !== id);
}

// toggle the lock state of a color
function toggleLock(index) {
  lockedColors.value[index] = !lockedColors.value[index];

  const color = colors.value[index];
  saveHistory();

  if (lockedColors.value[index]) {
    showToast(`${color} Locked!`, color);
  } else {
    showToast(`${color} Unlocked!`, color);
  }
}

function editColor(index) {
  editingColorIndex.value = index;
}

function cancelColorEdit() {
  editingColorIndex.value = null;
}

function applyColorEdit({ hue, saturation, lightness, unchanged }) {
  const index = editingColorIndex.value;

  if (index === null || !colors.value[index]) {
    return;
  }

  const editedColor = unchanged
    ? colors.value[index]
    : hslToHex(hue, saturation, lightness);

  if (colors.value[index] !== editedColor) {
    colors.value = colors.value.map((color, colorIndex) =>
      colorIndex === index ? editedColor : color,
    );
    saveHistory();
  }

  cancelColorEdit();
}

// copy color to clipboard
async function copyColor(color) {
  await navigator.clipboard.writeText(color);
  showToast("Color copied!", color);
}

// copy CSS variables to clipboard
async function copyCSS() {
  const cssCode = `:root {
${colors.value
  .map((color, index) => `  --color-${index + 1}: ${color};`)
  .join("\n")}
}`;

  await navigator.clipboard.writeText(cssCode);
  showToast("CSS copied!");
}

// handle spacebar key press to generate a new palette
function handleKeyboard(event) {
  if (
    event.code === "Space" &&
    event.target.tagName !== "INPUT" &&
    event.target.tagName !== "TEXTAREA" &&
    event.target.tagName !== "BUTTON"
  ) {
    event.preventDefault();
    generatePalette();
  }
}

// save the current palette state to history
function saveHistory() {
  // Remove future history if a new palette is generated after Undo
  history.value = history.value.slice(0, historyIndex.value + 1);

  history.value.push({
    colors: [...colors.value],
    lockedColors: [...lockedColors.value],
    paletteType: paletteType.value,
  });

  // Keep maximum 50 snapshots
  if (history.value.length > 50) {
    history.value.shift();
  }

  historyIndex.value = history.value.length - 1;
}

// restore a palette state from history
function restoreHistory(index) {
  const snapshot = history.value[index];

  if (!snapshot) return;
  colors.value = [...snapshot.colors];
  lockedColors.value = [...snapshot.lockedColors];
  paletteType.value = snapshot.paletteType;
  historyIndex.value = index;
}

function undoPalette() {
  if (historyIndex.value > 0) {
    restoreHistory(historyIndex.value - 1);
  }
}

function redoPalette() {
  if (historyIndex.value < history.value.length - 1) {
    restoreHistory(historyIndex.value + 1);
  }
}

onMounted(() => {
  // generatePalette();
  const loaded = loadSharedPalette();

  if (!loaded) {
    generatePalette();
  }

  // window.addEventListener("keydown", handleKeyboard);
  window.addEventListener("keydown", handleKeyboard);
  window.addEventListener("keydown", handleKeyboardShortcuts);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeyboard);
  window.removeEventListener("keydown", handleKeyboardShortcuts);

  toastTimers.forEach((timer) => clearTimeout(timer));
  toastTimers.clear();
});

const handleKeyboardShortcuts = (event) => {
  // Ctrl + Z → Undo
  if (event.ctrlKey && event.key.toLowerCase() === "z") {
    event.preventDefault();
    undoPalette();
  }

  // Ctrl + Y → Redo
  if (event.ctrlKey && event.key.toLowerCase() === "y") {
    event.preventDefault();
    redoPalette();
  }
};
</script>

<template>
  <div
    class="app-background"
    :style="backgroundStyle"
    aria-hidden="true"
  ></div>

  <section class="generator">
    <div class="generator-header">
      <div class="generator-brand">
        <img class="generator-logo" :src="appLogo" alt="" />
        <div>
          <h1>Color Studio</h1>
          <p>Discover your next color combination.</p>
        </div>
      </div>

      <div class="generator-actions">
        <button
          class="generator-action-btn preview-toggle"
          @click="showPreview = !showPreview"
          :aria-label="showPreview ? 'Hide live preview' : 'Show live preview'"
          :title="showPreview ? 'Hide live preview' : 'Show live preview'"
        >
          <span v-if="showPreview">
            <EyeOff :size="18" />
          </span>
          <span v-else>
            <Eye :size="18" />
          </span>
          <span class="generator-action-label">
            {{ showPreview ? "Hide Preview" : "Show Live Preview" }}
          </span>
        </button>
        
        <button
          class="generator-action-btn css-export-toggle"
          @click="showCSSExport = !showCSSExport"
          :aria-expanded="showCSSExport"
          :aria-label="showCSSExport ? 'Hide CSS export' : 'Show CSS export'"
          :title="showCSSExport ? 'Hide CSS export' : 'Show CSS export'"
        >
          <Copy v-if="!showCSSExport" :size="18" />
          <EyeOff v-else :size="18" />
          <span class="generator-action-label">
            {{ showCSSExport ? "Hide CSS" : "Copy CSS" }}
          </span>
        </button>

        <button
          class="generator-action-btn share-btn"
          @click="sharePalette"
          aria-label="Share palette"
          title="Share palette"
        >
          <Share2 :size="18" />
          <span class="generator-action-label">Share Palette</span>
        </button>

        <button
          class="generator-action-btn generate-btn"
          @click="generatePalette"
          aria-label="Generate palette"
          title="Generate palette"
        >
          <RefreshCw :size="18" />
          <span class="generator-action-label">Generate</span>
        </button>
      </div>
    </div>

    <SharePalette
      :open="showSharePanel"
      :share-url="shareUrl"
      @close="showSharePanel = false"
      @copy-link="copyShareLink"
    />

    <div class="palette-selector">
      <button
        v-for="type in paletteTypes"
        :key="type"
        :class="{ active: paletteType === type }"
        @click="
          paletteType = type;
          generatePalette();
        "
      >
        <component
          :is="paletteTypeIcons[type]"
          :size="16"
          aria-hidden="true"
        />
        {{ type }}
      </button>
    </div>

    <div class="palette-grid">
      <ColorCard
        v-for="(color, index) in colors"
        :key="index"
        :color="color"
        :locked="lockedColors[index]"
        @toggle-lock="toggleLock(index)"
        @copy="copyColor(color)"
        @edit="editColor(index)"
      />
    </div>

    <ColorEditor
      v-if="editingColorIndex !== null"
      :color="colors[editingColorIndex]"
      @apply="applyColorEdit"
      @cancel="cancelColorEdit"
    />

    <PaletteHistory
      :history="history"
      :history-index="historyIndex"
      @undo="undoPalette"
      @redo="redoPalette"
      @restore="restoreHistory"
    />

    <!-- Live Preview -->
    <LivePreview v-if="showPreview" :colors="colors" />
    <Transition name="css-export-popup">
      <CSSExport
        v-if="showCSSExport"
        :colors="colors"
        @close="showCSSExport = false"
        @copy="copyCSS"
      />
    </Transition>

    <p class="keyboard-hint">Press SPACE to generate a new palette</p>
  </section>

  <TransitionGroup name="toast" tag="div" class="toast-container">
    <div
      v-for="toast in toastItems"
      :key="toast.id"
      class="toast-notification"
      :style="{ backgroundColor: toast.background }"
      role="status"
      aria-live="polite"
    >
      <span class="toast-icon">✓</span>
      {{ toast.message }}
    </div>
  </TransitionGroup>
</template>
