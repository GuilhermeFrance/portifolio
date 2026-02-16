<script setup lang="ts">
import AboutComponent from './AboutComponent.vue';
import HeaderComponent from './HeaderComponent.vue';

</script>

<template>
    <HeaderComponent/>
    <div class="main-content">
    <AboutComponent/>
    </div>
</template>

<style scoped>

    .main-content{
        display: flex;
        height: 100vh;
        width: 100%;
        background-color: #121212;
    }
</style>