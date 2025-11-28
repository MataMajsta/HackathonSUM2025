<template>
    <div id="bigDino">
        <div id="dinogame" @click="jump()">
            <img src="https://cdn-icons-png.flaticon.com/512/5458/5458405.png" id="player"/>
            <img src="https://cdn-icons-png.flaticon.com/256/1141/1141794.png" id="block"/>
        </div>
        Score: {{ score }}
    </div>
    <Lesson/>
</template>

<script setup>
import { ref } from 'vue';
import Lesson from './Lesson.vue';

const score = ref(0);
const kontrola = ref(1);

const jump = () => {
    if(kontrola.value == 0){
        var player = document.getElementById("player");
        var block = document.getElementById("block");
        if(player.classList != "animate"){
            player.classList.add("animate");
            score.value += 1;
            setTimeout(() => {
                player.classList.remove("animate");
            }, 500);
        }
    }
    else if(kontrola.value == 1) {
        kontrola.value = 0;
        document.getElementById("block").classList.add("blocking");
    }
}

const abortiraj = () => {
    var element = document.getElementById("bigDino");
    element.style.opacity = 0;
    element.style.transition = "all 1s";
    var element2 = document.getElementById("Lesson");
    setTimeout(() => {
        element.style.display = "none";
        element2.style.opacity = 1;
        element2.style.display = "flex";
        document.getElementById("naslov").style.display = "none";
        kontrola.value = 2;
        setTimeout(() => {
            kontrola.value = 1;
            document.getElementById("block").style.display = "block";
            document.getElementById("block").style.top = "120px";
        }, 4000);
    }, 1000);   
}

var checkDead = setInterval(function() {
    var characterTop = parseInt(window.getComputedStyle(document.getElementById("player")).getPropertyValue("top"));
    var blockLeft = parseInt(window.getComputedStyle(document.getElementById("block")).getPropertyValue("left"));
    if(blockLeft < 80 && blockLeft > 20 && characterTop >= 120){
        document.getElementById("block").classList.remove("blocking");
        document.getElementById("block").style.display = "none";
        kontrola.value = 2;
        setTimeout(() => {
            abortiraj();
        }, 2000);
    }
})
</script>

<style>
#bigDino {
    display: none;
}
#dinogame {
  width: 1200px;
  height: 400px;
  align-items: center;
  margin-top: 150px;
  border: 2px solid black;
}
#player {
    width: 80px;
    height: 200px;
    position: relative;
    top: 200px;
    left: 100px;
}
.animate {
    animation: jump 500ms;
}
#block {
    width: 80px;
    height: 90px;
    position: relative;
    top: 210px;
    left: 1120px;
}
.blocking {
    animation: block 1.2s infinite linear;
}
@keyframes jump {
    0%{top:200px}
    30%{top:50px}
    70%{top:50px}
    100%{top:200px}
}
@keyframes block {
    0%{left:960px;}
    100%{left:-40px;}
}
</style>