<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import {
  RefreshCw,
  Copy,
  Undo2,
  Redo2,
  History as HistoryIcon,
  Share2,
} from "lucide-vue-next";

import { X, MessageCircle, Send, Facebook } from "lucide-vue-next";
import ColorCard from "./ColorCard.vue";
import LivePreview from "./LivePreview.vue";

const showSharePanel = ref(false);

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

function shareOn(platform) {
  const link = encodeURIComponent(shareUrl.value);
  const message = encodeURIComponent("Check out my color palette!");

  const shareLinks = {
    whatsapp: `https://wa.me/?text=${message}%20${link}`,
    telegram: `https://t.me/share/url?url=${link}&text=${message}`,
    facebook: `https://www.facebook.com/sharer/sharer.php?u=${link}`,
    x: `https://twitter.com/intent/tweet?text=${message}&url=${link}`,
  };

  window.open(shareLinks[platform], "_blank", "noopener,noreferrer");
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
    event.target.tagName !== "TEXTAREA"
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
  <section class="generator">
    <div class="generator-header">
      <div>
        <h1>Color Studio</h1>
        <p>Discover your next color combination.</p>
      </div>

      <div class="generator-actions">
        <button class="preview-toggle" @click="showPreview = !showPreview">
          {{ showPreview ? "Hide Preview" : "Show Live Preview" }}
        </button>

        <button class="generate-btn" @click="generatePalette">
          <RefreshCw :size="18" />
          Generate
        </button>

        <button class="share-btn" @click="sharePalette">
          <Share2 :size="18" />
          <span>Share Palette</span>
        </button>
      </div>
    </div>

    <Transition name="share-popup">
      <div
        v-if="showSharePanel"
        class="share-overlay"
        @click.self="showSharePanel = false"
      >
        <div class="share-popup">
          <div class="share-popup-header">
            <h3>Share Palette</h3>

            <button
              class="share-close"
              @click="showSharePanel = false"
              aria-label="Close share panel"
            >
              <X :size="18" />
            </button>
          </div>

          <p>Share your color palette with others.</p>

          <div class="share-link-box">
            <input type="text" :value="shareUrl" readonly />

            <button @click="copyShareLink" title="Copy link">
              <Copy :size="17" />
            </button>
          </div>

          <div class="share-divider">
            <span>Share via</span>
          </div>

          <div class="social-share">
            <button
              class="social-btn whatsapp"
              @click="shareOn('whatsapp')"
              aria-label="Share on WhatsApp"
              title="WhatsApp"
            >
              <MessageCircle />
            </button>

            <button
              class="social-btn telegram"
              @click="shareOn('telegram')"
              aria-label="Share on Telegram"
              title="Telegram"
            >
              <Send />
            </button>

            <button
              class="social-btn facebook"
              @click="shareOn('facebook')"
              aria-label="Share on Facebook"
              title="Facebook"
            >
              <Facebook />
            </button>

            <button
              class="social-btn x-social"
              @click="shareOn('x')"
              aria-label="Share on X"
              title="X"
            >
              𝕏
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- History Toolbar -->
    <div class="history-toolbar">
      <div class="history-actions">
        <button @click="undoPalette" :disabled="historyIndex <= 0" title="Undo">
          <Undo2 :size="17" />
          Undo
        </button>

        <button
          @click="redoPalette"
          :disabled="historyIndex >= history.length - 1"
          title="Redo"
        >
          <Redo2 :size="17" />
          Redo
        </button>
      </div>

      <span> {{ historyIndex + 1 }} / {{ history.length }} palettes </span>
    </div>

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
      />
    </div>

    <!-- Live Preview -->

    <LivePreview v-if="showPreview" :colors="colors" />
    <div class="history-section">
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
          @click="restoreHistory(index)"
          :title="`Palette ${index + 1}`"
        >
          <div class="history-colors">
            <span
              v-for="(color, i) in snapshot.colors"
              :key="i"
              :style="{ backgroundColor: color }"
            ></span>
          </div>

          <small>Palette {{ index + 1 }}</small>
        </button>
      </div>
    </div>

    <div class="css-export">
      <div class="css-export-header">
        <div>
          <h3>CSS Variables</h3>
          <p>Copy your palette as CSS custom properties.</p>
        </div>

        <button @click="copyCSS">
          <Copy :size="16" />
          Copy CSS
        </button>
      </div>

      <pre><code>:root {
<span
  v-for="(color, index) in colors"
  :key="index"
>  --color-{{ index + 1 }}: {{ color }};
</span>}</code></pre>
    </div>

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
