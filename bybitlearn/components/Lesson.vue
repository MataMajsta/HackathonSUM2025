<template>
    <div id="Lesson">
        <h1 id="naslovSkripte">Skripta: Robotika</h1>
        <p id="skripta">Robotika je grana tehnologije koja se bavi projektiranjem, izradom, radom i primjenom robota. Također, obuhvaća računarske sustave za kontrolu robota, senzorske povratne informacije i obradu podataka. Robotika se koristi za automatizirane strojeve koji mogu zamijeniti ljude u opasnim okruženjima ili u proizvodnji, a neki roboti čak nalikuju ljudima po izgledu, ponašanju ili sposobnostima razmišljanja.</p>
        <button class="button" id="nastaviButton" @click="Pitanje()">Nastavi na pitanja</button>
        <div id="pitanje1">
            <h3>Pitanje 1: Koji je odgovor na ovo pitanje?</h3>
            <div class="red1">
                <button class="odgovori" @click="Zeleni()">Prvi odgovor</button>
                <button class="odgovori" @click="Zeleni()">Drugi odgovor</button>
            </div>
            <div class="red1">
                <button class="odgovori" @click="Zeleni()">Treci odgovor</button>
                <button class="odgovori" @click="Zeleni()">Cetvrti odgovor</button>
            </div>
        </div>
        <div id="pitanje2">
            <h3>Pitanje 2: Koji je odgovor na ovo pitanje?</h3>
            <div class="red1">
                <button class="odgovori" @click="Crveni()">Prvi odgovor</button>
                <button class="odgovori" @click="Crveni()">Drugi odgovor</button>
            </div>
            <div class="red1">
                <button class="odgovori" @click="Crveni()">Treci odgovor</button>
                <button class="odgovori" @click="Crveni()">Cetvrti odgovor</button>
            </div>
        </div>
    </div>
</template>

<script setup>

const Pitanje = async () => {
    var element = document.getElementById("nastaviButton");
    element.style.opacity = 0;
    element.style.transition = "all 1s";
    document.getElementById("skripta").style.display = "none";
    var element2 = document.getElementById("pitanje1");
    setTimeout(() => {
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.display = "flex";
    }, 1000);
}

const Zeleni = async () => {
    var element = document.getElementById("pitanje1");
    element.style.opacity = 0;
    element.style.transition = "all 1s";
    var element2 = document.getElementById("pitanje2");
    setTimeout(() => {
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.display = "flex";
    }, 1000);
}

const Crveni = async () => {
    var element = document.getElementById("Lesson");
    element.style.opacity = 0;
    element.style.transition = "all 1s";
    document.getElementById("naslov").style.display = "none";
    var element2 = document.getElementById("bigDino");
    setTimeout(() => {
        element2.style.display = "block";
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.transition = "all 1s";
    }, 1000);
}
</script>

<style>
.odgovori {
  font-size: 40px;
  background-color: rgba(25,24,59,0.7);
  border-radius: 20px;
  border: solid 3px #708993;
  padding: 10px;
  color: #E7F2EF;
  margin-bottom: 10%;
}
#nastaviButton {
    font-size: 40px;
    background-color: #708993;
    border-radius: 20px;
    border: none;
    padding: 10px;
    color: #E7F2EF;
}
#nastaviButton:hover {
    background-color: #19183B;
    cursor: pointer;
}
p {
    font-size: 30px;
    width: 80%;
    background-color: rgba(25,24,59,0.7);
    border-radius: 20px;
    padding: 20px;
    text-align: center;
    color: #E7F2EF;
}
#Lesson {
  display: none;
  flex-direction: column;
  gap: 30px;
  width: 80%;
  align-items: center;
  align-content: center;
  align-self: center;
}
#naslovSkripte {
    border-radius: 20px;
    border: solid #708993;
    padding: 20px;
    color: #E7F2EF;
}
#naslovSkripte:hover {
    background-color: #708993;
    cursor: default;
}
#pitanje1 {
    display: none;
    flex-direction: column;
    gap: 20px;
    align-content: center;
    align-items: center;
}
#pitanje2 {
    display: none;
    flex-direction: column;
    gap: 20px;
    align-content: center;
    align-items: center;
}
.red1 {
    display: flex;
    flex-direction: row;
    width: 1000px;
    justify-content: space-between;
}
h3 {
    border-radius: 20px;
    padding: 20px;
    color: #E7F2EF;
}
</style>