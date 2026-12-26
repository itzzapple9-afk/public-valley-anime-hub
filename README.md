
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Public Valley Anime Hub</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
background:#090711;
color:white;
font-family:Arial,sans-serif;
}
header{
padding:20px;
background:#160d25;
border-bottom:1px solid #7134a5;
display:flex;
justify-content:space-between;
align-items:center;
flex-wrap:wrap;
gap:12px;
}
.logo{font-size:22px;font-weight:bold;color:#c084fc}
nav a{color:white;text-decoration:none;margin:8px;font-size:14px}
.hero{
text-align:center;
padding:65px 15px;
background:linear-gradient(135deg,#34105b,#090711);
}
.hero h1{font-size:34px;color:#d8b4fe}
.hero p{color:#d0c0df}
.btn{
display:inline-block;
background:#9333ea;
color:white;
padding:13px 22px;
border-radius:9px;
text-decoration:none;
font-weight:bold;
margin-top:12px;
}
section{padding:30px 6%}
h2{color:#d8b4fe}
.search{
width:100%;
padding:15px;
background:#171222;
border:1px solid #7134a5;
border-radius:10px;
color:white;
font-size:16px;
margin:12px 0 25px;
}
.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(145px,1fr));
gap:17px;
}
.card{
background:#171222;
border:1px solid #38204e;
border-radius:13px;
overflow:hidden;
}
.cover{
height:145px;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:12px;
background:linear-gradient(145deg,#6826a0,#171126);
font-size:22px;
font-weight:bold;
}
.card h3{font-size:16px;margin:13px}
.card p{font-size:13px;color:#b9a9c8;margin:0 13px 15px}
.join{
text-align:center;
background:#170e25;
padding:40px 15px;
}
footer{
text-align:center;
padding:25px;
color:#9988aa;
}
</style>
</head>
<body>

<header>
<div class="logo">✦ PUBLIC VALLEY</div>
<nav>
<a href="#home">Home</a>
<a href="#anime">Anime</a>
<a href="#discord">Discord</a>
</nav>
</header>

<div class="hero" id="home">
<h1>WELCOME TO PUBLIC VALLEY</h1>
<p>Your Anime World. Your Community.</p>
<a class="btn" href="#anime">Explore Anime</a>
</div>

<section id="anime">
<h2>✦ Anime Collection</h2>

<input class="search" id="search"
placeholder="🔍 Search your favourite anime...">

<div class="grid" id="animeGrid">

<div class="card">
<div class="cover">NARUTO</div>
<h3>Naruto</h3>
<p>Action • Adventure</p>
</div>

<div class="card">
<div class="cover">ONE PIECE</div>
<h3>One Piece</h3>
<p>Adventure • Fantasy</p>
</div>

<div class="card">
<div class="cover">DEMON SLAYER</div>
<h3>Demon Slayer</h3>
<p>Action • Fantasy</p>
</div>

<div class="card">
<div class="cover">JUJUTSU KAISEN</div>
<h3>Jujutsu Kaisen</h3>
<p>Action • Supernatural</p>
</div>

<div class="card">
<div class="cover">ATTACK ON TITAN</div>
<h3>Attack on Titan</h3>
<p>Action • Drama</p>
</div>

<div class="card">
<div class="cover">SOLO LEVELING</div>
<h3>Solo Leveling</h3>
<p>Action • Fantasy</p>
</div>

</div>
</section>

<div class="join" id="discord">
<h2>Join Our Discord Community 💜</h2>
<p>Meet anime fans and become part of Public Valley!</p>
<a class="btn"
href="https://discord.gg/Bt7SBXnYz"
target="_blank">JOIN DISCORD</a>
</div>

<footer>
© 2026 Public Valley Anime Hub
<br>Made with 💜
</footer>

<script>
document.getElementById("search").addEventListener("input",function(){
const query=this.value.toLowerCase();

document.querySelectorAll(".card").forEach(card=>{
card.style.display=
card.innerText.toLowerCase().includes(query)
?"block":"none";
});
});
</script>

</body>
</html>
