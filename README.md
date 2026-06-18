<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">

<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>
PAEC | El Peso de las Palabras
</title>

<!-- =====================================================
PROYECTO PAEC

EL PESO DE LAS PALABRAS

Trabajo elaborado por:
LÓPEZ SÁNCHEZ ALDO

Versión:
Bloque 1

===================================================== -->

<link rel="preconnect"
href="https://fonts.googleapis.com">

<link rel="preconnect"
href="https://fonts.gstatic.com"
crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap"
rel="stylesheet">

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>

/* =====================================================
VARIABLES GENERALES
===================================================== */

:root{

--azul-principal:#1E3A8A;

--azul-secundario:#3B82F6;

--turquesa:#22D3EE;

--turquesa-claro:#A5F3FC;

--violeta:#8B5CF6;

--violeta-claro:#C4B5FD;

--blanco:#FFFFFF;

--gris:#F8FAFC;

--texto:#1F2937;

}
  
/* =====================================================
RESET
===================================================== */

*{

margin:0;

padding:0;

box-sizing:border-box;

}

html{

scroll-behavior:smooth;

}

body{

font-family:'Poppins',sans-serif;

background:

background:

linear-gradient(
180deg,
#f8faff,
#eef2ff,
#f5f3ff
);

color:var(--texto);

overflow-x:hidden;

}

/* =====================================================
SCROLL
===================================================== */

::-webkit-scrollbar{

width:10px;

}

::-webkit-scrollbar-track{

background:#dceeff;

}

::-webkit-scrollbar-thumb{

background:

linear-gradient(
180deg,
var(--azul-principal),
var(--turquesa)
);

border-radius:20px;

}

/* =====================================================
BARRA DE PROGRESO
===================================================== */

#progressBar{

position:fixed;

top:0;

left:0;

height:5px;

width:0;

background:

linear-gradient(
90deg,
var(--azul-principal),
var(--violeta),
var(--turquesa)
);

z-index:9999;

}

/* =====================================================
PARTICULAS
===================================================== */

.particles{

position:fixed;

width:100%;

height:100%;

top:0;

left:0;

overflow:hidden;

z-index:-1;

}

.particles span{

position:absolute;

display:block;

border-radius:50%;

background:
rgba(30,58,138,.92);

animation:
floatParticle linear infinite;

}

@keyframes floatParticle{

0%{

transform:
translateY(120vh);

}

100%{

transform:
translateY(-120vh);

}

}

/* =====================================================
NAVBAR
===================================================== */

nav{

position:fixed;

top:0;

width:100%;

padding:18px 7%;

display:flex;

justify-content:space-between;

align-items:center;

background:
rgba(13,71,161,.85);

backdrop-filter:blur(10px);

z-index:999;

}

.logo{

color:white;

font-size:1.4rem;

font-weight:800;

}

.logo span{

color:var(--turquesa);

}

.nav-links{

display:flex;

gap:25px;

}

.nav-links a{

text-decoration:none;

color:white;

font-weight:500;

transition:.3s;

}

.nav-links a:hover{

color:var(--turquesa);

}

/* =====================================================
SECCIONES GENERALES
===================================================== */

section{

padding:
110px 8%;

}

.section-title{

text-align:center;

font-size:3rem;

color:var(--azul-principal);

margin-bottom:20px;

}

.section-subtitle{

max-width:900px;

margin:auto;

text-align:center;

line-height:2;

margin-bottom:60px;

}

/* =====================================================
PORTADA
===================================================== */

.hero{

min-height:100vh;

display:flex;

align-items:center;

justify-content:center;

gap:50px;

padding:0 8%;

}

.hero-content{

flex:1;

}

.badge{

display:inline-block;

padding:10px 20px;

border-radius:50px;

background:
rgba(38,198,218,.15);

margin-bottom:25px;

font-weight:600;

color:var(--azul-principal);

}

.hero h1{

font-size:4.5rem;

line-height:1.1;

color:var(--azul-principal);

margin-bottom:25px;

}

