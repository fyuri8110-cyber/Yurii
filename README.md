<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Feliz Aniversário 💙</title>

<style>
*{box-sizing:border-box}

body{
  margin:0;
  font-family:-apple-system, BlinkMacSystemFont, Arial, sans-serif;
  background: radial-gradient(circle at top, #1b1f3b 0%, #0b0e1a 60%, #05060c 100%);
  color:#fff;
  overflow-x:hidden;
}

header{
  min-height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:20px;
}

h1{
  font-size:42px;
  text-shadow:0 0 30px #9fb6ff, 0 0 60px #ff7ab3;
  animation:pulse 2s infinite alternate;
}

@keyframes pulse{
  from{transform:scale(1)}
  to{transform:scale(1.08)}
}

.card{
  margin:25px;
  padding:30px;
  border-radius:25px;
  background:rgba(255,255,255,0.08);
  backdrop-filter: blur(12px);
  box-shadow:0 0 35px rgba(255,120,180,0.6);
  font-size:20px;
  line-height:1.8;
}

.gallery img{
  width:100%;
  border-radius:25px;
  margin-top:20px;
  box-shadow:0 0 35px rgba(255,120,180,0.8);
}

footer{
  text-align:center;
  padding:50px 10px 100px;
  font-size:20px;
}

.fall-item{
  position:fixed;
  top:-10%;
  pointer-events:none;
  animation: fall linear forwards;
  white-space:nowrap;
}

@keyframes fall{
  to{
    transform:translateY(120vh) rotate(360deg);
    opacity:0;
  }
}

.button{
  display:inline-block;
  margin-top:20px;
  padding:18px 30px;
  border-radius:999px;
  background:linear-gradient(135deg,#ff7ab3,#8cb1ff);
  color:#000;
  font-weight:bold;
  text-decoration:none;
  box-shadow:0 0 30px #ff7ab3;
  font-size:18px;
}
</style>
</head>

<body>

<header>
  <div>
    <h1>FELIZ ANIVERSÁRIO MEU AMOR 💙</h1>
    <p>Desce a tela bem devagarzinho...</p>
    <a class="button" href="#carta">Clica aqui se tu me ama 😏</a>
  </div>
</header>

<div id="carta" class="card">
Feliz aniversário, meu amor! 🎉 Que hoje seja um dia de muita felicidade pra ti, meu bem, queria expressar, através desse texto, o quanto tu é importante pra mim, tu é uma pessoa que faz meus dias melhores, e eu sou muito grato por ter você na minha vida, teu jeito me deixa leve, e tua presença faz diferença nos meus dias, espero que tu nunca esqueça o quanto tu é especial, o quanto tu merece ser feliz, e o quanto tu merece alguém que te trate bem, que esse novo ano da tua vida venha com saúde, paz, conquistas e muitos motivos pra sorrir, e eu vou estar aqui pra te apoiar, te cuidar e dividir vários momentos bons contigo, aproveita teu dia, curte cada segundo e nunca deixa de ser esse teu jeitinho que eu gosto tanto, TE AMO, MINHA AUTISTA PREDILETA 💙💛💙💛❤️❤️❤️❤️
</div>

<div class="card gallery">
  <h2>Coloca aqui as fotos mais lindas do mundo</h2>
  <img src="foto1.jpg">
  <img src="foto2.jpg">
</div>

<footer>
Eu te amo hoje, amanhã e pra sempre 💙
</footer>

<script>
function createFallingItem() {
  const item = document.createElement("div");
  item.className = "fall-item";

  const elements = ["❤️","💖","💘","💙","💛","eu te amo","EU TE AMO","Eu te amo 💙"];
  item.innerText = elements[Math.floor(Math.random()*elements.length)];

  item.style.left = Math.random()*100 + "vw";
  item.style.animationDuration = (4 + Math.random()*5) + "s";
  item.style.fontSize = (18 + Math.random()*18) + "px";

  document.body.appendChild(item);
  setTimeout(()=>item.remove(),9000);
}

setInterval(createFallingItem, 250);
</script>

</body>
</html>
