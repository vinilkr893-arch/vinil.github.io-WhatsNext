<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WhatsNext - Horror Live Chat</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Creepster&family=Nosifer&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            height: 100vh;
            overflow: hidden;
            background: 
                radial-gradient(circle at 20% 80%, rgba(120,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(255,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(120,219,255,0.3) 0%, transparent 50%),
                #0a0a0a;
            position: relative;
            color: #e0e0e0;
        }

        /* Horror Background Effects */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
        }

        .lightning {
            position: absolute;
            width: 3px;
            height: 100px;
            background: #fff;
            opacity: 0;
            animation: lightning 3s infinite;
        }

        .fog {
            position: absolute;
            width: 200%;
            height: 200%;
            background: 
                radial-gradient(ellipse 100% 60% at 40% 40%, rgba(120,119,198,0.1) 0%, transparent 50%),
                radial-gradient(ellipse 100% 40% at 80% 80%, rgba(255,119,198,0.1) 0%, transparent 50%),
                radial-gradient(ellipse 100% 40% at 20% 20%, rgba(120,219,255,0.1) 0%, transparent 50%);
            animation: fog 20s infinite linear;
        }

        @keyframes lightning {
            0%, 90%, 100% { opacity: 0; transform: scale(1); }
            91% { opacity: 1; transform: scale(1.2); }
            92% { opacity: 0; }
        }

        @keyframes fog {
            0% { transform: translateX(-50%) translateY(-50%) rotate(0deg); }
            100% { transform: translateX(-25%) translateY(-25%) rotate(2deg); }
        }

        /* App Container */
        .app-container {
            height: 100vh;
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 350px 1fr 350px;
            gap: 0;
        }

        /* Left Panel - Connect */
        .connect-panel {
            background: rgba(20,20,20,0.95);
            backdrop-filter: blur(20px);
            border-right: 1px solid #444;
            padding: 2rem;
            display: flex;
            flex-direction: column;
        }

        .logo {
            font-family: 'Nosifer', cursive;
            font-size: 2.5rem;
            color: #ff4444;
            text-align: center;
            margin-bottom: 2rem;
            text-shadow: 0 0 20px #ff4444;
            animation: glow 2s infinite alternate;
        }

        @keyframes glow {
            from { text-shadow: 0 0 20px #ff4444; }
            to { text-shadow: 0 0 30px #ff4444, 0 0 40px #ff4444; }
        }

        .connect-form {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .form-group {
            position: relative;
        }

        .form-group input {
            width: 100%;
            padding: 1rem;
            background: rgba(0,0,0,0.7);
            border: 1px solid #666;
            border-radius: 10px;
            color: #fff;
            font-size: 1rem;
        }

        .form-group input:focus {
            outline: none;
            border-color: #ff4444;
            box-shadow: 0 0 20px rgba(255,68,68,0.3);
        }

        .connect-btn {
            background: linear-gradient(45deg, #ff4444, #cc0000);
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
        }

        .connect-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(255,68,68,0.4);
        }

        .online-users {
            margin-top: 2rem;
            padding-top: 1rem;
            border-top: 1px solid #444;
        }

        .user-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 0.8rem;
            background: rgba(255,68,68,0.1);
            border-radius: 8px;
            margin-bottom: 0.5rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .user-item:hover {
            background: rgba(255,68,68,0.2);
            transform: translateX(5px);
        }

        .user-status {
            width: 10px;
            height: 10px;
            background: #00ff00;
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.5; }
            100% { opacity: 1; }
        }

        /* Chat Panel */
        .chat-panel {
            background: rgba(10,10,10,0.95);
            backdrop-filter: blur(20px);
            display: flex;
            flex-direction: column;
            border-left: 1px solid #444;
            border-right: 1px solid #444;
        }

        .chat-header {
            background: rgba(255,68,68,0.2);
            padding: 1.5rem;
            text-align: center;
            border-bottom: 1px solid #444;
            font-family: 'Creepster', cursive;
            font-size: 1.5rem;
            color: #ff6666;
        }

        .messages {
            flex: 1;
            padding: 2rem;
            overflow-y: auto;
            max-height: calc(100vh - 200px);
        }

        .message {
            margin-bottom: 1.5rem;
            animation: messageSlide 0.3s ease-out;
        }

        @keyframes messageSlide {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .message.own {
            text-align: right;
        }

        .message-bubble {
            display: inline-block;
            max-width: 70%;
            padding: 1rem 1.5rem;
            border-radius: 20px;
            position: relative;
        }

        .message.own .message-bubble {
            background: linear-gradient(45deg, #ff4444, #cc0000);
            color: white;
        }

        .message.other .message-bubble {
            background: rgba(100,100,100,0.3);
            color: #e0e0e0;
        }

        .message-sender {
            font-size: 0.8rem;
            opacity: 0.7;
            margin-bottom: 0.5rem;
        }

        .message-time {
            font-size: 0.7rem;
            opacity: 0.5;
            margin-top: 0.3rem;
        }

        .chat-input {
            padding: 1.5rem 2rem;
            background: rgba(20,20,20,0.95);
            border-top: 1px solid #444;
            display: flex;
            gap: 1rem;
        }

        .chat-input input {
            flex: 1;
            padding: 1rem 1.5rem;
            background: rgba(0,0,0,0.7);
            border: 1px solid #666;
            border-radius: 25px;
            color: #fff;
            font-size: 1rem;
        }

        .send-btn {
            background: #ff4444;
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }

        .send-btn:hover {
            background: #cc0000;
            transform: scale(1.05);
        }

        /* Right Panel - Stranger Info */
        .stranger-panel {
            background: rgba(20,20,20,0.95);
            backdrop-filter: blur(20px);
            padding: 2rem;
            display: flex;
            flex-direction: column;
        }

        .stranger-info {
            text-align: center;
            margin-bottom: 2rem;
        }

        .stranger-avatar {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, #ff4444, #666);
            border-radius: 50%;
            margin: 0 auto 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            animation: rotate 10s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Responsive */
        @media (max-width: 1200px) {
            .app-container {
                grid-template-columns: 1fr;
                height: 100vh;
            }
            
            .connect-panel, .stranger-panel {
                display: none;
            }
        }

        /* Scrollbar */
        .messages::-webkit-scrollbar {
            width: 8px;
        }

        .messages::-webkit-scrollbar-track {
            background: rgba(0,0,0,0.3);
        }

        .messages::-webkit-scrollbar-thumb {
            background: #ff4444;
            border-radius: 4px;
        }
    </style>
</head>
<body>
    <!-- Horror Background -->
    <div class="bg-animation">
        <div class="fog"></div>
        <div class="lightning" style="top:10%; left:10%; animation-delay: 0s;"></div>
        <div class="lightning" style="top:30%; right:20%; animation-delay: 1s;"></div>
        <div class="lightning" style="top:70%; left:60%; animation-delay: 2s;"></div>
    </div>

    <div class="app-container">
        <!-- Left Panel - Connect -->
        <div class="connect-panel">
            <div class="logo">WHATS NEXT?</div>
            
            <div class="connect-form">
                <div class="form-group">
                    <input type="email" id="gmailInput" placeholder="Enter Gmail (you@gmail.com)" required>
                </div>
                <button class="connect-btn" onclick="connectUser()">🔗 CONNECT TO STRANGER</button>
            </div>

            <div class="online-users">
                <h3 style="margin-bottom: 1rem; color: #ff6666;">👻 Online Strangers</h3>
                <div class="user-item" onclick="selectStranger('ghost1@gmail.com')">
                    <div class="user-status"></div>
                    <div>
                        <div>👻 GhostUser1</div>
                        <div style="font-size: 0.8rem; opacity: 0.6;">ghost1@gmail.com</div>
                    </div>
                </div>
                <div class="user-item" onclick="selectStranger('demon2@gmail.com')">
                    <div class="user-status"></div>
                    <div>
                        <div>😈 DemonUser2</div>
                        <div style="font-size: 0.8rem; opacity: 0.6;">demon2@gmail.com</div>
                    </div>
                </div>
                <div class="user-item" onclick="selectStranger('shadow3@gmail.com')">
                    <div class="user-status"></div>
                    <div>
                        <div>🌑 ShadowUser3</div>
                        <div style="font-size: 0.8rem; opacity: 0.6;">shadow3@gmail.com</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Chat Panel -->
        <div class="chat-panel">
            <div class="chat-header" id="chatHeader">👻 CONNECT TO START CHATTING 👻</div>
            <div class="messages" id="messages"></div>
            <div class="chat-input">
                <input type="text" id="messageInput" placeholder="Type your horror message..." onkeypress="handleKeyPress(event)">
                <button class="send-btn" onclick="sendMessage()">SEND</button>
            </div>
        </div>

        <!-- Right Panel - Stranger Info -->
        <div class="stranger-panel">
            <div class="stranger-info">
                <div class="stranger-avatar" id="strangerAvatar">👻</div>
                <h3 id="strangerName">No Stranger Connected</h3>
                <p id="strangerEmail">-</p>
                <button class="connect-btn" onclick="endChat()" id="endChatBtn" style="display:none;">💀 END CHAT</button>
            </div>
            <div style="flex:1; display:flex; align-items:center; justify-content:center; color:#666;">
                <div>🔮 Waiting for stranger...</div>
            </div>
        </div>
    </div>

    <script>
        // App State
        let currentUser = '';
        let currentStranger = '';
        let messages = [];
        let messageId = 0;

        // Fake online users
        const fakeUsers = [
            { name: 'GhostUser1', email: 'ghost1@gmail.com', avatar: '👻' },
            { name: 'DemonUser2', email: 'demon2@gmail.com', avatar: '😈' },
            { name: 'ShadowUser3', email: 'shadow3@gmail.com', avatar: '🌑' },
            { name: 'VampireUser4', email: 'vampire4@gmail.com', avatar: '🧛' },
        ];

        // Connect user by Gmail
        function connectUser() {
            const gmail = document.getElementById('gmailInput').value.trim();
            if (!gmail || !gmail.includes('@gmail.com')) {
                alert('😱 Enter a valid Gmail address!');
                return;
            }
            
            currentUser = gmail;
            document.getElementById('chatHeader').innerHTML = `👻 CHATTING AS: ${gmail.split('@')[0].toUpperCase()} 👻`;
            addSystemMessage(`Welcome to the darkness, ${gmail.split('@')[0]}...`);
            
            // Simulate finding stranger
            setTimeout(() => {
                const randomStranger = fakeUsers[Math.floor(Math.random() * fakeUsers.length)];
                selectStranger(randomStranger.email);
            }, 2000);
        }

        // Select stranger
        function selectStranger(strangerEmail) {
            const stranger = fakeUsers.find(u => u.email === strangerEmail);
            if (stranger) {
                currentStranger = strangerEmail;
                document.getElementById('strangerAvatar').textContent = stranger.avatar;
                document.getElementById('strangerName').textContent = stranger.name;
                document.getElementById('strangerEmail').textContent = stranger.email;
                document.getElementById('endChatBtn').style.display = 'block';
                document.getElementById('chatHeader').innerHTML = `💀 CHATTING WITH: ${stranger.name}`;
                addSystemMessage(`Connected to ${stranger.name}... The horror begins...`);
            }
        }

        // Send message
        function sendMessage() {
            const input = document.getElementById('messageInput');
            const text = input.value.trim();
            if (!text || !currentStranger) return;

            // Add own message
            addMessage(text, 'own', currentUser);
            input.value = '';

            // Simulate stranger reply
            setTimeout(() => {
                const replies = [
                    "The shadows are watching...",
                    "What do you hear in the dark?",
                    "Something is behind you...",
                    "Don't look back...",
                    "Are you alone?",
                    "I can see you...",
                    "The door is locked...",
                    "It's too late now...",
                    "Join us...",
                    "Forever..."
                ];
                const reply = replies[Math.floor(Math.random() * replies.length)];
                addMessage(reply, 'other', currentStranger);
            }, 1000 + Math.random() * 2000);
        }

        // Add message to chat
        function addMessage(text, type, sender) {
            const messagesDiv = document.getElementById('messages');
            const senderName = sender.split('@')[0];
            const time = new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
            
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${type}`;
            messageDiv.innerHTML = `
                <div class="message-sender">${senderName}</div>
                <div class="message-bubble">${text}</div>
                <div class="message-time">${time}</div>
            `;
            
            messagesDiv.appendChild(messageDiv);
            messagesDiv.scrollTop = messagesDiv.scrollHeight;
        }

        // Add system message
        function addSystemMessage(text) {
            const messagesDiv = document.getElementById('messages');
            const messageDiv = document.createElement('div');
            messageDiv.style.textAlign = 'center';
            messageDiv.style.color = '#ff6666';
            messageDiv.style.fontStyle = 'italic';
           # vinil.github.io-WhatsNext