.hero h1 span{

color:var(--turquesa);

}

.hero p{

font-size:1.2rem;

line-height:2;

margin-bottom:30px;

}

.hero-image{

flex:1;

}

.hero-image img{

width:100%;

max-width:600px;

border-radius:25px;

box-shadow:
0 20px 50px rgba(0,0,0,.15);

}

/* =====================================================
BOTONES
===================================================== */

.btn{

display:inline-block;

padding:15px 35px;

border-radius:50px;

text-decoration:none;

font-weight:600;

transition:.4s;

}

.btn-primary{

background:

linear-gradient(
135deg,
var(--azul-principal),
var(--azul-secundario)
);

color:white;

}

.btn-primary:hover{

transform:
translateY(-5px);

}

/* =====================================================
RESPONSIVE
===================================================== */

@media(max-width:900px){

.hero{

flex-direction:column;

padding-top:130px;

}

.hero h1{

font-size:3rem;

}

.nav-links{

display:none;

}

}

</style>

</head>

<body>

<div id="progressBar"></div>

<div class="particles"
id="particles"></div>

<nav>

<div class="logo">

PAEC <span>2026</span>

</div>

<div class="nav-links">

<a href="#inicio">Inicio</a>

<a href="#simples-palabras">
Tema
</a>

<a href="#datos">
Datos
</a>

<a href="#quiz">
Quiz
</a>

</div>

</nav>

<section
class="hero"
id="inicio">

<div class="hero-content">

<div class="badge">

Proyecto PAEC

</div>

<h1>

El Peso de las
<span>Palabras</span>

</h1>

<p>

Lo que decimos puede construir
confianza o dejar una marca difícil
de borrar.

</p>

<a href="#simples-palabras"
class="btn btn-primary">

Explorar Proyecto

</a>

</div>

<div class="hero-image">

<img
src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=1200&q=80"
alt="Convivencia escolar">

</div>

</section>

<style>

/* =====================================================
CONTENEDORES GENERALES
===================================================== */

.section-container{

max-width:1200px;

margin:auto;

}

.section-divider{

width:120px;

height:5px;

margin:
20px auto 50px;

border-radius:50px;

background:

linear-gradient(
90deg,
var(--azul-principal),
var(--turquesa)
);

}

/* =====================================================
TARJETAS
===================================================== */

.cards{

display:grid;

grid-template-columns:
repeat(auto-fit,minmax(260px,1fr));

gap:30px;

margin-top:50px;

}

.card{

background:white;

padding:35px;

border-radius:25px;

box-shadow:
0 15px 35px rgba(0,0,0,.08);

transition:.4s;

cursor:pointer;

}

.card:hover{

transform:
translateY(-10px);

}

.card i{

font-size:2.5rem;

color:var(--turquesa);

margin-bottom:20px;

}

.card h3{

color:var(--azul-principal);

margin-bottom:15px;

}

.card p{

line-height:1.8;

}

/* =====================================================
IMAGEN + TEXTO
===================================================== */

.image-section{

display:grid;

grid-template-columns:
1fr 1fr;

gap:50px;

align-items:center;

margin-top:70px;

}

.image-box img{

width:100%;

border-radius:25px;

box-shadow:
0 20px 45px rgba(0,0,0,.12);

transition:.5s;

}

.image-box img:hover{

transform:
scale(1.03);

}

.text-box h3{

font-size:2rem;

color:var(--azul-principal);

margin-bottom:20px;

}

.text-box p{

line-height:2;

}

/* =====================================================
TABLAS
===================================================== */

.table-container{

overflow-x:auto;

margin-top:50px;

}

table{

width:100%;

border-collapse:collapse;

background:white;

border-radius:20px;

overflow:hidden;

box-shadow:
0 15px 35px rgba(0,0,0,.08);

}

thead{

background:

linear-gradient(
135deg,
var(--azul-principal),
var(--azul-secundario)
);

color:white;

}

th{

padding:20px;

}

td{

padding:20px;

border-bottom:
1px solid #e8eef7;

}

