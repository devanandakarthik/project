# HerShield

HerShield ensures women’s safety using SOS, real-time alerts, health tips, and safe-path guidance.

---

## 📌 Overview

HerShield is a web-based women safety platform that provides:

- 🚨 Emergency SOS Alerts  
- 📍 Real-time location-based awareness  
- 🛣 Safe path guidance  
- 🛡 Safety precautions & tools  
- 💗 Women's health support  
- 👥 Community engagement  

This project was built as part of **Tink-Her-Hack** by **Team Innovate**.

---

## 🚀 Features

### 🔴 SOS Emergency Mode  
- Instant SOS activation  
- Alerts nearby authorities  
- Notifies trusted contacts  
- Simulated audio recording  
- Safety status indicators  

### 🛣 Safe Path  
- Shows secure routes  
- Lists nearest safe locations  
- Helps avoid unsafe areas  

### 👥 Community  
- A safe space for women  
- Share updates & experiences  
- Read daily safety posts  

### 🧰 Tools  
- Safety Precautions  
- Women’s Health Tips  
- Essential emergency tools  
- Helpline numbers  

### 💗 Health Tips  
- Menstrual health  
- Self-care  
- Diet & wellness  

---

## 🔧 Tech Stack

- **HTML5**
- **CSS3**
- **JavaScript**
- **Responsive Web App Design**

---
## 📂 Project Structure

---
##code
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HerShield</title>

<!-- MATERIAL ICONS -->
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">

