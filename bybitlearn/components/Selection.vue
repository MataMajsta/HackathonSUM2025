<template>
    <div id="starter2">
        <button @click="testiraj2" class="button" id="startButton">Odaberite predavanje</button>
        <button @click="testiraj2" class="button">Import svoje skripte</button>
        <button @click="testiraj2" class="button">Nabavite još predavanja!</button>
        <input type="file" id="hiddenInput"/>
    </div>
    <Games/>
</template>

<script setup>
import Games from './Games.vue';

const testiraj2 = async () => {
    var fileInput = document.getElementById("hiddenInput");
    fileInput.click();

    fileInput.addEventListener('change', (event) => {
        var element = document.getElementById("starter2");
        element.style.opacity = 0;
        element.style.transition = "all 1s";
        document.getElementById("naslov").style.display = "none";
        setTimeout(() => {
            element.style.display = "none";
            document.getElementById("games").style.display = "flex";
            document.getElementById("games").style.opacity = 1;
        }, 1000);
    });
}
</script>

<style>
#starter2 {
  display: none;
  flex-direction: column;
  gap: 50px;
  margin-top: 200px;
  align-items: center;
}
#startButton {
  background-color: #708993;
}
#startButton:hover {
    background-color: #19183B;
    cursor: pointer;
}
.button {
  font-size: 60px;
  background-color: #708993;
  border-radius: 10px;
  border: none;
  padding: 10px;
  color: #E7F2EF;
}
.button:hover {
    background-color: #19183B;
    cursor: pointer;
}
#hiddenInput {
    display: none;
}
</style>