tbody tr:hover{

background:#f5fbff;

}

/* =====================================================
CAJA DE REFLEXIÓN
===================================================== */

.reflection-box{

margin-top:60px;

padding:40px;

background:white;

border-left:
6px solid var(--turquesa);

border-radius:20px;

box-shadow:
0 15px 35px rgba(0,0,0,.08);

}

.reflection-box h3{

color:var(--azul-principal);

margin-bottom:20px;

}

.reflection-box p{

line-height:2;

}

/* =====================================================
ANIMACIONES SCROLL
===================================================== */

.reveal{

opacity:0;

transform:
translateY(60px);

transition:
all 1s ease;

}

.reveal.active{

opacity:1;

transform:
translateY(0);

}

/* =====================================================
BOTÓN ARRIBA
===================================================== */

#topBtn{

position:fixed;

bottom:25px;

right:25px;

width:55px;

height:55px;

border:none;

border-radius:50%;

cursor:pointer;

background:

linear-gradient(
135deg,
var(--azul-principal),
var(--turquesa)
);

color:white;

font-size:1.2rem;

display:none;

z-index:999;

box-shadow:
0 10px 25px rgba(0,0,0,.2);

}

/* =====================================================
RESPONSIVE EXTRA
===================================================== */

@media(max-width:900px){

.image-section{

grid-template-columns:1fr;

}

.section-title{

font-size:2.3rem;

}

.text-box h3{

font-size:1.6rem;

}

}

</style>
<!-- =====================================================
MÁS QUE SIMPLES PALABRAS
===================================================== -->

<section id="simples-palabras" class="reveal">

<h2 class="section-title">
Más que simples palabras
</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

Cuando escuchamos la palabra violencia,
es común pensar en peleas o agresiones físicas.
Sin embargo, existe una forma de violencia que
muchas veces pasa desapercibida: la violencia verbal.

Se presenta mediante insultos, burlas,
apodos ofensivos, amenazas o comentarios que buscan
hacer sentir mal a otra persona.

Aunque no deja heridas visibles,
sus consecuencias pueden durar mucho tiempo.

</p>

<div class="cards">

<div class="card">

<i class="fas fa-comment-slash"></i>

<h3>Insultos</h3>

<p>
Palabras utilizadas para ofender o humillar.
</p>

</div>

<div class="card">

<i class="fas fa-face-angry"></i>

<h3>Burlas</h3>

<p>
Comentarios que ridiculizan características,
errores o diferencias.
</p>

</div>

<div class="card">

<i class="fas fa-tags"></i>

<h3>Apodos ofensivos</h3>

<p>
Etiquetas negativas que pueden afectar la autoestima.
</p>

</div>

<div class="card">

<i class="fas fa-triangle-exclamation"></i>

<h3>Amenazas</h3>

<p>
Expresiones destinadas a provocar miedo
o intimidación.
</p>

</div>

</div>

<div class="image-section">

<div class="image-box">

<img
src="https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?auto=format&fit=crop&w=1200&q=80"
alt="Convivencia escolar">

</div>

<div class="text-box">

<h3>
Las palabras tienen más impacto del que imaginamos
</h3>

<p>

Una conversación puede cambiar el día de una persona.

Las palabras pueden motivar,
generar confianza y fortalecer relaciones,
pero también pueden causar inseguridad,
vergüenza o aislamiento cuando se utilizan para herir.

Por eso la manera en que nos comunicamos
es una parte fundamental de la convivencia.

</p>

</div>

</div>

</section>
<!-- =====================================================
CUANDO UNA PALABRA PESA DEMASIADO
===================================================== -->

<section id="importa" class="reveal">

<h2 class="section-title">
Cuando una palabra pesa demasiado
</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

Las palabras desaparecen rápidamente,
pero algunas permanecen en la memoria durante años.

La violencia verbal puede afectar la forma
en que una persona se siente,
participa en clase o convive con los demás.

</p>

<div class="cards">

<div class="card">

<i class="fas fa-heart-crack"></i>

<h3>Autoestima</h3>

