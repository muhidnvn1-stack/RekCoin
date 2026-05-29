# RekCoin
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RekCoin</title>

<style>

body{
    margin:0;
    font-family:Arial;
    background:#08140d;
    color:white;
}

.header{
    padding:20px;
    text-align:center;
    font-size:28px;
    font-weight:bold;
    color:#22c55e;
}

.card{
    background:#112117;
    margin:15px;
    padding:20px;
    border-radius:20px;
    border:1px solid #22c55e;
    box-shadow:0 0 15px #22c55e33;
}

.balance{
    font-size:35px;
    text-align:center;
    color:#22c55e;
}

button{
    width:100%;
    padding:14px;
    border:none;
    border-radius:14px;
    background:#22c55e;
    color:white;
    font-size:16px;
    margin-top:10px;
    cursor:pointer;
    box-shadow:0 0 10px #22c55e;
}

input{
    width:100%;
    padding:12px;
    border:none;
    border-radius:12px;
    margin-top:10px;
}

.menu{
    position:fixed;
    bottom:0;
    width:100%;
    display:flex;
    justify-content:space-around;
    background:#112117;
    padding:10px 0;
    border-top:1px solid #22c55e;
}

.menu button{
    width:auto;
    padding:10px;
    font-size:14px;
}

.page{
    display:none;
    padding-bottom:90px;
}

.active{
    display:block;
}

.task{
    background:#0d1a11;
    padding:15px;
    border-radius:15px;
    margin-top:10px;
}

.auction-img{
    width:100%;
    border-radius:15px;
}

.rank-item{
    padding:10px;
    border-bottom:1px solid #22c55e33;
}

</style>
</head>
<body>

<div class="header">
💎 RekCoin
</div>

<!-- HOME -->
<div class="page active" id="homePage">

<div class="card">
<div class="balance" id="diamondBalance">
💎 0
</div>

<button onclick="mineDiamond()">
💎 Olmos yig‘ish
</button>

<button onclick="dailyBonus()">
🎁 Daily Bonus
</button>
</div>

<div class="card">
<h3>🎁 Bonus Code</h3>

<input type="text" id="bonusInput" placeholder="Bonus code">

<button onclick="useBonusCode()">
Ishlatish
</button>
</div>

<div class="card">
<h3>🌍 Til</h3>

<button onclick="setLanguage('uz')">🇺🇿 O‘zbek</button>
<button onclick="setLanguage('en')">🇺🇸 English</button>
<button onclick="setLanguage('ru')">🇷🇺 Русский</button>
</div>

</div>

<!-- TASKS -->
<div class="page" id="taskPage">

<div class="card">
<h2>📋 Vazifalar</h2>

<div class="task">
<p>📢 Kanalga obuna bo‘ling</p>
<p>💎 Mukofot: 50</p>

<button onclick="joinChannel()">
Obuna bo‘lish
</button>
</div>

<div class="task">
<p>👥 Do‘st taklif qiling</p>
<p>💎 Mukofot: 100</p>
</div>

</div>

</div>

<!-- AUCTION -->
<div class="page" id="auctionPage">

<div class="card">
<h2>⚔ Auction</h2>

<img
class="auction-img"
src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1200"
>

<h3>🧥 NAKURTKA</h3>
<p>💎 4500</p>
<p>⏰ 02:12:44</p>

<button onclick="bidAuction()">
💎 Stavka qo‘yish
</button>
</div>

</div>

<!-- MARKET -->
<div class="page" id="marketPage">

<div class="card">
<h2>🛒 P2P Bozor</h2>

<div class="task">
<p>👑 Premium</p>
<p>💎 3000</p>
</div>

<div class="task">
<p>📢 Reklama</p>
<p>💎 1500</p>
</div>

</div>

</div>

<!-- FREE -->
<div class="page" id="freePage">

<div class="card">
<h2>🎁 Tekin</h2>

<button onclick="freeReward()">
🎁 Tekin mukofot
</button>

<button onclick="spinReward()">
🎡 Spin Wheel
</button>
</div>

</div>

<!-- PROFILE -->
<div class="page" id="profilePage">

<div class="card">
<h2>👤 Profil</h2>

<p>ID: 102938</p>
<p>Level: <span id="level">1</span></p>
<p>Referal: 0</p>
<p>VIP: No</p>
</div>

<div class="card">
<h2>🏆 Reyting</h2>

<div class="rank-item">🥇 @user1 — 💎 50000</div>
<div class="rank-item">🥈 @user2 — 💎 42000</div>
<div class="rank-item">🥉 @user3 — 💎 39000</div>
</div>

</div>

<!-- MENU -->
<div class="menu">
<button onclick="openPage('homePage')">🏠</button>
<button onclick="openPage('taskPage')">📋</button>
<button onclick="openPage('auctionPage')">⚔</button>
<button onclick="openPage('marketPage')">🛒</button>
<button onclick="openPage('freePage')">🎁</button>
<button onclick="openPage('profilePage')">👤</button>
</div>

<script>

let diamond = parseInt(localStorage.getItem('diamond')) || 0;

updateBalance();

function updateBalance(){

 document.getElementById('diamondBalance')
 .innerText = '💎 ' + diamond;

 let level = Math.floor(diamond / 1000) + 1;

 document.getElementById('level')
 .innerText = level;

 localStorage.setItem('diamond', diamond);
}

function mineDiamond(){
 diamond += 1;
 updateBalance();
}

function dailyBonus(){
 diamond += 100;
 alert('🎁 100 olmos berildi');
 updateBalance();
}

function freeReward(){
 diamond += 50;
 alert('🎁 Tekin reward olindi');
 updateBalance();
}

function spinReward(){

 let reward = Math.floor(Math.random() * 500);

 diamond += reward;

 alert('🎡 Siz ' + reward + ' olmos yutdingiz');

 updateBalance();
}

function bidAuction(){

 if(diamond >= 100){

   diamond -= 100;

   alert('⚔ Stavka qo‘yildi');

   updateBalance();

 }else{

   alert('Olmos yetarli emas');
 }
}

function joinChannel(){
 window.open('https://t.me/telegram', '_blank');
}

const bonusCodes = [
 {
   code:'REK100',
   diamond:100
 },
 {
   code:'VIP500',
   diamond:500
 }
];

function useBonusCode(){

 let input =
 document.getElementById('bonusInput')
 .value.toUpperCase();

 let found =
 bonusCodes.find(item => item.code === input);

 if(found){

   diamond += found.diamond;

   alert('🎁 Bonus olindi: ' + found.diamond);

   updateBalance();

 }else{

   alert('Code noto‘g‘ri');
 }
}

function openPage(pageId){

 document.querySelectorAll('.page')
 .forEach(page => {
   page.classList.remove('active');
 });

 document.getElementById(pageId)
 .classList.add('active');
}

function setLanguage(lang){

 localStorage.setItem('language', lang);

 alert('🌍 Til o‘zgartirildi: ' + lang);
}

</script>

</body>
</html>
