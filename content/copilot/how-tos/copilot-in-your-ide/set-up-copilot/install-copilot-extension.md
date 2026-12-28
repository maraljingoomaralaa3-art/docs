<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MGOO VERSION 6</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px 18px 45px;background:#171116;color:#f6e8ef;font-family:Arial,sans-serif}
header{display:flex;justify-content:space-between;align-items:center}
.logo{font:35px Georgia;color:#d9a8bd;letter-spacing:4px}
.sub{color:#b79eab;font-size:11px;letter-spacing:1px}
h2{font:27px Georgia;margin-top:32px}
h3{color:#d9a8bd}
p{line-height:1.5}
.card{background:#30212d;padding:17px;border-radius:16px;border:1px solid #493342;margin-top:15px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:22px}
.menu-card{background:#30212d;padding:18px 12px;border-radius:16px;border:1px solid #493342;min-height:100px;cursor:pointer}
.menu-card:active{background:#493342}
.icon{font-size:25px;color:#d9a8bd}
.menu-card p{font-size:13px}
button{background:#a65f76;color:white;border:0;border-radius:10px;padding:11px 14px;cursor:pointer;font-size:13px}
input,select,textarea{width:100%;padding:12px;margin:9px 0;border-radius:10px;border:1px solid #76505e;background:#170f14;color:white;font-size:14px}
textarea{min-height:100px}
.page{display:none}
.page.active{display:block}
.back{background:#493342;margin-top:20px}
.task,.habit{display:flex;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid #493342}
.task span,.habit span{flex:1}
.task input,.habit input{width:20px;margin:0;accent-color:#d9a8bd}
.done{text-decoration:line-through;color:#9b8991}
.delete{background:#493342;padding:8px 12px}
.stat{font:24px Georgia;color:#d9a8bd}
.entry{padding:12px 0;border-bottom:1px solid #493342}
.entry small{color:#b79eab}
footer{text-align:center;margin-top:40px;color:#b79eab;font-size:11px}
.calendar-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin:15px 0}
.calendar-head button{padding:9px 13px}
.calendar-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;text-align:center}
.weekday{color:#b79eab;font-size:11px;padding:8px 0}
.day{min-height:40px;display:flex;align-items:center;justify-content:center;border-radius:9px;background:#382634;font-size:13px;cursor:pointer;position:relative}
.day.selected{background:#a65f76;color:white}
.day.today{border:1px solid #d9a8bd}
.day.empty{background:transparent}
.day.has-task:after{content:"•";color:#e7a8c1;position:absolute;margin-top:26px}
.selected-date{color:#d9a8bd;font-family:Georgia,serif}
.week-row{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center;margin-top:15px}
.week-cell{font-size:10px;color:#b79eab}
.week-cell input{width:19px;height:19px;padding:0;accent-color:#d9a8bd;display:block;margin:8px auto}
.progress{background:#493342;height:9px;border-radius:10px;overflow:hidden;margin:12px 0}
.progress-fill{background:#d9a8bd;height:100%;border-radius:10px}
.finance-bar{height:12px;background:#493342;border-radius:10px;overflow:hidden;margin:7px 0 15px}
.finance-fill{height:100%;border-radius:10px;background:#d9a8bd}
.finance-fill.expense{background:#a65f76}
.summary-number{font:22px Georgia;color:#d9a8bd}
.profile-photo{width:110px;height:110px;border-radius:50%;object-fit:cover;border:3px solid #d9a8bd;margin:10px auto;display:block}
body[data-theme="pink"]{background:#24151e;color:#ffeaf2}
body[data-theme="pink"] .card,body[data-theme="pink"] .menu-card{background:#49303e;border-color:#82576d}
body[data-theme="wine"]{background:#160b11;color:#f8e8ed}
body[data-theme="wine"] .card,body[data-theme="wine"] .menu-card{background:#351a27;border-color:#754052}
body[data-theme="light"]{background:#f4eaf0;color:#30212d}
body[data-theme="light"] .card,body[data-theme="light"] .menu-card{background:#fff7fa;border-color:#d9a8bd}
body[data-theme="light"] input,body[data-theme="light"] select,body[data-theme="light"] textarea{background:#fff;color:#30212d;border-color:#d9a8bd}
body[data-theme="light"] .sub,body[data-theme="light"] footer{color:#806575}
body[data-theme="light"] .day{background:#ead8e1;color:#30212d}
body[data-theme="light"] .day.empty{background:transparent}
body[data-theme="light"] .weekday{color:#806575}
body[data-theme="light"] .back,body[data-theme="light"] .delete{background:#d9c0ce;color:#30212d}
</style>
</head>
<body>

<header>
 <div><div class="logo">MGOO.</div><div class="sub">YOUR PRIVATE SPACE</div></div>
 <div class="icon">☾</div>
</header>

<section id="dashboard" class="page active">
<h2>Welcome back ♡</h2><p class="sub">Make today yours.</p>
<div class="card">
<p class="sub">YOUR PERSONAL SPACE</p><h3>This is your universe. ♡</h3>
<p id="today"></p><p>Tasks completed</p>
<span class="stat" id="completedCount">0</span>
</div>
<div class="grid">
 <div class="menu-card" onclick="openPage('planner')"><div class="icon">✧</div><p>Daily Planner</p></div>
 <div class="menu-card" onclick="openPage('calendar')"><div class="icon">▦</div><p>Calendar PRO</p></div>
 <div class="menu-card" onclick="openPage('habits')"><div class="icon">♡</div><p>Habit Tracker PRO</p></div>
 <div class="menu-card" onclick="openPage('mood')"><div class="icon">☾</div><p>Mood Tracker</p></div>
 <div class="menu-card" onclick="openPage('diary')"><div class="icon">✎</div><p>Personal Diary</p></div>
 <div class="menu-card" onclick="openPage('goals')"><div class="icon">✧</div><p>Goal Tracker</p></div>
 <div class="menu-card" onclick="openPage('finance')"><div class="icon">₮</div><p>Finance PRO</p></div>
 <div class="menu-card" onclick="openPage('profile')"><div class="icon">♡</div><p>My Profile</p></div>
 <div class="menu-card" onclick="openPage('themes')"><div class="icon">✿</div><p>Theme Settings</p></div>
 <div class="menu-card" onclick="openPage('reminders')"><div class="icon">♧</div><p>Reminders</p></div>
 <div class="menu-card" onclick="openPage('backup')"><div class="icon">✧</div><p>Data Backup</p></div>
</div>
</section>

<section id="planner" class="page">
<h2>Daily Planner ✧</h2><p class="sub">Өдрийн хийх зүйлс</p>
<div class="card"><p class="selected-date" id="plannerDate"></p>
<input id="taskInput" placeholder="Хийх зүйлээ бич...">
<button onclick="addTask()">+ Add task</button><div id="taskList"></div></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="calendar" class="page">
<h2>Calendar ▦</h2><p class="sub">Plan your days.</p>
<div class="card">
<div class="calendar-head"><button onclick="changeMonth(-1)">←</button><h3 id="monthTitle"></h3><button onclick="changeMonth(1)">→</button></div>
<div class="calendar-grid" id="calendarGrid"></div><p class="sub">● Төлөвлөгөөтэй өдөр</p>
</div>
<div class="card"><h3 id="selectedDateTitle"></h3><p class="sub">Энэ өдрийн төлөвлөгөө</p>
<input id="calendarTaskInput" placeholder="Ажил нэмэх..."><button onclick="addCalendarTask()">+ Add task</button><div id="calendarTaskList"></div></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="habits" class="page">
<h2>Habit Tracker ♡</h2><p class="sub">Small habits. Big changes.</p>
<div class="card"><input id="habitInput" placeholder="Шинэ дадал нэмэх..."><button onclick="addHabit()">+ Add habit</button><div id="habitList"></div></div>
<div class="card"><h3>Weekly Progress</h3><p class="sub" id="weekLabel"></p><div class="week-row" id="weekGrid"></div><p>Weekly completion</p><div class="progress"><div class="progress-fill" id="habitProgress"></div></div><h3 id="habitPercent">0%</h3><p class="sub" id="habitStreak">Consistency is built one day at a time ♡</p></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="mood" class="page">
<h2>Mood Tracker ☾</h2><div class="card">
<select id="moodSelect"><option>😊 Happy</option><option>🥰 Loved</option><option>😌 Calm</option><option>😐 Normal</option><option>😔 Sad</option><option>😣 Stressed</option></select>
<textarea id="moodNote" placeholder="Юу мэдэрч байгаагаа бич..."></textarea>
<button onclick="saveMood()">Save mood</button><div id="moodHistory"></div>
</div><button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="diary" class="page">
<h2>Personal Diary ✎</h2><div class="card"><textarea id="diaryInput" placeholder="Өнөөдрийн тухай бичээрэй..."></textarea><button onclick="saveDiary()">Save entry</button><div id="diaryList"></div></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="goals" class="page">
<h2>Goal Tracker ✧</h2><div class="card"><input id="goalInput" placeholder="Зорилгоо бич..."><button onclick="addGoal()">+ Add goal</button><div id="goalList"></div></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<section id="finance" class="page">
<h2>Finance PRO ₮</h2><p class="sub">Your money, your control.</p>
<div class="card"><h3>Monthly Overview</h3><input type="month" id="financeMonth">
<p class="sub">Income</p><div class="summary-number" id="incomeTotal">0 ₮</div>
<p class="sub">Expense</p><div class="summary-number" id="expenseTotal">0 ₮</div>
<p class="sub">Balance</p><div class="summary-number" id="balanceTotal">0 ₮</div></div>
<div class="card"><h3>Monthly Budget</h3><p class="sub">Зарлагын сарын төсөв</p>
<input id="budgetInput" type="number" min="0" placeholder="Төсвийн хэмжээ ₮">
<button onclick="saveBudget()">Save budget</button><p id="budgetMessage" class="sub"></p>
<div class="progress"><div class="progress-fill" id="budgetProgress"></div></div><p id="budgetUsage"></p></div>
<div class="card"><h3>Income vs Expense</h3><p class="sub">Monthly comparison</p>
<p>Income</p><div class="finance-bar"><div class="finance-fill" id="incomeBar"></div></div>
<p>Expense</p><div class="finance-bar"><div class="finance-fill expense" id="expenseBar"></div></div></div>
<div class="card"><h3>Add transaction</h3>
<select id="financeType"><option value="income">Орлого (+)</option><option value="expense">Зарлага (-)</option></select>
<input id="financeAmount" type="number" min="1" placeholder="Мөнгөн дүн ₮">
<input id="financeNote" placeholder="Тайлбар"><button onclick="addFinance()">+ Add transaction</button><div id="financeList"></div></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<!-- PROFILE -->
<section id="profile" class="page">
<h2>My Profile ♡</h2><div class="card" style="text-align:center">
<img id="profilePreview" class="profile-photo" style="display:none" alt="Profile photo">
<p class="sub">YOUR PROFILE PHOTO</p>
<input type="file" id="profilePhoto" accept="image/*">
<input id="profileName" placeholder="Your name">
<input id="profileBirthday" type="date">
<textarea id="profileBio" placeholder="Write something about yourself..."></textarea>
<button onclick="saveProfile()">Save Profile ♡</button>
<h3 id="profileGreeting"></h3>
</div><button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<!-- THEMES -->
<section id="themes" class="page">
<h2>Theme Settings ✿</h2><p class="sub">Choose your universe.</p>
<div class="card">
<button style="background:#171116;width:100%;margin:6px 0" onclick="setTheme('dark')">Dark Burgundy</button>
<button style="background:#75475f;width:100%;margin:6px 0" onclick="setTheme('pink')">Soft Pink</button>
<button style="background:#351a27;width:100%;margin:6px 0" onclick="setTheme('wine')">Deep Wine</button>
<button style="background:#f2e8ed;color:#30212d;width:100%;margin:6px 0" onclick="setTheme('light')">Soft Light</button>
<p id="themeMessage" class="sub">Your theme will be saved automatically.</p>
</div><button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<!-- REMINDERS -->
<section id="reminders" class="page">
<h2>Reminders ♧</h2><p class="sub">Remember what matters.</p>
<div class="card">
<input id="reminderTitle" placeholder="Reminder title">
<input id="reminderDate" type="date">
<input id="reminderTime" type="time">
<button onclick="addReminder()">+ Add reminder</button>
<div id="reminderList"></div>
</div><button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<!-- BACKUP -->
<section id="backup" class="page">
<h2>Data Backup ✧</h2><p class="sub">Keep your memories safe.</p>
<div class="card"><h3>Export Data</h3><p class="sub">Download your MGOO information as a JSON file.</p><button onclick="exportData()">↓ Download Backup</button></div>
<div class="card"><h3>Import Data</h3><p class="sub">Restore your previously exported backup.</p>
<input type="file" id="backupFile" accept=".json,application/json">
<button onclick="importData()">↑ Restore Backup</button></div>
<div class="card"><h3>Important ♡</h3><p class="sub">Backup files may contain private diary entries and financial records. Keep them safe.</p></div>
<button class="back" onclick="openPage('dashboard')">← Dashboard</button>
</section>

<footer>YOUR LIFE. YOUR RULES. ♡<br><br>MGOO VERSION 6</footer>

<script>
function load(key,fallback){
 try{const v=localStorage.getItem(key);return v?JSON.parse(v):fallback}
 catch(e){return fallback}
}
function save(key,data){localStorage.setItem(key,JSON.stringify(data))}
function dateKey(date){
 const y=date.getFullYear(),m=String(date.getMonth()+1).padStart(2,'0'),d=String(date.getDate()).padStart(2,'0');
 return `${y}-${m}-${d}`;
}
function parseDate(key){const [y,m,d]=key.split('-').map(Number);return new Date(y,m-1,d)}
function money(n){return Number(n).toLocaleString('mn-MN')}
function escapeText(value){return String(value).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}

let tasks=load('mgooTasks',[]),habits=load('mgooHabits',[]),habitChecks=load('mgooHabitChecks',{}),moods=load('mgooMoods',[]),diaries=load('mgooDiaries',[]),goals=load('mgooGoals',[]),finances=load('mgooFinances',[]),budgets=load('mgooBudgets',{});
const todayKey=dateKey(new Date());
tasks.forEach(t=>{if(!t.date)t.date=todayKey});
save('mgooTasks',tasks);

function openPage(id){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 if(id==='planner')showTasks();
 if(id==='calendar')renderCalendar();
 if(id==='habits')showHabits();
 if(id==='mood')showMoods();
 if(id==='diary')showDiaries();
 if(id==='goals')showGoals();
 if(id==='finance')showFinance();
 if(id==='profile')showProfile();
 if(id==='reminders')showReminders();
 window.scrollTo(0,0);
}
document.getElementById('today').textContent=new Date().toLocaleDateString('mn-MN',{year:'numeric',month:'long',day:'numeric'});

// PLANNER
let selectedDate=todayKey;
function addTask(){
 const input=document.getElementById('taskInput'),value=input.value.trim();
 if(!value)return;
 tasks.push({text:value,done:false,date:selectedDate});save('mgooTasks',tasks);input.value='';showTasks();
}
function showTasks(){
 document.getElementById('plannerDate').textContent=parseDate(selectedDate).toLocaleDateString('mn-MN',{year:'numeric',month:'long',day:'numeric'});
 const list=document.getElementById('taskList');list.innerHTML='';
 tasks.forEach((task,index)=>{
  if(task.date!==selectedDate)return;
  const div=document.createElement('div');div.className='task';
  const check=document.createElement('input');check.type='checkbox';check.checked=!!task.done;
  check.onchange=()=>{tasks[index].done=check.checked;save('mgooTasks',tasks);showTasks()};
  const span=document.createElement('span');span.textContent=task.text;if(task.done)span.className='done';
  const del=document.createElement('button');del.textContent='×';del.className='delete';
  del.onclick=()=>{tasks.splice(index,1);save('mgooTasks',tasks);showTasks()};
  div.append(check,span,del);list.appendChild(div);
 });
 document.getElementById('completedCount').textContent=tasks.filter(t=>t.done).length+'/'+tasks.length;
}

// CALENDAR
let calendarDate=new Date();calendarDate.setDate(1);
function changeMonth(amount){calendarDate.setMonth(calendarDate.getMonth()+amount);renderCalendar()}
function renderCalendar(){
 const year=calendarDate.getFullYear(),month=calendarDate.getMonth();
 document.getElementById('monthTitle').textContent=calendarDate.toLocaleDateString('en-US',{month:'long',year:'numeric'});
 const grid=document.getElementById('calendarGrid');grid.innerHTML='';
 ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'].forEach(day=>{const el=document.createElement('div');el.className='weekday';el.textContent=day;grid.appendChild(el)});
 const firstDay=(new Date(year,month,1).getDay()+6)%7,total=new Date(year,month+1,0).getDate();
 for(let i=0;i<firstDay;i++){const empty=document.createElement('div');empty.className='day empty';grid.appendChild(empty)}
 for(let day=1;day<=total;day++){
  const key=dateKey(new Date(year,month,day)),el=document.createElement('div');el.className='day';el.textContent=day;
  if(key===selectedDate)el.classList.add('selected');if(key===todayKey)el.classList.add('today');if(tasks.some(t=>t.date===key))el.classList.add('has-task');
  el.onclick=()=>{selectedDate=key;renderCalendar();showCalendarTasks()};grid.appendChild(el);
 }
 document.getElementById('selectedDateTitle').textContent=parseDate(selectedDate).toLocaleDateString('mn-MN',{year:'numeric',month:'long',day:'numeric'});
 showCalendarTasks();
}
function addCalendarTask(){
 const input=document.getElementById('calendarTaskInput'),value=input.value.trim();if(!value)return;
 tasks.push({text:value,done:false,date:selectedDate});save('mgooTasks',tasks);input.value='';renderCalendar();
}
function showCalendarTasks(){
 const list=document.getElementById('calendarTaskList');list.innerHTML='';
 tasks.forEach((task,index)=>{
  if(task.date!==selectedDate)return;
  const div=document.createElement('div');div.className='task';
  const check=document.createElement('input');check.type='checkbox';check.checked=!!task.done;
  check.onchange=()=>{tasks[index].done=check.checked;save('mgooTasks',tasks);renderCalendar()};
  const span=document.createElement('span');span.textContent=task.text;if(task.done)span.className='done';
  const del=document.createElement('button');del.textContent='×';del.className='delete';
  del.onclick=()=>{tasks.splice(index,1);save('mgooTasks',tasks);renderCalendar()};
  div.append(check,span,del);list.appendChild(div);
 });
}

// HABITS
function addHabit(){
 const input=document.getElementById('habitInput'),value=input.value.trim();if(!value)return;
 habits.push(value);save('mgooHabits',habits);input.value='';showHabits();
}
function getWeek(){
 const now=new Date(),day=(now.getDay()+6)%7,monday=new Date(now);
 monday.setDate(now.getDate()-day);monday.setHours(0,0,0,0);
 return Array.from({length:7},(_,i)=>{const d=new Date(monday);d.setDate(monday.getDate()+i);return d});
}
function showHabits(){
 const list=document.getElementById('habitList');list.innerHTML='';
 const week=getWeek(),days=['Mon','Tue','Wed','Thu','Fri','Sat','Sun'];
 habits.forEach((habit,index)=>{
  const row=document.createElement('div');row.className='card';
  const title=document.createElement('strong');title.textContent=habit;row.appendChild(title);
  const weekRow=document.createElement('div');weekRow.className='week-row';
  week.forEach((date,i)=>{
   const cell=document.createElement('div');cell.className='week-cell';
   const label=document.createElement('span');label.textContent=days[i];
   const check=document.createElement('input');check.type='checkbox';const key=dateKey(date);
   check.checked=!!(habitChecks[key]&&habitChecks[key][index]);
   check.onchange=()=>{if(!habitChecks[key])habitChecks[key]={};habitChecks[key][index]=check.checked;save('mgooHabitChecks',habitChecks);showHabits()};
   cell.append(label,check);weekRow.appendChild(cell);
  });
  const del=document.createElement('button');del.textContent='Delete habit';del.className='delete';del.style.marginTop='10px';
  del.onclick=()=>{habits.splice(index,1);save('mgooHabits',habits);showHabits()};
  row.append(weekRow,del);list.appendChild(row);
 });
 document.getElementById('weekLabel').textContent='Monday – Sunday';
 let completed=0;const total=habits.length*7;
 week.forEach(date=>{const key=dateKey(date);habits.forEach((h,index)=>{if(habitChecks[key]&&habitChecks[key][index])completed++})});
 const percent=total?Math.round(completed/total*100):0;
 document.getElementById('habitProgress').style.width=percent+'%';
 document.getElementById('habitPercent').textContent=percent+'%';
 document.getElementById('habitStreak').textContent=completed+' / '+total+' weekly check-ins completed ♡';
}

// MOOD
function saveMood(){
 const mood=document.getElementById('moodSelect').value,note=document.getElementById('moodNote').value;
 moods.unshift({mood,note,date:new Date().toLocaleDateString('mn-MN')});save('mgooMoods',moods);
 document.getElementById('moodNote').value='';showMoods();
}
function showMoods(){
 const list=document.getElementById('moodHistory');list.innerHTML='<h3>My mood history</h3>';
 moods.forEach((item,index)=>{
  const div=document.createElement('div');div.className='entry';
  const title=document.createElement('strong');title.textContent=item.mood+' — '+item.date;
  const note=document.createElement('p');note.textContent=item.note||'';
  const del=document.createElement('button');del.textContent='Delete';del.className='delete';
  del.onclick=()=>{moods.splice(index,1);save('mgooMoods',moods);showMoods()};
  div.append(title,note,del);list.appendChild(div);
 });
}

// DIARY
function saveDiary(){
 const input=document.getElementById('diaryInput'),value=input.value.trim();if(!value)return;
 diaries.unshift({text:value,date:new Date().toLocaleDateString('mn-MN')});save('mgooDiaries',diaries);input.value='';showDiaries();
}
function showDiaries(){
 const list=document.getElementById('diaryList');list.innerHTML='<h3>My entries</h3>';
 diaries.forEach((item,index)=>{
  const div=document.createElement('div');div.className='entry';
  const date=document.createElement('small');date.textContent=item.date;
  const text=document.createElement('p');text.textContent=item.text;
  const del=document.createElement('button');del.textContent='Delete';del.className='delete';
  del.onclick=()=>{diaries.splice(index,1);save('mgooDiaries',diaries);showDiaries()};
  div.append(date,text,del);list.appendChild(div);
 });
}

// GOALS
function addGoal(){
 const input=document.getElementById('goalInput'),value=input.value.trim();if(!value)return;
 goals.push({text:value,done:false});save('mgooGoals',goals);input.value='';showGoals();
}
function showGoals(){
 const list=document.getElementById('goalList');list.innerHTML='';
 goals.forEach((goal,index)=>{
  const div=document.createElement('div');div.className='task';
  const check=document.createElement('input');check.type='checkbox';check.checked=!!goal.done;
  check.onchange=()=>{goals[index].done=check.checked;save('mgooGoals',goals);showGoals()};
  const span=document.createElement('span');span.textContent=goal.text;if(goal.done)span.className='done';
  const del=document.createElement('button');del.textContent='×';del.className='delete';
  del.onclick=()=>{goals.splice(index,1);save('mgooGoals',goals);showGoals()};
  div.append(check,span,del);list.appendChild(div);
 });
}

// FINANCE
function getFinanceMonth(){return document.getElementById('financeMonth').value||dateKey(new Date()).slice(0,7)}
document.getElementById('financeMonth').value=dateKey(new Date()).slice(0,7);
document.getElementById('financeMonth').onchange=showFinance;
function addFinance(){
 const type=document.getElementById('financeType').value,amount=Number(document.getElementById('financeAmount').value),note=document.getElementById('financeNote').value.trim();
 if(!Number.isFinite(amount)||amount<=0)return;
 finances.unshift({type,amount,note,date:dateKey(new Date())});save('mgooFinances',finances);
 document.getElementById('financeAmount').value='';document.getElementById('financeNote').value='';showFinance();
}
function saveBudget(){
 const amount=Number(document.getElementById('budgetInput').value);if(!Number.isFinite(amount)||amount<0)return;
 budgets[getFinanceMonth()]=amount;save('mgooBudgets',budgets);showFinance();document.getElementById('budgetMessage').textContent='Budget saved ♡';
}
function showFinance(){
 const month=getFinanceMonth(),list=document.getElementById('financeList');list.innerHTML='<h3>Transactions</h3>';
 let income=0,expense=0;
 finances.forEach((item,index)=>{
  if(!item.date||item.date.slice(0,7)!==month)return;
  if(item.type==='income')income+=item.amount;else expense+=item.amount;
  const div=document.createElement('div');div.className='entry';
  const title=document.createElement('strong');title.textContent=(item.type==='income'?'+':'-')+money(item.amount)+' ₮';
  const note=document.createElement('p');note.textContent=item.note||'No description';
  const date=document.createElement('small');date.textContent=item.date;
  const del=document.createElement('button');del.textContent='Delete';del.className='delete';
  del.onclick=()=>{finances.splice(index,1);save('mgooFinances',finances);showFinance()};
  div.append(title,note,date,del);list.appendChild(div);
 });
 document.getElementById('incomeTotal').textContent=money(income)+' ₮';
 document.getElementById('expenseTotal').textContent=money(expense)+' ₮';
 document.getElementById('balanceTotal').textContent=money(income-expense)+' ₮';
 const max=Math.max(income,expense,1);
 document.getElementById('incomeBar').style.width=(income/max*100)+'%';
 document.getElementById('expenseBar').style.width=(expense/max*100)+'%';
 const budget=Number(budgets[month]||0);document.getElementById('budgetInput').value=budget||'';
 const used=budget?Math.min(expense/budget*100,100):0;
 document.getElementById('budgetProgress').style.width=used+'%';
 document.getElementById('budgetUsage').textContent=budget?money(expense)+' / '+money(budget)+' ₮ ('+Math.round(expense/budget*100)+'%)':'Set your monthly budget ♡';
}

// PROFILE
let profile=load('mgooProfile',{name:'',birthday:'',bio:'',photo:''});
function showProfile(){
 document.getElementById('profileName').value=profile.name||'';
 document.getElementById('profileBirthday').value=profile.birthday||'';
 document.getElementById('profileBio').value=profile.bio||'';
 document.getElementById('profileGreeting').textContent=profile.name?'Welcome, '+profile.name+' ♡':'';
 const preview=document.getElementById('profilePreview');
 if(profile.photo){preview.src=profile.photo;preview.style.display='block'}else{preview.style.display='none'}
}
document.getElementById('profilePhoto').onchange=function(){
 const file=this.files[0];if(!file)return;
 if(!file.type.startsWith('image/')){alert('Please choose an image.');return}
 if(file.size>3*1024*1024){alert('Choose an image smaller than 3 MB.');this.value='';return}
 const reader=new FileReader();
 reader.onload=e=>{profile.photo=e.target.result;showProfile()};
 reader.readAsDataURL(file);
};
function saveProfile(){
 profile.name=document.getElementById('profileName').value.trim();
 profile.birthday=document.getElementById('profileBirthday').value;
 profile.bio=document.getElementById('profileBio').value.trim();
 try{save('mgooProfile',profile);showProfile();alert('Profile saved ♡')}
 catch(e){alert('Storage is full. Try a smaller profile photo.')}
}

// THEMES
function setTheme(theme){
 if(!['dark','pink','wine','light'].includes(theme))return;
 document.body.dataset.theme=theme;
 localStorage.setItem('mgooTheme',theme);
 document.getElementById('themeMessage').textContent='Theme changed successfully ♡';
}
function loadTheme(){
 const theme=localStorage.getItem('mgooTheme')||'dark';
 document.body.dataset.theme=['dark','pink','wine','light'].includes(theme)?theme:'dark';
}

// REMINDERS
let reminders=load('mgooReminders',[]);
function addReminder(){
 const title=document.getElementById('reminderTitle').value.trim();
 const date=document.getElementById('reminderDate').value;
 const time=document.getElementById('reminderTime').value;
 if(!title||!date||!time){alert('Please complete all reminder fields.');return}
 const due=new Date(date+'T'+time);
 if(Number.isNaN(due.getTime())||due.getTime()<=Date.now()){alert('Please choose a future date and time.');return}
 reminders.push({title,date,time,completed:false,notified:false});
 save('mgooReminders',reminders);
 document.getElementById('reminderTitle').value='';
 document.getElementById('reminderDate').value='';
 document.getElementById('reminderTime').value='';
 showReminders();
}
function showReminders(){
 const list=document.getElementById('reminderList');list.innerHTML='<h3>My reminders</h3>';
 reminders.forEach((item,index)=>{
  const div=document.createElement('div');div.className='entry';
  const title=document.createElement('strong');title.textContent=item.title;
  const date=document.createElement('p');date.textContent=item.date+' • '+item.time;
  const status=document.createElement('p');status.className='sub';status.textContent=item.completed?'Completed ♡':'Upcoming';
  const complete=document.createElement('button');complete.textContent=item.completed?'Undo':'Complete';
  complete.onclick=()=>{reminders[index].completed=!reminders[index].completed;save('mgooReminders',reminders);showReminders()};
  const del=document.createElement('button');del.textContent='Delete';del.className='delete';del.style.marginLeft='7px';
  del.onclick=()=>{reminders.splice(index,1);save('mgooReminders',reminders);showReminders()};
  div.append(title,date,status,complete,del);list.appendChild(div);
 });
 if(!reminders.length)list.innerHTML+='<p class="sub">No reminders yet ♡</p>';
}
function checkReminders(){
 let changed=false;
 reminders.forEach(item=>{
  if(item.completed||item.notified)return;
  const due=new Date(item.date+'T'+item.time);
  if(!Number.isNaN(due.getTime())&&Date.now()>=due.getTime()){
   item.notified=true;changed=true;alert('MGOO REMINDER ♡\n'+item.title);
  }
 });
 if(changed){save('mgooReminders',reminders);showReminders()}
}

// BACKUP
const backupKeys=['mgooTasks','mgooHabits','mgooHabitChecks','mgooMoods','mgooDiaries','mgooGoals','mgooFinances','mgooBudgets','mgooProfile','mgooTheme','mgooReminders'];
function exportData(){
 try{
  const backup={app:'MGOO',version:6,exportedAt:new Date().toISOString(),data:{}};
  backupKeys.forEach(key=>{const value=localStorage.getItem(key);if(value!==null)backup.data[key]=JSON.parse(value)});
  const file=new Blob([JSON.stringify(backup,null,2)],{type:'application/json'});
  const url=URL.createObjectURL(file),link=document.createElement('a');
  link.href=url;link.download='MGOO-Backup-'+dateKey(new Date())+'.json';
  document.body.appendChild(link);link.click();link.remove();
  setTimeout(()=>URL.revokeObjectURL(url),1000);
 }catch(e){alert('Could not create backup.')}
}
function importData(){
 const input=document.getElementById('backupFile'),file=input.files[0];
 if(!file){alert('Please select a backup file.');return}
 const reader=new FileReader();
 reader.onload=e=>{
  try{
   const backup=JSON.parse(e.target.result);
   if(backup.app!=='MGOO'||!backup.data||typeof backup.data!=='object'||Array.isArray(backup.data))throw new Error('Invalid');
   if(!confirm('Restore this MGOO backup? Existing MGOO data will be replaced.'))return;
   backupKeys.forEach(key=>{
    if(Object.prototype.hasOwnProperty.call(backup.data,key))localStorage.setItem(key,JSON.stringify(backup.data[key]));
    else localStorage.removeItem(key);
   });
   alert('Backup restored! Please reload MGOO.');
  }catch(err){alert('Invalid or unreadable backup file.')}
 };
 reader.readAsText(file);
}

// INITIALIZE
showTasks();showHabits();showProfile();showReminders();loadTheme();
setInterval(checkReminders,30000);
checkReminders();
</script>
</body>
</html>
