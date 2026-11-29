
<script setup>

// import '../live-preview.css';

defineProps({
  colors: {
    type: Array,
    required: true
  }
});
</script>


<template>
  <section class="live-preview">
    <h2>Live Preview</h2>

    <div
      class="preview-page"
      :style="{
        '--c1': colors[0],
        '--c2': colors[1],
        '--c3': colors[2],
        '--c4': colors[3],
        '--c5': colors[4]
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
          Explore beautiful color combinations and create
          something amazing.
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
