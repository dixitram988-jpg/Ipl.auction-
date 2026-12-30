# Ipl.auction-
Under game they are tag team and buy player for making best team
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IPL Mega Auction</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  padding: 18px;
  font-family: Arial, sans-serif;
  background: #101827;
  color: white;
}
.container { max-width: 850px; margin: auto; }
h1 { color: #fbbf24; text-align: center; }
.card {
  background: #1e293b;
  padding: 18px;
  border-radius: 14px;
  margin: 15px 0;
}
button, select {
  padding: 12px;
  margin: 5px;
  border: none;
  border-radius: 8px;
  font-weight: bold;
}
button {
  background: #fbbf24;
  cursor: pointer;
}
button:disabled { opacity: .5; }
input, select {
  background: white;
  color: #111827;
}
.player {
  padding: 12px;
  border-bottom: 1px solid #475569;
}
.hidden { display: none; }
.purse { color: #4ade80; font-weight: bold; }
</style>
</head>
<body>

<div class="container">
<h1>🏏 IPL MEGA AUCTION</h1>
<p style="text-align:center">
Build your dream IPL team!
</p>

<div class="card" id="setup">
<h2>Choose Your Team</h2>
<select id="teamSelect">
<option>CSK</option>
<option>MI</option>
<option>RCB</option>
<option>KKR</option>
<option>SRH</option>
<option>RR</option>
<option>DC</option>
<option>PBKS</option>
<option>GT</option>
<option>LSG</option>
</select>
<button onclick="startGame()">Start Auction</button>
</div>

<div class="card hidden" id="auction">
<h2 id="teamName"></h2>
<p class="purse">Remaining Purse: ₹<span id="purse">120</span> Cr</p>
<hr>

<h2>Current Player</h2>
<h2 id="playerName">Player Name</h2>
<p>Role: <span id="role"></span></p>
<p>Base Price: ₹<span id="base"></span> Cr</p>

<h2>Current Bid: ₹<span id="bid">0</span> Cr</h2>

<button onclick="placeBid(0.5)">+ ₹0.5 Cr</button>
<button onclick="placeBid(1)">+ ₹1 Cr</button>
<button onclick="placeBid(2)">+ ₹2 Cr</button>
<br>
<button onclick="buyPlayer()">SOLD</button>
<button onclick="skipPlayer()">SKIP</button>
</div>

<div class="card hidden" id="squadCard">
<h2>My Team Squad</h2>
<div id="squad"></div>
</div>

<div class="card">
<h2>Auction Results</h2>
<div id="results"></div>
</div>
</div>

<script>
const players = [
 {name:"Aarav Sharma",role:"Batsman",base:2},
 {name:"Vihaan Patel",role:"Batsman",base:1.5},
 {name:"Kabir Singh",role:"Batsman",base:2},
 {name:"Arjun Mehta",role:"Batsman",base:1},
 {name:"Ishaan Rao",role:"Batsman",base:1.5},
 {name:"Aditya Das",role:"Wicketkeeper",base:2},
 {name:"Dev Malhotra",role:"Wicketkeeper",base:1.5},
 {name:"Atharv Nair",role:"All-rounder",base:2},
 {name:"Krish Verma",role:"All-rounder",base:1.5},
 {name:"Anay Reddy",role:"Bowler",base:2},
 {name:"Vivaan Iyer",role:"Bowler",base:1.5},
 {name:"Ayaan Khan",role:"Bowler",base:1}
];

let index = 0;
let purse = 120;
let currentBid = 0;
let squad = [];

function startGame() {
 const team = document.getElementById("teamSelect").value;
 document.getElementById("teamName").innerText =
 "Your Team: " + team;
 document.getElementById("setup").classList.add("hidden");
 document.getElementById("auction").classList.remove("hidden");
 showPlayer();
}

function showPlayer() {
 if(index >= players.length) {
   document.getElementById("playerName").innerText =
   "Auction Completed!";
   document.getElementById("role").innerText = "";
   document.getElementById("base").innerText = "-";
   document.getElementById("bid").innerText = "0";
   document.querySelectorAll("#auction button")
     .forEach(b => b.disabled = true);
   return;
 }

 const p = players[index];
 currentBid = p.base;
 document.getElementById("playerName").innerText = p.name;
 document.getElementById("role").innerText = p.role;
 document.getElementById("base").innerText = p.base;
 document.getElementById("bid").innerText = currentBid;
}

function placeBid(amount) {
 if(index >= players.length) return;
 let newBid = currentBid + amount;
 if(newBid > purse) {
   alert("Not enough virtual purse!");
   return;
 }
 currentBid = newBid;
 document.getElementById("bid").innerText = currentBid;
}

function buyPlayer() {
 if(index >= players.length) return;
 purse -= currentBid;
 const p = players[index];

 squad.push({...p, price:currentBid});
 document.getElementById("purse").innerText = purse;

 document.getElementById("squadCard").classList.remove("hidden");
 document.getElementById("squad").innerHTML = squad.map(p =>
 `<div class="player">${p.name} — ${p.role} — ₹${p.price} Cr</div>`
 ).join("");

 document.getElementById("results").innerHTML +=
 `<div class="player">${p.name} SOLD for ₹${currentBid} Cr</div>`;

 index++;
 showPlayer();
}

function skipPlayer() {
 if(index >= players.length) return;
 const p = players[index];

 document.getElementById("results").innerHTML +=
 `<div class="player">${p.name} — UNSOLD</div>`;

 index++;
 showPlayer();
}
</script>
</body>
</html>

HTML
