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

<style scoped>

template {
  width: 100%;
}

header {
  background-color: #f5f5f5;
  width: 100%;
  height: 75px;
}
</style>
