# Mini-Quiz
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Quiz-Rusli</title>
<style>
:root {
  --bg1: #050617;
  --bg2: #0a1a40;
  --card: rgba(7,16,52,0.8);
  --text: #E6F7FF;
  --primary: #00E5FF;
  --secondary: #7EFFC6;
  --danger: #FF6B6B;
}

/* Tema Terang */
body.light {
  --bg1: #F9FAFB;
  --bg2: #E0E7FF;
  --card: rgba(255,255,255,0.9);
  --text: #1E293B;
  --primary: #0077FF;
  --secondary: #00BFA6;
  --danger: #E63946;
}

/* Tema Cyber Neon */
body.cyber {
  --bg1: #1a0033;
  --bg2: #390073;
  --card: rgba(30,0,70,0.8);
  --text: #F3E8FF;
  --primary: #FF00FF;
  --secondary: #00FFFF;
  --danger: #FF4C4C;
}

/* Tema Forest Green */
body.forest {
  --bg1: #002b20;
  --bg2: #004d40;
  --card: rgba(0, 51, 35, 0.85);
  --text: #e8f5e9;
  --primary: #00e676;
  --secondary: #80cbc4;
  --danger: #ff5252;
}

/* Tema Ocean */
body.ocean {
  --card: rgba(0,0,50,0.6);
  --text: #E0F7FA;
  --primary: #00BFFF;
  --secondary: #80DEEA;
  --danger: #FF6B6B;
}

/* Tema Space */
body.space {
  --card: rgba(10,0,30,0.7);
  --text: #F3E8FF;
  --primary: #AA00FF;
  --secondary: #00FFFF;
  --danger: #FF4C4C;
}

/* Tema Sunset */
body.sunset {
  --card: rgba(50,20,0,0.7);
  --text: #FFF3E0;
  --primary: #FF6F00;
  --secondary: #FFB74D;
  --danger: #FF5252;
}

/* Tema Desert */
body.desert {
  --card: rgba(150,100,50,0.7);
  --text: #FFF8E1;
  --primary: #FF9800;
  --secondary: #FFD54F;
  --danger: #FF5252;
}

body {
  font-family: Poppins, sans-serif;
  color: var(--text);
  margin: 0;
  min-height: 100vh;
  overflow-x: hidden;
  transition: background 0.6s, color 0.6s;
  background-position: center center;
  background-repeat: no-repeat;
  background-size: cover;
}

.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  backdrop-filter: blur(3px);
  background: var(--card);
  transition: background 0.4s;
  padding: 20px;
  box-sizing: border-box;
  border-left: 2px solid var(--primary);
  border-right: 2px solid var(--primary);
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 10px;
}

#themeBtn {
  background: transparent;
  border: 1px solid var(--primary);
  color: var(--primary);
  font-size: 14px;
  padding: 6px 12px;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.3s;
}
#themeBtn:hover {
  background: var(--primary);
  color: #000;
}

main {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

footer {
  margin-top: auto;
  text-align: center;
  padding-top: 10px;
}

button {
  padding: 10px 15px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  margin: 5px;
  transition: background-color 0.4s, color 0.4s, transform 0.2s;
}
button:hover { transform: scale(1.05); }

button.primary {
  background: var(--primary);
  color: #021028;
}

button.secondary {
  background: transparent;
  color: var(--secondary);
  border: 1px solid var(--secondary);
}

.answers {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
  margin-top: 15px;
}

.hidden { display: none; }

.modal {
  position: fixed;
  inset: 0;
  background: rgba(2,6,23,0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  visibility: hidden;
  opacity: 0;
  transition: opacity .2s;
  z-index: 10;
}

.modal.show {
  visibility: visible;
  opacity: 1;
}

.modal-content {
  background: var(--card);
  padding: 20px;
  border-radius: 12px;
  border: 1px solid var(--primary);
  width: 300px;
  text-align: center;
  box-shadow: 0 0 20px rgba(0,229,255,0.3);
}

input {
  width: 100%;
  padding: 8px;
  margin-top: 10px;
  border-radius: 8px;
  border: none;
  background: var(--bg1);
  color: var(--text);
}

#leaderboard {
  margin-top: 15px;
  padding: 10px;
  background: rgba(0,0,0,0.3);
  border-radius: 12px;
  max-height: 150px;
  overflow: auto;
  font-size: 14px;
}

#resetLb {
  background: var(--danger);
  color: #fff;
  border: none;
  padding: 8px 12px;
  border-radius: 8px;
  margin-top: 10px;
  cursor: pointer;
}

