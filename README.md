
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no"/>
<title>Aqsa Noreen 🎂</title>
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Nunito:wght@400;700;900&display=swap" rel="stylesheet"/>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Nunito',sans-serif;background:#020d05;color:#e8fff2;min-height:100vh;overflow-x:hidden}
canvas#bgc{position:fixed;inset:0;z-index:0;pointer-events:none}
#wrap{position:relative;z-index:1;max-width:520px;margin:0 auto;padding:20px 14px 60px;display:flex;flex-direction:column;gap:16px}
.card{background:rgba(0,20,10,.78);border:1px solid rgba(0,255,136,.22);border-radius:18px;padding:24px 18px;backdrop-filter:blur(12px);box-shadow:0 0 28px rgba(0,255,136,.1),0 4px 20px rgba(0,0,0,.5)}
.card:hover{box-shadow:0 0 48px rgba(0,255,136,.24),0 4px 20px rgba(0,0,0,.5)}
.cake{font-size:64px;display:inline-block;animation:bounce 1.2s ease-in-out infinite alternate,vibe .18s linear infinite;filter:drop-shadow(0 0 16px #00ff88)}
@keyframes bounce{from{transform:translateY(0)}to{transform:translateY(-12px)}}
@keyframes vibe{0%,100%{transform:translate(0,0)}25%{transform:translate(-2px,1px)}75%{transform:translate(2px,-1px)}}
h1{font-family:'Pacifico',cursive;font-size:clamp(20px,5vw,32px);text-align:center;background:linear-gradient(135deg,#00ff88,#b9ffd6,#00e676);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.badge{display:inline-block;background:rgba(0,200,83,.12);border:1px solid rgba(0,200,83,.35);border-radius:30px;padding:4px 14px;font-size:11px;letter-spacing:2px;text-transform:uppercase;color:#00c853;margin-bottom:12px}
.btn{width:100%;background:rgba(0,255,136,.07);border:1.5px solid rgba(0,255,136,.28);border-radius:12px;color:#e8fff2;font-family:'Nunito',sans-serif;font-size:14px;font-weight:700;padding:12px 16px;cursor:pointer;text-align:left;transition:.2s;margin-bottom:8px;position:relative;overflow:hidden}
.btn:last-child{margin-bottom:0}
.btn::before{content:'';position:absolute;inset:0;background:linear-gradient(90deg,transparent,rgba(0,255,136,.14),transparent);transform:translateX(-100%);transition:.35s}
.btn:hover::before{transform:translateX(100%)}
.btn:hover{background:rgba(0,255,136,.2);border-color:#00ff88;transform:scale(1.02)}
.btn.ok{background:rgba(0,255,136,.3);border-color:#00ff88}
.btn.no{background:rgba(255,80,60,.12);border-color:rgba(255,80,60,.45)}
.hidden{display:none}
.revealin{animation:rin .5s ease forwards}
@keyframes rin{from{opacity:0;transform:translateY(18px) scale(.96)}to{opacity:1;transform:none}}
.hearts{text-align:center;font-size:24px;letter-spacing:3px;animation:vibe .14s linear infinite;filter:drop-shadow(0 0 5px #00ff88)}
.celebrate{text-align:center;font-size:28px;letter-spacing:2px;margin:6px 0}
.msg{font-size:15px;line-height:1.85;color:#b9ffd6}
.msg strong{color:#00ff88;text-shadow:0 0 8px #39ff14}
.sign{font-family:'Pacifico',cursive;font-size:18px;text-align:center;color:#00ff88;text-shadow:0 0 10px #39ff14;margin-top:16px}
.celebbtn{display:block;margin:0 auto;background:linear-gradient(135deg,#00c853,#00ff88);border:none;border-radius:50px;color:#002b10;font-family:'Pacifico',cursive;font-size:16px;padding:14px 32px;cursor:pointer;box-shadow:0 0 22px #39ff14;animation:vibe .16s linear infinite}
.celebbtn:hover{transform:scale(1.07);box-shadow:0 0 40px #39ff14}
.confp{position:fixed;top:-20px;border-radius:2px;pointer-events:none;z-index:9999;animation:fall linear forwards}
@keyframes fall{0%{transform:translateY(0) rotate(0deg);opacity:1}100%{transform:translateY(110vh) rotate(720deg);opacity:0}}
.jokemsg{color:#ff7043;text-align:center;font-weight:700;font-size:13px;margin-top:8px}
.twobtn{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:14px}
.twobtn .btn{width:auto;padding:11px 18px}
.qtitle{font-size:18px;font-weight:900;color:#00ff88;text-align:center;text-shadow:0 0 8px #39ff14;margin-bottom:4px}
.qsub{font-size:13px;color:#b9ffd6;text-align:center;margin-bottom:14px}
.qicon{text-align:center;font-size:40px;margin-bottom:8px}
.center{text-align:center}
.particle{position:fixed;border-radius:50%;background:#00ff88;pointer-events:none;z-index:0;animation:floatUp linear infinite}
@keyframes floatUp{0%{opacity:.5;transform:translateY(0) scale(1)}100%{opacity:0;transform:translateY(-110vh) scale(0)}}
.ring{position:fixed;border-radius:50%;border:1.5px solid #00e676;opacity:0;animation:ringp 4s ease-out infinite;pointer-events:none;z-index:0}
@keyframes ringp{0%{transform:translate(-50%,-50%) scale(0);opacity:.6}100%{transform:translate(-50%,-50%) scale(4);opacity:0}}
</style>
</head>
<body>
<canvas id="bgc"></canvas>
<div id="wrap">

  <div class="card center" style="padding-top:30px">
    <span class="cake">🎂</span>
    <p style="color:#00ff88;font-size:11px;letter-spacing:2px;text-transform:uppercase;margin-top:10px;font-weight:700">Wait... who is this for?</p>
    <h1>Ek Khaas Message Hai</h1>
    <p style="color:#b9ffd6;font-size:14px;margin-top:6px">Ek khaas Bandii keliee..!!!</p>
  </div>

  <div class="card center">
    <p style="font-size:14px;line-height:1.85;color:#b9ffd6">
      Arey ruko ruko! 🙅‍♂️<br>
      Ye link randomly nahi khola...<br>
      kisi ne <strong style="color:#00ff88">specially</strong> banaa ky bheja hai 👀<br><br>
      Esko access sy pehly kuch proof karna hoga —<br>
      ky kya tum sach mein <strong style="color:#00ff88">wahi h0</strong> jo main soch raha hoon? 😏
    </p>
    <div class="twobtn">
      <button class="btn" onclick="goLevel1()">Haan, main hi hoon! Chalte hain →</button>
      <button class="btn" onclick="showFake()">Nahin, main koi aur hoon 😇</button>
    </div>
    <p id="fakemsg" class="jokemsg hidden">😂 Haan haan bilkul! Badi innocent lagti ho!<br>Tumhe hi dekha tha 👀 Sach bolo aur click karo!</p>
  </div>

  <div id="lv1" class="card hidden">
    <div class="center"><span class="badge">🔐 Level 1 — Security Check</span></div>
    <div class="qicon">📱</div>
    <div class="qtitle">Pehla Sawaal!</div>
    <div class="qsub">Meri contact list mein tumara number<br>kis naam se save hai? 😏</div>
    <button class="btn" onclick="ans(this,false)">🦋 Aqsa MOttii</button>
    <button class="btn" onclick="ans(this,false)">👑 Blister Wali Sarkaar</button>
    <button class="btn" onclick="ans(this,true)">🐦 Chirri</button>
    <button class="btn" onclick="ans(this,false)">😂 Larraku Kurrii</button>
  </div>

  <div id="lv2" class="card hidden">
    <div class="center"><span class="badge">🔐 Level 2 — Sach Bolo!</span></div>
    <div class="center" style="margin-bottom:14px">
      <div class="qicon">👑</div>
      <h1 style="font-size:clamp(24px,7vw,38px)">Happy Birthday<br>!!..ASQA..!!</h1>
      <div class="hearts" style="margin-top:10px">💚💚💚💚💚</div>
      <div class="celebrate">🎉🎊🥳🎈🎁✨</div>
    </div>
    <div class="msg">
      <p>💌</p>
      <p style="margin-top:10px">From fighting with you...<br>to teasing you endlessly...<br>to calling you <strong>Chirri / Asqa wgera wgera</strong> every other minute...</p>
      <p style="margin-top:10px">You've become someone really special in my life 💚</p>
      <p style="margin-top:10px">🤲</p>
      <p style="margin-top:8px">I pray that your life is filled with happiness, success, and peace.<br>May you achieve everything you dream of 🤲✨</p>
      <p style="margin-top:10px">And honestly... I hope we keep fighting like idiots forever 😄</p>
      <p style="margin-top:10px">😌 Because life without irritating you would be... kinda boring.</p>
      <p style="margin-top:10px">💚</p>
      <p style="margin-top:8px">Stay the same crazy, annoying, amazing person you are 💚</p>
      <div class="hearts" style="margin-top:12px">💚💚💚💚💚💚💚</div>
    </div>
    <div class="sign">Forever your… favorite problem 😎<br>💚💚 Your Bachaaa 💚💚</div>
  </div>

  <div id="celebsec" class="hidden center">
    <button class="celebbtn" onclick="blast()">🎉 Ek Baar Aur! Confetti Chalaao!</button>
  </div>

</div>
<script>
const cv=document.getElementById('bgc'),cx=cv.getContext('2d');
function rsz(){cv.width=innerWidth;cv.height=innerHeight}
rsz();window.addEventListener('resize',rsz);
let t=0;
(function frame(){
  cx.clearRect(0,0,cv.width,cv.height);
  const g=cx.createRadialGradient(cv.width/2,cv.height/2,0,cv.width/2,cv.height/2,Math.max(cv.width,cv.height));
  g.addColorStop(0,'#0a3b1a');g.addColorStop(.6,'#041a0a');g.addColorStop(1,'#020d05');
  cx.fillStyle=g;cx.fillRect(0,0,cv.width,cv.height);
  const sp=34;
  for(let x=0;x<cv.width+sp;x+=sp)for(let y=0;y<cv.height+sp;y+=sp){
    const w=Math.sin((x+y)*.04+t)*.5+.5;
    cx.beginPath();cx.arc(x,y,w*3+.8,0,Math.PI*2);
    cx.fillStyle=`rgba(0,255,136,${w*.2+.03})`;cx.fill();
  }
  for(let i=0;i<5;i++){
    const yb=(cv.height/5)*i;cx.beginPath();cx.moveTo(0,yb);
    for(let x=0;x<=cv.width;x+=4)cx.lineTo(x,yb+Math.sin(x*.009+t+i)*38);
    cx.strokeStyle=`rgba(0,255,136,${.04+i*.012})`;cx.lineWidth=1.2;cx.stroke();
  }
  t+=.022;requestAnimationFrame(frame);
})();
for(let i=0;i<28;i++){
  const p=document.createElement('div');p.className='particle';
  const s=Math.random()*5+2;
  p.style.cssText=`width:${s}px;height:${s}px;left:${Math.random()*100}vw;bottom:${Math.random()*20}vh;animation-duration:${Math.random()*10+6}s;animation-delay:${Math.random()*8}s`;
  document.body.appendChild(p);
}
for(let i=0;i<4;i++){
  const r=document.createElement('div');r.className='ring';
  r.style.cssText=`width:${300+i*80}px;height:${300+i*80}px;left:50%;top:50%;animation-delay:${i}s`;
  document.body.appendChild(r);
}
function showFake(){document.getElementById('fakemsg').classList.remove('hidden')}
function goLevel1(){
  const el=document.getElementById('lv1');
  el.classList.remove('hidden');el.classList.add('revealin');
  el.scrollIntoView({behavior:'smooth',block:'center'});
}
function ans(btn,ok){
  btn.parentElement.querySelectorAll('.btn').forEach(b=>b.disabled=true);
  btn.classList.add(ok?'ok':'no');
  if(ok){
    setTimeout(()=>{
      ['lv2','celebsec'].forEach(id=>{
        const e=document.getElementById(id);
        e.classList.remove('hidden');e.classList.add('revealin');
      });
      document.getElementById('lv2').scrollIntoView({behavior:'smooth',block:'start'});
      blast();
    },600);
  }else{
    setTimeout(()=>{btn.parentElement.querySelectorAll('.btn').forEach(b=>{b.disabled=false;b.classList.remove('ok','no')})},800);
  }
}
const cols=['#00ff88','#39ff14','#00e676','#b9ffd6','#fff176','#80ff80','#00bfa5'];
function blast(){
  for(let i=0;i<80;i++){
    setTimeout(()=>{
      const c=document.createElement('div');c.className='confp';
      const s=Math.random()*10+5;
      c.style.cssText=`left:${Math.random()*100}vw;background:${cols[Math.floor(Math.random()*cols.length)]};width:${s}px;height:${s}px;border-radius:${Math.random()>.5?'50%':'2px'};animation-duration:${Math.random()*2+1.4}s`;
      document.body.appendChild(c);setTimeout(()=>c.remove(),3500);
    },i*16);
  }
}
</script>
</body>
</html>
