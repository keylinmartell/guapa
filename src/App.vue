<template>
  <div class="app-container">
    <Transition name="fade" mode="out-in">
      <WelcomeScreen v-if="!started" @start="handleStart" />
      
      <div v-else class="main-content">
        <!-- Audio element hidden as requested -->
        <audio ref="bgMusic" loop>
          <source :src="musicUrl" type="audio/mpeg">
        </audio>

        <header class="glass nav-header">
          <div class="sign-buttons">
            <button @click="focusConstellation = 'Acuario'" :class="{ active: focusConstellation === 'Acuario' }">Acuario</button>
            <button @click="focusConstellation = 'Virgo'" :class="{ active: focusConstellation === 'Virgo' }">Virgo</button>
          </div>
          <div class="actions">
            <button @click="handleLocationChange('Santa Clara')" :class="{ active: currentLocation === 'Santa Clara' && !focusConstellation }">Santa Clara</button>
            <button @click="handleLocationChange('Colombia')" :class="{ active: currentLocation === 'Colombia' && !focusConstellation }">Colombia, Las Tunas</button>
          </div>
        </header>

        <Transition name="fade" mode="out-in">
          <ConstellationMap 
            :key="currentLocation"
            :lat="locations[currentLocation].lat"
            :lon="locations[currentLocation].lon"
            :locationName="currentLocation"
            :date="specialDate"
            :time="locations[currentLocation].time"
            :focusConstellation="focusConstellation"
          />
        </Transition>

        <div class="message-container glass" v-if="showMessage">
          <p>{{ message }}</p>
          <button @click="showMessage = false" class="btn-close">×</button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import WelcomeScreen from './components/WelcomeScreen.vue'
import ConstellationMap from './components/ConstellationMap.vue'

const started = ref(false)
const showMessage = ref(true)
const bgMusic = ref(null)
const currentLocation = ref('Colombia')
const focusConstellation = ref(null)
const specialDate = '2026-01-06' // Día del primer mensaje

const handleLocationChange = (loc) => {
  currentLocation.value = loc
  focusConstellation.value = null 
}

// This would be the Supabase Storage URL
const musicUrl = 'YOUR_SUPABASE_STORAGE_URL_HERE'

const message = "Dos ciudades, un mismo cielo. Mientras tú estabas en Colombia, Las Tunas y yo en Santa Clara, la magia de un chat nos unió bajo estas mismas estrellas..."

const locations = {
  'Santa Clara': { 
    lat: 22.4069, 
    lon: -79.9644, 
    label: 'Santa Clara, VC',
    time: '23:45' 
  },
  'Colombia': { 
    lat: 20.9908, 
    lon: -77.4158, 
    label: 'Colombia, Las Tunas',
    time: '19:45'
  }
}

const handleStart = () => {
  // Crucial: The user interaction allows us to play audio
  setTimeout(() => {
    if (bgMusic.value) {
      bgMusic.value.play().catch(e => console.log("Audio play blocked:", e))
    }
  }, 500)
  started.value = true
}
</script>

<style>
@import './style.css';

.app-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.nav-header {
  position: fixed;
  top: 1rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem 1rem;
  white-space: nowrap;
  width: auto;
  max-width: 95vw;
}

.logo {
  font-weight: 800;
  font-size: 1.2rem;
  color: var(--accent-color);
}

.sign-buttons {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.sign-buttons button {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #9ca3af;
  padding: 4px 12px;
  cursor: pointer;
  border-radius: 6px;
  font-size: 0.75rem;
  transition: all 0.3s ease;
  font-weight: 600;
  text-transform: uppercase;
}

.sign-buttons button.active {
  background: var(--accent-color);
  color: #050510;
  border-color: var(--accent-color);
}

.actions {
  display: flex;
  gap: 0.5rem;
}

.actions button {
  background: transparent;
  border: none;
  color: #9ca3af;
  padding: 0.5rem 1rem;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.3s ease;
  font-weight: 500;
}

.actions button.active {
  background: rgba(124, 58, 237, 0.2);
  color: white;
}

@media (max-width: 768px) {
  .nav-header {
    top: 0.5rem;
    gap: 0.5rem;
    padding: 0.5rem;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .sign-buttons {
    flex-direction: row;
  }
  
  .sign-buttons button {
    padding: 2px 8px;
    font-size: 0.65rem;
  }
  
  .actions button {
    padding: 0.4rem 0.6rem;
    font-size: 0.8rem;
  }
}

.message-container {
  position: fixed;
  top: 15%;
  right: 2rem;
  width: 300px;
  padding: 2rem;
  z-index: 90;
}

@media (max-width: 768px) {
  .message-container {
    top: auto;
    bottom: 8rem;
    right: 50%;
    transform: translateX(50%);
    width: 85%;
    padding: 1.5rem;
  }
}

.btn-close {
  position: absolute;
  top: 0.5rem;
  right: 0.75rem;
  background: transparent;
  border: none;
  color: #9ca3af;
  font-size: 1.5rem;
  cursor: pointer;
}

.main-content {
  position: relative;
  width: 100%;
  height: 100%;
}
</style>
