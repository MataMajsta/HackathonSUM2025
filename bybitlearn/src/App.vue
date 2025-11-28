<template>
  <Start></Start>
  <img src="https://freepngimg.com/download/icon/direction/10606-curved-arrow-back-red.png" id="strelicaNazad" @click="homeScreen()"/>
</template>

<script setup>
import Start from '../components/Start.vue';

const homeScreen = () => {
  document.getElementById("naslov").style.display = "flex";
  document.getElementById("starter").style.opacity = 1;
  document.getElementById("starter").style.display = "flex";
  document.getElementById("starter2").style.display = "none";
  document.getElementById("bigDino").style.display = "none";
  document.getElementById("games").style.display = "none";
  document.getElementById("pitanje1").style.display = "none";
  document.getElementById("pitanje2").style.display = "none";
  document.getElementById("strelicaNazad").style.display = "none";
}
</script>

<style>
body {
  background-color: #212D40;
  color: #D66853;
  font-family: cursive;
}
#mainApp {
  display: flex;
}
#strelicaNazad {
  display: none;
  height: 150px;
  width: 150px;
  position: absolute;
  top: 50px;
  left: 50px;
}
</style>
