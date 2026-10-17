Welcome to the Novyra- wiki!

<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#100c0b">
<title>Novyra | Your Private Universe</title>
<style>
:root {
  --bg:#100c0b;
  --panel:#1b1513;
  --gold:#c6a76a;
  --muted:#a99b91;
  --white:#f4ede5;
}
* { box-sizing:border-box; }
body {
  margin:0; background:var(--bg); color:var(--white);
  font-family:Georgia,serif;
}
header { padding:28px 20px 18px; text-align:center; }
.brand { color:var(--gold); letter-spacing:7px; font-size:29px; }
.tagline { color:var(--muted); font-size:12px; margin-top:8px; }
nav {
  display:flex; gap:8px; padding:12px;
  overflow-x:auto; border-block:1px solid #392b25;
  position:sticky; top:0; background:var(--bg); z-index:5;
}
nav button,.btn {
  background:#251c18; color:var(--gold);
  border:1px solid #49382b; padding:10px 13px;
  border-radius:9px; white-space:nowrap;
}
main { padding:16px; max-width:760px; margin:auto; }
h2 { color:var(--gold); font-weight:normal; }
.panel {
  background:var(--panel); border:1px solid #392b25;
  border-radius:15px; padding:17px; margin:14px 0;
}
input,textarea,select {
  background:#120e0d; color:var(--white);
  border:1px solid #49382b; border-radius:8px;
  padding:12px; width:100%; margin:5px 0 12px;
  font:15px Georgia,serif;
}
textarea { min-height:150px; resize:vertical; }
button { cursor:pointer; font:inherit; }
.btn { margin:4px 3px 4px 0; }
.task { display:flex; gap:10px; align-items:center; margin:12px 0; }
.task input { width:auto; margin:0; }
.task span { flex:1; }
.task.done span { text-decoration:line-through; color:var(--muted); }
.stickers { display:flex; flex-wrap:wrap; gap:9px; }
.sticker {
  font-size:30px; background:#2a201a; padding:10px;
  border-radius:10px; cursor:pointer;
}
#canvas {
  min-height:210px; background:#120e0d;
  border:1px dashed var(--gold); border-radius:12px;
  position:relative; overflow:hidden; padding:8px;
}
.placed {
  position:absolute; font-size:30px; cursor:grab;
  touch-action:none; user-select:none;
}
.small { font-size:12px; color:var(--muted); }
footer { text-align:center; padding:25px; color:var(--muted); }
</style>
</head>
<body>
<header>
  <div class="brand">NOVYRA</div>
  <div class="tagline">YOUR PRIVATE LITTLE UNIVERSE</div>
</header>

<nav>
  <button onclick="show('home')">Home</button>
  <button onclick="show('journal')">Journal</button>
  <button onclick="show('planner')">Planner</button>
  <button onclick="show('tasks')">To-do</button>
  <button onclick="show('stickers')">Stickers</button>
  <button onclick="show('goals')">Goals</button>
</nav>

<main>
<section id="home">
  <div class="panel">
    <p class="small">YOUR SPACE. YOUR RULES.</p>
    <h2>Welcome to Novyra.</h2>
    <p>Write your thoughts. Plan your future. Make it yours.</p>
    <button class="btn" onclick="show('journal')">Open my journal ↗</button>
  </div>
  <div class="panel">
    <h2>Today's focus</h2>
    <input id="focus" placeholder="What matters to you today?">
    <button class="btn" onclick="saveFocus()">Save focus</button>
    <p id="focusSaved" class="small"></p>
  </div>
  <div class="panel">
    <h2>Your universe</h2>
    <p>✦ Write in your journal</p>
    <p>✦ Organize your day</p>
    <p>✦ Decorate with stickers</p>
  </div>
</section>

<section id="journal" hidden>
  <h2>My Journal</h2>
  <div class="panel">
    <label for="journalDate">Date</label>
    <input id="journalDate" type="date">
    <label for="journalTitle">Page title</label>
    <input id="journalTitle" placeholder="A thought, a dream...">
    <label for="journalText">Your private page</label>
    <textarea id="journalText" placeholder="Write your heart out..."></textarea>
    <button class="btn" onclick="saveJournal()">Save page</button>
    <button class="btn" onclick="loadJournal()">Open saved page</button>
    <p class="small">Pages stay in this browser on this device.</p>
  </div>
