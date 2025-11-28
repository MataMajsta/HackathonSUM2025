<template>
    <div id="Lesson">
        <h1 id="naslovSkripte">Skripta: Robotika</h1>
        <p>Robotika je grana tehnologije koja se bavi projektiranjem, izradom, radom i primjenom robota. Također, obuhvaća računarske sustave za kontrolu robota, senzorske povratne informacije i obradu podataka. Robotika se koristi za automatizirane strojeve koji mogu zamijeniti ljude u opasnim okruženjima ili u proizvodnji, a neki roboti čak nalikuju ljudima po izgledu, ponašanju ili sposobnostima razmišljanja.</p>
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
    var element2 = document.getElementById("bigDino");
    setTimeout(() => {
        element2.style.display = "block";
        document.getElementById("naslov").style.display = "flex";
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.transition = "all 1s";
    }, 1000);
}
</script>

<style>
.odgovori {
  font-size: 40px;
  background-color: #364156;
  border-radius: 10px;
  border: solid 3px #D66853;
  padding: 10px;
  color: #D66853;
}
#Lesson {
  display: none;
  flex-direction: column;
  gap: 50px;
  width: 80%;
  align-items: center;
  align-content: center;
  align-self: center;
}
#naslovSkripte {
    border-radius: 20px;
    border: solid #D66853;
    padding: 10px;
}
#pitanje1 {
    display: flex;
    flex-direction: column;
    gap: 30px;
    align-content: center;
    align-items: center;
}
#pitanje2 {
    display: none;
    flex-direction: column;
    gap: 30px;
    align-content: center;
    align-items: center;
}
.red1 {
    display: flex;
    flex-direction: row;
    width: 1000px;
    justify-content: space-between;
}
</style>