<script setup>
// объявляем два пропса 1данные поста и 2функцию удаления
defineProps(['post', 'onDelete'])
</script>

<template>
  <div class="post-card">
    <strong>@{{ post.name }}</strong>
    <small style="color: gray; margin-left: 10px;">
      {{ new Date(post.created_at).toLocaleString('ru-RU') }}
    </small>
    <p>{{ post.message }}</p>
    
    <button @click="onDelete(post.id)" class="delete-btn">Удалить</button>
  </div>
</template>