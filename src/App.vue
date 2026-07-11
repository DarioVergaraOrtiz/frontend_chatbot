<script setup>
import { ref, onMounted, nextTick } from 'vue'

const messages = ref([
  { role: 'assistant', content: '¡Hola! Soy tu asistente virtual. ¿En qué puedo ayudarte hoy?' }
])
const userInput = ref('')
const isLoading = ref(false)
const chatContainer = ref(null)

const scrollToBottom = async () => {
  await nextTick()
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
}

const sendMessage = async () => {
  if (!userInput.value.trim() || isLoading.value) return

  const userMessage = userInput.value.trim()
  messages.value.push({ role: 'user', content: userMessage })
  userInput.value = ''
  isLoading.value = true
  scrollToBottom()

  try {
    const apiUrl = import.meta.env.VITE_API_URL || 'http://localhost:8080';
    const response = await fetch(`${apiUrl}/api/chat`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ message: userMessage })
    })

    if (!response.ok) {
      throw new Error('Error al comunicar con el servidor')
    }

    const data = await response.json()
    messages.value.push({ role: 'assistant', content: data.reply })
  } catch (error) {
    console.error(error)
    messages.value.push({ role: 'assistant', content: 'Lo siento, ha ocurrido un error de conexión.' })
  } finally {
    isLoading.value = false
    scrollToBottom()
  }
}
</script>

<template>
  <div class="chat-wrapper">
    <div class="chat-container">
      <header class="chat-header">
        <h1>AI Assistant</h1>
        <p>Powered by Gemma</p>
      </header>

      <div class="chat-messages" ref="chatContainer">
        <div 
          v-for="(msg, index) in messages" 
          :key="index" 
          class="message-wrapper"
          :class="msg.role === 'user' ? 'message-user' : 'message-assistant'"
        >
          <div class="message-bubble">
            {{ msg.content }}
          </div>
        </div>

        <div v-if="isLoading" class="message-wrapper message-assistant">
          <div class="message-bubble typing-indicator">
            <span></span><span></span><span></span>
          </div>
        </div>
      </div>

      <div class="chat-input-container">
        <input 
          v-model="userInput" 
          @keyup.enter="sendMessage"
          type="text" 
          placeholder="Escribe tu mensaje..."
          :disabled="isLoading"
        />
        <button @click="sendMessage" :disabled="isLoading || !userInput.trim()">
          Enviar
        </button>
      </div>
    </div>
  </div>
</template>