<p>

Los comentarios negativos repetidos pueden
hacer que una persona dude de sí misma.

</p>

</div>

<div class="card">

<i class="fas fa-brain"></i>

<h3>Estrés</h3>

<p>

La preocupación constante por recibir burlas
o insultos puede generar tensión emocional.

</p>

</div>

<div class="card">

<i class="fas fa-user-group"></i>

<h3>Aislamiento</h3>

<p>

Algunas personas prefieren guardar silencio
para evitar convertirse en el centro de las agresiones.

</p>

</div>

<div class="card">

<i class="fas fa-book-open"></i>

<h3>Rendimiento escolar</h3>

<p>

La concentración y la participación pueden verse afectadas
cuando el ambiente no es respetuoso.

</p>

</div>

</div>

<div class="image-section">

<div class="text-box">

<h3>
No siempre comienza con un conflicto
</h3>

<p>

Expresiones como:

<br><br>

"Solo era una broma"

<br><br>

"Así nos llevamos"

<br><br>

"No fue para tanto"

<br><br>

pueden parecer inofensivas.

Sin embargo,
si alguien se siente lastimado,
es importante reflexionar sobre el impacto
que nuestras palabras pueden tener.

</p>

</div>

<div class="image-box">

<img
src="https://images.unsplash.com/photo-1529390079861-591de354faf5?auto=format&fit=crop&w=1200&q=80"
alt="Reflexión escolar">

</div>

</div>

</section>
<!-- =====================================================
CUANDO LOS DATOS HABLAN
===================================================== -->

<section id="datos" class="reveal">

<h2 class="section-title">

Cuando los datos hablan

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

A veces una palabra ofensiva parece algo pequeño.

Sin embargo, cuando observamos los datos,
podemos entender que la violencia verbal forma parte
de una situación que afecta a miles de estudiantes.

Los números no cuentan toda la historia,
pero ayudan a comprender la dimensión del problema.

</p>

<div class="cards">

<div class="card">

<i class="fas fa-chart-pie"></i>

<h3>44%</h3>

<p>

Entre quienes reportan violencia escolar,
una gran parte menciona agresiones verbales
como insultos, burlas o apodos ofensivos.

</p>

</div>

<div class="card">

<i class="fas fa-school"></i>

<h3>3,406</h3>

<p>

Reportes de violencia escolar registrados
en ciclos escolares recientes dentro del
Estado de México.

</p>

</div>

<div class="card">

<i class="fas fa-file-circle-exclamation"></i>

<h3>9.8%</h3>

<p>

Porcentaje de inconformidades relacionadas
con situaciones de acoso escolar en reportes
educativos recientes.

</p>

</div>

</div>

</section>
<!-- =====================================================
TABLA INFORMATIVA
===================================================== -->

<section class="reveal">

<h2 class="section-title">

Resumen de información

</h2>

<div class="section-divider"></div>

<div class="table-container">

<table>

<thead>

<tr>

<th>Indicador</th>

<th>Dato</th>

<th>¿Qué significa?</th>

</tr>

</thead>

<tbody>

<tr>

<td>Violencia verbal</td>

<td>44%</td>

<td>
Representa una de las formas más frecuentes
de agresión escolar reportada.
</td>

</tr>

<tr>

<td>Estado de México</td>

<td>3,406 reportes</td>

<td>
Muestra que la violencia escolar sigue siendo
un problema presente.
</td>

</tr>

<tr>

<td>Acoso escolar</td>

<td>9.8%</td>

<td>
Refleja la importancia de fortalecer la
convivencia y el respeto.
</td>

</tr>

</tbody>

</table>

</div>

<div class="reflection-box">

<h3>

Detrás de cada número hay una historia

</h3>

<p>

Las estadísticas permiten observar tendencias,
pero cada dato representa experiencias reales.

Por ello, la cultura de paz no consiste únicamente
en evitar conflictos, sino en construir espacios
donde todas las personas puedan sentirse escuchadas,
respetadas y valoradas.

</p>

</div>

