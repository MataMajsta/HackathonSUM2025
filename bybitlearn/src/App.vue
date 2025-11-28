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
  background-color: #19183B;
  color: #708993;
  font-family: Bookman;
}
#mainApp {
  display: flex;
}
#strelicaNazad {
  display: none;
  height: 100px;
  width: 100px;
  position: absolute;
  top: 50px;
  left: 50px;
  filter: hue-rotate(100deg) saturate(4) brightness(0.9);
}
</style>
