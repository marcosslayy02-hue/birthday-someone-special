
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Someone Special | Birthday</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050505;color:#f5d99a;
 font-family:Georgia,serif;overflow:hidden;
}
.scene{
 height:100svh;display:flex;flex-direction:column;
 align-items:center;justify-content:center;
 text-align:center;position:relative;
 background:radial-gradient(ellipse,#302315,#100d09 55%,#000);
 overflow:hidden;
}
.glow{
 position:absolute;width:280px;height:280px;
 background:#d6a33e;filter:blur(110px);
 opacity:.2;animation:glow 3s infinite alternate;
}
@keyframes glow{to{transform:scale(1.5);opacity:.4}}
.small{
 letter-spacing:7px;font-size:11px;color:#b89a60;
 animation:fade 3s both;z-index:2;
}
h1{
 font-size:clamp(30px,8vw,58px);
 letter-spacing:5px;margin:22px 10px 5px;
 color:#f5d99a;text-shadow:0 0 30px #bd8b37;
 animation:fade 3s both;z-index:2;
}
h2{
 font-size:clamp(20px,5vw,32px);
 letter-spacing:4px;color:#e8c77d;
 margin:8px;z-index:2;
}
.cake{position:relative;width:260px;height:220px;
 margin-top:30px;z-index:2;
 animation:rise 2s ease both}
.layer{
 position:absolute;left:50%;transform:translateX(-50%);
 border:2px solid #e8c77d;border-radius:10px;
 background:linear-gradient(90deg,#76501e,#f5d99a,
 #a87528,#f8e7b9,#704719);
 box-shadow:0 0 20px #bd8b37;
}
.layer:before{
 content:"";position:absolute;top:-7px;left:0;
 width:100%;height:15px;border-radius:50%;
 background:#fff0c9;
}
.one{top:35px;width:105px;height:55px}
.two{top:90px;width:175px;height:65px}
.three{top:155px;width:245px;height:65px}
.plate{
 position:absolute;bottom:-10px;left:-12px;
 width:284px;height:15px;border-radius:50%;
 background:linear-gradient(#f9e5ac,#80561e);
 box-shadow:0 5px 20px #c99b43;
}
.candle{
 position:absolute;top:0;left:50%;
 height:42px;width:9px;
 background:repeating-linear-gradient(45deg,#fff,#fff 5px,#b58a3c 5px,#b58a3c 9px);
 z-index:5;
}
.flame{
 position:absolute;top:-21px;left:-2px;
 width:13px;height:21px;border-radius:50%;
 background:radial-gradient(#fffbd0,#ffb52e,#ff6500);
 filter:drop-shadow(0 0 10px orange);
 animation:flicker .3s infinite alternate;
}
@keyframes flicker{to{transform:scale(1.2) rotate(7deg)}}
.message{
 margin-top:40px;letter-spacing:5px;
 font-size:clamp(14px,4vw,20px);
 color:#f3d89f;z-index:2;
}
.name{font-size:18px;letter-spacing:4px;
 color:#fff0cc;margin-top:12px;z-index:2}
button{
 margin-top:23px;padding:13px 25px;
 border:1px solid #d9b56d;border-radius:30px;
 background:linear-gradient(120deg,#75501d,#f4d58e);
 color:#1b1206;letter-spacing:2px;
 font-weight:bold;z-index:5;
}
.particle{
 position:absolute;top:-10px;width:4px;height:4px;
 border-radius:50%;background:#f9d98a;
 box-shadow:0 0 10px #e5b84f;
 animation:fall linear infinite;
}
@keyframes fall{to{transform:translateY(110vh);opacity:0}}
@keyframes fade{
 from{opacity:0;transform:translateY(25px)}
 to{opacity:1;transform:translateY(0)}
}
@keyframes rise{
 from{opacity:0;transform:translateY(60px)}
 to{opacity:1;transform:translateY(0)}
}
.footer{
 position:absolute;bottom:18px;
 font-size:9px;letter-spacing:4px;color:#9e8049;
}
</style>
</head>
<body>
<div class="scene" id="scene">
<div class="glow"></div>

<div class="small">A CELEBRATION OF LIFE</div>

<h1>HAPPY BIRTHDAY</h1>
<h2>Someone Special</h2>

<div class="cake">
 <div class="layer one"></div>
 <div class="layer two"></div>
 <div class="layer three"></div>
 <div class="candle"><div class="flame"></div></div>
 <div class="plate"></div>
</div>

<div class="message">A NEW CHAPTER BEGINS</div>
<div class="name">MAY YOUR DREAMS COME TRUE</div>

<button onclick="celebrate()">CELEBRATE ✨</button>
<button onclick="music()">MUSIC ON / OFF ♪</button>

<div class="footer">MADE WITH GOLDEN WISHES</div>
</div>

<script>
const scene=document.getElementById("scene");

function createParticle(){
 const p=document.createElement("div");
 p.className="particle";
 p.style.left=Math.random()*100+"%";
 p.style.animationDuration=(4+Math.random()*5)+"s";
 p.style.animationDelay=Math.random()*4+"s";
 scene.appendChild(p);
 setTimeout(()=>p.remove(),10000);
}
for(let i=0;i<70;i++)createParticle();

function celebrate(){
 for(let i=0;i<100;i++)createParticle();
 document.querySelector("h1").animate([
 {opacity:0,transform:"scale(.7)"},
 {opacity:1,transform:"scale(1.1)"},
 {opacity:1,transform:"scale(1)"}
 ],{duration:1500});
}

let ctx=null,playing=false,timer=null;
function music(){
 if(playing){
  clearInterval(timer);playing=false;
  return;
 }
 ctx=ctx||new(window.AudioContext||window.webkitAudioContext)();
 ctx.resume();playing=true;
 const notes=[523,587,659,698,784,698,659,587];
 let i=0;
 timer=setInterval(()=>{
  if(!playing)return;
  const o=ctx.createOscillator();
  const g=ctx.createGain();
  o.frequency.value=notes[i++%notes.length];
  o.type="sine";
  g.gain.setValueAtTime(.1,ctx.currentTime);
  g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.6);
  o.connect(g);g.connect(ctx.destination);
  o.start();o.stop(ctx.currentTime+.6);
 },500);
}
</script>
</body>
</html>
