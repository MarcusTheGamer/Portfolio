<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>

    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
    </nav>
  </header>

  <RouterView />
</template>

<style>
@import url("./assets/colors.css");

template {
  width: 100%;
}

header {
  background-color: var(--accent);
  width: 100%;
  height: 75px;
}
</style>
