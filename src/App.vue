<script setup>
import { ref } from 'vue'

const accepted = ref(false)
const noBtnStyle = ref({})

const moveNoButton = () => {
  const x = Math.random() * (window.innerWidth - 100)
  const y = Math.random() * (window.innerHeight - 50)
  
  noBtnStyle.value = {
    position: 'absolute',
    left: `${x}px`,
    top: `${y}px`,
    transition: 'all 0.2s ease'
  }
}

const acceptProposal = () => {
  accepted.value = true
}
</script>

<template>
  <div class="container">
    <div v-if="!accepted" class="proposal-card">
      <h1>Will you be my Valentine? 💖</h1>
      <div class="actions">
        <button class="yes-btn" @click="acceptProposal">Yes! 😍</button>
        <button 
          class="no-btn" 
          @mouseover="moveNoButton" 
          @click="moveNoButton"
          :style="noBtnStyle"
        >
          No 😢
        </button>
      </div>
    </div>

    <div v-else class="success-card">
      <h1>Yay! I knew you'd say yes! 🥰</h1>
      <p>Happy Valentine's Day! ❤️</p>
      <div class="hearts">
        💖 💘 💝 💖 💘 💝
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
}

h1 {
  font-size: 3rem;
  color: #d63384;
  margin-bottom: 2rem;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.actions {
  display: flex;
  gap: 2rem;
  justify-content: center;
  align-items: center;
}

button {
  font-size: 1.5rem;
  padding: 1rem 2rem;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: transform 0.2s;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.yes-btn {
  background-color: #28a745;
  color: white;
}

.yes-btn:hover {
  transform: scale(1.1);
  background-color: #218838;
}

.no-btn {
  background-color: #dc3545;
  color: white;
}

.success-card {
  animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.hearts {
  font-size: 3rem;
  margin-top: 2rem;
  animation: float 3s ease-in-out infinite;
}

@keyframes popIn {
  from { transform: scale(0); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}
</style>
