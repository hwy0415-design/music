<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>NEON BEAT</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#090d1d;color:white;
 font-family:Arial,sans-serif;text-align:center;
}
header{padding:18px}
h1{color:#52eaff;font-size:36px;letter-spacing:3px}
.panel{
 max-width:440px;width:94%;margin:12px auto;
 padding:18px;background:#18223b;border-radius:16px;
}
select,button{
 width:100%;padding:14px;margin:7px 0;
 border:0;border-radius:10px;font-size:16px;
}
select{background:#263653;color:white}
button{background:#52eaff;color:#07101c;font-weight:bold}
.secondary{background:#35445f;color:white}
.stats{
 display:grid;grid-template-columns:repeat(3,1fr);
 gap:7px;max-width:440px;width:94%;margin:auto
}
.stat{background:#18223b;padding:12px;border-radius:10px}
.stat b{display:block;color:#52eaff;font-size:21px}
#game{
 width:94%;max-width:440px;height:480px;
 margin:12px auto;background:#121a30;
 display:grid;grid-template-columns:repeat(4,1fr);
 position:relative;overflow:hidden;border:2px solid #52eaff;
}
.lane{position:relative;border-right:1px solid #36435e}
.note{
 position:absolute;width:80%;height:17px;left:10%;
 border-radius:8px;box-shadow:0 0 12px currentColor
}
#target{
 position:absolute;bottom:65px;width:100%;
 display:grid;grid-template-columns:repeat(4,1fr)
}
.target{
 margin:0 10%;height:30px;border:2px solid white;
 border-radius:7px
}
#hitline{
 position:absolute;bottom:78px;width:100%;
 border-top:3px solid white
}
.keys{
 display:grid;grid-template-columns:repeat(4,1fr);
 gap:6px;max-width:440px;width:94%;margin:auto
}
.key{
 height:70px;background:#263653;color:white;
 font-size:24px;touch-action:manipulation
}
#gameArea,#result{display:none}
#message{font-size:23px;color:#52eaff;min-height:32px}
.small{color:#a9b8d4;font-size:13px}
</style>
</head>
<body>

<header>
<h1>NEON BEAT</h1>
<p class="small">ULTIMATE 4 KEY RHYTHM GAME</p>
</header>

<section id="menu" class="panel">
<h2>🎵 SELECT MUSIC</h2>
<select id="song">
<option value="0">NEON DRIVE</option>
<option value="1">CYBER NIGHT</option>
<option value="2">STAR LIGHT</option>
</select>

<h3>난이도</h3>
<select id="difficulty">
<option value="easy">EASY</option>
<option value="normal" selected>NORMAL</option>
<option value="hard">HARD</option>
<option value="expert">EXPERT</option>
</select>

<h3>경기 시간</h3>
<select id="duration">
<option value="30">30초</option>
<option value="60" selected>60초</option>
<option value="90">90초</option>
</select>

<button onclick="startGame()">GAME START ▶</button>
<p class="small">최고 점수: <b id="best">0</b></p>
</section>

<section id="gameArea">
<div class="stats">
<div class="stat">SCORE<b id="score">0</b></div>
<div class="stat">COMBO<b id="combo">0</b></div>
<div class="stat">TIME<b id="time">60</b></div>
</div>
<p id="message">READY!</p>

<div id="game">
<div class="lane"></div>
<div class="lane"></div>
<div class="lane"></div>
<div class="lane"></div>
<div id="hitline"></div>
<div id="target">
<div class="target"></div>
<div class="target"></div>
<div class="target"></div>
<div class="target"></div>
</div>
</div>

<div class="keys">
<button class="key" onclick="hit(0)">D</button>
<button class="key" onclick="hit(1)">F</button>
<button class="key" onclick="hit(2)">J</button>
<button class="key" onclick="hit(3)">K</button>
</div>
<button class="secondary" onclick="pauseGame()">Ⅱ 일시정지 / 계속</button>
<button class="secondary" onclick="backMenu()">메뉴로</button>
</section>

<section id="result" class="panel">
<h2>🏆 RESULT</h2>
<h1 id="finalScore">0</h1>
<p>최종 점수</p>
<p id="judgements"></p>
<h2 id="rank"></h2>
<button onclick="startGame()">다시 플레이</button>
<button class="secondary" onclick="backMenu()">메뉴로</button>
</section>

<script>
const lanes=[...document.querySelectorAll(".lane")];
const colors=["#ff4e91","#52eaff","#bd75ff","#ffe45c"];
let notes=[];
let score=0,combo=0;
let running=false,paused=false;
let start=0,elapsedPause=0,pauseAt=0;
let duration=60,spawnAt=0,last=0,raf=0;
let counts={perfect:0,great:0,good:0,miss:0};
let speed=1;

function startGame(){
 stop();
 notes.forEach(n=>n.el.remove());
 notes=[];
 score=0;combo=0;
 counts={perfect:0,great:0,good:0,miss:0};
 duration=Number(document.getElementById("duration").value);
 const level=document.getElementById("difficulty").value;
 speed={easy:.75,normal:1,hard:1.3,expert:1.6}[level];
 document.getElementById("menu").style.display="none";
 document.getElementById("result").style.display="none";
 document.getElementById("gameArea").style.display="block";
 running=true;paused=false;
 elapsedPause=0;spawnAt=0;
 start=performance.now();last=start;
 update();
 raf=requestAnimationFrame(loop);
}

function spawn(now){
 let lane=Math.floor(Math.random()*4);
 let el=document.createElement("div");
 el.className="note";
 el.style.background=colors[lane];
 el.style.color=colors[lane];
 lanes[lane].appendChild(el);
 notes.push({lane,el,due:now+1600/speed});
}

function loop(now){
 if(!running||paused)return;
 let elapsed=now-start-elapsedPause;
 let remaining=duration-elapsed/1000;
 document.getElementById("time").textContent=Math.max(0,Math.ceil(remaining));
 if(remaining<=0){finish();return}
 if(elapsed>=spawnAt){
  spawn(now);
  spawnAt=elapsed+650/speed;
 }
 let target=document.getElementById("game").clientHeight-120;
 for(let i=notes.length-1;i>=0;i--){
  let n=notes[i];
  let y=target-((n.due-now)/(1600/speed))*500;
  n.el.style.top=y+"px";
  if(now>n.due+180/speed){
   n.el.remove();notes.splice(i,1);
   judge("miss");
  }
 }
 raf=requestAnimationFrame(loop);
}

function hit(lane){
 if(!running||paused)return;
 let now=performance.now(),index=-1,dist=Infinity;
 notes.forEach((n,i)=>{
  if(n.lane===lane){
   let d=Math.abs(n.due-now);
   if(d<dist){dist=d;index=i}
  }
 });
 if(index<0||dist>180/speed){
  judge("miss");return;
 }
 let n=notes[index];
 n.el.remove();notes.splice(index,1);
 if(dist<45/speed)judge("perfect");
 else if(dist<100/speed)judge("great");
 else judge("good");
}

function judge(type){
 counts[type]++;
 if(type==="miss"){
  combo=0;show("MISS","#ff526c");
 }else{
  combo++;
  score+=({perfect:1000,great:700,good:400}[type])+Math.min(combo,100)*5;
  show(type.toUpperCase()+"!","#52eaff");
 }
 update();
}

function show(message,color){
 let el=document.getElementById("message");
 el.textContent=message;el.style.color=color;
}

function update(){
 document.getElementById("score").textContent=score.toLocaleString();
 document.getElementById("combo").textContent=combo;
}

function pauseGame(){
 if(!running)return;
 if(!paused){
  paused=true;pauseAt=performance.now();
  stop();show("PAUSED","#ffe45c");
 }else{
  elapsedPause+=performance.now()-pauseAt;
  paused=false;raf=requestAnimationFrame(loop);
 }
}

function finish(){
 running=false;stop();
 notes.forEach(n=>n.el.remove());notes=[];
 document.getElementById("gameArea").style.display="none";
 document.getElementById("result").style.display="block";
 document.getElementById("finalScore").textContent=score.toLocaleString();
 document.getElementById("judgements").textContent=
 "PERFECT "+counts.perfect+" | GREAT "+counts.great+
 " | GOOD "+counts.good+" | MISS "+counts.miss;
 let total=Object.values(counts).reduce((a,b)=>a+b,0);
 let accuracy=total?(counts.perfect+counts.great*.7+counts.good*.4)/total*100:0;
 document.getElementById("rank").textContent=
 accuracy>=95?"S RANK 🏆":accuracy>=85?"A RANK":accuracy>=70?"B RANK":"C RANK";
 let key="neonBest_"+document.getElementById("song").value+"_"+document.getElementById("difficulty").value;
 let best=Number(localStorage.getItem(key)||0);
 if(score>best)localStorage.setItem(key,score);
 document.getElementById("best").textContent=Math.max(score,best).toLocaleString();
}

function stop(){
 if(raf)cancelAnimationFrame(raf);
 raf=0;
}

function backMenu(){
 running=false;paused=false;stop();
 notes.forEach(n=>n.el.remove());notes=[];
 document.getElementById("gameArea").style.display="none";
 document.getElementById("result").style.display="none";
 document.getElementById("menu").style.display="block";
 showBest();
}

function showBest(){
 let key="neonBest_"+document.getElementById("song").value+"_"+document.getElementById("difficulty").value;
 document.getElementById("best").textContent=Number(localStorage.getItem(key)||0).toLocaleString();
}
document.getElementById("song").addEventListener("change",showBest);
document.getElementById("difficulty").addEventListener("change",showBest);

document.addEventListener("keydown",e=>{
 let map={d:0,f:1,j:2,k:3};
 if(map[e.key.toLowerCase()]!==undefined){
  e.preventDefault();hit(map[e.key.toLowerCase()]);
 }
});
showBest();
</script>
</body>
</html>




