<template>
    <div id="games" @click="paliIgru()">
        <div class="redoviIgara">
            <div class="slikaTekst">
                <img src='https://images.seeklogo.com/logo-png/47/1/dinosaur-game-logo-png_seeklogo-473669.png' class="gameIcons" alt="Dino game" loading="lazy" /> <p>Dino game</p>
            </div>
            <div class="slikaTekst">
                <img src='https://cdn-icons-png.freepik.com/512/3292/3292221.png' class="gameIcons"/> <p> Snake </p>
            </div>
            </div>
        <div class="redoviIgara">
            <div class="slikaTekst">
                <img src='https://media.istockphoto.com/id/1470771878/vector/number-puzzle.jpg?s=612x612&w=0&k=20&c=Z49l3PWAKqm5zl9WtxFX9UyuxXvmUBO2hliyaa7h6rw=' class="gameIcons"/> <p> Sudoku </p>
            </div>
            <div class="slikaTekst">
                <img src='https://upload.wikimedia.org/wikipedia/en/thumb/0/0a/Flappy_Bird_icon.png/250px-Flappy_Bird_icon.png' class="gameIcons"/> <p> Flappy Bird </p>
            </div>
        </div>
    </div>
    <Dinogame/>
</template>

<script setup>
import Dinogame from './Dinogame.vue';

const paliIgru = async () => {
    var element = document.getElementById("games");
    element.style.opacity = 0;
    element.style.transition = "all 1s";
    document.getElementById("naslov").style.display = "none";
    var element2 = document.getElementById("bigDino");
    setTimeout(() => {
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.display = "block";
    }, 1000);
}
</script>

<style>
#games {
    display: none;
    flex-direction: column;
    gap: 20px;
    margin-top: 100px;
}
.gameIcons {
    height: 200px;
    width: 200px;
    border-radius: 20px;
}
.redoviIgara {
    display: flex;
    width: 600px;
    flex-direction: row;
    justify-content: space-between;
}
.slikaTekst {
    display: flex;
    flex-direction: column;
    align-items: center;
}
</style>