</section>
<!-- =====================================================
MÁS CERCA DE LO QUE PARECE
===================================================== -->

<section id="situaciones" class="reveal">

<h2 class="section-title">

Más cerca de lo que parece

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

La violencia verbal no siempre aparece de forma evidente.

En muchas ocasiones se esconde detrás de frases
que parecen normales o que se repiten con frecuencia.

Reflexionar sobre estas situaciones ayuda a identificar
conductas que pueden afectar a otras personas.

</p>

<div class="cards">

<div class="card">

<h3>
"Solo era una broma"
</h3>

<p>

Las bromas forman parte de la convivencia,
pero dejan de ser divertidas cuando una persona
se siente humillada o incómoda.

La intención puede ser diferente al resultado.

</p>

</div>

<div class="card">

<h3>
"Así nos llevamos"
</h3>

<p>

Algunas formas de comunicación se vuelven costumbre.

Sin embargo, una conducta repetida no siempre significa
que sea adecuada o respetuosa.

</p>

</div>

<div class="card">

<h3>
"No fue para tanto"
</h3>

<p>

Minimizar lo que siente otra persona puede impedir
que se expresen emociones o preocupaciones importantes.

Escuchar también es una forma de respeto.

</p>

</div>

<div class="card">

<h3>
"Todos se ríen"
</h3>

<p>

Que muchas personas participen en una conducta
no significa que sea correcta.

El respeto no depende de la cantidad de personas
que hagan algo.

</p>

</div>

</div>

</section>
<!-- =====================================================
CONSTRUYENDO UNA MEJOR CONVIVENCIA
===================================================== -->

<section id="paz" class="reveal">

<h2 class="section-title">

Construyendo una mejor convivencia

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

La cultura de paz no significa vivir sin diferencias.

Significa aprender a resolverlas mediante el diálogo,
el respeto y la empatía.

Cada acción cotidiana puede contribuir a crear
un ambiente más positivo.

</p>

<div class="cards">

<div class="card">

<i class="fas fa-comments"></i>

<h3>
Escuchar
</h3>

<p>

Prestar atención a las ideas y sentimientos
de otras personas favorece la comprensión mutua.

</p>

</div>

<div class="card">

<i class="fas fa-handshake"></i>

<h3>
Respetar
</h3>

<p>

Reconocer las diferencias permite convivir
de manera más saludable.

</p>

</div>

<div class="card">

<i class="fas fa-lightbulb"></i>

<h3>
Dialogar
</h3>

<p>

Hablar con calma ayuda a resolver conflictos
sin recurrir a agresiones.

</p>

</div>

<div class="card">

<i class="fas fa-users"></i>

<h3>
Participar
</h3>

<p>

Todos pueden contribuir a mejorar el ambiente
en el que conviven diariamente.

</p>

</div>

</div>

</section>
<!-- =====================================================
PIENSA ANTES DE DECIRLO
===================================================== -->

<section id="reflexion" class="reveal">

<h2 class="section-title">

Piensa antes de decirlo

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

A veces una pequeña modificación en nuestras palabras
puede cambiar completamente el mensaje.

</p>

<div class="table-container">

<table>

<thead>

<tr>

<th>En lugar de...</th>

<th>Podríamos decir...</th>

</tr>

</thead>

<tbody>

<tr>

<td>
"Siempre haces todo mal"
</td>

<td>
"Creo que podemos mejorar esta parte"
</td>

</tr>

<tr>

<td>
"Qué tonto eres"
</td>

<td>
"Tal vez hubo una confusión"
</td>

</tr>

<tr>

<td>
"Nadie te quiere aquí"
</td>

<td>
"Podemos buscar una mejor forma de convivir"
</td>

</tr>

<tr>

<td>
"Das pena"
</td>

<td>
"Todos cometemos errores y podemos aprender"
</td>

</tr>

</tbody>

</table>

</div>

</section>
<!-- =====================================================
QUIZ PAEC
===================================================== -->

<section id="quiz" class="reveal">

<h2 class="section-title">

