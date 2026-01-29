# usd-mining-app
Demo USD mining reward app (HTML based)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>USD Mining Demo</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
margin:0;
font-family:Segoe UI,Arial;
background:linear-gradient(180deg,#050505,#120012);
color:#fff;
}

.app{max-width:420px;margin:auto;padding:15px}

/* ---------- AUTH ---------- */
.auth{
text-align:center;
margin-top:80px;
}
.auth input{
width:100%;
padding:14px;
margin-top:10px;
border-radius:14px;
border:none;
background:#1e001e;
color:#fff;
}
.auth button{
width:100%;
padding:14px;
margin-top:15px;
border:none;
border-radius:14px;
background:linear-gradient(90deg,#ff0077,#b300ff);
color:#fff;
font-size:16px;
}

/* ---------- CARD ---------- */
.card{
background:rgba(30,0,40,0.9);
border-radius:20px;
padding:16px;
margin-bottom:16px;
box-shadow:0 0 25px rgba(255,0,200,0.25);
}

.title{text-align:center;font-size:22px;font-weight:bold}
.balance{text-align:center;font-size:32px}
.small{text-align:center;color:#ff9df5;font-size:13px}

/* ---------- MINING ---------- */
.miner{
width:170px;height:170px;border-radius:50%;
background:radial-gradient(circle,#ff2fd1,#7a00a8);
display:flex;align-items:center;justify-content:center;
margin:25px auto;
font-size:18px;
cursor:pointer;
transition:0.3s;
box-shadow:0 0 40px rgba(255,0,200,0.6);
}
.miner.active{
animation:pulse 1.5s infinite;
}
@keyframes pulse{
0%{transform:scale(1)}
50%{transform:scale(1.08)}
100%{transform:scale(1)}
}

.timer{text-align:center;font-size:14px;color:#ffd6ff}

/* ---------- FOOTER ---------- */
.footer{
display:flex;justify-content:space-around;
font-size:12px;color:#bbb;margin-top:10px
}
</style>
</head>

<body>

<div class="app">

<!-- LOGIN -->
<div id="auth" class="auth">
<h2>Login / Register</h2>
<input id="user" placeholder="Username">
<input id="pass" type="password" placeholder="Password">
<button onclick="login()">Continue</button>
<p class="small">Demo account (local only)</p>
</div>

<!-- MAIN APP -->
<div id="main" style="display:none">

<div class="title">USD Mining (Demo)</div>

<div class="card">
<div class="balance">$<span id="bal">0.000000</span></div>
<div class="small">+ $0.000000643 / sec</div>
</div>

<div id="mineBtn" class="miner" onclick="toggleMining()">
Start Mining
</div>

<div class="timer">
Mining stops in: <span id="time">04:00:00</span>
</div>

<div class="card">
<b>Daily Reward</b>
<p class="small">$0.02 / day</p>
<button onclick="daily()">Claim</button>
</div>

<div class="card">
<b>Withdraw</b>
<p class="small">Minimum $10 (Demo)</p>
<select>
<option>Bkash</option>
<option>Nagad</option>
<option>Rocket</option>
</select>
<input placeholder="Mobile Number">
<button>Request Withdraw</button>
</div>

<div class="footer">
<div>Home</div>
<div>Reward</div>
<div>Wallet</div>
<div>Profile</div>
</div>

</div>
</div>

<script>
/* ---------- AUTH ---------- */
function login(){
 if(user.value.length<3) return alert("Enter username");
 localStorage.setItem("user",user.value);
 auth.style.display="none";
 main.style.display="block";
}

/* ---------- MINING LOGIC ---------- */
let bal=0;
let rate=0.000000643;
let mining=false;
let maxTime=14400; // 4 hours (seconds)
let timeLeft=maxTime;
let interval, timer;

function toggleMining(){
 if(mining){
 stopMining();
 }else{
 startMining();
 }
}

function startMining(){
 if(timeLeft<=0){timeLeft=maxTime;}
 mining=true;
 mineBtn.classList.add("active");
 mineBtn.innerText="Stop Mining";

 interval=setInterval(()=>{
   bal+=rate;
   balElem.innerText=bal.toFixed(6);
 },1000);

 timer=setInterval(()=>{
   timeLeft--;
   updateTime();
   if(timeLeft<=0) stopMining();
 },1000);
}

function stopMining(){
 mining=false;
 clearInterval(interval);
 clearInterval(timer);
 mineBtn.classList.remove("active");
 mineBtn.innerText="Start Mining";
}

function updateTime(){
 let h=String(Math.floor(timeLeft/3600)).padStart(2,"0");
 let m=String(Math.floor(timeLeft%3600/60)).padStart(2,"0");
 let s=String(timeLeft%60).padStart(2,"0");
 time.innerText=`${h}:${m}:${s}`;
}

function daily(){
 bal+=0.02;
 alert("Daily reward added!");
}

/* ELEMENTS */
let balElem=document.getElementById("bal");
</script>

</body>
</html>
