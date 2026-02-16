<script setup lang="ts"></script>

<template>
  <div class="header">
    <div><p style="font-weight: 800;">Guilherme.</p></div>

    <div class="header-links">
      <a href="">Home</a>
      <a href="">Experiencias</a>
      <a href="">Contato</a>
      <a href="">Projetos</a>
    </div>

    <div ><button class="contact">Contate-me</button></div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');

template{}

.header {
  height: 120px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #121212;
  /* box-shadow: 0 6px 12px rgba(33, 33, 33, 0.115); */
  position: relative;
  z-index: 10;
  color: white;
  padding: 25px;
  font-size: 18px;
  font-family: 'Inter', sans-serif;
}

.header-links {
  display: flex;
  align-items: center;
  gap: 70px;
  font-size: 18px;
  font-weight: 300;
}
a {
  text-decoration: none;
  color: white;
  font-size: 18px;
  transition: 0.3s ease;
}
a:hover{
    color: rgb(229, 229, 229);
}

.contact{
    display: flex;
    justify-content: center;
    align-items: center;
    text-decoration: none;
    font-size: 14px;
    display: flex;
    background-color: #f86d00;
    width: 150px;
    color: rgb(255, 255, 255);
    padding: 12px;
    border-radius: 8px;
    border: none;
    font-weight: 600;

}
</style>
