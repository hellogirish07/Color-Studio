<script setup>
import { Copy, Facebook, MessageCircle, Send, X } from "lucide-vue-next";
import "./css/SharePalette.css";

const props = defineProps({
  open: {
    type: Boolean,
    required: true,
  },
  shareUrl: {
    type: String,
    required: true,
  },
});

const emit = defineEmits(["close", "copy-link"]);

function shareOn(platform) {
  const link = encodeURIComponent(props.shareUrl);
  const message = encodeURIComponent("Check out my color palette!");

  const shareLinks = {
    whatsapp: `https://wa.me/?text=${message}%20${link}`,
    telegram: `https://t.me/share/url?url=${link}&text=${message}`,
    facebook: `https://www.facebook.com/sharer/sharer.php?u=${link}`,
    x: `https://twitter.com/intent/tweet?text=${message}&url=${link}`,
  };

  window.open(shareLinks[platform], "_blank", "noopener,noreferrer");
}
</script>

<template>
  <Transition name="share-popup">
    <div
      v-if="open"
      class="share-overlay"
      @click.self="emit('close')"
    >
      <div class="share-popup">
        <div class="share-popup-header">
          <h3>Share Palette</h3>

          <button
            class="share-close"
            @click="emit('close')"
            aria-label="Close share panel"
          >
            <X :size="18" />
          </button>
        </div>

        <p>Share your color palette with others.</p>

        <div class="share-link-box">
          <input type="text" :value="shareUrl" readonly />

          <button @click="emit('copy-link')" title="Copy link">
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
</template>