</section>

<section id="planner" hidden>
  <h2>My Planner</h2>
  <div class="panel">
    <input id="planDate" type="date">
    <input id="planTitle" placeholder="Plan title">
    <textarea id="planText" placeholder="Your schedule, ideas and plans..."></textarea>
    <button class="btn" onclick="savePlan()">Save plan</button>
    <button class="btn" onclick="loadPlan()">Open saved plan</button>
  </div>
</section>

<section id="tasks" hidden>
  <h2>My To-do List</h2>
  <div class="panel">
    <input id="taskInput" placeholder="What do you need to do?">
    <button class="btn" onclick="addTask()">+ Add task</button>
    <div id="taskList"></div>
  </div>
</section>

<section id="stickers" hidden>
  <h2>My Sticker Studio</h2>
  <div class="panel">
    <p class="small">Tap a sticker to add it to your page. Drag it to move it.</p>
    <div class="stickers" id="stickerTray"></div>
    <p class="small">Your canvas</p>
    <div id="canvas"></div>
    <button class="btn" onclick="saveCanvas()">Save page</button>
    <button class="btn" onclick="loadCanvas()">Open saved page</button>
    <button class="btn" onclick="clearCanvas()">Clear canvas</button>
  </div>
  <div class="panel">
    <h2>Add your own sticker</h2>
    <input id="customSticker" placeholder="Paste an image URL">
    <button class="btn" onclick="addCustomSticker()">Add image</button>
    <p class="small">Use an image URL you have permission to use.</p>
  </div>
</section>

<section id="goals" hidden>
  <h2>My Goals</h2>
  <div class="panel">
    <input id="goalInput" placeholder="A dream you want to work toward">
    <button class="btn" onclick="addGoal()">+ Add goal</button>
    <div id="goalList"></div>
  </div>
</section>
</main>
<footer>Made with intention · Novyra</footer>

<script>
const $ = id => document.getElementById(id);
const read = key => {
  try { return JSON.parse(localStorage.getItem('novyra_'+key) || 'null'); }
  catch { return null; }
};
const write = (key,value) =>
  localStorage.setItem('novyra_'+key,JSON.stringify(value));

function show(id) {
  document.querySelectorAll('main section').forEach(s=>s.hidden=true);
  $(id).hidden=false;
  if(id==='tasks') renderTasks();
  if(id==='goals') renderGoals();
  if(id==='stickers') renderTray();
  window.scrollTo(0,0);
}
function saveFocus() {
  write('focus',$('focus').value);
  $('focusSaved').textContent='Focus saved ✦';
}
$('focus').value=read('focus')||'';