#progressBarContainer {
  width: 100%;
  height: 10px;
  background: rgba(2,16,40,0.6);
  border-radius: 5px;
  margin-top: 10px;
  overflow: hidden;
}

#progressBar {
  height: 100%;
  width: 100%;
  background: var(--primary);
  border-radius: 5px;
  transition: width 0.2s, background-color 0.3s;
}

#confetti {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 20;
}
</style>
</head>
<body>

<div class="app">
  <header>
    <h2>🎯 Mini Quiz </h2>
    <button id="themeBtn">🎨 Ganti Tema</button>
  </header>

  <main>
    <button class="primary" id="startBtn">Mulai Quiz</button>

    <div class="question-section hidden">
      <div id="progressBarContainer"><div id="progressBar"></div></div>
      <div id="timer">⏳ 10</div>
      <div id="question" style="margin-top:10px; font-size:18px; text-align:center;"></div>
      <div class="answers" id="answersContainer">
        <button class="secondary ans-btn" id="ans0"></button>
        <button class="secondary ans-btn" id="ans1"></button>
        <button class="secondary ans-btn" id="ans2"></button>
        <button class="secondary ans-btn" id="ans3"></button>
      </div>
    </div>

    <div id="score" class="hidden"></div>
    <button class="primary hidden" id="restartBtn">Main Lagi</button>
  </main>

  <footer>
    <button id="resetLb">Reset Leaderboard</button>
    <div id="leaderboard"></div>
  </footer>
</div>

<div class="modal" id="nameModal">
  <div class="modal-content">
    <h3>Masukkan Nama Kamu</h3>
    <input type="text" id="playerName" placeholder="Nama..." />
    <button class="primary" id="submitName">OK</button>
  </div>
</div>

<canvas id="confetti"></canvas>

<script>
const quizData = [
  {q:"Ibu kota Indonesia adalah...", a:["Bandung","Jakarta","Surabaya","Bali"], c:1},
  {q:"Gunung tertinggi di Indonesia adalah...", a:["Semeru","Rinjani","Kerinci","Puncak Jaya Wijaya"], c:3},
  {q:"Bahasa markup utama web adalah...", a:["Python","C++","HTML","Java"], c:2},
  {q:"Planet terbesar di tata surya adalah...", a:["Mars","Bumi","Jupiter","Saturnus"], c:2},
  {q:"Lambang sila pertama adalah...", a:["Bintang","Pohon Beringin","Padi dan Kapas","Kepala Banteng"], c:0},
  {q:"Bagian komputer yang berfungsi sebagai otak pemrosesan adalah...", a:["RAM","CPU","Hardisk","GPU"], c:1},
  {q:"Ibu kota negara Amerika Serikat adalah...", a:["New York","Los Angeles","Washington D.C","Texas"], c:2},
  {q:"Negara dengan penduduk terbanyak di dunia adalah...", a:["India","Indonesia","China","Amerika Serikat"], c:0},
  {q:"Perangkat jaringan yang berfungsi membagi koneksi ke banyak perangkat adalah...", a:["Router","Modem","Access Point","Switch"], c:3},
  {q:"Sistem operasi yang bersifat open source adalah...", a:["Windows","MacOS","Linux","iOS"], c:2}
];

const themes=["default","light","cyber","forest","ocean","space","sunset","desert"];
let themeIndex=0;

const startBtn=document.getElementById('startBtn');
const questionSection=document.querySelector('.question-section');
const questionEl=document.getElementById('question');
const ansBtns=[0,1,2,3].map(i=>document.getElementById('ans'+i));
const scoreEl=document.getElementById('score');
const restartBtn=document.getElementById('restartBtn');
const leaderboardEl=document.getElementById('leaderboard');
const timerEl=document.getElementById('timer');
const resetLbBtn=document.getElementById('resetLb');
const nameModal=document.getElementById('nameModal');
const playerNameInput=document.getElementById('playerName');
const submitName=document.getElementById('submitName');
const progressBar=document.getElementById('progressBar');
const themeBtn=document.getElementById('themeBtn');
const canvas=document.getElementById('confetti');
const ctx=canvas.getContext('2d');
let W=canvas.width=window.innerWidth,H=canvas.height=window.innerHeight,confettiPieces=[],confettiRAF=null;
window.addEventListener('resize',()=>{W=canvas.width=window.innerWidth;H=canvas.height=window.innerHeight;});

