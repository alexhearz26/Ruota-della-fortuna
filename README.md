<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DMC ACC Randomizer PRO</title>

<style>
body{
    margin:0;
    background:#0b0f14;
    font-family:Arial, Helvetica, sans-serif;
    color:white;
    text-align:center;
}

h1{
    margin-top:20px;
    color:#00ff88;
    letter-spacing:3px;
}

#wheelContainer{
    position:relative;
    margin:30px auto;
    width:550px;
    height:550px;
}

canvas{
    border-radius:50%;
    box-shadow:0 0 50px #00ff8855;
    background:#111;
}

#pointer{
    position:absolute;
    top:-10px;
    left:50%;
    transform:translateX(-50%);
    width:0;
    height:0;
    border-left:20px solid transparent;
    border-right:20px solid transparent;
    border-bottom:40px solid #00ff88;
}

#spinButton{
    margin-top:20px;
    cursor:pointer;
    transition:0.3s;
}

#spinButton:hover{
    transform:scale(1.08);
}

#result{
    margin-top:30px;
    font-size:20px;
    line-height:1.6;
    color:#00eaff;
    font-weight:bold;
}
</style>
</head>

<body>

<h1>🐉 DMC ACC RANDOMIZER PRO 🐉</h1>

<div id="wheelContainer">
    <div id="pointer"></div>
    <canvas id="wheel" width="550" height="550"></canvas>
</div>

<img src="dmc.png" id="spinButton" width="160" onclick="spin()">

<div id="result"></div>

<script>
/* ---------------- DATI ACC ---------------- */

const cars = [
"Ferrari 296 GT3","BMW M4 GT3","Porsche 992 GT3 R",
"Audi R8 LMS Evo II","Lamborghini Huracán GT3 Evo2",
"Mercedes AMG GT3 Evo","McLaren 720S GT3 Evo",
"Aston Martin V8 Vantage GT3","Bentley Continental GT3 2018",
"Lexus RC F GT3","Honda NSX GT3 Evo",
"Nissan GT-R Nismo GT3 2018",
"Ferrari 488 GT3 Evo","BMW M6 GT3",
"Porsche 991.2 GT3 R"
];

const tracks = [
"Monza","Imola","Misano","Mugello",
"Paul Ricard","Spa-Francorchamps","Zolder",
"Brands Hatch","Silverstone","Barcelona",
"Nürburgring","Hungaroring","Oulton Park",
"Suzuka","Mount Panorama","Kyalami"
];

const weather = [
"Soleggiato ☀️","Variabile 🌤",
"Nuvoloso ☁️","Pioggia leggera 🌦",
"Pioggia intensa 🌧","Temporale ⛈"
];

const times = [
"Alba 🌅","Mattina","Mezzogiorno",
"Pomeriggio","Tramonto 🌇","Notte 🌙"
];

/* ---------------- RUOTA ---------------- */

const canvas = document.getElementById("wheel");
const ctx = canvas.getContext("2d");

let angle = 0;
let spinning = false;
let velocity = 0;

const arc = 2 * Math.PI / cars.length;

function drawWheel(){
    ctx.clearRect(0,0,550,550);
    ctx.save();
    ctx.translate(275,275);
    ctx.rotate(angle);

    for(let i=0;i<cars.length;i++){
        ctx.beginPath();
        ctx.fillStyle = i%2==0 ? "#00ff88" : "#00eaff";
        ctx.moveTo(0,0);
        ctx.arc(0,0,250,i*arc,(i+1)*arc);
        ctx.fill();

        ctx.save();
        ctx.rotate(i*arc + arc/2);
        ctx.fillStyle="#000";
        ctx.font="13px Arial";
        ctx.textAlign="right";
        ctx.fillText(cars[i],230,5);
        ctx.restore();
    }
    ctx.restore();
}

drawWheel();

/* ---------------- SPIN ---------------- */

function spin(){
    if(spinning) return;
    spinning=true;
    velocity=Math.random()*0.3+0.35;
    animate();
}

function animate(){
    if(velocity>0.002){
        angle+=velocity;
        velocity*=0.985;
        drawWheel();
        tickSound();
        requestAnimationFrame(animate);
    } else {
        spinning=false;
        showResult();
        winSound();
    }
}

function showResult(){
    const index = Math.floor((cars.length - (angle%(2*Math.PI))/(2*Math.PI)*cars.length)) % cars.length;
    const car = cars[index];
    const track = tracks[Math.floor(Math.random()*tracks.length)];
    const meteo = weather[Math.floor(Math.random()*weather.length)];
    const time = times[Math.floor(Math.random()*times.length)];

    document.getElementById("result").innerHTML =
    "🚗 AUTO: " + car + "<br>" +
    "🏁 PISTA: " + track + "<br>" +
    "🌦 METEO: " + meteo + "<br>" +
    "🕒 ORARIO: " + time;
}

/* ---------------- SUONI ---------------- */

function tickSound(){
    const ctxAudio = new (window.AudioContext || window.webkitAudioContext)();
    const osc = ctxAudio.createOscillator();
    const gain = ctxAudio.createGain();
    osc.type="square";
    osc.frequency.value=700;
    gain.gain.value=0.02;
    osc.connect(gain);
    gain.connect(ctxAudio.destination);
    osc.start();
    osc.stop(ctxAudio.currentTime+0.02);
}

function winSound(){
    const ctxAudio = new (window.AudioContext || window.webkitAudioContext)();
    const osc = ctxAudio.createOscillator();
    const gain = ctxAudio.createGain();
    osc.type="sine";
    osc.frequency.value=300;
    gain.gain.value=0.1;
    osc.connect(gain);
    gain.connect(ctxAudio.destination);
    osc.start();
    osc.frequency.exponentialRampToValueAtTime(900, ctxAudio.currentTime+0.4);
    osc.stop(ctxAudio.currentTime+0.4);
}
</script>

</body>
</html>