¿Qué tanto identificas la violencia verbal?

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

Responde las siguientes preguntas y descubre
qué tanto identificas situaciones relacionadas
con la violencia verbal.

</p>

<div class="card" style="max-width:900px;margin:auto;">

<form id="quizForm">

<h3>
1. ¿Cuál de las siguientes acciones puede considerarse violencia verbal?
</h3>

<label>
<input type="radio" name="p1" value="1">
 Insultar o ridiculizar a una persona.
</label>

<br><br>

<label>
<input type="radio" name="p1" value="0">
 Saludar con respeto.
</label>

<hr><br>

<h3>
2. ¿Qué puede provocar la violencia verbal?
</h3>

<label>
<input type="radio" name="p2" value="1">
 Baja autoestima.
</label>

<br><br>

<label>
<input type="radio" name="p2" value="0">
 Mejor concentración.
</label>

<hr><br>

<h3>
3. ¿Qué frase puede minimizar los sentimientos de alguien?
</h3>

<label>
<input type="radio" name="p3" value="1">
 "No fue para tanto".
</label>

<br><br>

<label>
<input type="radio" name="p3" value="0">
 "¿Cómo te sientes?"
</label>

<hr><br>

<h3>
4. ¿Qué ayuda a construir una cultura de paz?
</h3>

<label>
<input type="radio" name="p4" value="1">
 El diálogo respetuoso.
</label>

<br><br>

<label>
<input type="radio" name="p4" value="0">
 Las burlas constantes.
</label>

<hr><br>

<h3>
5. ¿Por qué es importante cuidar nuestras palabras?
</h3>

<label>
<input type="radio" name="p5" value="1">
 Porque pueden afectar a otras personas.
</label>

<br><br>

<label>
<input type="radio" name="p5" value="0">
 Porque no tienen consecuencias.
</label>

<br><br><br>

<button
type="button"
onclick="calificarQuiz()"
class="btn btn-primary">

Ver resultado

</button>

</form>

<div
id="resultadoQuiz"
style="
margin-top:30px;
font-size:1.2rem;
font-weight:600;">
</div>

</div>

</section>
<script>

function calificarQuiz(){

let total = 0;

for(let i=1;i<=5;i++){

let respuesta =
document.querySelector(
'input[name="p'+i+'"]:checked'
);

if(respuesta){

total += parseInt(
respuesta.value
);

}

}

let mensaje = "";

if(total <= 2){

mensaje =

"Vale la pena revisar nuevamente algunos conceptos sobre violencia verbal.";

}

else if(total <= 4){

mensaje =

"Buen trabajo. Ya identificas varias situaciones relacionadas con la violencia verbal.";

}

else{

mensaje =

"¡5 de 5! Entender el problema es el primer paso para cambiarlo.";

}

document.getElementById(
"resultadoQuiz"
).innerHTML =

"Resultado: " +
total +
"/5<br><br>" +
mensaje;

}

</script>
<!-- =====================================================
COMPROMISO PAEC
===================================================== -->

<section id="compromiso" class="reveal">

<h2 class="section-title">

Un compromiso que empieza hoy

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

Los cambios importantes suelen comenzar con
acciones pequeñas.

Cada palabra puede convertirse en una oportunidad
para construir confianza, respeto y una mejor convivencia.

</p>

<div
style="
text-align:center;
max-width:800px;
margin:auto;">

<button
onclick="mostrarCompromiso()"
class="btn btn-primary">

Me comprometo a usar mis palabras con respeto

</button>

<div
id="mensajeCompromiso"
style="
margin-top:35px;
font-size:1.3rem;
font-weight:600;">
</div>

</div>

</section>

<script>

function mostrarCompromiso(){

document.getElementById(
"mensajeCompromiso"
).innerHTML =

"Gracias por sumarte. Cada conversación es una oportunidad para construir un mejor ambiente.";

}

</script>
<!-- =====================================================
CONCLUSIÓN
===================================================== -->

<section id="conclusion" class="reveal">

<h2 class="section-title">

El valor de cada palabra

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

