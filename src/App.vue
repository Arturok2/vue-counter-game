<script setup>
import GameCounter from '@/components/GameCounter.vue'
const MIN_NUMBER = 0
const MAX_NUMBER = 50
</script>

<template>
  <main class="main">
    <div class="wrapper">
      <div class="wrapper__content">
        <h1 class="title">Guess the number! 🎉</h1>
        <div>
          <GameCounter :min-number="MIN_NUMBER" :max-number="MAX_NUMBER" />
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped>
.main {
  display: flex;
  min-height: 100vh;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(to bottom right, #60fab2, #3b82f6, #2563e1);
}
.title {
  font-size: 3rem;
  font-weight: bold;
  color: white;
}
.wrapper {
  padding: 15px 40px;
  border-radius: 15px;
  background: rgba(0, 97, 200, 0.2);
  -webkit-backdrop-filter: blur(5px);
  backdrop-filter: blur(5px);
  border: 1.5px solid rgba(209, 213, 219, 0.3);
}
</style>
