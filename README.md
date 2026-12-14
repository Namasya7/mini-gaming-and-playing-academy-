
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Games Academy</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#faf7ff;color:#403653;font-family:Arial,sans-serif}
header{text-align:center;padding:30px 15px;background:linear-gradient(120deg,#e9ddff,#ffe4f0)}
header h1{font-size:clamp(28px,5vw,43px);margin:0}
header p{margin:10px 0 0}
nav{display:flex;justify-content:center;gap:9px;padding:15px;flex-wrap:wrap}
nav button,.btn{border:0;border-radius:13px;padding:12px 18px;background:#e8ddfa;color:#493967;font-weight:bold;cursor:pointer}
nav button.active,.btn.primary{background:#8b70bd;color:white}
main{max-width:1100px;margin:auto;padding:10px 15px 40px}
.section{display:none}.section.active{display:block}
h2{text-align:center}
.intro{text-align:center;color:#756987}
.game-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px;margin-top:24px}
.game-card{background:white;border:2px solid #eee5fb;border-radius:19px;padding:20px;text-align:center;box-shadow:0 5px 15px #6040800d}
.emoji{font-size:38px}
.game-card h3{margin:10px 0 7px}
.game-card p{font-size:14px;color:#796f86;min-height:34px}
.game-card button{width:100%;background:#947bc4;color:white;border:0;border-radius:12px;padding:11px;cursor:pointer;font-weight:bold}
#gameArea{display:none;background:white;border:2px solid #eadff8;border-radius:20px;padding:20px;margin-top:24px;text-align:center}
#gameArea h2{margin-top:10px}
.back{background:#eee6f8;color:#493967;border:0;border-radius:10px;padding:9px 15px;font-weight:bold;cursor:pointer}
.status{font-weight:bold;margin:14px 0;min-height:24px}
.board{margin:16px auto;display:grid;justify-content:center;gap:5px}
.cell{border:0;border-radius:9px;background:#eee7fa;color:#493967;font-weight:bold;display:flex;align-items:center;justify-content:center;cursor:pointer}
.tic{grid-template-columns:repeat(3,min(23vw,75px))}
.tic .cell{width:min(23vw,75px);height:min(23vw,75px);font-size:30px}
.connect{grid-template-columns:repeat(7,min(11vw,48px));gap:5px;background:#8b70bd;padding:8px;border-radius:14px;width:max-content}
.connect .cell{width:min(11vw,48px);height:min(11vw,48px);border-radius:50%;background:white;font-size:24px}
.memory{grid-template-columns:repeat(4,min(18vw,70px))}
.memory .cell{width:min(18vw,70px);height:min(18vw,70px);font-size:28px}
.wordgrid{grid-template-columns:repeat(8,min(9vw,42px));gap:3px}
.wordgrid .cell{width:min(9vw,42px);height:min(9vw,42px);font-size:16px;padding:0}
.wordgrid .cell.found{background:#bfe7ce;color:#245c39}
.molegrid{grid-template-columns:repeat(3,min(23vw,85px));gap:9px}
.molegrid .cell{width:min(23vw,85px);height:min(23vw,85px);font-size:34px}
#snakeCanvas{width:min(90vw,360px);height:min(90vw,360px);background:#f1eafa;border:5px solid #d8c8ef;border-radius:12px;display:block;margin:15px auto}
.dpad{display:grid;grid-template-columns:repeat(3,48px);gap:5px;justify-content:center;margin:12px auto}
.dpad button{border:0;border-radius:9px;background:#e9def9;padding:12px;font-size:18px}
.hangword{font-size:28px;letter-spacing:8px;margin:20px}
.letters{display:flex;justify-content:center;flex-wrap:wrap;gap:6px;max-width:420px;margin:auto}
.letters button{border:0;border-radius:8px;background:#e9def9;padding:9px 12px;font-weight:bold;cursor:pointer}
.letters button:disabled{opacity:.3}
.learn-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px;margin-top:20px}
.lesson,.about-card{background:white;border:1px solid #eadff8;border-radius:16px;padding:19px}
.lesson h3{margin:0 0 9px}
.lesson p{font-size:14px;line-height:1.6;color:#655b73}
.lesson strong{color:#7255a5}
.chessboard{display:grid;grid-template-columns:repeat(8,min(10.8vw,52px));width:max-content;margin:16px auto;border:4px solid #725c91}
.chesssq{width:min(10.8vw,52px);height:min(10.8vw,52px);border:0;border-radius:0;font-size:min(8vw,38px);padding:0;cursor:pointer}
.light{background:#f4e9d8}.dark{background:#a889a2}
.chesssq.selected{outline:4px solid #f3b5d1;outline-offset:-4px}
.chesssq.legal{box-shadow:inset 0 0 0 4px #8fc49c}
.dots{display:grid;grid-template-columns:repeat(4,1fr);width:min(90vw,360px);margin:20px auto}
.dotcell{height:78px;position:relative}
.dot{position:absolute;width:11px;height:11px;background:#594773;border-radius:50%;z-index:2;left:50%;top:50%;transform:translate(-50%,-50%)}
.edge{position:absolute;border:0;background:#e9def9;padding:0;border-radius:5px;cursor:pointer;z-index:1}
.edge.h{height:8px;width:100%;top:50%;left:0;transform:translateY(-50%)}
.edge.v{width:8px;height:100%;left:50%;top:0;transform:translateX(-50%)}
.edge.on{background:#8b70bd}
.boxfill{position:absolute;inset:7px;background:#f8d9e9;pointer-events:none}
.about-wrap{max-width:750px;margin:20px auto;display:grid;gap:16px}
.about-card{text-align:center;line-height:1.7}
.about-card .big{font-size:48px}
.feedback{text-align:left}
.feedback textarea{width:100%;min-height:100px;border:2px solid #e6dafa;border-radius:12px;padding:12px;font:inherit;resize:vertical}
.feedback input{width:100%;border:2px solid #e6dafa;border-radius:12px;padding:12px;font:inherit;margin:8px 0}
.feedback label{font-weight:bold}
.small{font-size:13px;color:#82768f}
footer{text-align:center;padding:20px;color:#9386a4;font-size:13px}
@media(max-width:500px){main{padding:8px 10px 35px}#gameArea{padding:13px}.lesson{padding:15px}}
</style>
</head>
<body>

<header>
<h1>🎀 Mini Games Academy</h1>
<p>Play, practise and learn how to win!</p>
</header>

<nav>
<button class="active" onclick="showSection('play',this)">🎮 PLAY GAMES</button>
<button onclick="showSection('learn',this)">🏆 LEARN TO WIN</button>
<button onclick="showSection('about',this)">💜 ABOUT ME</button>
</nav>

<main>
<section id="play" class="section active">
<h2>Choose a Game!</h2>
<p class="intro">Pick a game and have fun. No downloads, no accounts, just play!</p>
<div class="game-grid" id="gameGrid"></div>
<div id="gameArea">
<button class="back" onclick="closeGame()">← Back to games</button>
<div id="gameContent"></div>
</div>
</section>

<section id="learn" class="section">
<h2>🏆 Learn to Win</h2>
<p class="intro">Simple tips and strategies to help you play smarter.</p>
<div class="learn-grid" id="learnGrid"></div>
</section>

<section id="about" class="section">
<h2>💜 About Me</h2>
<div class="about-wrap">
<div class="about-card">
<div class="big">🎀</div>
<h2>Hi! I'm Namasya!</h2>
<p>I love making websites and enjoy bringing my creative ideas to life. I also love reading books, especially <em>Diary of a Wimpy Kid</em> and <em>Geronimo Stilton</em>.</p>
<p>When I'm not busy creating websites, I enjoy playing with my cats, Ginger and Leo. I also love playing Xbox games like Minecraft and Roblox.</p>
<p>I made Mini Games Academy because I enjoy games and wanted to create a place where everyone can play and learn how to win!</p>
<h3>I hope you enjoy playing and learning! 🎮💜</h3>
</div>

<div class="about-card feedback">
<h2>💌 Which game do you like?</h2>
<p>Tell me your favourite game! I'd love to hear your answer.</p>
<form onsubmit="sendFeedback(event)">
<label for="visitorName">Your name (optional)</label>
<input id="visitorName" maxlength="40" placeholder="Enter your name">
<label for="favouriteGame">Which game do you like?</label>
<textarea id="favouriteGame" maxlength="500" required placeholder="I like..."></textarea>
<button class="btn primary" type="submit">Send my answer 💌</button>
<p class="small">Your email app will open with your answer ready to send.</p>
</form>
</div>
</div>
</section>
</main>
<footer>Made with 💜 for game lovers</footer>

<script>
const games=[
["Tic-Tac-Toe","❌","Get three in a row to win.",ticTacToe],
["Connect Four","🔴","Connect four discs in a line.",connectFour],
["Memory Match","🧠","Find all matching pairs.",memoryGame],
["Snake","🐍","Eat the food and grow longer.",snakeGame],
["Chess","♟️","Move your pieces and checkmate.",chessGame],
["Hangman","🔤","Guess the hidden word.",hangmanGame],
["Word Search","🔎","Find hidden words in the grid.",wordSearch],
["Whack-a-Mole","🐹","Tap the mole before it moves.",whackMole],
["Dots and Boxes","🔵","Join dots, complete boxes and score.",dotsBoxes]
];

const lessons=[
["Tic-Tac-Toe","❌",["Take the centre when you can.","Look for two of your symbols in a row.","Block your opponent when they have two in a row.","Try to create two winning chances at once."]],
["Connect Four","🔴",["Look for chances to make four in a row.","Watch for your opponent's possible winning move.","The centre columns give you more opportunities.","Think about what your move allows next."]],
["Memory Match","🧠",["Remember the position of every card you reveal.","Try to remember cards by rows or groups.","Take your time instead of clicking randomly.","Match pairs as soon as you remember their locations."]],
["Snake","🐍",["Avoid turning too close to your own tail.","Plan a path before moving into a corner.","Keep space around your snake.","Stay calm as the snake gets longer."]],
["Chess","♟️",["Protect your king at all times.","Develop your knights and bishops early.","Try to control the centre of the board.","Do not leave pieces undefended.","Think about your opponent's next move."]],
["Hangman","🔤",["Start by guessing common vowels.","Try common letters like R, S, T, L and N.","Look at the length of the word for clues.","Avoid guessing the same letter twice."]],
["Word Search","🔎",["Read the word list before searching.","Check rows from left to right and right to left.","Look vertically and diagonally too.","Cross off each word after you find it."]],
["Whack-a-Mole","🐹",["Keep your eyes on the whole board.","Tap the mole as soon as it appears.","Use quick, accurate taps.","Don't tap empty holes."]],
["Dots and Boxes","🔵",["Avoid making a line that gives your opponent a box.","Look for boxes with only one missing side.","Complete a box whenever you can.","Sometimes you may need to give away one box to win a longer chain."]],
["Ludo","🎲",["Try to move different tokens out of your home.","Keep an eye on nearby opponent tokens.","Use safe squares when possible.","Think before moving a token into danger."]],
["Snakes & Ladders","🪜",["A ladder moves you forward, so enjoy the shortcut.","Watch out for snakes that send you backwards.","You cannot control the dice, so stay patient.","Keep playing until you reach the final square."]],
["Rock Paper Scissors","✊",["Rock beats scissors.","Scissors beat paper.","Paper beats rock.","Try not to repeat the same choice every round."]]
];

function showSection(id,btn){
stopTimers();
document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
document.getElementById(id).classList.add("active");
document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
btn.classList.add("active");
closeGame();
}
function sendFeedback(e){
e.preventDefault();
let name=document.getElementById("visitorName").value.trim()||"A visitor";
let answer=document.getElementById("favouriteGame").value.trim();
if(!answer)return;
let subject=encodeURIComponent("Mini Games Academy - Favourite Game");
let body=encodeURIComponent("Name: "+name+"\n\nFavourite game / feedback:\n"+answer);
location.href="mailto:nehabhakhda@gmail.com?subject="+subject+"&body="+body;
}
function closeGame(){
stopTimers();
document.getElementById("gameArea").style.display="none";
document.getElementById("gameContent").innerHTML="";
document.getElementById("gameGrid").style.display="grid";
}
function openGame(name){
stopTimers();
document.getElementById("gameGrid").style.display="none";
document.getElementById("gameArea").style.display="block";
document.getElementById("gameContent").innerHTML="";
document.getElementById("gameContent").innerHTML="<h2>"+name+"</h2>";
games.find(g=>g[0]===name)[3]();
document.getElementById("gameArea").scrollIntoView({behavior:"smooth",block:"start"});
}
let timers=[];
function later(fn,ms){let t=setInterval(fn,ms);timers.push(t);return t}
function stopTimers(){timers.forEach(clearInterval);timers=[]}
function say(txt){let s=document.getElementById("status");if(s)s.textContent=txt}
function status(){let d=document.createElement("div");d.id="status";d.className="status";document.getElementById("gameContent").appendChild(d);return d}
function button(txt,fn){let b=document.createElement("button");b.className="btn";b.textContent=txt;b.onclick=fn;return b}
function add(el){document.getElementById("gameContent").appendChild(el);return el}
function makeGrid(cls){let g=document.createElement("div");g.className="board "+cls;return add(g)}

games.forEach(g=>{
let card=document.createElement("div");card.className="game-card";
card.innerHTML='<div class="emoji">'+g[1]+'</div><h3>'+g[0]+'</h3><p>'+g[2]+'</p>';
let b=document.createElement("button");b.textContent="Play Now";b.onclick=()=>openGame(g[0]);card.appendChild(b);
document.getElementById("gameGrid").appendChild(card);
});
lessons.forEach(l=>{
let card=document.createElement("div");card.className="lesson";
card.innerHTML="<h3>"+l[1]+" "+l[0]+"</h3>"+l[2].map((tip,i)=>"<p><strong>Tip "+(i+1)+":</strong> "+tip+"</p>").join("");
document.getElementById("learnGrid").appendChild(card);
});

// TIC TAC TOE
function ticTacToe(){
let board=Array(9).fill(""),turn="X",over=false;
let g=makeGrid("tic"),st=status();
function win(p){return [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]].some(a=>a.every(i=>board[i]===p))}
function draw(){
g.innerHTML="";
board.forEach((v,i)=>{let b=document.createElement("button");b.className="cell";b.textContent=v;b.onclick=()=>move(i);g.appendChild(b)});
}
function move(i){
if(over||board[i])return;
board[i]=turn;
if(win(turn)){over=true;st.textContent=turn+" wins! 🎉"}
else if(board.every(Boolean)){over=true;st.textContent="It's a draw!"}
else{turn=turn==="X"?"O":"X";st.textContent=turn+"'s turn"}
draw();
}
st.textContent="X's turn";draw();add(button("Restart",ticTacToe));
}

// CONNECT FOUR
function connectFour(){
let a=Array.from({length:6},()=>Array(7).fill(""));
let turn="R",over=false,g=makeGrid("connect"),st=status();
function won(r,c,p){
for(let [dr,dc] of [[0,1],[1,0],[1,1],[1,-1]]){
let n=1;
for(let d of [-1,1]){let rr=r+dr*d,cc=c+dc*d;while(rr>=0&&rr<6&&cc>=0&&cc<7&&a[rr][cc]===p){n++;rr+=dr*d;cc+=dc*d}}
if(n>=4)return true;
}return false;
}
function draw(){
g.innerHTML="";
for(let r=0;r<6;r++)for(let c=0;c<7;c++){
let b=document.createElement("button");b.className="cell";b.textContent=a[r][c]==="R"?"🔴":a[r][c]==="Y"?"🟡":"";
b.onclick=()=>drop(c);g.appendChild(b);
}
}
function drop(c){
if(over)return;
let r=5;while(r>=0&&a[r][c])r--;
if(r<0)return;
a[r][c]=turn;
if(won(r,c,turn)){over=true;st.textContent=(turn==="R"?"Red":"Yellow")+" wins! 🎉"}
else if(a.every(row=>row.every(Boolean))){over=true;st.textContent="It's a draw!"}
else{turn=turn==="R"?"Y":"R";st.textContent=(turn==="R"?"Red":"Yellow")+"'s turn"}
draw();
}
st.textContent="Red's turn";draw();add(button("Restart",connectFour));
}

// MEMORY MATCH
function memoryGame(){
let icons=["🍓","🐱","🌸","🦋","🍰","🐼","🌈","🐸"];
let deck=[...icons,...icons].sort(()=>Math.random()-.5);
let open=[],matched=[],moves=0,locked=false;
let g=makeGrid("memory"),st=status();
function draw(){
g.innerHTML="";
deck.forEach((v,i)=>{
let b=document.createElement("button");b.className="cell";
b.textContent=matched.includes(i)||open.includes(i)?v:"?";
b.onclick=()=>flip(i);g.appendChild(b);
});
st.textContent="Moves: "+moves+" | Pairs: "+matched.length/2+"/8";
}
function flip(i){
if(locked||matched.includes(i)||open.includes(i))return;
open.push(i);draw();
if(open.length===2){
moves++;
if(deck[open[0]]===deck[open[1]]){matched.push(...open);open=[];draw();if(matched.length===16)st.textContent="You found every pair! 🎉"}
else{locked=true;setTimeout(()=>{open=[];locked=false;draw()},700)}
}
}
draw();add(button("Restart",memoryGame));
}

// SNAKE
function snakeGame(){
let canvas=document.createElement("canvas");canvas.id="snakeCanvas";canvas.width=360;canvas.height=360;add(canvas);
let ctx=canvas.getContext("2d"),snake=[{x:8,y:8},{x:7,y:8},{x:6,y:8}],dir={x:1,y:0},next={x:1,y:0};
let food={x:13,y:10},score=0,dead=false,st=status();
function placeFood(){do{food={x:Math.floor(Math.random()*18),y:Math.floor(Math.random()*18)}}while(snake.some(p=>p.x===food.x&&p.y===food.y))}
function draw(){
ctx.clearRect(0,0,360,360);ctx.fillStyle="#f3eafa";ctx.fillRect(0,0,360,360);
ctx.fillStyle="#ef9fc4";ctx.fillRect(food.x*20,food.y*20,20,20);
snake.forEach((p,i)=>{ctx.fillStyle=i===0?"#72549f":"#a88bd0";ctx.fillRect(p.x*20+1,p.y*20+1,18,18)});
}
function tick(){
if(dead)return;dir=next;
let h={x:snake[0].x+dir.x,y:snake[0].y+dir.y};
if(h.x<0||h.y<0||h.x>=18||h.y>=18||snake.some((p,i)=>i>0&&p.x===h.x&&p.y===h.y)){dead=true;st.textContent="Game over! Score: "+score;return}
snake.unshift(h);
if(h.x===food.x&&h.y===food.y){score++;placeFood()}else snake.pop();
st.textContent="Score: "+score;draw();
}
function change(x,y){if(x!==-dir.x||y!==-dir.y)next={x,y}}
let keyHandler=e=>{
if(!document.getElementById("snakeCanvas"))return;
if(e.key==="ArrowUp"){e.preventDefault();change(0,-1)}
if(e.key==="ArrowDown"){e.preventDefault();change(0,1)}
if(e.key==="ArrowLeft"){e.preventDefault();change(-1,0)}
if(e.key==="ArrowRight"){e.preventDefault();change(1,0)}
};
document.addEventListener("keydown",keyHandler);
let d=document.createElement("div");d.className="dpad";
[["⬆️",0,-1],["⬅️",-1,0],["⬇️",0,1],["➡️",1,0]].forEach(([t,x,y])=>{let b=document.createElement("button");b.textContent=t;b.onclick=()=>change(x,y);d.appendChild(b)});
add(d);st.textContent="Score: 0";draw();later(tick,130);add(button("Restart",snakeGame));
}

// HANGMAN
function hangmanGame(){
let words=["GARDEN","RAINBOW","PLANET","FLOWER","CASTLE","PUZZLE","BUTTERFLY","SUNSHINE"];
let word=words[Math.floor(Math.random()*words.length)],guessed=[],wrong=0,over=false;
let st=status(),pic=document.createElement("div"),w=document.createElement("div"),letters=document.createElement("div");
pic.style.fontSize="40px";w.className="hangword";letters.className="letters";
add(pic);add(w);add(letters);
function draw(){
pic.textContent=["😊","😐","😟","😣","😵","💀"][Math.min(wrong,5)];
w.textContent=word.split("").map(x=>guessed.includes(x)?x:"_").join(" ");
letters.innerHTML="";
"ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("").forEach(x=>{let b=document.createElement("button");b.textContent=x;b.disabled=guessed.includes(x)||over;b.onclick=()=>guess(x);letters.appendChild(b)});
if(word.split("").every(x=>guessed.includes(x))){over=true;st.textContent="You guessed it! 🎉"}
else if(wrong>=6){over=true;st.textContent="The word was "+word}
else st.textContent="Wrong guesses: "+wrong+"/6";
}
function guess(x){if(over)return;guessed.push(x);if(!word.includes(x))wrong++;draw()}
draw();add(button("New word",hangmanGame));
}

// WORD SEARCH
function wordSearch(){
let words=["CAT","SUN","MOON","STAR","TREE","CAKE"],n=8;
let grid=Array.from({length:n},()=>Array(n).fill(""));
words.forEach(word=>{
let placed=false;
for(let tries=0;tries<300&&!placed;tries++){
let dir=Math.random()<.5?[0,1]:[1,0],r=Math.floor(Math.random()*n),c=Math.floor(Math.random()*n);
if(r+dir[0]*(word.length-1)>=n||c+dir[1]*(word.length-1)>=n)continue;
let ok=true;
for(let k=0;k<word.length;k++)if(grid[r+dir[0]*k][c+dir[1]*k]&&grid[r+dir[0]*k][c+dir[1]*k]!==word[k])ok=false;
if(ok){for(let k=0;k<word.length;k++)grid[r+dir[0]*k][c+dir[1]*k]=word[k];placed=true}
}
});
for(let r=0;r<n;r++)for(let c=0;c<n;c++)if(!grid[r][c])grid[r][c]="ABCDEFGHIJKLMNOPQRSTUVWXYZ"[Math.floor(Math.random()*26)];
let found=[],selected=[],g=makeGrid("wordgrid"),st=status(),list=document.createElement("p");
list.className="words";add(list);
function draw(){
g.innerHTML="";
grid.flat().forEach((letter,i)=>{
let b=document.createElement("button");b.className="cell";b.textContent=letter;
if(selected.includes(i))b.classList.add("found");
b.onclick=()=>pick(i);g.appendChild(b);
});
list.innerHTML="<b>Find these words:</b><br>"+words.map(w=>found.includes(w)?"✅ "+w:"🔎 "+w).join("　");
st.textContent="Found: "+found.length+"/"+words.length;
}
function pick(i){
if(found.length===words.length)return;
selected.push(i);
let row=Math.floor(i/n),col=i%n;
let candidates=[];
for(let [dr,dc] of [[0,1],[0,-1],[1,0],[-1,0]]){
let letters="";
for(let k=0;k<8;k++){let rr=row+dr*k,cc=col+dc*k;if(rr<0||rr>=n||cc<0||cc>=n)break;letters+=grid[rr][cc];}
candidates.push(letters);
}
let match=words.find(w=>!found.includes(w)&&candidates.some(x=>x.startsWith(w)));
if(match){found.push(match);selected=[]}
else if(selected.length>=2)selected=[];
draw();
if(found.length===words.length)st.textContent="You found every word! 🎉";
}
draw();add(button("New puzzle",wordSearch));
}

// WHACK A MOLE
function whackMole(){
let score=0,time=30,active=-1,over=false;
let st=status(),g=makeGrid("molegrid");
let clock=status();
function draw(){
g.innerHTML="";
for(let i=0;i<9;i++){
let b=document.createElement("button");b.className="cell";b.textContent=i===active?"🐹":"🕳️";
b.onclick=()=>{if(over||i!==active)return;score++;active=-1;draw();st.textContent="Score: "+score};
g.appendChild(b);
}
}
st.textContent="Score: 0";clock.textContent="Time: 30 seconds";
draw();
later(()=>{
if(over)return;
active=Math.floor(Math.random()*9);draw();
},750);
later(()=>{
time--;clock.textContent="Time: "+time+" seconds";
if(time<=0){over=true;active=-1;draw();clock.textContent="Time's up!";st.textContent="Final score: "+score+" 🎉";stopTimers()}
},1000);
add(button("Restart",whackMole));
}

// DOTS AND BOXES
function dotsBoxes(){
const n=4;
let h=Array.from({length:n},()=>Array(n-1).fill(""));
let v=Array.from({length:n-1},()=>Array(n).fill(""));
let boxes=Array.from({length:n-1},()=>Array(n-1).fill(""));
let turn=1,score=[0,0],over=false,root=document.createElement("div"),st=status();
root.className="dots";add(root);
function draw(){
root.innerHTML="";
for(let r=0;r<n;r++)for(let c=0;c<n;c++){
let cell=document.createElement("div");cell.className="dotcell";
if(c<n-1){let b=document.createElement("button");b.className="edge h"+(h[r][c]?" on":"");b.onclick=()=>play("h",r,c);cell.appendChild(b)}
if(r<n-1){let b=document.createElement("button");b.className="edge v"+(v[r][c]?" on":"");b.onclick=()=>play("v",r,c);cell.appendChild(b)}
if(r<n-1&&c<n-1&&boxes[r][c]){let fill=document.createElement("div");fill.className="boxfill";fill.textContent=boxes[r][c]===1?"1":"2";fill.style.display="flex";fill.style.alignItems="center";fill.style.justifyContent="center";cell.appendChild(fill)}
let dot=document.createElement("div");dot.className="dot";cell.appendChild(dot);
root.appendChild(cell);
}
st.textContent="Player "+turn+"'s turn | Player 1: "+score[0]+" | Player 2: "+score[1];
}
function play(type,r,c){
if(over)return;
let lines=type==="h"?h:v;
if(lines[r][c])return;
lines[r][c]=turn;
let gained=0;
for(let [br,bc] of (type==="h"?[[r-1,c],[r,c]]:[[r,c-1],[r,c]])){
if(br>=0&&br<n-1&&bc>=0&&bc<n-1&&!boxes[br][bc]&&h[br][bc]&&h[br+1][bc]&&v[br][bc]&&v[br][bc+1]){
boxes[br][bc]=turn;gained++;
}
}
score[turn-1]+=gained;
if(boxes.flat().every(Boolean)){over=true;draw();st.textContent=score[0]===score[1]?"It's a draw!": "Player "+(score[0]>score[1]?1:2)+" wins! 🎉";return}
if(!gained)turn=turn===1?2:1;
draw();
}
draw();add(button("Restart",dotsBoxes));
}

// CHESS
function chessGame(){
const icons={wK:"♔",wQ:"♕",wR:"♖",wB:"♗",wN:"♘",wP:"♙",bK:"♚",bQ:"♛",bR:"♜",bB:"♝",bN:"♞",bP:"♟"};
let board=[
["bR","bN","bB","bQ","bK","bB","bN","bR"],
["bP","bP","bP","bP","bP","bP","bP","bP"],
["","","","","","","",""],["","","","","","","",""],
["","","","","","","",""],["","","","","","","",""],
["wP","wP","wP","wP","wP","wP","wP","wP"],
["wR","wN","wB","wQ","wK","wB","wN","wR"]
];
let turn="w",selected=null,legal=[],over=false,ep=null;
let g=document.createElement("div");g.className="chessboard";add(g);
let st=status();
function inside(r,c){return r>=0&&r<8&&c>=0&&c<8}
function copy(b){return b.map(row=>row.slice())}
function attacked(b,r,c,by){
for(let rr=0;rr<8;rr++)for(let cc=0;cc<8;cc++){
let p=b[rr][cc];if(!p||p[0]!==by)continue;
let type=p[1],dr=r-rr,dc=c-cc;
if(type==="P"&&Math.abs(dc)===1&&dr===(by==="w"?-1:1))return true;
if(type==="N"&&((Math.abs(dr)===2&&Math.abs(dc)===1)||(Math.abs(dr)===1&&Math.abs(dc)===2)))return true;
if(type==="K"&&Math.max(Math.abs(dr),Math.abs(dc))===1)return true;
if(type==="R"&&(dr===0||dc===0)||type==="B"&&Math.abs(dr)===Math.abs(dc)||type==="Q"&&(dr===0||dc===0||Math.abs(dr)===Math.abs(dc))){
let steps=Math.max(Math.abs(dr),Math.abs(dc)),sr=Math.sign(dr),sc=Math.sign(dc),clear=true;
for(let k=1;k<steps;k++)if(b[rr+sr*k][cc+sc*k])clear=false;
if(clear)return true;
}
}
return false;
}
function kingInCheck(b,color){
for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(b[r][c]===color+"K")return attacked(b,r,c,color==="w"?"b":"w");
return true;
}
function pseudo(r,c,b,epSquare){
let p=b[r][c],out=[],color=p[0],t=p[1],enemy=color==="w"?"b":"w";
function addMove(rr,cc){if(inside(rr,cc)&&(!b[rr][cc]||b[rr][cc][0]!==color))out.push([rr,cc])}
if(t==="P"){
let d=color==="w"?-1:1,start=color==="w"?6:1;
if(inside(r+d,c)&&!b[r+d][c]){
out.push([r+d,c]);
if(r===start&&!b[r+2*d][c])out.push([r+2*d,c]);
}
for(let dc of [-1,1]){
let rr=r+d,cc=c+dc;
if(inside(rr,cc)&&b[rr][cc]&&b[rr][cc][0]===enemy)out.push([rr,cc]);
if(epSquare&&epSquare[0]===rr&&epSquare[1]===cc)out.push([rr,cc]);
}
}else if(t==="N"){
for(let [dr,dc] of [[2,1],[2,-1],[-2,1],[-2,-1],[1,2],[1,-2],[-1,2],[-1,-2]])addMove(r+dr,c+dc);
}else if(t==="K"){
for(let dr=-1;dr<=1;dr++)for(let dc=-1;dc<=1;dc++)if(dr||dc)addMove(r+dr,c+dc);
}else{
let dirs=t==="R"?[[1,0],[-1,0],[0,1],[0,-1]]:t==="B"?[[1,1],[1,-1],[-1,1],[-1,-1]]:[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]];
for(let [dr,dc] of dirs){let rr=r+dr,cc=c+dc;while(inside(rr,cc)){if(b[rr][cc]){if(b[rr][cc][0]!==color)out.push([rr,cc]);break}out.push([rr,cc]);rr+=dr;cc+=dc}}
}
return out;
}
function movesFor(r,c){
let p=board[r][c];if(!p)return [];
let candidates=pseudo(r,c,board,ep),out=[];
candidates.forEach(([rr,cc])=>{
let b=copy(board);b[rr][cc]=b[r][c];b[r][c]="";
if(p[1]==="P"&&ep&&rr===ep[0]&&cc===ep[1]&&!board[rr][cc])b[rr+(p[0]==="w"?1:-1)][cc]="";
if(!kingInCheck(b,p[0]))out.push([rr,cc]);
});
if(p[1]==="K"&&!kingInCheck(board,p[0])){
let row=p[0]==="w"?7:0,enemy=p[0]==="w"?"b":"w";
if(r===row&&c===4){
if(board[row][7]===p[0]+"R"&&!board[row][5]&&!board[row][6]&&!attacked(board,row,5,enemy)&&!attacked(board,row,6,enemy))out.push([row,6]);
if(board[row][0]===p[0]+"R"&&!board[row][1]&&!board[row][2]&&!board[row][3]&&!attacked(board,row,3,enemy)&&!attacked(board,row,2,enemy))out.push([row,2]);
}
}
return out;
}
function allMoves(color){
let result=[];
for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(board[r][c]&&board[r][c][0]===color)for(let m of movesFor(r,c))result.push([r,c,m[0],m[1]]);
return result;
}
function draw(){
g.innerHTML="";
for(let r=0;r<8;r++)for(let c=0;c<8;c++){
let b=document.createElement("button");b.className="chesssq "+((r+c)%2?"dark":"light");
b.textContent=icons[board[r][c]]||"";
if(selected&&selected[0]===r&&selected[1]===c)b.classList.add("selected");
if(legal.some(m=>m[0]===r&&m[1]===c))b.classList.add("legal");
b.onclick=()=>clickSquare(r,c);g.appendChild(b);
}
}
function clickSquare(r,c){
if(over)return;
if(selected&&legal.some(m=>m[0]===r&&m[1]===c)){movePiece(selected[0],selected[1],r,c);return}
if(board[r][c]&&board[r][c][0]===turn){selected=[r,c];legal=movesFor(r,c)}
else{selected=null;legal=[]}
draw();
}
function movePiece(r,c,rr,cc){
let p=board[r][c],target=board[rr][cc],oldEp=ep;
board[rr][cc]=p;board[r][c]="";
if(p[1]==="P"&&oldEp&&rr===oldEp[0]&&cc===oldEp[1]&&!target)board[rr+(p[0]==="w"?1:-1)][cc]="";
if(p[1]==="K"&&Math.abs(cc-c)===2){if(cc===6){board[rr][5]=board[rr][7];board[rr][7]=""}else{board[rr][3]=board[rr][0];board[rr][0]=""}}
ep=p[1]==="P"&&Math.abs(rr-r)===2?[(rr+r)/2,c]:null;
if(p[1]==="P"&&(rr===0||rr===7)){
let choice=prompt("Promote your pawn: Q (queen), R (rook), B (bishop), N (knight)","Q");
let type=(choice||"Q").toUpperCase();if(!["Q","R","B","N"].includes(type))type="Q";
board[rr][cc]=p[0]+type;
}
turn=turn==="w"?"b":"w";selected=null;legal=[];
let check=kingInCheck(board,turn),moves=allMoves(turn);
if(!moves.length){over=true;st.textContent=check?(turn==="w"?"White":"Black")+" is checkmated! "+(turn==="w"?"Black":"White")+" wins! 🎉":"Stalemate! It's a draw."}
else st.textContent=(turn==="w"?"White":"Black")+"'s turn"+(check?" — CHECK!":"");
draw();
}
st.textContent="White's turn. Tap a piece, then its destination.";
draw();
add(button("Restart Chess",chessGame));
}

// LEARN SECTION is created above from lesson data.
</script>
</body>
</html>
