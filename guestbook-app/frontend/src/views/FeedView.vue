<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
// импортируем нашу новую карточку
import PostCard from '../components/PostCard.vue'

const posts = ref([])
const loading = ref(false)
const formData = ref({ name: 'admin', message: '' })
const API_BASE = 'http://127.0.0.1:8000/api'

// загрузка всех постов
const fetchPosts = async () => {
    try {
        const response = await axios.get(`${API_BASE}/user/all/posts`)
        posts.value = response.data
    } catch (e) {
        console.error("Ошибка при получении постов");
    }
}

// отправка нового поста
const sendPost = async () => {
    if (!formData.value.message.trim()) return
    loading.value = true
    try {
        const response = await axios.post(`${API_BASE}/posts`, formData.value)
        // Добавляем новый пост в начало списка (реактивность Vue)
        posts.value.unshift(response.data)
        formData.value.message = ''
    } catch (e) {
        alert('Не удалось отправить пост')
    } finally { 
        loading.value = false 
    }
}

// удаление поста
const deletePost = async (id) => {
    if (!confirm('Удалить этот пост?')) return
    try {
        await axios.delete(`${API_BASE}/guestbook/${id}`)
                                                // фильтруем массив удаляя пост из видимости без перезагрузки страницы
        posts.value = posts.value.filter(p => p.id !== id)
    } catch (e) {
        alert('Ошибка при удалении')
    }
}

onMounted(fetchPosts)
</script>

<template>
    <div class="post-form">
        <form @submit.prevent="sendPost">
            <input type="text" v-model="formData.name" class="input-name" placeholder="Ваше имя">
            <textarea v-model="formData.message" rows="3" placeholder="Что нового?"></textarea>
            <div style="text-align: right;">
                <button type="submit" class="send-btn" :disabled="loading">
                    {{ loading ? 'Отправка...' : 'Твитнуть' }}
                </button>
            </div>
        </form>
    </div>

    <div class="page-title">Главная лента</div>

    <div id="feed">
        <PostCard 
            v-for="post in posts" 
            :key="post.id" 
            :post="post" 
            :onDelete="deletePost" 
        />

        <div v-if="posts.length === 0" style="padding: 40px; text-align: center; color: gray;">
            В ленте пока пусто...
        </div>
    </div>
</template>