No siempre recordamos todas las conversaciones
que hemos tenido a lo largo de nuestra vida.

Sin embargo, muchas veces sí recordamos cómo
nos hicieron sentir esas conversaciones.

Las palabras tienen la capacidad de acercar,
motivar, apoyar y fortalecer relaciones,
pero también pueden provocar daño cuando
se utilizan para ofender o humillar.

Promover una cultura de paz no significa
que nunca existan diferencias.

Significa aprender a expresarlas con respeto,
escuchar a los demás y reconocer que nuestras
acciones tienen un impacto en quienes nos rodean.

Cada palabra cuenta.

Y cada conversación representa una oportunidad
para construir un entorno mejor.

</p>

</section>

<!-- =====================================================
CRÉDITOS
===================================================== -->

<section id="creditos" class="reveal">

<h2 class="section-title">

Créditos

</h2>

<div class="section-divider"></div>

<div class="card"
style="
max-width:900px;
margin:auto;
text-align:center;">

<h3>

Trabajo elaborado por

</h3>

<br>

<h2 style="color:#0D47A1;">

LÓPEZ SÁNCHEZ ALDO

</h2>

<br>

<p>

Proyecto desarrollado para PAEC
(Cultura de Paz)

</p>

<br>

<p>

Tema:
Violencia Verbal y Convivencia Escolar

</p>

</div>

</section>

<!-- =====================================================
REDES DEL PROYECTO
===================================================== -->

<section id="redes" class="reveal">

<h2 class="section-title">

Redes del Proyecto

</h2>

<div class="section-divider"></div>

<div class="cards">

<div class="card">

<i class="fab fa-instagram"></i>

<h3>

@PesoDeLasPalabrasPAEC

</h3>

<p>

Espacio dedicado a compartir mensajes,
reflexiones y acciones relacionadas con la convivencia.

</p>

</div>

<div class="card">

<i class="fab fa-facebook"></i>

<h3>

PAEC El Peso de las Palabras

</h3>

<p>

Publicaciones informativas y contenido
relacionado con la cultura de paz.

</p>

</div>

<div class="card">

<i class="fab fa-youtube"></i>

<h3>

El Peso de las Palabras TV

</h3>

<p>

Videos educativos sobre comunicación,
respeto y convivencia.

</p>

</div>

</div>

</section>

<!-- =====================================================
REFERENCIAS
===================================================== -->

<section id="referencias" class="reveal">

<h2 class="section-title">

Referencias

</h2>

<div class="section-divider"></div>

<div class="card"
style="max-width:1000px;margin:auto;">

<p>

UNICEF México.
Información sobre violencia escolar y agresiones verbales.

</p>

<br>

<p>

Instituto Nacional de Estadística y Geografía (INEGI).

</p>

<br>

<p>

Comisión de Derechos Humanos del Estado de México (CODHEM).

</p>

<br>

<p>

Secretaría de Educación Pública (SEP).

</p>

<br>

<p>

Información periodística y reportes públicos
relacionados con convivencia escolar
en el Estado de México.

</p>

</div>

</section>

<!-- =====================================================
PIE DE PÁGINA
===================================================== -->

<footer
style="
background:#0D47A1;
color:white;
text-align:center;
padding:40px;
margin-top:50px;">

<h3>

PAEC: El Peso de las Palabras

</h3>

<br>

<p>

Lo que decimos puede construir confianza
o dejar una marca difícil de borrar.

</p>

<br>

<p>

© 2026

</p>

</footer>

<!-- =====================================================
BOTÓN VOLVER ARRIBA
===================================================== -->

<button id="topBtn">

<i class="fas fa-arrow-up"></i>

</button>

<script>

/* ==========================================
PARTÍCULAS
========================================== */

const particles =
document.getElementById('particles');

if(particles){

for(let i=0;i<40;i++){

const span =
document.createElement('span');

const size =
Math.random()*18+5;

span.style.width =
size+'px';

span.style.height =
size+'px';

span.style.left =
Math.random()*100+'%';

span.style.animationDuration =
Math.random()*20+10+'s';

particles.appendChild(span);

}

}

