<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>For You ❤️</title>  
  
<style>  
*{  
  margin:0;  
  padding:0;  
  box-sizing:border-box;  
  font-family:Poppins, sans-serif;  
}  
  
body{  
  height:100vh;  
  overflow:hidden;  
  display:flex;  
  justify-content:center;  
  align-items:center;  
  color:white;  
  background:#000;  
}  
  
/* ❤️ HEART RAIN */  
.heart{  
  position:absolute;  
  top:-10px;  
  font-size:18px;  
  animation:fall linear forwards;  
}  
@keyframes fall{  
  to{ transform:translateY(110vh); opacity:0;}  
}  
  
/* card */  
.card{  
  text-align:center;  
  padding:40px;  
  border-radius:20px;  
  background:rgba(255,255,255,0.1);  
  backdrop-filter:blur(10px);  
  z-index:2;  
  width:90%;  
  max-width:340px;  
}  
  
/* typing text */  
#typed{  
  font-size:26px;  
  margin-bottom:25px;  
  font-weight:700;  
}  
  
/* buttons */  
button{  
  border:none;  
  border-radius:40px;  
  cursor:pointer;  
  transition:.3s;  
}  
  
.startBtn{  
  font-size:22px;  
  padding:14px 38px;  
  background:#ff4d6d;  
  color:white;  
}  
  
.yes{  
  font-size:24px;  
  padding:16px 45px;  
  font-weight:800;  
  background:white;  
  color:#ff2e63;  
  transform:scale(1.3);  
  margin:10px;  
}  
  
.no{  
  font-size:13px;  
  padding:8px 18px;  
  background:#ff2e63;  
  color:white;  
  position:relative;  
  margin:10px;  
}  
  
.hidden{display:none;}  
  
/* 🎆 fireworks canvas */  
canvas{  
  position:absolute;  
  top:0;  
  left:0;  
  pointer-events:none;  
}  
</style>  
</head>  
  
<body>  
  
<!-- 🎵 MUSIC -->  
<audio id="bgMusic" loop>  
  <source src="music.mp3" type="audio/mpeg">  
</audio>  
  
<canvas id="fireworks"></canvas>  
  
<div class="card">  
  
  <div id="typed"></div>  
  
  <div id="start">  
    <button class="startBtn" onclick="startLove()">Click Here ❤️</button>  
  </div>  
  
  <div id="question" class="hidden">  
    <h2>Will you be my Valentine? 💖</h2>  
    <button class="yes" onclick="yesClick()">YES 🥰</button>  
    <button class="no" id="noBtn">No 😒</button>  
    <div id="result"></div>  
  </div>  
  
</div>  
  
<script>  
/* ❤️ AUTO TYPING NAME */  
const name = "HER_NAME"; // change name here  
const text = "Hey " + DEVANSHI + " ❤️";  
let i=0;  
  
function type(){  
  if(i<text.length){  
    document.getElementById("typed").innerHTML+=text.charAt(i);  
    i++;  
    setTimeout(type,80);  
  }  
}  
type();  
  
/* ❤️ HEART RAIN LOOP */  
function createHeart(){  
  const heart=document.createElement("div");  
  heart.innerHTML="❤️";  
  heart.className="heart";  
  heart.style.left=Math.random()*100+"vw";  
  heart.style.animationDuration=(3+Math.random()*3)+"s";  
  document.body.appendChild(heart);  
  setTimeout(()=>heart.remove(),6000);  
}  
setInterval(createHeart,300);  
  
/* start click */  
function startLove(){  
  document.getElementById("bgMusic").play();  
  start.classList.add("hidden");  
  question.classList.remove("hidden");  
}  
  
/* 😈 NO button runs away */  
const noBtn=document.getElementById("noBtn");  
  
function move(){  
  const x=Math.random()*200-100;  
  const y=Math.random()*200-100;  
  const r=Math.random()*360;  
  noBtn.style.transform=`translate(${x}px,${y}px) rotate(${r}deg)`;  
}  
noBtn.addEventListener("mouseover",move);  
noBtn.addEventListener("touchstart",move);  
  
/* 🎆 FIREWORKS */  
const canvas=document.getElementById("fireworks");  
const ctx=canvas.getContext("2d");  
canvas.width=window.innerWidth;  
canvas.height=window.innerHeight;  
  
function firework(x,y){  
  for(let i=0;i<40;i++){  
    let angle=Math.random()*Math.PI*2;  
    let speed=Math.random()*4+2;  
  
    let vx=Math.cos(angle)*speed;  
    let vy=Math.sin(angle)*speed;  
  
    let life=60;  
  
    let interval=setInterval(()=>{  
      ctx.fillStyle="hsl("+Math.random()*360+",100%,60%)";  
      ctx.fillRect(x,y,3,3);  
      x+=vx; y+=vy;  
      life--;  
      if(life<=0) clearInterval(interval);  
    },16);  
  }  
}  
  
function yesClick(){  
  result.innerHTML="YAYYYY ❤️ Best decision ever 😌";  
  
  setInterval(()=>{  
    firework(  
      Math.random()*canvas.width,  
      Math.random()*canvas.height/2  
    );  
  },400);  
}  
</script>  
  
</body>  
</html>  
