<script setup>
  import IndexVista from './components/IndexVista.vue';
</script>

<template>
  <header>
    <div class="title">
      <img src="./assets/gatito-con-lata.png" alt="así como estamos...">
      <h1>Así como estamos...</h1>
    </div>
    <h2>¡Tu diario de ánimo!</h2>
  </header>
  
  
  <IndexVista />
</template>

<style scoped>
    h2 {
    background-color: aqua;
    color: purple;
    padding: 1%;
    width: 35%;
    font-family: "Permanent Marker", cursive;
    font-weight: normal;
    margin: 1% auto;
    border-radius: 50px;
  }

  img {
    border-radius: 100px;
    width: 145px;
    height: 145px;
    border: 10px solid pink;
  }

  .title {
    display: flex;
    flex-wrap: wrap;
    width: 60%;
    margin: auto;
  }

  .title h1 {
    font-family: "Permanent Marker", cursive;
    font-weight: normal;
    margin: 5% 1%;
    font-size: 48px;
    color: aqua;
    width: 70%;
  }
</style>
