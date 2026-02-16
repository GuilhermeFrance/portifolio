<script setup lang="ts"></script>

<template>
  <div class="about">
    <div class="about-content">
        <div class="photo">
            <img src="./../assets/port-photo.png" alt="">
        </div>
        <div></div>
        
        <div> <span class="text">
            <span class="subtitle">Olá, eu sou</span>
            Desenvolvedor Web FullStack,
              <span class="subtitle">me chamo <span style="color: #f86d00; font-weight: 500;">Guilherme France</span>, seja bem-vindo(a) ao meu portfólio.</span>
             </span class="text">
           
            </div>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');

.about{
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 500px;
}


.photo{
    display: flex;
    width: 150px;
    height: 150px;
    background-color: gray;
}
.about-content{
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.text{
    display: flex;
    flex-direction: column;
    font-size: 60px;
    color: white;
    font-weight: 700;
    font-family: 'Inter', sans-serif;
}

.subtitle{
    font-size: 20px;
    color: white;
    font-family: 'Inter', sans-serif;
    font-weight: 200;
}
</style>