<style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
        font-family: 'Segoe UI', Roboto, sans-serif;
        background: #fff;
        overflow-x: hidden;
    }

    .screen { display: none; min-height: 100vh; flex-direction: column; }
    .screen.active { display: flex; animation: fadeIn 0.4s ease; }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(10px); }
        to { opacity: 1; transform: translateY(0); }
    }

    /* HEADER */
    .app-bar {
        background: linear-gradient(90deg, #b1004c, #d6006e);
        padding: 18px 22px; color: white;
        font-size: 22px; font-weight: 600;
        box-shadow: 0 3px 15px rgba(0,0,0,0.2);
    }

    .body {
        flex: 1; display: flex;
        justify-content: center; align-items: center;
        padding: 25px;
        flex-direction: column;
        padding-bottom: 90px;
    }

    /* BUTTON */
    .btn {
        padding: 14px 26px;
        background: linear-gradient(45deg,#b1004c,#d6006e);
        color: white; border: none;
        border-radius: 10px; cursor: pointer;
        font-size: 17px; font-weight: 600;
        box-shadow: 0 6px 20px rgba(179, 0, 82, 0.3);
    }

    /* INPUT */
    .input-field {
        width: 100%; max-width: 320px;
        padding: 14px; margin: 12px 0;
        border-radius: 8px;
        border: 2px solid #d6006e33;
        font-size: 16px;
    }

    /* DASHBOARD SOS */
    .sos-big {
        width: 180px;
        height: 180px;
        border-radius: 50%;
        background: #ff3333;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 45px;
        font-weight: bold;
        margin-bottom: 30px;
        animation: pulse 1.5s infinite;
        cursor: pointer;
        border: none;
    }

    @keyframes pulse {
        0% { transform: scale(1); }
        50% { transform: scale(1.08); }
        100% { transform: scale(1); }
    }

    /* FEATURE GRID */
    .grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
        width: 90%;
    }

    .feature-card {
        padding: 20px;
        background: white;
        text-align: center;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        font-weight: 600;
        border-top: 5px solid #d6006e;
        cursor: pointer;
    }

    /* BOTTOM NAVBAR */
    .bottom-nav {
        height: 65px;
        background: #ffffff;
        border-top: 2px solid #eee;
        position: fixed;
        bottom: 0; left: 0; width: 100%;
        display: flex;
        justify-content: space-around;
        align-items: center;
        z-index: 10;
    }

    .nav-item {
        text-align: center;
        color: #555;
        font-size: 13px;
        cursor: pointer;
    }

    .nav-item .material-icons {
        display: block;
        font-size: 28px;
        margin-bottom: 2px;
    }

    .nav-active {
        color: #d6006e;
    }
</style>
</head>

<body>

<!-- WELCOME -->
<div id="welcome" class="screen active">
    <div class="app-bar">HerShield</div>
    <div class="body">
        <h1 style="font-size: 42px; color:#b1004c; margin-bottom:30px;">
            Welcome to HerShield
        </h1>
        <button class="btn" onclick="openScreen('login')">Continue</button>
    </div>
</div>

<!-- LOGIN -->
<div id="login" class="screen">
    <div class="app-bar">Login</div>
    <div class="body">
        <input class="input-field" type="text" placeholder="Email / Phone Number">
        <input class="input-field" type="password" placeholder="Password">

        <button class="btn" onclick="openScreen('dashboard')">Login</button>

        <p onclick="openScreen('signup')" style="color:#d6006e; margin-top:15px; cursor:pointer;">
            Create Account
        </p>
    </div>
</div>

<!-- SIGNUP -->
<div id="signup" class="screen">
    <div class="app-bar">Create Account</div>
    <div class="body">
        <input class="input-field" placeholder="Full Name">
        <input class="input-field" placeholder="Email">
        <input class="input-field" placeholder="Password">
        <input class="input-field" placeholder="Confirm Password">

        <button class="btn" onclick="openScreen('dashboard')">Sign Up</button>
    </div>
</div>


<!-- DASHBOARD -->
<div id="dashboard" class="screen">
    <div class="app-bar">Dashboard</div>

    <div class="body">

        <!-- SOS Button -->
        <button class="sos-big" onclick="goToSOS()">SOS</button>

        <!-- Feature Grid -->
        <div class="grid">

            <div class="feature-card" onclick="openScreen('safePath')">
                Safe Path
            </div>

            <div class="feature-card" onclick="goToSOS()">
                Emergency
            </div>

            <div class="feature-card" onclick="gotoCommunity()">
                Community
            </div>            
            

            <div class="feature-card" onclick="openScreen('tools')">
                Tools
            </div>

            <div class="feature-card" onclick="openScreen('login')">
                Logout
            </div>

        </div>
    </div>
</div>

<!-- TOOLS -->
 
<div id="tools" class="screen">
    <div class="app-bar">Tools</div>

    <div class="body" style="padding-top: 20px;">

        <h2 style="color:#b1004c; font-size:24px; margin-bottom:20px;">
            Essential Tools for Your Safety
        </h2>

        <!-- Safety Precautions -->
        <div class="feature-card" style="width:90%; text-align:left;" onclick="openScreen('safetyPrecautions')">
            <div style="font-size:20px; font-weight:700; color:#d6006e;">🛡 Safety Precautions</div>
            <div style="font-size:14px; color:#444; margin-top:5px;">
                Important tips for safety in public, travel, and home situations.
            </div>
        </div>

        <!-- Health Tips -->
        <div class="feature-card" style="width:90%; text-align:left;" onclick="openScreen('healthTips')">
            <div style="font-size:20px; font-weight:700; color:#d6006e;">💗 Women Health Tips</div>
            <div style="font-size:14px; color:#444; margin-top:5px;">
                Menstrual health, diet, self-care & wellness tips for women.
            </div>
        </div>

        <!-- More Essentials -->
        <div class="feature-card" style="width:90%; text-align:left;" onclick="openScreen('moreEssentials')">
            <div style="font-size:20px; font-weight:700; color:#d6006e;">✨ More Essentials</div>
            <div style="font-size:14px; color:#444; margin-top:5px;">
                Emergency numbers, travel safety, stress relief tools & more.
            </div>
        </div>

    </div>
</div>

<!-- SAFETY PRECAUTIONS PAGE -->
<div id="safetyPrecautions" class="screen">
    <div class="app-bar">Safety Precautions</div>
    <div class="body" style="padding:20px; text-align:left;">
        <h2 style="color:#b1004c;">Must-Follow Safety Tips</h2>
        <ul style="margin-top:15px; font-size:18px; line-height:1.6;">
            <li>Avoid isolated areas whenever possible.</li>
            <li>Share your live location with someone you trust.</li>
            <li>Carry a small self-defense tool.</li>
            <li>Use well-lit and busy roads.</li>
            <li>Do not share personal details with strangers.</li>
            <li>Stay alert while using public transport.</li>
        </ul>

        <button class="btn" style="margin-top:30px;" onclick="openScreen('tools')">
            Back to Tools
        </button>
    </div>
</div>

<!-- HEALTH TIPS PAGE -->
<div id="healthTips" class="screen">
    <div class="app-bar">Health Tips</div>
    <div class="body" style="padding:20px; text-align:left;">
        <h2 style="color:#b1004c;">Women's Health Tips</h2>
        <ul style="margin-top:15px; font-size:18px; line-height:1.6;">
            <li>Drink at least 2.5L water daily.</li>
            <li>Eat iron-rich foods during periods.</li>
            <li>Track your menstrual cycle regularly.</li>
            <li>Exercise lightly for 20 minutes a day.</li>
            <li>Maintain sleep hygiene (7–8 hours).</li>
        </ul>

        <button class="btn" style="margin-top:30px;" onclick="openScreen('tools')">
            Back to Tools
        </button>
    </div>
</div>

<!-- MORE ESSENTIALS PAGE -->
<div id="moreEssentials" class="screen">
    <div class="app-bar">More Essentials</div>
    <div class="body" style="padding:20px; text-align:left;">
        <h2 style="color:#b1004c;">Additional Safety Tools</h2>
        <ul style="margin-top:15px; font-size:18px; line-height:1.6;">
            <li>Women Helpline: 1091</li>
            <li>Travel safety checklist</li>
            <li>Stress relief & breathing exercises</li>
            <li>Self-defense video collection</li>
        </ul>

        <button class="btn" style="margin-top:30px;" onclick="openScreen('tools')">
            Back to Tools
        </button>
    </div>
</div>


<!-- NAVBAR -->
<div class="bottom-nav">
    <div class="nav-item" onclick="openScreen('dashboard', this)">
        <span class="material-icons">home</span>
        Home
    </div>

    <div class="nav-item" onclick="goToSafePath()">
        <span class="material-icons">map</span>
        Safe Path
    </div>

    <div class="nav-item" onclick="goToSOS()" style="color:#ff0000;">
        <span class="material-icons" style="font-size:36px;">warning</span>
        SOS
    </div>

    <div class="nav-item" onclick="openScreen('tools', this)">
        <span class="material-icons">build</span>
        Tools
    </div>
</div>


<script>
/* SWITCH SCREEN (internal screens) */
function openScreen(id, element) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');

    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('nav-active'));
    if (element) element.classList.add('nav-active');
}

/* OPEN SOS HTML FILE */
function goToSOS() {
    window.location.href = "sos.html";
}

/* OPEN SAFE PATH HTML */
function goToSafePath() {
    window.location.href = "SafePath.html";
}

function goToCommunity() {
    window.location.href = "community.html";
}

window.onload = function () {
    openScreen("welcome");
};
</script>

</body>
</html>

