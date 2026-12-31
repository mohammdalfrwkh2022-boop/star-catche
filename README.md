
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Star Catcher - صائد النجوم</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 font-family:Arial,sans-serif;
 color:white;text-align:center;
 background:linear-gradient(160deg,#10052e,#27105c,#080d2b);
 padding:20px;
}
h1{color:#ffd45c;font-size:34px}
.info{
 display:flex;justify-content:center;
 gap:12px;flex-wrap:wrap;margin:20px 0;
}
.info span{
 background:#ffffff20;padding:12px 17px;
 border-radius:14px;
}
button{
 border:0;border-radius:12px;padding:12px 18px;
 background:#ffd45c;color:#241044;
 font-size:17px;font-weight:bold;margin:6px;
}
#board{
 display:grid;grid-template-columns:repeat(4,1fr);
 gap:10px;max-width:420px;margin:20px auto;
}
.card{
 aspect-ratio:1;background:#593a9b;
 border:2px solid #a98bff;border-radius:14px;
 display:flex;align-items:center;justify-content:center;
 font-size:30px;cursor:pointer;
}
.card.open{background:#fff;color:#241044}
.card.done{background:#23845d;border-color:#75ffc0}
</style>
</head>
<body>
<h1>⭐ STAR CATCHER ⭐</h1>
<p>صائد النجوم - اكتشف الأزواج المتشابهة!</p>

<div class="info">
<span>⭐ النقاط: <b id="score">0</b></span>
<span>🪙 العملات: <b id="coins">0</b></span>
<span>❤️ المحاولات: <b id="lives">3</b></span>
</div>

<h3 id="level">المرحلة 1</h3>
<div id="board"></div>

<button onclick="newGame()">🔄 لعبة جديدة</button>
<button onclick="hint()">💡 تلميح (10 عملات)</button>
<button onclick="daily()">🎁 مكافأة يومية</button>
<p id="message">اجمع النجوم واربح النقاط!</p>

<script>
const symbols=["⭐","🌙","💎","🚀","🪐","☄️","🌟","👾"];
let cards=[],first=null,locked=false;
let score=0,coins=0,lives=3,level=1;
let matched=0;

function save(){
 localStorage.setItem("starScore",score);
 localStorage.setItem("starCoins",coins);
}
function update(){
 document.getElementById("score").textContent=score;
 document.getElementById("coins").textContent=coins;
 document.getElementById("lives").textContent=lives;
 document.getElementById("level").textContent="المرحلة "+level;
 save();
}
function newGame(){
 let count=Math.min(2+level,8);
 cards=[...symbols.slice(0,count),...symbols.slice(0,count)];
 cards.sort(()=>Math.random()-.5);
 first=null;locked=false;matched=0;
 document.getElementById("board").innerHTML="";
 cards.forEach((s,i)=>{
  let c=document.createElement("div");
  c.className="card";
  c.textContent="❔";
  c.onclick=()=>flip(c,s);
  document.getElementById("board").appendChild(c);
 });
 update();
 document.getElementById("message").textContent="ابحث عن الأزواج المتشابهة!";
}
function flip(c,s){
 if(locked||c.classList.contains("open")||c.classList.contains("done"))return;
 c.textContent=s;c.classList.add("open");
 if(!first){first={c,s};return;}
 locked=true;
 if(first.s===s){
  first.c.classList.add("done");
  c.classList.add("done");
  matched++;score+=10;coins+=2;
  first=null;locked=false;update();
  if(matched===cards.length/2){
   document.getElementById("message").textContent="🎉 ممتاز! فزت بالمرحلة!";
   level++;setTimeout(newGame,1400);
  }
 }else{
  lives--;
  update();
  let old=first.c;
  first=null;
  setTimeout(()=>{
   old.textContent="❔";c.textContent="❔";
   old.classList.remove("open");c.classList.remove("open");
   locked=false;
   if(lives<=0){
    document.getElementById("message").textContent="انتهت المحاولات! اضغط لعبة جديدة.";
    locked=true;
   }
  },850);
 }
}
function hint(){
 if(coins<10){
  document.getElementById("message").textContent="تحتاج 10 عملات للتلميح!";
  return;
 }
 coins-=10;update();
 document.getElementById("message").textContent="💡 تذكر أماكن الرموز التي كشفتها!";
}
function daily(){
 let today=new Date().toDateString();
 if(localStorage.getItem("dailyReward")===today){
  document.getElementById("message").textContent="أخذت مكافأتك اليوم!";
  return;
 }
 coins+=30;
 localStorage.setItem("dailyReward",today);
 update();
 document.getElementById("message").textContent="🎁 حصلت على 30 عملة!";
}
score=Number(localStorage.getItem("starScore")||0);
coins=Number(localStorage.getItem("starCoins")||0);
newGame();
</script>
</body>
</html>
