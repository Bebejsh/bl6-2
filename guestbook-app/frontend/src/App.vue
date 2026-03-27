<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="container">
    <nav>
        <RouterLink to="/" class="logo">Bitter</RouterLink>
        <div class="nav-links">
            <RouterLink to="/" class="nav-item">Лента</RouterLink> | 
            <RouterLink to="/user/admin" class="nav-item">Мой профиль</RouterLink>
        </div>
    </nav>

    <RouterView />
  </div>
</template>

<style shadow>
    /* Глобальные стили Bitter */
    body { 
        font-family: sans-serif; 
        background: #e6ecf0; 
        margin: 0; 
    }

    .container { 
        max-width: 600px; 
        margin: 0 auto; 
        background: white; 
        min-height: 100vh;
        box-shadow: 0 0 10px rgba(0,0,0,0.05);
    }

    nav { 
        background: white; 
        padding: 15px; 
        border-bottom: 1px solid #ddd; 
        position: sticky;
        top: 0; 
        z-index: 100;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .logo {
        font-weight: bold; 
        text-decoration: none; 
        color: #1da1f2; 
        font-size: 1.5em;
    }

    .nav-links {
        font-size: 0.9em;
        color: #ccc;
    }

    .nav-item {
        text-decoration: none;
        color: #1da1f2;
        margin: 0 5px;
    }

    .nav-item:hover {
        text-decoration: underline;
    }

    /* стили для форм и карточек они будут работать и в ДОЧЕРНИХ компонентах */
    .post-form { 
        padding: 20px; 
        border-bottom: 8px solid #e6ecf0; 
    }

    .input-name {
        width: 100%; 
        margin-bottom: 10px; 
        border: 1px solid #ccd6dd; 
        border-radius: 8px; 
        padding: 10px; 
        box-sizing: border-box;
    }

    textarea { 
        width: 100%; 
        border: 1px solid #ccd6dd; 
        border-radius: 8px; 
        padding: 10px; 
        resize: none; 
        box-sizing: border-box;
        font-size: 1.1em;
    }

    button.send-btn { 
        background: #1da1f2;
        color: white; 
        border: none; 
        padding: 10px 20px; 
        border-radius: 20px; 
        font-weight: bold; 
        cursor: pointer; 
        margin-top: 10px; 
    }

    button.send-btn:disabled {
        opacity: 0.5;
    }

    .page-title { 
        padding: 15px; 
        border-bottom: 1px solid #eee; 
        font-size: 1.2em; 
        font-weight: bold; 
    }

    .post-card {
        padding: 15px;
        border-bottom: 1px solid #eee;
    }

    .post-card strong { color: #14171a; }
    .post-card p { margin: 5px 0; color: #1c2022; line-height: 1.4; }

    .delete-btn {
        background: none;
        border: none;
        color: #e0245e;
        cursor: pointer;
        font-size: 0.85em;
        padding: 0;
    }
</style>