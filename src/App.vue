<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <RouterLink class="title geo-font" to="/">Test Test Test</RouterLink>
    <nav>
      <RouterLink class="nav-link sixtyfour-font" to="/">Home</RouterLink>
      <RouterLink class="nav-link sixtyfour-font" to="/about">About</RouterLink>
      <RouterLink class="nav-link sixtyfour-font" to="/projects">Projects</RouterLink>
      <RouterLink class="nav-link sixtyfour-font" to="/test">Test</RouterLink>
    </nav>
  </header>
  <div class="palette">
    <div class="swatch" style="background: var(--primary)">#1A1D22<br></br>Black Grape<br></br>Primary</div>
    <div class="swatch" style="background: var(--secondary)">#0F1115<br></br>Black Steel<br></br>Secondary</div>
    <div class="swatch" style="background: var(--tertiary)">#080c0f<br></br>Space Black<br></br>Tertiary</div>
    <div class="swatch" style="background: var(--highlight)">#AFA268<br></br>Brushed Brass<br></br>Highlight</div>
    <div class="swatch" style="background: var(--accent)">#eb7501<br></br>Clementine<br></br>Accent</div>
    <div class="swatch" style="background: var(--accent-subtle)">#0E1B16<br></br>Aztec<br></br>Accent-Subtle</div>
    <div class="swatch" style="background: var(--text); color: var(--primary); ">#E6E6E6<br></br>Gray Hint<br></br>Text</div>
  </div>
  <main>
    <RouterView/>
  </main>
</template>

<style>
@import url("./assets/colors.css");
@import url("./assets/main.css");
@import url("./assets/fonts.css");
</style>

<style scoped>
header {
  background-color: var(--accent);
  width: 100%;
  height: 75px;
  display: inline-flex;
  align-items: center;
  justify-content: flex-end;
}

main {
  flex: 1;
  min-height: 0;
  width: 100%;
}

template {
  width: 100%;
  height: 100%;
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
  top: 75px;
  right: 0;
  position: absolute;
  padding: 10px;
  background: var(--secondary);
}

.nav-link {
  margin: 10px;
  font-size: 20px;
  color: var(--text);
  text-decoration: none;
}

.nav-link:active {
  transform: scale(0.95);
}

.title {
  font-size: 45px;
  margin-right: auto;
  margin-left: 10px;
    text-decoration: none;
  color: linear-gradient(
    90deg,
    var(--text),
    var(--accent)
  );
}

.title:active {
  transform: scale(0.99);
  color: var(--text);
}
</style>
