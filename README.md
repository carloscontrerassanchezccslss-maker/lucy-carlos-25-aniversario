<!DOCTYPE html>
<html lang="es">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Bodas de Plata | Lucy & Carlos</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;500;700&family=Great+Vibes&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:"Cormorant Garamond", serif;
background:#faf8f5;
color:#333;
overflow-x:hidden;
}

.hero{
height:100vh;
background:
linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.55)),
url("caballos.jpg");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
}

.hero h1{
font-family:"Great Vibes", cursive;
font-size:6rem;
}

.hero h2{
font-size:2rem;
letter-spacing:4px;
}

.hero p{
font-size:1.4rem;
margin-top:15px;
}

.btn{
display:inline-block;
margin-top:25px;
padding:15px 35px;
background:gold;
color:black;
text-decoration:none;
border-radius:40px;
font-weight:bold;
transition:.3s;
}

.btn:hover{
transform:scale(1.05);
}

.section{
padding:80px 20px;
text-align:center;
}

.title{
font-size:3rem;
color:#b08d57;
margin-bottom:30px;
}

.quote{
max-width:700px;
margin:auto;
font-size:1.5rem;
font-style:italic;
}

.countdown{
display:flex;
justify-content:center;
gap:20px;
flex-wrap:wrap;
margin-top:40px;
}

.time{
background:white;
padding:25px;
min-width:120px;
border-radius:15px;
box-shadow:0 8px 20px rgba(0,0,0,.1);
}

.time span{
display:block;
font-size:3rem;
color:#b08d57;
font-weight:bold;
}

.slider{
max-width:900px;
margin:auto;
overflow:hidden;
border-radius:20px;
box-shadow:0 10px 30px rgba(0,0,0,.15);
}

.slider img{
width:100%;
display:none;
}

.slider img.active{
display:block;
animation:fade 1s;
}

@keyframes fade{
from{opacity:.3;}
to{opacity:1;}
}

.card{
background:white;
margin:25px auto;
max-width:700px;
padding:30px;
border-radius:18px;
box-shadow:0 10px 20px rgba(0,0,0,.1);
}

.card h3{
font-size:2rem;
color:#b08d57;
}

.buttons{
display:flex;
justify-content:center;
gap:20px;
flex-wrap:wrap;
margin-top:25px;
}

.map{
background:#b08d57;
color:white;
padding:14px 28px;
border-radius:40px;
text-decoration:none;
}

.whatsapp{
background:#25D366;
color:white;
padding:14px 28px;
border-radius:40px;
text-decoration:none;
}

.footer{
background:#222;
color:white;
padding:50px;
text-align:center;
}

.music{
position:fixed;
top:20px;
right:20px;
z-index:1000;
}

@media(max-width:768px){

.hero h1{
font-size:4rem;
}

.hero h2{
font-size:1.5rem;
}

}

</style>

</head>

<body>

<!-- Música -->
<div class="music">
<button onclick="document.getElementById('audio').play()">
🎵 Música
</button>
</div>

<audio id="audio" loop>
 julion.mp3
</audio>

<section class="hero">

<div>

<h1>Lucy & Carlos</h1>

<h2>BODAS DE PLATA</h2>

<p>14 de Noviembre de 2026</p>

<p>25 años compartiendo nuestra historia de amor</p>

<a href="#inicio" class="btn">
Ver Invitación
</a>

</div>

</section>

<section id="inicio" class="section">

<h2 class="title">Nuestra Historia</h2>

<p class="quote">
"El amor no consiste en mirarse el uno al otro,
sino en mirar juntos en la misma dirección."
</p>

</section>

<section class="section">

<h2 class="title">Cuenta Regresiva</h2>

<div class="countdown">

<div class="time">
<span id="dias">0</span>
Días
</div>

<div class="time">
<span id="horas">0</span>
Horas
</div>

<div class="time">
<span id="minutos">0</span>
Minutos
</div>

<div class="time">
<span id="segundos">0</span>
Segundos
</div>

</div>

</section>

<section class="section">

<h2 class="title">Galería</h2>

<div class="slider">
<img src="1.jpeg" class="active">
<img src="2.jpeg">
<img src="3.jpeg">
</div>

</section>

<section class="section">

<h2 class="title">Programa</h2>

<div class="card">

<h3>⛪ Misa de Acción de Gracias</h3>

<br>

<p><strong>Iglesia del Rayito</strong></p>

<p>12:00 PM</p>

<div class="buttons">

<a class="map"
href="https://maps.app.goo.gl/n5jKFNLKMu9pQBGPA"
target="_blank">
Ver Ubicación
</a>
</div>

</div>

<div class="card">

<h3>🎉 Recepción</h3>

<br>

<p><strong>Salón Las Palmeras</strong></p>

<p>3:00 PM</p>

<p>Boulevard de los Gobernadores esq. Av. Pasteur, Colonia Valle del Cimatario</p>

<div class="buttons">

<a class="map"
href="https://maps.app.goo.gl/EuPJprbW1XMLS3h88"
target="_blank">
Ver Ubicación
</a>

</div>

</div>

</section>

<section class="section">

<h2 class="title">Confirmar Asistencia</h2>

<a class="whatsapp"
href="https://wa.me/524423516065?text=Confirmo%20mi%20asistencia%20a%20las%20Bodas%20de%20Plata%20de%20Lucy%20y%20Carlos"
target="_blank">
Confirmar por WhatsApp
</a>

</section>

<footer class="footer">

<h2>Lucy & Carlos</h2>

<p>14 de Noviembre de 2026</p>

<p>Gracias por acompañarnos en este momento tan especial.</p>

</footer>

<script>

// Cuenta regresiva

var fecha =
new Date("Nov 14, 2026 12:00:00").getTime();

setInterval(function(){

var ahora = new Date().getTime();
var distancia = fecha - ahora;

document.getElementById('dias').innerHTML =
Math.floor(distancia/(1000*60*60*24));

document.getElementById('horas').innerHTML =
Math.floor((distancia%(1000*60*60*24))/(1000*60*60));

document.getElementById('minutos').innerHTML =
Math.floor((distancia%(1000*60*60))/(1000*60));

document.getElementById('segundos').innerHTML =
Math.floor((distancia%(1000*60))/1000);

},1000);


// Slider automático

let slides =
document.querySelectorAll('.slider img');

let current = 0;

setInterval(()=>{

slides[current].classList.remove('active');

current++;

if(current>=slides.length){
current=0;
}

slides[current].classList.add('active');

},4000);

</script>

</body>
</html>
