<script setup>
import { ref } from 'vue'

const data = ref('')
const message = ref('')
const loading = ref(false)
const backendUrl = 'http://127.0.0.1:8000/save-data'


const fetchedData = ref('')
const fetching = ref(false)

async function sendData() {
  if (!data.value.trim()) {
    message.value = 'Пожалуйста, введите текст.'
    return
  }
  loading.value = true
  message.value = ''
  try {
    const res = await fetch(backendUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ data: data.value })
    })

    if (res.status === 201) {
      const json = await res.json().catch(() => null)
      message.value =
        'Готово — сервер вернул 201 Created.' +
        (json ? ' Ответ: ' + JSON.stringify(json) : '')
      data.value = ''
    } else {
      const text = await res.text().catch(() => null)
      message.value = `Ошибка: ${res.status} ${res.statusText}. ${
        text ? 'Тело ответа: ' + text : ''
      }`
    }
  } catch (err) {
    message.value = 'Сетевая ошибка или CORS: ' + err.message
  } finally {
    loading.value = false
  }
}

async function loadData() {
  fetching.value = true
  fetchedData.value = ''
  try {
    const res = await fetch('http://127.0.0.1:8000/data')
    if (res.ok) {
      const json = await res.json()
      fetchedData.value = JSON.stringify(json, null, 2)
    } else {
      fetchedData.value = `Ошибка: ${res.status} ${res.statusText}`
    }
  } catch (err) {
    fetchedData.value = 'Сетевая ошибка или CORS: ' + err.message
  } finally {
    fetching.value = false
  }
}
</script>

<template>
  <div class="container">
    <div class="card">
      <h1>Отправить текст на бэкенд</h1>
      <p class="subtitle">Vue.js + Vite приложение</p>
      
      <form @submit.prevent="sendData" class="form">
        <div class="input-group">
          <label for="data">Текст для отправки</label>
          <input
            id="data"
            v-model="data"
            type="text"
            placeholder="Введите что-нибудь"
            required
          />
        </div>
        <button type="submit" :disabled="loading" class="submit-btn">
          {{ loading ? 'Отправка...' : 'Отправить' }}
        </button>
      </form>
      
      <div class="message" :class="{ 'error': message.includes('Ошибка') }">
        {{ message }}
      </div>

      <div class="divider"></div>
      
      <div class="fetch-section">
        <h2>Получить данные с сервера</h2>
        <button @click="loadData" :disabled="fetching" class="fetch-btn">
          {{ fetching ? 'Загрузка...' : 'Загрузить данные' }}
        </button>
        <div v-if="fetchedData" class="result-container">
          <h3>Результат:</h3>
          <pre>{{ fetchedData }}</pre>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  font-family: 'Segoe UI', system-ui, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 1rem;
}

.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  width: 100%;
  max-width: 500px;
}

h1 {
  color: #2c3e50;
  margin: 0 0 0.5rem 0;
  font-weight: 600;
}

.subtitle {
  color: #7f8c8d;
  margin: 0 0 1.5rem 0;
  font-size: 0.9rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-weight: 500;
  color: #2c3e50;
  font-size: 0.9rem;
}

input {
  padding: 0.75rem;
  font-size: 1rem;
  border: 1px solid #dcdfe6;
  border-radius: 8px;
  transition: all 0.3s ease;
}

input:focus {
  outline: none;
  border-color: #0069ff;
  box-shadow: 0 0 0 3px rgba(0, 105, 255, 0.1);
}

.submit-btn {
  padding: 0.75rem;
  font-size: 1rem;
  font-weight: 500;
  border-radius: 8px;
  border: none;
  background: #0069ff;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0, 105, 255, 0.2);
}

.submit-btn:hover:not(:disabled) {
  background: #0051cc;
  transform: translateY(-2px);
  box-shadow: 0 6px 8px rgba(0, 105, 255, 0.3);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.message {
  margin-top: 1rem;
  padding: 0.75rem;
  border-radius: 8px;
  background: #e8f4fd;
  color: #0069ff;
  font-size: 0.9rem;
  min-height: 1.2rem;
}

.message.error {
  background: #fde8e8;
  color: #e74c3c;
}

.divider {
  height: 1px;
  background: #ecf0f1;
  margin: 1.5rem 0;
}

.fetch-section h2 {
  color: #2c3e50;
  margin: 0 0 1rem 0;
  font-size: 1.2rem;
  font-weight: 600;
}

.fetch-btn {
  padding: 0.75rem 1.5rem;
  font-size: 0.9rem;
  font-weight: 500;
  border-radius: 8px;
  border: 1px solid #dcdfe6;
  background: white;
  color: #2c3e50;
  cursor: pointer;
  transition: all 0.3s ease;
}

.fetch-btn:hover:not(:disabled) {
  background: #f8f9fa;
  border-color: #0069ff;
  color: #0069ff;
}

.fetch-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.result-container {
  margin-top: 1.5rem;
}

.result-container h3 {
  color: #2c3e50;
  margin: 0 0 0.5rem 0;
  font-size: 1rem;
  font-weight: 500;
}

pre {
  background: #1f1f1f;
  color: #f8f8f2;
  padding: 1rem;
  border-radius: 8px;
  white-space: pre-wrap;
  font-size: 0.85rem;
  overflow-x: auto;
  max-height: 300px;
  overflow-y: auto;
}
</style>