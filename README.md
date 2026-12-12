<ARABIAN TREADER>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARABIAN FOREX BOT PREDICTOR</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#080b10;
color:white;
}

header{
padding:22px 15px;
text-align:center;
background:#111820;
border-bottom:2px solid #c9a544;
}

.logo{
color:#e5c15a;
font-size:23px;
font-weight:bold;
}

.subtitle{
color:#aaa;
font-size:11px;
margin-top:8px;
letter-spacing:2px;
}

.container{
max-width:900px;
margin:auto;
padding:18px;
}

.card{
background:#111820;
border:1px solid #29333e;
border-radius:14px;
padding:20px;
margin-bottom:18px;
}

h2{
color:#e5c15a;
margin-bottom:18px;
font-size:20px;
}

input,select{
width:100%;
padding:14px;
margin:8px 0;
background:#080d13;
border:1px solid #34414d;
border-radius:8px;
color:white;
outline:none;
}

button{
width:100%;
padding:14px;
border:none;
border-radius:8px;
background:#d5ad45;
color:#111;
font-weight:bold;
cursor:pointer;
margin-top:10px;
}

button:hover{
background:#f3d16e;
}

a{
color:#e5c15a;
text-decoration:none;
}

.hidden{
display:none!important;
}

.small{
color:#aaa;
font-size:13px;
text-align:center;
margin-top:15px;
}

.badge{
display:inline-block;
padding:7px 13px;
background:#263c2e;
color:#69e69b;
border-radius:20px;
font-size:12px;
margin-bottom:15px;
}

.stats{
display:grid;
grid-template-columns:1fr 1fr;
gap:12px;
}

.stat{
background:#18212a;
padding:18px;
border-radius:10px;
}

.stat p{
color:#aaa;
font-size:12px;
margin-bottom:8px;
}

.stat h3{
color:#e5c15a;
font-size:17px;
}

.menu{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:8px;
margin-bottom:20px;
}

.menu button{
margin:0;
}

.package{
border:1px solid #66552c;
border-radius:12px;
padding:20px;
margin:13px 0;
background:#151a20;
}

.package h3{
color:#e5c15a;
margin-bottom:12px;
}

.price{
font-size:25px;
font-weight:bold;
margin-bottom:10px;
}

.package p{
color:#aaa;
font-size:13px;
}

.signal{
text-align:center;
padding:25px;
background:#18212a;
border-radius:12px;
}

.signal h1{
color:#e5c15a;
font-size:35px;
margin:15px;
}

.currency{
display:flex;
justify-content:space-between;
padding:13px;
background:#18212a;
border-radius:8px;
margin:8px 0;
}

footer{
text-align:center;
padding:30px 15px;
color:#888;
border-top:1px solid #333;
font-size:13px;
}

footer h3{
color:#e5c15a;
margin-bottom:15px;
}

.whatsapp{
display:inline-block;
padding:13px 22px;
background:#1ca75b;
color:white;
border-radius:8px;
margin:15px;
font-weight:bold;
}

@media(max-width:450px){
.stats{
grid-template-columns:1fr 1fr;
}
.logo{
font-size:19px;
}
}
</style>
</head>

<body>

<header>
<div class="logo">👑 ARABIAN FOREX</div>
<div class="subtitle">
BOT PREDICTOR • PREMIUM TRADING PLATFORM
</div>
</header>

<div class="container">

<!-- REGISTER -->

<div id="register" class="card">

<h2>CREATE YOUR ACCOUNT</h2>

<input id="name" placeholder="Full Name">

<input id="email" type="email" placeholder="Email Address">

<input id="phone" type="tel" placeholder="Phone Number">

<input id="password" type="password" placeholder="Create Password">

<button onclick="registerUser()">CREATE ACCOUNT</button>

<p class="small">
Already have an account?
<a href="#" onclick="showLogin()">Login Here</a>
</p>

</div>

<!-- LOGIN -->

<div id="login" class="card hidden">

<h2>WELCOME BACK</h2>

<input id="loginEmail" placeholder="Email or Phone Number">