function saveJournal() {
  const date=$('journalDate').value;
  if(!date) return alert('Choose a date first.');
  let data=read('journals')||{};
  data[date]={title:$('journalTitle').value,text:$('journalText').value};
  write('journals',data); alert('Journal page saved.');
}
function loadJournal() {
  const data=read('journals')||{};
  const p=data[$('journalDate').value];
  if(!p) return alert('No saved page for this date.');
  $('journalTitle').value=p.title;
  $('journalText').value=p.text;
}
function savePlan() {
  const date=$('planDate').value;
  if(!date) return alert('Choose a date first.');
  let data=read('plans')||{};
  data[date]={title:$('planTitle').value,text:$('planText').value};
  write('plans',data); alert('Plan saved.');
}
function loadPlan() {
  const p=(read('plans')||{})[$('planDate').value];
  if(!p) return alert('No saved plan for this date.');
  $('planTitle').value=p.title;
  $('planText').value=p.text;
}
function addTask() {
  const value=$('taskInput').value.trim();
  if(!value) return;
  const tasks=read('tasks')||[];
  tasks.push({text:value,done:false});
  write('tasks',tasks); $('taskInput').value=''; renderTasks();
}
function renderTasks() {
  $('taskList').innerHTML='';
  (read('tasks')||[]).forEach((t,i)=>{
    const row=document.createElement('div'); row.className='task'+(t.done?' done':'');
    const cb=document.createElement('input'); cb.type='checkbox'; cb.checked=t.done;
    cb.onchange=()=>{let a=read('tasks')||[];a[i].done=cb.checked;write('tasks',a);renderTasks();};
    const label=document.createElement('span'); label.textContent=t.text;
    const del=document.createElement('button');del.className='btn';del.textContent='×';
    del.onclick=()=>{let a=read('tasks')||[];a.splice(i,1);write('tasks',a);renderTasks();};
    row.append(cb,label,del);$('taskList').append(row);
  });
}
const emojis=['🖤','✦','☆','🕯️','🌙','🦇','🗝️','🪞','🥀','🕸️','🖋️','📓','☕','🎧','💌','🦢'];
function renderTray() {
  $('stickerTray').innerHTML='';
  emojis.forEach(e=>{
    const b=document.createElement('button');b.className='sticker';b.textContent=e;
    b.onclick=()=>placeSticker(e);
    $('stickerTray').append(b);
  });
}
function placeSticker(content,imageUrl='') {
  const el=document.createElement(imageUrl?'img':'div');
  el.className='placed';
  if(imageUrl){el.src=imageUrl;el.alt='Custom sticker';el.style.width='65px';}
  else el.textContent=content;
  el.style.left='12px';el.style.top='12px';
  $('canvas').append(el); makeDraggable(el);
}
function makeDraggable(el) {
  let sx,sy,ox,oy;
  el.addEventListener('pointerdown',e=>{
    const r=el.getBoundingClientRect(),c=$('canvas').getBoundingClientRect();
    sx=e.clientX;sy=e.clientY;ox=r.left-c.left;oy=r.top-c.top;
    el.setPointerCapture(e.pointerId);
    const move=ev=>{
      el.style.left=Math.max(0,Math.min($('canvas').clientWidth-el.offsetWidth,ox+ev.clientX-sx))+'px';
      el.style.top=Math.max(0,Math.min($('canvas').clientHeight-el.offsetHeight,oy+ev.clientY-sy))+'px';
    };
    const end=()=>{el.removeEventListener('pointermove',move);el.removeEventListener('pointerup',end);};
    el.addEventListener('pointermove',move);el.addEventListener('pointerup',end);
  });
}
function saveCanvas() {
  const data=[...$('canvas').querySelectorAll('.placed')].map(el=>({
    text:el.tagName==='IMG'?'':el.textContent,
    src:el.tagName==='IMG'?el.src:'',
    left:el.style.left,top:el.style.top
  }));
  write('canvas',data);alert('Sticker page saved.');
}
function loadCanvas() {
  $('canvas').innerHTML='';
  (read('canvas')||[]).forEach(s=>{
    placeSticker(s.text,s.src);
    const el=$('canvas').lastElementChild;el.style.left=s.left;el.style.top=s.top;
  });
}
function clearCanvas() { $('canvas').innerHTML=''; }
function addCustomSticker() {
  const url=$('customSticker').value.trim();
  if(!/^https?:\/\//i.test(url)) return alert('Enter a valid image URL.');
  placeSticker('',url);
}
function addGoal() {
  const value=$('goalInput').value.trim();if(!value)return;
  const goals=read('goals')||[];goals.push({text:value,done:false});
  write('goals',goals);$('goalInput').value='';renderGoals();
}
function renderGoals() {
  $('goalList').innerHTML='';
  (read('goals')||[]).forEach((g,i)=>{
    const row=document.createElement('div');row.className='task'+(g.done?' done':'');
    const cb=document.createElement('input');cb.type='checkbox';cb.checked=g.done;
    cb.onchange=()=>{let a=read('goals')||[];a[i].done=cb.checked;write('goals',a);renderGoals();};
    const label=document.createElement('span');label.textContent=g.text;
    const del=document.createElement('button');del.className='btn';del.textContent='×';
    del.onclick=()=>{let a=read('goals')||[];a.splice(i,1);write('goals',a);renderGoals();};
    row.append(cb,label,del);$('goalList').append(row);
  });
}
renderTray();
</script>
</body>
</html>

