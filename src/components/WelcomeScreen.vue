<template>
  <div class="welcome-screen">
    <div class="stars" v-for="n in 50" :key="n" :style="starStyle()"></div>
    
    <div class="content glass">
      <h1 class="title">Hola, mi niña guapa</h1>
      <p class="subtitle">De un chat en ciudades distintas a un mismo cielo. He preparado algo especial para ti. ¿Lista para verlo?</p>
      <button @click="$emit('start')" class="btn-primary">
        Abrir nuestra sorpresa ❤️
      </button>
    </div>
  </div>
</template>

<script setup>
defineEmits(['start'])

const starStyle = () => {
  return {
    top: `${Math.random() * 100}%`,
    left: `${Math.random() * 100}%`,
    animationDelay: `${Math.random() * 5}s`,
    width: `${1 + Math.random() * 2}px`,
    height: `${1 + Math.random() * 2}px`,
  }
}
</script>

<style scoped>
.welcome-screen {
  height: 100vh;
  width: 100vw;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle at center, #1e1b4b 0%, #050510 100%);
  position: relative;
  overflow: hidden;
}

.stars {
  position: absolute;
  background: white;
  border-radius: 50%;
  animation: twinkle 3s infinite ease-in-out;
}

.content {
  padding: 4rem;
  text-align: center;
  max-width: 600px;
  z-index: 10;
  animation: float 6s infinite ease-in-out;
}

.title {
  font-size: 3.5rem;
  margin-bottom: 1.5rem;
  background: linear-gradient(to right, #fefce8, #fbbf24);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  font-weight: 800;
}

.subtitle {
  font-size: 1.25rem;
  margin-bottom: 2.5rem;
  color: #d1d5db;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.2; }
  50% { opacity: 0.8; }
}
</style>
