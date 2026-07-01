<template>
  <main>
    <div class="container">
      <div class="business-card-bounding-box" @mousemove="mousemove" @mouseout="mouseout">
        <div class="business-card" id="card">
          <div class="business-card-content" style="height: 100%; display: flex; justify-content: center; align-items: center; flex-direction: column; height: 100%;">
            <p style="font-size: 60px; margin:0; padding:0;">TEXT</p>
            <p style="font-size: 60px; margin:0; padding:0;">TEXT</p>
            <p style="font-size: 60px; margin:0; padding:0;">TEXT</p>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>
<script setup>

  function mousemove(event)
  {
    const card = document.getElementById("card");
    const rect = card.getBoundingClientRect();
    const rotateY = (event.clientX - rect.left - rect.width / 2) / 20;
    const rotateX = -(event.clientY - rect.top - rect.height / 2) / 10;
    card.style.transition = "none";
    card.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
    card.style.background = `linear-gradient(${Math.atan2(rotateY * 20, rotateX * 10) * (180 / Math.PI)}deg, var(--accent), var(--accent-dark))`
  }

  function mouseout()
  {
    card.style.transition = "transform 1000ms ease";
    card.style.transform = `rotateX(0deg) rotateY(0deg)`;
  }
</script>

<style scoped>

.container {
  height: 100%;
  display: flex;
  justify-content: start;
  align-items: center;
}

:root {
  --card-height: 300px;
}

.business-card {
  width: calc(var(--card-height) * 1.586); /* height/width ratio of a standard credit card */
  height: var(--card-height);
  border-radius: calc(var(--card-height) / 17); /* height/fillet radius ratio of a standard credit card */
  margin: 20px;
  background: linear-gradient(45deg, var(--accent), var(--accent-dark));
  transition-duration: 500ms;
}

</style>