// ===== Confetti =====
function startConfetti(count=100){
  confettiPieces=[];
  for(let i=0;i<count;i++){
    confettiPieces.push({
      x:Math.random()*W,y:Math.random()*-H,w:Math.random()*10+5,h:Math.random()*10+5,
      r:Math.random()*2*Math.PI,vx:Math.random()*2-1,vy:Math.random()*3+2,
      color:`hsl(${Math.random()*360},80%,60%)`,spin:(Math.random()*0.2-0.1)
    });
  }
  confettiRAF=requestAnimationFrame(confettiFrame);
  setTimeout(stopConfetti,4000);
}
function confettiFrame(){
  ctx.clearRect(0,0,W,H);
  confettiPieces.forEach(p=>{
    p.x+=p.vx;p.y+=p.vy;p.r+=p.spin;
    ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.r);
    ctx.fillStyle=p.color;ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h);ctx.restore();
    if(p.y>H){p.y=-10;p.x=Math.random()*W;}
  });
  confettiRAF=requestAnimationFrame(confettiFrame);
}
function stopConfetti(){if(confettiRAF){cancelAnimationFrame(confettiRAF);confettiRAF=null;}ctx.clearRect(0,0,W,H);}

// ===== Leaderboard & Quiz =====
const TIME_PER_QUESTION=10;
let currentIndex=0,score=0,timer=TIME_PER_QUESTION, timerInterval=null, playerName='', totalTime=0;
const QUIZ_KEY='mini_quiz_multi_theme_lb';
function readBoard(){return JSON.parse(localStorage.getItem(QUIZ_KEY)||'[]');}
function writeBoard(arr){localStorage.setItem(QUIZ_KEY,JSON.stringify(arr));renderLeaderboard();}
function pushLeaderboard(name,score,time){const b=readBoard(); b.push({name,score,time,ts:Date.now()}); b.sort((a,b)=>b.score-b.score||a.time-b.time||a.ts-b.ts); writeBoard(b);}
function renderLeaderboard(){
  const b=readBoard();
  leaderboardEl.innerHTML='<b>Leaderboard:</b><br>'+b.map((e,i)=>{
    let t='';if(i===0)t='🏆';else if(i===1)t='🥈';else if(i===2)t='🥉';
    return `${i+1}. ${e.name}: ${e.score} pts ⏱${e.time}s ${t}`;
  }).join('<br>');
}

// Timer & Question
function startTimer(){
  timer=TIME_PER_QUESTION;progressBar.style.width='100%';
  progressBar.style.backgroundColor='var(--primary)';
  timerEl.textContent=`⏳ ${timer}`;
  timerInterval=setInterval(()=>{
    timer--; totalTime++;
    progressBar.style.width=`${(timer/TIME_PER_QUESTION)*100}%`;
    if(timer<=5&&timer>0) progressBar.style.backgroundColor='orange';
    if(timer<=0) progressBar.style.backgroundColor='red';
    timerEl.textContent=`⏳ ${timer}`;
    if(timer<=0){clearInterval(timerInterval);showAnswerColors('green');setTimeout(nextQuestion,1000);}
  },1000);
}

function shuffleArray(arr){return arr.map(a=>[Math.random(),a]).sort((a,b)=>a[0]-b[0]).map(a=>a[1]);}
function loadQuestion(){
  const q=quizData[currentIndex];
  const shuffled=shuffleArray(q.a.map((t,i)=>({t,origIndex:i})));
  ansBtns.forEach((btn,i)=>{ btn.textContent=shuffled[i].t; btn.dataset.origIndex=shuffled[i].origIndex; btn.disabled=false; btn.style.backgroundColor=''; });
  questionEl.textContent=q.q; startTimer();
}

