<script setup>
import { ref, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'
// импортируем нашу общую карточку
import PostCard from '../components/PostCard.vue'

const route = useRoute()
const posts = ref([])
const API_BASE = 'http://127.0.0.1:8000/api'

// загрузка постов конкрет пользователя
const fetchUserPosts = async () => {
    const username = route.params.username
    try {
        const response = await axios.get(`${API_BASE}/user/${username}/posts`)
        posts.value = response.data
    } catch (e) {
        console.error("Ошибка загрузки профиля");
    }
}

const deletePost = async (id) => {
    if (!confirm('Удалить этот твит?')) return
    try {
        await axios.delete(`${API_BASE}/guestbook/${id}`)
        posts.value = posts.value.filter(p => p.id !== id)
    } catch (e) {
        alert('Ошибка при удалении')
    }
}

onMounted(fetchUserPosts)
// чекаем за сменой ника в URL 
watch(() => route.params.username, fetchUserPosts)
</script>

<template>
    <div class="page-title">Посты пользователя @{{ route.params.username }}</div>
    
    <div id="feed">
        <PostCard 
            v-for="post in posts" 
            :key="post.id" 
            :post="post" 
            :onDelete="deletePost" 
        />

        <div v-if="posts.length === 0" style="padding: 40px; text-align: center; color: gray;">
            У пользователя @{{ route.params.username }} пока нет твитов.
        </div>
    </div>
</template>