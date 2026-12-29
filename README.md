index.html
<!doctype html>
<html lang="hi-Latn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Lamp of Shadows</title>
<meta name="claude:search" content="A small atmospheric 2D puzzle platformer in Hinglish. You carry an oil lamp: gold blocks are solid only in its light, violet shadow blocks only in the dark. One hundred levels with keyboard and touch controls.">
<link href="https://fonts.googleapis.com/css2?family=Tillana:wght@600&family=Mukta:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#171333;--ink:#f6e7c8;--gold:#ffb84a;--sz:64px;--op:.75;--up:10px}
html,body{height:100%;margin:0;overflow:hidden}
body{background:#08060f;color:var(--ink);font:16px Mukta,sans-serif;text-align:center;user-select:none;-webkit-user-select:none;display:grid;place-items:center}
#stage{position:relative;width:min(100vw,177.78vh);aspect-ratio:16/9}
canvas{width:100%;height:100%;display:block}
#msg{position:absolute;top:4px;left:56px;right:56px;margin:0;font-size:clamp(11px,2vw,16px);text-shadow:0 1px 3px #000;pointer-events:none}
button{font:600 16px Mukta,sans-serif;background:#2b2456;color:var(--ink);border:1px solid var(--gold);border-radius:12px;padding:10px 14px;touch-action:manipulation}
button:disabled{opacity:.4}
#gear{position:fixed;top:calc(8px + env(safe-area-inset-top,0px));right:calc(8px + env(safe-area-inset-right,0px));z-index:6;font-size:22px}
#next{position:absolute;left:50%;top:65%;transform:translateX(-50%)}
.pad{position:fixed;bottom:calc(var(--up) + env(safe-area-inset-bottom,0px));display:flex;gap:8px;opacity:var(--op)}
.pad button{width:var(--sz);height:var(--sz);padding:0;touch-action:none;font-size:calc(var(--sz)/3.6)}
#left{left:calc(8px + env(safe-area-inset-left,0px))}#right{right:calc(8px + env(safe-area-inset-right,0px))}
.swap #left{left:auto;right:8px}.swap #right{right:auto;left:8px}
.screen{position:fixed;inset:0;overflow:auto;background:var(--bg);padding:calc(16px + env(safe-area-inset-top,0px)) 16px 24px;z-index:5;display:flex;flex-direction:column;align-items:center;gap:12px}
[hidden]{display:none!important}
h1,h2{font-family:Tillana,serif;color:var(--gold);margin:4px}
.screen>button{width:220px;flex:none}
#grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;width:min(100%,520px)}
#grid button{padding:10px 0}
label{display:flex;justify-content:space-between;gap:12px;width:min(100%,360px)}
@media (orientation:portrait){
 body{position:fixed;left:100vw;top:0;width:100vh;height:100vw;height:100dvw;width:100dvh;transform-origin:0 0;transform:rotate(90deg)}
 #stage{width:min(100dvh,177.78dvw)}
}
</style>
</head>
<body>
<div id="stage">
<canvas width="800" height="450" aria-label="Game"></canvas>
<p id="msg" aria-live="polite"></p>
<button id="gear" aria-label="Settings">⚙</button>
<button id="next" hidden>Agla level</button>
</div>
<div class="pad" id="left"><button data-k="l" aria-label="Left">◀</button><button data-k="r" aria-label="Right">▶</button></div>
<div class="pad" id="right"><button data-k="e">Diya</button><button data-k="j">Jump</button></div>
<section class="screen" id="menu"><img alt="Lamp of Shadows" width="170" height="170" style="border-radius:24px;flex:none" src="data:image/jpeg;base64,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"><button data-go="game">Khelo</button><button data-go="levels">Levels</button></section>
<section class="screen" id="levels" hidden><h2>Levels</h2><button data-go="menu">Menu</button><div id="grid"></div></section>
<section class="screen" id="settings" hidden><h2>Settings</h2>
<button data-go="game">Wapas game</button><button id="restart">Level restart</button>
<label>Button size<input id="sz" type="range" min="44" max="100"></label>
<label>Button saaf-pan<input id="op" type="range" min="20" max="100"></label>
<label>Button oonchai<input id="up" type="range" min="0" max="160"></label>
<label>Buttons ki side badlo<input id="swap" type="checkbox"></label>
<label>Upar ka text dikhao<input id="txt" type="checkbox"></label>
<label>Sound effects<input id="snd" type="checkbox"></label>
<label>Music<input id="mus" type="checkbox"></label>
<button id="wipe">Progress reset (Level 1)</button><button id="def">HUD default karo</button><button data-go="menu">Main menu</button></section>
<script>
const c=document.querySelector('canvas'),g=c.getContext('2d'),msg=document.getElementById('msg'),R=110;
const row=(t,a,b,y)=>{const o=[];for(let x=a;x<b;x+=20)o.push({t,x,y,w:20,h:20});return o};
const G=(x,w,y=360,h=90)=>({t:'g',x,y,w,h});
function build(n){
 let seed=n*7919+13;const rnd=k=>(seed=(seed*48271)%2147483647)%k;
 const b=[];let x=0;const pad=w=>{b.push(G(x,w));x+=w};
 const gap=(t,w)=>{b.push(...row(t,x,x+w,360));x+=w};
 const types=n<3?1:n<4?2:n<6?3:4,count=n<3?1:Math.min(8,3+Math.floor(n/15));
 let last=-1;
 for(let i=0;i<(n==1||n==2?0:count);i++){
  let k=rnd(types);if(k==last)k=(k+1)%types;last=k;
  if(n>=3&&(i==0||rnd(100)<30+n/2)){
   pad(i==0?200:60);const q=rnd(3);
   if(q==0){b.push({t:'s',pop:1,x,y:348,w:40,h:12});pad(140)}
   if(q==1){b.push({t:'g',trap:1,x,y:360,w:60,h:90});x+=60;pad(140)}
   if(q==2){b.push({t:'r',x,y:-40,w:30,h:30,vy:0});pad(140)}
  }
  pad(120);
  if(k==0)gap('L',160+20*rnd(3+Math.floor(n/20)));
  if(k==1){for(let y=0;y<360;y+=20)b.push({t:'D',x,y,w:20,h:20});pad(20)}
  if(k==2){b.push(...row('L',x,x+40,290));b.push(G(x+40,60,220,230));pad(100)}
  if(k==3){const w=50+10*rnd(1+Math.min(2,Math.floor(n/25)));pad(w+40);b.push({t:'s',x:x-w-20,y:348,w,h:12})}
 }
 const end=n==0?0:n==1?1:n==2?2:rnd(3);
 pad(200);
 if(end==1){gap('D',160+20*rnd(3+Math.floor(n/25)));pad(120);return{b,w:x,ex:[x-50,360]}}
 if(end==2){b.push(...row('D',x,x+60,290),G(x+100,160,220,20));pad(260);return{b,w:x,ex:[x-40,220]}}
 if(n==0){gap('L',280);pad(200)}else pad(100);
 return{b,w:x,ex:[x-50,360]};
}
const tips=['Sunehre patthar diye ki roshni mein thos hote hain. Diya saath rakho.','Baingani chhaya sirf andhere mein thos hoti hai. Diya (E) door peeche rakh do.','Seedhi chadhne ke liye diya peeche chhodo.'];
const $=id=>document.getElementById(id);let open=1,L,paused=true,won=0;
try{open=Math.min(100,+localStorage.getItem('los-open')||1)}catch(e){}
let n=0,p,lamp,keys={},done=false,dead=0,born=0;
function load(){L=build(n);$('next').hidden=true;p={x:50,y:332,w:16,h:28,vy:0,on:true,f:1};lamp={held:true,x:0,y:0};done=false;dead=0;born=performance.now();msg.textContent=`Level ${n+1}. ${tips[n]||''}`}
const lampPos=()=>lamp.held?[p.x+8+p.f*10,p.y+16]:[lamp.x,lamp.y];
function solid(b){if(b.t=='g')return true;const[x,y]=lampPos(),lit=Math.hypot(b.x+10-x,b.y+10-y)<R;return b.t=='L'?lit:!lit}
const hit=b=>p.x<b.x+b.w&&p.x+p.w>b.x&&p.y<b.y+b.h&&p.y+p.h>b.y;
function press(k){
 if(k=='x')load();
 if(done||performance.now()-born<700)return;
 if(k=='j'&&p.on){p.vy=-9;p.on=false}
 if(k=='e'){
  if(lamp.held&&p.on){const[x,y]=lampPos();lamp={held:false,x,y};sfx('drop')}
  else if(!lamp.held&&Math.hypot(lamp.x-p.x-8,lamp.y-p.y-16)<36){lamp.held=true;sfx('pick')}}
}
function step(){
 if(done||paused||performance.now()-born<700)return;
 if(dead){if(!--dead){load();msg.textContent=`Level ${n+1}. Trap yaad rakho, phir koshish karo!`}return}
 for(const b of L.b){
  if(b.pop&&p.x+16>b.x-16)b.on=1;
  if(b.trap&&p.x+16>b.x-8)b.gone=1;
  if(b.t=='r'&&p.x+16>b.x-60)b.on=1;
  if(b.t=='r'&&b.on&&!b.gone){b.vy+=1.3;b.y+=b.vy;if(b.y>330)b.gone=1}
 }
 const S=L.b.filter(b=>b.t!='s'&&b.t!='r'&&!b.gone&&solid(b)),dx=((keys.r?1:0)-(keys.l?1:0))*3;
 if(dx)p.f=Math.sign(dx);
 if(dx&&p.on&&++walk%14==0)sfx('walk');
 p.x+=dx;for(const b of S)if(hit(b)&&p.y+p.h-b.y>4)p.x=dx>0?b.x-p.w:b.x+b.w;
 p.x=Math.max(0,Math.min(L.w-16,p.x));
 const old=p.y;p.vy=Math.min(9,p.vy+.45);p.y+=p.vy;p.on=false;
 for(const b of S)if(hit(b)){
  if(p.vy>0&&old+p.h<=b.y+4){p.y=b.y-p.h;p.vy=0;p.on=true}
  else if(p.vy<0&&old>=b.y+b.h-4){p.y=b.y+b.h;p.vy=0}}
 if(p.y>460||L.b.some(b=>!b.gone&&((b.t=='s'&&(!b.pop||b.on))||(b.t=='r'&&b.on))&&hit(b))){dead=40;sfx('die');return}
 const[ex,ey]=L.ex;
 if(Math.abs(p.x+8-ex)<16&&Math.abs(p.y+p.h-ey)<8){
  done=true;sfx('win');won=performance.now();open=Math.max(open,Math.min(100,n+2));
  try{localStorage.setItem('los-open',open)}catch(e){}
  msg.textContent=n<99?`Level ${n+1} clear!`:'100 levels poore, aap jeet gaye!';$('next').hidden=false}
}
function party(t){
 const k=(t-won)/1000,motion=n%5,shape=Math.floor(n/5)%4,col=['#ffb84a','#9b7bff','#5ee6c5','#ff7a9c','#fff3c4'][Math.floor(n/20)];
 for(let i=0;i<48;i++){
  const a=i*2.4,u=(k*.5+i/48)%1;let x,y;
  if(motion==0){x=400+Math.cos(a)*u*420;y=225+Math.sin(a)*u*260}
  if(motion==1){x=(i*137)%800;y=u*470}
  if(motion==2){x=(i*137)%800+Math.sin(k*3+i)*20;y=460-u*470}
  if(motion==3){x=400+Math.cos(a+k*2)*i*7;y=225+Math.sin(a+k*2)*i*4}
  if(motion==4){x=u*840-20;y=225+Math.sin(u*9+i)*(40+i*3)}
  g.fillStyle=col;g.beginPath();
  if(shape==0)g.arc(x,y,5,0,7);
  else if(shape==2)g.rect(x-5,y-5,10,10);
  else{const q=shape==1?10:4;for(let j=0;j<q;j++){const r=shape==1&&j%2?3:8,h=j*6.283/q+k*2;g.lineTo(x+Math.cos(h)*r,y+Math.sin(h)*r)}}
  g.fill();
 }
}
let ac,walk=0;
function audio(){try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();if(ac.state!='running')ac.resume()}catch(e){}}
addEventListener('pointerdown',audio);addEventListener('keydown',audio);
function tone(f,to,d,type,vol,at=0){
 const o=ac.createOscillator(),a=ac.createGain(),t=ac.currentTime+at;
 o.type=type;o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(to,t+d);
 a.gain.setValueAtTime(vol,t);a.gain.exponentialRampToValueAtTime(.001,t+d);
 o.connect(a).connect(ac.destination);o.start(t);o.stop(t+d);
}
function sfx(k){
 if(!ac||!hud.snd)return;
 if(k=='die')tone(420,50,.5,'sawtooth',.25);
 if(k=='win')[523,659,784,1047].forEach((f,i)=>tone(f,f,.22,'triangle',.25,i*.11));
 if(k=='pick'){tone(520,780,.12,'square',.35);tone(880,1320,.2,'triangle',.7,.1)}
 if(k=='drop'){tone(700,350,.14,'square',.35);tone(330,160,.25,'triangle',.8,.1)}
 if(k=='walk')tone(330,110,.08,'square',.3);
}
let beat=0;
const tune=[220,0,262,330,0,294,262,0,196,0,247,294,0,262,247,0];
setInterval(()=>{
 if(!ac||ac.state!='running'||!hud.mus||document.hidden)return;
 const i=beat++%tune.length,f=tune[i];
 if(f)tone(f*2,f*2,.7,'sine',.25);
 if(i%8==0){const low=i?98:110;tone(low,low,3,'triangle',.3)}
},400);
const box=(col,x,y,w,h)=>{g.fillStyle=col;g.fillRect(x,y,w,h)};
const dot=(col,x,y,r)=>{g.fillStyle=col;g.beginPath();g.arc(x,y,r,0,7);g.fill()};
function draw(t){
 const sky=g.createLinearGradient(0,0,0,450);sky.addColorStop(0,'#070b1c');sky.addColorStop(1,'#1d2a4d');
 box(sky,0,0,800,450);dot('#f6e7c8',650,80,30);
 for(let i=0;i<40;i++){g.globalAlpha=.3+.3*Math.sin(t/500+i);box('#dbe4ff',i*197%800,i*83%220,2,2)}
 g.globalAlpha=1;
 const sx=400+Math.sin(t/4000)*220,sy=215+Math.sin(t/1300)*10;
 g.fillStyle='#030611';g.beginPath();
 for(const[a,b]of[[-130,240],[-90,30],[-100,-90],[-45,-40],[45,-40],[100,-90],[90,30],[130,240]])g.lineTo(sx+a,sy+b);
 g.fill();
 if(t%3500>160){dot('#8d6cff',sx-35,sy+10,7);dot('#8d6cff',sx+35,sy+10,7)}
 g.strokeStyle='#4b5a8c';g.lineWidth=2;
 for(let i=0;i<5;i++){const x=(t*(.04+i*.008)+i*190)%880-40,y=60+i*28+Math.sin(t/400+i)*14,w=Math.sin(t/90+i)*7;g.beginPath();g.moveTo(x-11,y-w);g.lineTo(x,y);g.lineTo(x+11,y-w);g.stroke()}
 for(let i=0;i<9;i++){const x=i*97%800+Math.sin(t/900+i)*18,y=470-(t*(.012+i%3*.006)+i*131)%520;g.globalAlpha=.55;box('#d9883c',x-5,y-7,10,14);box('#ffdc8a',x-2,y-2,4,7);g.globalAlpha=1}
 g.fillStyle='#111a36';
 for(let x=20;x<800;x+=150){const h=120+(x*7%90);g.beginPath();g.moveTo(x,450);g.lineTo(x,450-h);g.quadraticCurveTo(x+35,390-h,x+70,450-h);g.lineTo(x+70,450);g.fill()}
 const cam=Math.max(0,Math.min(L.w-800,p.x-400));g.save();g.translate(-cam,0);
 const[lx,ly]=lampPos(),r=R+Math.sin(t/200)*2;
 const glow=g.createRadialGradient(lx,ly,5,lx,ly,r);glow.addColorStop(0,'#ffd27a77');glow.addColorStop(1,'#ffb84a22');
 dot(glow,lx,ly,r);
 for(const b of L.b){
  if(b.gone||(b.pop&&!b.on))continue;
  const s=solid(b);
  if(b.t=='r')dot('#5b5470',b.x+15,b.y+15,16);
  else if(b.t=='s'){g.fillStyle='#ff5d6c';for(let x=b.x;x<b.x+b.w;x+=10){g.beginPath();g.moveTo(x,360);g.lineTo(x+5,346);g.lineTo(x+10,360);g.fill()}}
  else if(b.t=='g'){box('#5a3826',b.x,b.y,b.w,b.h);box('#3f8f4e',b.x,b.y,b.w,8);for(let x=b.x+3;x<b.x+b.w;x+=9)box('#5fbf6a',x,b.y-3-x%5,2,8)}
  else{const col=b.t=='L'?'#ffb84a':'#9b7bff';g.globalAlpha=s?1:.25;box(col,b.x+1,b.y,18,14);g.globalAlpha=1}
 }
 box('#0d0a1c',40,312,36,48);dot('#0d0a1c',58,312,18);box('#c9785a',49,324,18,36);
 const[ex,ey]=L.ex;box('#0d0a1c',ex-18,ey-48,36,48);dot('#0d0a1c',ex,ey-48,18);box(done?'#ffd27a':'#c9785a',ex-9,ey-36,18,36);
 const x=p.x+8,y=p.y,leg=keys.l||keys.r?Math.sin(t/80)*4:0;
 const now=performance.now(),out=done?Math.min(1,(now-won)/700):0,inn=Math.min(1,(now-born)/700),a=done?1-out:inn,z=.4+.6*a;
 g.save();g.globalAlpha=a;g.translate(x+(done?(ex-x)*out:0),y+28);g.scale(z,z);g.translate(-x,-y-28);
 const f=p.f,limb=(x1,y1,x2,y2,col,w)=>{g.strokeStyle=col;g.lineWidth=w;g.lineCap='round';g.beginPath();g.moveTo(x1,y1);g.lineTo(x2,y2);g.stroke()};
 for(const[c,e]of[['#fff',2.5],[null,0]]){
  limb(x-1,y+20,x-2+leg,y+27,c||'#2b3a67',3.5+e);limb(x+1,y+20,x+2-leg,y+27,c||'#3d5291',3.5+e);
  limb(x,y+13,x-f*5-leg*f*.5,y+19,c||'#c98d62',2.5+e);
  limb(x,y+13,x,y+20,c||'#1fb5a8',8+e);
  limb(x,y+13,x+f*7,y+17,c||'#f2b98a',2.5+e);
  dot(c||'#f2b98a',x,y+5,5.5+e/2);
 }
 g.fillStyle='#2a1a12';g.beginPath();g.arc(x,y+4,6,Math.PI,0);g.fill();box('#2a1a12',x-(f>0?6:-3),y+3,3,5);
 dot('#171333',x+f*2.5,y+5,1.2);
 g.restore();g.save();if(lamp.held)g.globalAlpha=a;
 box('#7a3f24',lx-7,ly,14,5);dot('#ffb84a',lx,ly-4,4);dot('#fff3c4',lx,ly-3,2);
 g.restore();
 g.restore();
 if(done)party(t);
 if(dead)box(`rgba(255,40,70,${dead/80})`,0,0,800,450);
}
const map={ArrowLeft:'l',a:'l',ArrowRight:'r',d:'r',ArrowUp:'j',w:'j',' ':'j',e:'e',r:'x'};
addEventListener('keydown',e=>{const k=map[e.key.length>1?e.key:e.key.toLowerCase()];if(!k||paused)return;e.preventDefault();if(!e.repeat)press(k);keys[k]=true});
addEventListener('keyup',e=>{keys[map[e.key.length>1?e.key:e.key.toLowerCase()]]=false});
addEventListener('blur',()=>keys={});
document.querySelectorAll('[data-k]').forEach(b=>{const k=b.dataset.k;
 b.onpointerdown=e=>{e.preventDefault();keys[k]=true;press(k)};
 b.onpointerup=b.onpointerleave=b.onpointercancel=()=>keys[k]=false});
let last=0,acc=0;
function loop(t){acc+=Math.min(100,t-last);last=t;while(acc>16.6){step();acc-=16.6}draw(t);requestAnimationFrame(loop)}
function show(id){
 paused=id!='game';keys={};if(!paused&&p.x==50)born=performance.now();$('gear').hidden=id=='settings';
 for(const e of document.querySelectorAll('.screen'))e.hidden=e.id!=id;
 for(const e of document.querySelectorAll('.pad'))e.hidden=paused;
 if(id=='levels'){$('grid').innerHTML='';for(let i=0;i<100;i++){const b=document.createElement('button');b.textContent=i<open?i+1:'🔒 '+(i+1);b.disabled=i>=open;b.onclick=()=>{n=i;load();show('game')};$('grid').append(b)}}
}
document.querySelectorAll('[data-go]').forEach(b=>b.onclick=()=>show(b.dataset.go));
$('gear').onclick=()=>show('settings');
$('restart').onclick=()=>{load();show('game')};
$('next').onclick=()=>{if(n<99){n++;load()}else show('levels')};
addEventListener('keydown',e=>{if(e.key=='Escape')show('settings')});
const def={sz:64,op:75,up:10,swap:false,txt:true,snd:true,mus:true};let hud={...def};
try{Object.assign(hud,JSON.parse(localStorage.getItem('diya-hud')))}catch(e){}
function apply(){
 const r=document.documentElement.style;r.setProperty('--sz',hud.sz+'px');r.setProperty('--op',hud.op/100);r.setProperty('--up',hud.up+'px');
 document.body.classList.toggle('swap',hud.swap);msg.hidden=!hud.txt;
 for(const k in def)$(k)[typeof def[k]=='boolean'?'checked':'value']=hud[k];
 try{localStorage.setItem('diya-hud',JSON.stringify(hud))}catch(e){}
}
for(const k in def)$(k).oninput=e=>{hud[k]=typeof def[k]=='boolean'?e.target.checked:+e.target.value;apply()};
$('wipe').onclick=e=>{const b=e.target;if(!b.dataset.sure){b.dataset.sure=1;b.textContent='Pakka? Dobara dabayein';setTimeout(()=>{delete b.dataset.sure;b.textContent='Progress reset (Level 1)'},3000);return}
 delete b.dataset.sure;b.textContent='Progress reset (Level 1)';open=1;n=0;try{localStorage.setItem('los-open',1)}catch(x){}load();show('menu')};
$('def').onclick=()=>{hud={...def};apply()};
n=open-1;load();apply();show('menu');requestAnimationFrame(loop);
</script>
</body>
</html>