// === Jawaban diklik ===
ansBtns.forEach(btn=>{
  btn.addEventListener('click',()=>{
    clearInterval(timerInterval);
    const correct=quizData[currentIndex].c;
    const selected=parseInt(btn.dataset.origIndex);
    ansBtns.forEach(b=>b.disabled=true);

    if(selected===correct){
      let bonus = 0;
      const timeUsed = TIME_PER_QUESTION - timer;

      // BONUS < 3 detik
      if(timeUsed < 3) bonus = 5;

      score += 10 + bonus;
      btn.style.backgroundColor='green';
    }
    else{
      btn.style.backgroundColor='red';
      showAnswerColors('green');
    }
    setTimeout(nextQuestion,1000);
  });
});

function showAnswerColors(color='green'){
  const cIdx=ansBtns.findIndex(btn=>parseInt(btn.dataset.origIndex)===quizData[currentIndex].c);
  ansBtns[cIdx].style.backgroundColor=color;
}

// === START BUTTON → Masukkan nama ===
startBtn.addEventListener('click',()=>nameModal.classList.add('show'));

// === OK nama → mulai quiz ===
submitName.addEventListener('click',()=>{
  const name=playerNameInput.value.trim();
  if(!name) return alert('Isi nama dulu!');
  playerName=name;
  nameModal.classList.remove('show');
  startBtn.classList.add('hidden');

  // 🔥 Soal diacak setiap mulai
  quizData.sort(() => Math.random() - 0.5);

  questionSection.classList.remove('hidden');
  currentIndex=0;score=0;totalTime=0;loadQuestion();
});

function nextQuestion(){currentIndex++; if(currentIndex<quizData.length) loadQuestion(); else finishQuiz();}

// === Finish ===
function finishQuiz(){
  questionSection.classList.add('hidden'); scoreEl.classList.remove('hidden');
  scoreEl.innerHTML=`Quiz selesai ${playerName}, skor kamu: <strong>${score}</strong>, waktu: ${totalTime}s`;
  pushLeaderboard(playerName,score,totalTime); renderLeaderboard(); restartBtn.classList.remove('hidden');
  if(score/quizData.length>=0.8) startConfetti(120);
}

restartBtn.addEventListener('click',()=>{
  scoreEl.classList.add('hidden'); restartBtn.classList.add('hidden');
  playerNameInput.value=''; nameModal.classList.add('show');
});
resetLbBtn.addEventListener('click',()=>{
  if(confirm('Yakin reset leaderboard?')){localStorage.removeItem(QUIZ_KEY); renderLeaderboard();}
});

// ===== Tema =====
themeBtn.addEventListener('click',()=>{
  themeIndex=(themeIndex+1)%themes.length;
  const selected = themes[themeIndex];
  document.body.className = selected==="default"?"":selected;

  const icons = { default:"🤖", light:"🌞", cyber:"🛜", forest:"🌿", ocean:"🌊", space:"🌌", sunset:"🌅", desert:"🏜️" };
  const names = { default:"Futuristik", light:"Terang", cyber:"Cyber Neon", forest:"Forest", ocean:"Ocean Blue", space:"Space Galaxy", sunset:"Sunset Orange", desert:"Desert Yellow" };
  themeBtn.textContent=`${icons[selected]} ${names[selected]}`;

  let bg="";
  if(selected==="default") bg="https://img.freepik.com/vektor-gratis/gradien-teknologi-dan-latar-belakang-futuristik_52683-75947.jpg?semt=ais_hybrid&w=740&q=80";
  else if(selected==="light") bg="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1920&q=100";
  else if(selected==="cyber") bg="https://img.lovepik.com/photo/48023/1103.jpg_wh860.jpg";
  else if(selected==="forest") bg="https://images8.alphacoders.com/422/422896.jpg";
  else if(selected==="ocean") bg="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1920&q=100";
  else if(selected==="space") bg="https://images.wallpapersden.com/image/download/space-galaxy_a25rbWuUmZqaraWkpJRobWllrWdma2U.jpg";
  else if(selected==="sunset") bg="https://images.unsplash.com/photo-1501973801540-537f08ccae7b?auto=format&fit=crop&w=1920&q=100";
  else if(selected==="desert") bg="https://png.pngtree.com/thumb_back/fh260/background/20230329/pngtree-tropical-desert-desert-image_2121120.jpg";

  document.body.style.backgroundImage = `url('${bg}')`;
  document.body.style.backgroundSize = 'cover';
  document.body.style.backgroundPosition = 'center center';
  document.body.style.filter = 'contrast(1.1) saturate(1.2)';
});

renderLeaderboard();
</script>
</body>
</html>
