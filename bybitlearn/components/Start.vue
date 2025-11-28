<template id="hello">
    <div id="mainApp">
    <div id="naslov">
      <h2> Welcome to... </h2>
      <h1> ByBit Learning! </h1>
    </div>
    <div id="starter">
        <button @click="testiraj" class="button" id="startButton">Zapocmite igru!</button>
        <button @click="testiraj" class="button">Profil</button>
        <button @click="testiraj" class="button">Leaderboard</button>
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
  background-color: #7D4E57;
}
#starter {
  display: flex;
  flex-direction: column;
  gap: 50px;
  align-items: center;
}
.button {
  font-size: 80px;
  background-color: #364156;
  border-radius: 10px;
  border: none;
  padding: 10px;
  color: white;
}
#mainApp {
  display: flex;
  flex-direction: column;
  gap: 50px;
  margin: 0;
  width: 99vw;
  height: 98vh;
  align-content: center;
  align-items: center;
  font-size: xx-large;
}
#naslov {
  display: flex;
  flex-direction: column;
  align-content: center;
  align-items: center;
  line-height: 60px;
}
</style>