<input id="loginPassword" type="password" placeholder="Password">

<button onclick="loginUser()">LOGIN NOW</button>

<p class="small">
Don't have an account?
<a href="#" onclick="showRegister()">Register Here</a>
</p>

</div>

<!-- DASHBOARD -->

<div id="dashboard" class="hidden">

<div class="card">

<h2>WELCOME TO ARABIAN 👑</h2>

<div class="badge">PREMIUM PLATFORM</div>

<p id="welcome"></p>

</div>

<!-- MENU -->

<div class="menu">

<button onclick="section('home')">🏠 Dashboard</button>

<button onclick="section('signals')">📊 Signals</button>

<button onclick="section('packages')">👑 Packages</button>

<button onclick="section('profile')">👤 Profile</button>

<button onclick="logout()">🚪 Logout</button>

</div>

<!-- HOME -->

<div id="home">

<div class="card">

<h2>ACCOUNT OVERVIEW</h2>

<div class="stats">

<div class="stat">
<p>ACCOUNT STATUS</p>
<h3 id="accountStatus">ACTIVE</h3>
</div>

<div class="stat">
<p>MEMBERSHIP</p>
<h3 id="membership">FREE</h3>
</div>

</div>

</div>

<div class="card">

<h2>AVAILABLE CURRENCY PAIRS</h2>

<div class="currency">
<span>EUR/USD</span>
<span>Forex</span>
</div>

<div class="currency">
<span>GBP/USD</span>
<span>Forex</span>
</div>

<div class="currency">
<span>USD/JPY</span>
<span>Forex</span>
</div>

<div class="currency">
<span>XAU/USD</span>
<span>GOLD</span>
</div>

<div class="currency">
<span>GBP/JPY</span>
<span>Forex</span>
</div>

</div>

<div class="card">

<h2>ABOUT ARABIAN</h2>

<p style="color:#aaa;line-height:1.8">
Welcome to ARABIAN FOREX BOT PREDICTOR.
Explore the dashboard, view demo signals and
choose your preferred subscription package.
</p>

</div>

</div>

<!-- SIGNALS -->

<div id="signals" class="hidden">

<div class="card">

<h2>FOREX SIGNAL CENTER</h2>

<select id="pair">
<option>EUR/USD</option>
<option>GBP/USD</option>
<option>USD/JPY</option>
<option>XAU/USD</option>
<option>GBP/JPY</option>
</select>

<button onclick="generateSignal()">
GENERATE DEMO SIGNAL
</button>

<div class="signal" style="margin-top:20px">

<p>DEMO SIGNAL</p>

<h1 id="signalResult">---</h1>

<p id="signalPair">Select Currency Pair</p>

<p id="signalNote" style="color:#aaa;margin-top:15px">
Demo interface only.
</p>

</div>

</div>

<div class="card">

<h2>IMPORTANT NOTICE</h2>

<p style="color:#aaa;line-height:1.8">
The displayed signals are for demonstration
purposes only. They are not live market
predictions or guaranteed trading signals.
Forex trading involves financial risk.
</p>

</div>

</div>

<!-- PACKAGES -->

<div id="packages" class="hidden">

<div class="card">

<h2>👑 PREMIUM SUBSCRIPTIONS</h2>

<p style="color:#aaa">
Choose your preferred membership.
</p>

<div class="package">

<h3>MONTHLY SUBSCRIPTION</h3>

<div class="price">TSh 39,999</div>

<p>30 Days Membership</p>

<button onclick="choosePackage('Monthly','39,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>3 MONTHS SUBSCRIPTION</h3>

<div class="price">TSh 99,999</div>

<p>90 Days Membership</p>

<button onclick="choosePackage('3 Months','99,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>1 YEAR SUBSCRIPTION</h3>

<div class="price">TSh 999,999</div>

<p>365 Days Membership</p>

<button onclick="choosePackage('1 Year','999,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>💎 LIFETIME MEMBERSHIP</h3>

<div class="price">TSh 4,999,999</div>

<p>Lifetime Access</p>

<button onclick="choosePackage('Lifetime','4,999,999')">
SELECT PACKAGE
</button>

