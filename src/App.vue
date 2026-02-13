<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// --- CONFIGURATION ---
// Customize your love letter here!
const fullLetter = `My Dearest,

From the moment we met, my life has been brighter. 
Every laugh we share is my favorite song, and every moment with you is a treasure I hold dear.

I wanted to ask you something special today...
`

// --- STATE ---
const typedIndex = ref(0)
const isFinished = ref(false)
const showQuestion = ref(false)
const accepted = ref(false)

// The text that is currently visible on screen
const displayedText = computed(() => {
  return fullLetter.slice(0, typedIndex.value)
})

// --- LOGIC ---
const handleInteraction = () => {
  if (isFinished.value) return

  // Advance the text by one character
  if (typedIndex.value < fullLetter.length) {
    typedIndex.value++
  }

  // Check if we just finished the letter
  if (typedIndex.value === fullLetter.length && !isFinished.value) {
    isFinished.value = true
    setTimeout(() => {
      showQuestion.value = true
    }, 1000) // Small pause before the big question
  }
}

// Handle keyboard input
const handleKeydown = () => {
  handleInteraction()
}

// Handle touch/click for mobile users
const handleClick = () => {
  handleInteraction()
}

// Lifecycle hooks to add/remove listeners
onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('click', handleClick)
  window.addEventListener('touchstart', handleClick)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('click', handleClick)
  window.removeEventListener('touchstart', handleClick)
})

const acceptProposal = () => {
  accepted.value = true
}
</script>

<template>
  <div class="typewriter-container">
    <!-- Phase 1: The Typing Experience -->
    <div v-if="!accepted" class="paper-area">
      <div v-if="typedIndex === 0" class="hint">
        (Type any key or tap the screen...)
      </div>
      
      <div class="letter-content">
        {{ displayedText }}<span class="cursor" v-if="!isFinished">|</span>
      </div>

      <!-- Phase 2: The Question -->
      <div v-if="showQuestion" class="question-area fade-in">
        <h2>Will you be my Valentine? 🌹</h2>
        <div class="buttons">
          <button class="yes-btn" @click.stop="acceptProposal">YES! ❤️</button>
        </div>
      </div>
    </div>

    <!-- Phase 3: Success -->
    <div v-else class="success-area fade-in">
      <h1>I love you! ❤️</h1>
      <div class="hearts">
        💖 💑 🌹 💌
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Google Fonts import is handled in style.css or index.html, 
   but we'll use a typewriter font stack here */

.typewriter-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  font-family: 'Courier New', Courier, monospace;
}

.paper-area {
  max-width: 800px;
  width: 100%;
  text-align: left;
}

.hint {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  color: #888;
  font-size: 0.9rem;
  font-style: italic;
  opacity: 0.7;
}

.letter-content {
  font-size: 1.5rem;
  line-height: 1.6;
  white-space: pre-wrap; /* Preserves newlines in the letter */
  min-height: 200px;
}

.cursor {
  display: inline-block;
  width: 10px;
  animation: blink 1s infinite;
  font-weight: bold;
  color: #d63384;
}

.question-area {
  margin-top: 3rem;
  text-align: center;
  border-top: 2px dashed #ffb7b2;
  padding-top: 2rem;
}

.question-area h2 {
  font-size: 2rem;
  margin-bottom: 1.5rem;
  color: #d63384;
}

.buttons button {
  font-size: 1.5rem;
  padding: 1rem 3rem;
  border: none;
  border-radius: 50px;
  background-color: #d63384;
  color: white;
  cursor: pointer;
  transition: transform 0.2s, background-color 0.2s;
  font-family: 'Segoe UI', sans-serif; /* Switch back to clean font for UI */
}

.buttons button:hover {
  transform: scale(1.1);
  background-color: #c2185b;
}

.success-area {
  text-align: center;
}

.success-area h1 {
  font-size: 4rem;
  color: #d63384;
}

.hearts {
  font-size: 4rem;
  margin-top: 20px;
  animation: float 3s ease-in-out infinite;
}

/* Animations */
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

.fade-in {
  animation: fadeIn 1s ease-in forwards;
  opacity: 0;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
</style>
