# ChotuTech-
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>COBRA-X | Shardul Raut Official</title>
    
    <meta name="description" content="Official Secure Node of Shardul Raut. Digital Creator & YouTuber.">
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-database-compat.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        body { background: #000; color: #fff; font-family: sans-serif; overflow-x: hidden; }
        .glass { background: rgba(255, 255, 255, 0.02); backdrop-filter: blur(15px); border: 1px solid rgba(59, 130, 246, 0.2); }
        .glow { text-shadow: 0 0 20px #3b82f6; }
        #chat-window { height: 300px; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; padding-right: 5px; }
        .msg { padding: 10px 15px; border-radius: 15px; font-size: 12px; max-width: 80%; }
        .msg-me { background: rgba(59, 130, 246, 0.3); align-self: flex-end; border-bottom-right-radius: 2px; }
        .msg-other { background: rgba(255, 255, 255, 0.1); align-self: flex-start; border-bottom-left-radius: 2px; }
    </style>
</head>
<body class="p-6 flex flex-col items-center">
    <h1 class="text-6xl font-black italic glow text-blue-500 mb-2">COBRA-X</h1>
    <p class="text-[10px] tracking-[10px] uppercase text-blue-300 mb-10">Shardul Raut • Global Node</p>

    <div class="max-w-6xl w-full grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="glass p-8 rounded-[2.5rem] text-center border-t-2 border-blue-500">
            <i class="fas fa-user-astronaut text-4xl text-blue-400 mb-4"></i>
            <h2 class="text-xl font-bold uppercase">Shardul Raut</h2>
            <p class="text-[10px] text-gray-500 mt-2">Khamgaon, India</p>
            <button onclick="window.open('https://www.youtube.com/@CHOTU_WORLD-SR')" class="w-full mt-6 bg-red-600 py-3 rounded-xl font-bold text-[10px] uppercase">YouTube: 62 Subs</button>
        </div>

        <div class="glass p-8 rounded-[2.5rem] font-mono text-sm border-b-2 border-blue-500">
            <p class="text-blue-400 mb-4">>> SYSTEM_BOOT_v7.0</p>
            <div class="space-y-2 text-xs">
                <p><span class="text-blue-600">DEPT:</span> Computer Engineering</p>
                <p><span class="text-blue-600">SKILLS:</span> Java, C++, HTML5</p>
                <p><span class="text-blue-600">WORK:</span> Digital Creator</p>
            </div>
            <button onclick="window.location.href='upi://pay?pa=shardulraut2049@okaxis&pn=Shardul%20Raut&cu=INR'" class="w-full mt-8 bg-blue-600 py-3 rounded-xl font-bold text-[10px] uppercase">Support (UPI)</button>
        </div>

        <div class="glass p-6 rounded-[2.5rem] border-r-2 border-blue-500 flex flex-col">
            <p class="text-[10px] font-bold text-blue-400 uppercase mb-4">Secure Chat Node</p>
            <div id="chat-window"></div>
            <div class="mt-4 flex gap-2">
                <input id="uName" type="text" placeholder="Naam" class="bg-white/5 border border-white/10 rounded-lg px-2 py-2 text-[10px] w-20">
                <input id="uMsg" type="text" placeholder="Message..." class="bg-white/5 border border-white/10 rounded-lg px-2 py-2 text-[10px] flex-1">
                <button onclick="send()" class="bg-blue-600 px-3 rounded-lg"><i class="fas fa-paper-plane text-xs"></i></button>
            </div>
        </div>
    </div>

    <script>
        // 🔥 PASTE YOUR FIREBASE CONFIG HERE
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY",
            authDomain: "YOUR_PROJECT.firebaseapp.com",
            databaseURL: "YOUR_DATABASE_URL",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT.appspot.com",
            messagingSenderId: "YOUR_ID",
            appId: "YOUR_APP_ID"
        };
        firebase.initializeApp(firebaseConfig);
        const db = firebase.database().ref("global_chat");

        function send() {
            const name = document.getElementById('uName').value || "Guest";
            const msg = document.getElementById('uMsg').value;
            if(msg.trim()) {
                db.push().set({ name, message: msg, time: Date.now() });
                document.getElementById('uMsg').value = "";
            }
        }

        db.on("child_added", (snap) => {
            const data = snap.val();
            const box = document.getElementById('chat-window');
            const isMe = data.name === document.getElementById('uName').value;
            const div = document.createElement('div');
            div.className = `msg ${isMe ? 'msg-me' : 'msg-other'}`;
            div.innerHTML = `<span class="text-[8px] block font-bold opacity-50 mb-1">${data.name}</span>${data.message}`;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        });
    </script>
</body>
</html>
