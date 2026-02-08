<!DOCTYPE html>
<html>
<head>
    <title>Techno Game: The Awakening</title>
    <style>
        body { margin: 0; background: #000; color: #00f0ff; font-family: 'Courier New', monospace; overflow: hidden; display: flex; justify-content: center; align-items: center; height: 100vh; }
        #loading-ui { text-align: center; width: 80%; }
        .bar-container { border: 2px solid #00f0ff; height: 30px; width: 100%; margin: 20px 0; position: relative; }
        #bar { background: #00f0ff; height: 100%; width: 0%; transition: width 0.1s; box-shadow: 0 0 15px #00f0ff; }
        .glitch { font-size: 24px; font-weight: bold; text-transform: uppercase; letter-spacing: 5px; animation: glow 2s infinite; }
        @keyframes glow { 0% { opacity: 1; } 50% { opacity: 0.3; } 100% { opacity: 1; } }
    </style>
</head>
<body>
    <div id="loading-ui">
        <div class="glitch">SYSTEM ONLINE: TECHNO GAME</div>
        <div style="margin-top:10px;">SYNCING SQUAD: AYUSH, RAVI, REDHI...</div>
        <div class="bar-container"><div id="bar"></div></div>
        <div id="status">INITIATING 440MB DATA SYNC... 0%</div>
    </div>

    <script>
        let progress = 0;
        const bar = document.getElementById('bar');
        const status = document.getElementById('status');
        
        const loading = setInterval(() => {
            progress += Math.random() * 5;
            if (progress > 100) progress = 100;
            bar.style.width = progress + "%";
            status.innerText = "INITIATING 440MB DATA SYNC... " + Math.floor(progress) + "%";
            
            if (progress >= 100) {
                clearInterval(loading);
                status.innerText = "SYNC COMPLETE. WELCOME TO MUMBAI 2077.";
                setTimeout(() => {
                    document.body.innerHTML = "<h1 style='color:#00f0ff; text-align:center;'>3D WORLD ACTIVE<br><small>Ready for Joystick Control</small></h1>";
                }, 1000);
            }
        }, 100);
    </script>
</body>
</html>