/* ==========================================
BARRA DE PROGRESO
========================================== */

window.addEventListener(
'scroll',
()=>{

const winScroll =
document.body.scrollTop ||
document.documentElement.scrollTop;

const height =
document.documentElement.scrollHeight -
document.documentElement.clientHeight;

const scrolled =
(winScroll/height)*100;

const progress =
document.getElementById(
'progressBar'
);

if(progress){

progress.style.width =
scrolled + "%";

}

}
);

/* ==========================================
REVEAL
========================================== */

const reveals =
document.querySelectorAll('.reveal');

function revealSections(){

reveals.forEach(sec=>{

const top =
sec.getBoundingClientRect().top;

const visible =
window.innerHeight - 100;

if(top < visible){

sec.classList.add('active');

}

});

}

window.addEventListener(
"scroll",
revealSections
);

revealSections();

/* ==========================================
BOTÓN ARRIBA
========================================== */

const topBtn =
document.getElementById("topBtn");

window.addEventListener(
"scroll",
()=>{

if(window.scrollY > 500){

topBtn.style.display =
"block";

}else{

topBtn.style.display =
"none";

}

}
);

topBtn.addEventListener(
"click",
()=>{

window.scrollTo({

top:0,

behavior:"smooth"

});

}
);

</script>
<!-- =====================================================
VIDEO INFORMATIVO
===================================================== -->

<section id="video" class="reveal">

<h2 class="section-title">

Aprender también es escuchar

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

A continuación se muestra un video relacionado
con la convivencia escolar y el respeto.

</p>

<div
style="
max-width:1000px;
margin:auto;
border-radius:25px;
overflow:hidden;
box-shadow:0 15px 35px rgba(0,0,0,.15);
">

<iframe
width="100%"
height="550"
src="https://www.youtube.com/embed/6T7Y7K7L4cA"
title="Cultura de Paz"
frameborder="0"
allowfullscreen>
</iframe>

</div>

</section>
<!-- =====================================================
GALERÍA VISUAL
===================================================== -->

<section id="galeria" class="reveal">

<h2 class="section-title">

Imágenes para reflexionar

</h2>

<div class="section-divider"></div>

<p class="section-subtitle">

Las imágenes también transmiten mensajes.
Cada una representa aspectos relacionados
con la convivencia, el respeto y la comunicación.

</p>

<div
style="
display:grid;
grid-template-columns:
repeat(auto-fit,minmax(300px,1fr));
gap:25px;
max-width:1200px;
margin:auto;
">

<img
src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=1200&q=80"
style="width:100%;border-radius:20px;">

<img
src="https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?auto=format&fit=crop&w=1200&q=80"
style="width:100%;border-radius:20px;">

<img
src="https://images.unsplash.com/photo-1529390079861-591de354faf5?auto=format&fit=crop&w=1200&q=80"
style="width:100%;border-radius:20px;">

<img
src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=1200&q=80"
style="width:100%;border-radius:20px;">

</div>

</section>
<!-- =====================================================
FRASES DE REFLEXIÓN
===================================================== -->

<section id="frases" class="reveal">

<h2 class="section-title">

Palabras que invitan a pensar

</h2>

<div class="section-divider"></div>

<div class="cards">

<div class="card">

<h3>

"Las palabras tienen poder."

</h3>

<p>

Pueden construir confianza o dejar una marca
difícil de borrar.

</p>

</div>

<div class="card">

<h3>

"Escuchar también es respeto."

</h3>

<p>

Comprender a otras personas ayuda a prevenir conflictos.

</p>

</div>

<div class="card">

<h3>

"El diálogo abre caminos."

</h3>

<p>

Hablar con respeto permite encontrar soluciones.

</p>

</div>

<div class="card">

<h3>

"Cada conversación cuenta."

</h3>

<p>

Las pequeñas acciones pueden transformar el ambiente.

</p>

</div>

</div>

</section>
</body>
</HTML>
