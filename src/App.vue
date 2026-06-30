<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>

    <nav>
      <RouterLink class="nav-link sixtyfour-font" to="/">Home</RouterLink>
      <RouterLink class="nav-link sixtyfour-font" to="/about">About</RouterLink>
    </nav>
  </header>
  <div class="palette">
    <div class="swatch" style="background:#1A1D22">#1A1D22<br></br>Black Grape<br></br>Primary</div>
    <div class="swatch" style="background:#0F1115">#0F1115<br></br>Black Steel<br></br>Secondary</div>
    <div class="swatch" style="background:#3A3F46">#3A3F46<br></br>Charcoal Frost<br></br>Tertiary</div>
    <div class="swatch" style="background:#B1A342">#B1A342<br></br>Brass<br></br>Highlight</div>
    <div class="swatch" style="background:#FF8A00">#FF8A00<br></br>Dark Orange<br></br>Accent</div>
    <div class="swatch" style="background:#0E1B16">#0E1B16<br></br>Aztec<br></br>Accent-Subtle</div>
  </div>

  <RouterView />
</template>

<style>
@import url("./assets/colors.css");
@import url("./assets/main.css");
@import url("./assets/fonts.css");

template {
  width: 100%;
}

.swatch {
  height: 90px;
  width: 90px;
  border-radius: 10px;
  margin-bottom: 5px;
  color: #eeeeee;
  font-weight: bold;
  font-size: 12px;
  padding: 5px;
}

.palette {
  height: 100vh;
  right: 0;
  position: absolute;
  padding: 10px;
  background: var(--secondary);
}

header {
  background-color: var(--accent);
  width: 100%;
  height: 75px;
  display: inline-flex;
  align-items: center;
  justify-content: flex-end;

  .nav-link {
    margin: 10px;
    font-size: 25px;
  }
}
</style>