</div>

</div>

</div>

<!-- PROFILE -->

<div id="profile" class="hidden">

<div class="card">

<h2>MY PROFILE</h2>

<p style="color:#aaa;margin-bottom:15px">
Account Information
</p>

<p id="profileName"></p>
<br>

<p id="profileEmail"></p>
<br>

<p id="profilePhone"></p>
<br>

<p id="profilePackage"></p>

</div>

</div>

</div>

</div>

<!-- FOOTER -->

<footer>

<h3>👑 ARABIAN FOREX BOT PREDICTOR</h3>

<p>Premium Trading Experience</p>

<a class="whatsapp"
href="https://wa.me/255XXXXXXXXX"
target="_blank">
📲 SUPPORT FOR WHATSAPP
</a>

<p style="margin-top:15px">
© 2026 ARABIAN FOREX. All Rights Reserved.
</p>

</footer>

<script>

let currentUser = null;

function showLogin(){

document.getElementById("register").classList.add("hidden");

document.getElementById("login").classList.remove("hidden");

}

function showRegister(){

document.getElementById("login").classList.add("hidden");

document.getElementById("register").classList.remove("hidden");

}

function registerUser(){

let name=document.getElementById("name").value.trim();

let email=document.getElementById("email").value.trim();

let phone=document.getElementById("phone").value.trim();

let password=document.getElementById("password").value;

if(!name || !email || !phone || !password){

alert("Please complete all fields!");

return;

}

if(!email.includes("@")){

alert("Enter a valid email!");

return;

}

if(password.length<6){

alert("Password must have at least 6 characters!");

return;

}

let users=JSON.parse(localStorage.getItem("arabianUsers")||"[]");

if(users.some(u=>u.email===email || u.phone===phone)){

alert("Account already exists!");

return;

}

let user={

name:name,

email:email,

phone:phone,

password:password,

package:"FREE"

};

users.push(user);

localStorage.setItem("arabianUsers",JSON.stringify(users));

alert("Account Created Successfully!");

showLogin();

}

function loginUser(){

let identity=document.getElementById("loginEmail").value.trim();

let password=document.getElementById("loginPassword").value;

let users=JSON.parse(localStorage.getItem("arabianUsers")||"[]");

let user=users.find(u=>(u.email===identity || u.phone===identity)&&u.password===password);

if(!user){

alert("Invalid Login Details!");

return;

}

currentUser=user;

document.getElementById("login").classList.add("hidden");

document.getElementById("register").classList.add("hidden");

document.getElementById("dashboard").classList.remove("hidden");

updateDashboard();

section("home");

}

function updateDashboard(){

document.getElementById("welcome").innerText=
"Welcome, "+currentUser.name;

document.getElementById("membership").innerText=
currentUser.package;

document.getElementById("profileName").innerText=
"Name: "+currentUser.name;

document.getElementById("profileEmail").innerText=
"Email: "+currentUser.email;

document.getElementById("profilePhone").innerText=
"Phone: "+currentUser.phone;

document.getElementById("profilePackage").innerText=
"Membership: "+currentUser.package;

}

function section(id){

["home","signals","packages","profile"].forEach(s=>{

document.getElementById(s).classList.add("hidden");

});

document.getElementById(id).classList.remove("hidden");

}

function generateSignal(){

let pair=document.getElementById("pair").value;

document.getElementById("signalResult").innerText="DEMO";

document.getElementById("signalPair").innerText=pair;

document.getElementById("signalNote").innerText=
"Illustrative demo only. No live market prediction.";

}

function choosePackage(name,price){

if(!currentUser)return;

let message=
"Hello ARABIAN FOREX SUPPORT. I want to purchase "+
name+" Subscription for TSh "+price+
". My account: "+currentUser.email;

window.open(
"https://wa.me/255708699720?text="+encodeURIComponent(message),
"_blank"
);

}

function logout(){

currentUser=null;

document.getElementById("dashboard").classList.add("hidden");

document.getElementById("login").classList.remove("hidden");

}

</script>

</body>
</html>
