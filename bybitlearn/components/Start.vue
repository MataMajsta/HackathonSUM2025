<template id="hello">
    <div id="mainApp">
    <div id="naslov">
      <h3> Welcome to... </h3>
      <h1> ByBit Learning! </h1>
    </div>
    <div id="starter">
        <button @click="testiraj" class="button" id="startButton">Zapocmite igru!</button>
        <button @click="testiraj" class="button">Profil</button>
        <button @click="goToPage('/leaderboard')" class="button">Leaderboard</button>
    </div>
    <Selection />
  </div>
</template>

<script setup>
import Selection from './Selection.vue';

const testiraj = () => {
  var element = document.getElementById("starter");
  element.style.opacity = 0;
  element.style.transition = "all 1s";
  document.getElementById("naslov").style.display = "none";
  var element2 = document.getElementById("starter2");
  setTimeout(() => {
    element.style.display = "none";
    element2.style.display = "flex";
    element2.style.opacity = 1;
    document.getElementById("strelicaNazad").style.display = "block";
  }, 1000);
}
</script>

<style>
#startButton {
  background-color: #708993;
}
#starter {
  display: flex;
  flex-direction: column;
  gap: 50px;
  align-items: center;
}
.button {
  font-size: 60px;
  background-color: #708993;
  border-radius: 10px;
  border: none;
  padding: 10px;
  color: #E7F2EF;
}
#mainApp {
  display: flex;
  flex-direction: column;
  gap: 50px;
  margin: 0;
  min-width: 95%;
  min-height: 100vh;
  align-content: center;
  align-items: center;
  font-size: xx-large;
  background-image: linear-gradient(rgba(255,255,255,0.1), rgba(255,255,255,0.1)), url('pozadina.png');
  background-size: cover;  
  background-position: center; 
  background-repeat: no-repeat;  
  background-color: rgba(255, 255, 255, 0.1); 
}

#naslov {
  display: flex;
  font-family: Bookman;
  flex-direction: column;
  align-content: center;
  align-items: center;
  line-height: 60px;
  color: #E7F2EF;
}
</style>