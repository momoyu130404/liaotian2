# liaotian2
聊天小网站2.0版
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>聊天室</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: -apple-system, "Microsoft YaHei", sans-serif;
    background: #f0f2f5;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
  }
  .app {
    width: 100%;
    max-width: 480px;
    height: 100vh;
    max-height: 720px;
    background: #fff;
    display: flex;
    flex-direction: column;
    box-shadow: 0 0 40px rgba(0,0,0,0.08);
    border-radius: 16px;
    overflow: hidden;
  }
  .header {
    padding: 16px 20px;
    background: #fff;
    border-bottom: 1px solid #eee;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .header h1 { font-size: 17px; color: #1a1a1a; }
  .online {
    font-size: 13px;
    color: #00a884;
    background: #e8f8f3;
    padding: 4px 12px;
    border-radius: 20px;
  }
  .online::before {
    content: '';
    display: inline-block;
    width: 7px; height: 7px;
    background: #00a884;
    border-radius: 50%;
    margin-right: 6px;
  }
  .messages {
    flex: 1;
    overflow-y: auto;
    padding: 16px 20px;
    background: #f7f9fb;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .msg {
    max-width: 80%;
    padding: 10px 14px;
    border-radius: 14px;
    font-size: 15px;
    line-height: 1.5;
    word-break: break-word;
  }
  .msg.mine {
    align-self: flex-end;
    background: #00a884;
    color: #fff;
    border-bottom-right-radius: 4px;
  }
  .msg.other {
    align-self: flex-start;
    background: #fff;
    color: #1a1a1a;
    border-bottom-left-radius: 4px;
    box-shadow: 0 1px 2px rgba(0,0,0,0.06);
  }
  .msg .meta {
    font-size: 11px;
    opacity: 0.65;
    margin-bottom: 3px;
  }
  .input-area {
    padding: 12px 16px;
    background: #fff;
    border-top: 1px solid #eee;
  }
  .emoji-bar {
    display: flex;
    gap: 4px;
    padding: 8px 0;
    overflow-x: auto;
    flex-wrap: nowrap;
  }
  .emoji-bar button {
    background: none;
    border: 1px solid #eee;
    border-radius: 10px;
    font-size: 22px;
    padding: 4px 8px;
    cursor: pointer;
    flex-shrink: 0;
    transition: background 0.15s;
  }
  .emoji-bar button:hover { background: #f0f2f5; }
  .input-row {
    display: flex;
    gap: 8px;
    align-items: center;
  }
  .input-row input {
    flex: 1;
    padding: 12px 16px;
    border: 1px solid #e0e0e0;
    border-radius: 24px;
    font-size: 15px;
    outline: none;
    transition: border-color 0.2s;
  }
  .input-row input:focus { border-color: #00a884; }
  .input-row button {
    padding: 12px 24px;
    background: #00a884;
    color: #fff;
    border: none;
    border-radius: 24px;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
  }
  .input-row button:active { transform: scale(0.97); }
  .name-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.4);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 100;
  }
  .name-box {
    background: #fff;
    padding: 32px;
    border-radius: 20px;
    width: 300px;
    text-align: center;
  }
  .name-box h2 { font-size: 18px; margin-bottom: 16px; color: #1a1a1a; }
  .name-box input {
    width: 100%;
    padding: 12px 16px;
    border: 1px solid #e0e0e0;
    border-radius: 12px;
    font-size: 15px;
    outline: none;
    margin-bottom: 12px;
  }
  .name-box button {
    width: 100%;
    padding: 12px;
    background: #00a884;
    color: #fff;
    border: none;
    border-radius: 12px;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
  }
  .name-box.hide { display: none; }
</style>
</head>
<body>

<div class="name-overlay" id="nameOverlay">
  <div class="name-box">
    <h2>👋 请输入昵称</h2>
    <input type="text" id="nameInput" placeholder="你的名字" maxlength="12" autofocus>
    <button id="nameBtn">进入聊天室</button>
  </div>
</div>

<div class="app">
  <div class="header">
    <h1>💬 公共聊天室</h1>
    <span class="online" id="onlineCount">0 人在线</span>
  </div>
  <div class="messages" id="messages"></div>
  <div class="input-area">
    <div class="emoji-bar" id="emojiBar"></div>
    <div class="input-row">
      <input type="text" id="msgInput" placeholder="输入消息..." maxlength="500">
      <button id="sendBtn">发送</button>
    </div>
  </div>
</div>

<script src="/socket.io/socket.io.js"></script>
<script>
  const socket = io();
  let myName = '';

  const messagesEl = document.getElementById('messages');
  const msgInput = document.getElementById('msgInput');
  const sendBtn = document.getElementById('sendBtn');
  const onlineCount = document.getElementById('onlineCount');
  const nameOverlay = document.getElementById('nameOverlay');
  const nameInput = document.getElementById('nameInput');
  const nameBtn = document.getElementById('nameBtn');
  const emojiBar = document.getElementById('emojiBar');

  // 常用表情包（可自行增删）
  const emojis = ['😀','😂','🥰','😎','🤔','😅','😭','😡','👍','👏','🙏','💪','🎉','🔥','❤️','💔','⭐','🌈','🍕','☕','🐱','🐶','🚀','💡'];

  emojis.forEach(e => {
    const btn = document.createElement('button');
    btn.textContent = e;
    btn.addEventListener('click', () => {
      msgInput.value += e;
      msgInput.focus();
    });
    emojiBar.appendChild(btn);
  });

  // 进入聊天室
  function enterChat() {
    const name = nameInput.value.trim();
    if (!name) { nameInput.focus(); return; }
    myName = name;
    nameOverlay.classList.add('hide');
    msgInput.focus();
  }
  nameBtn.addEventListener('click', enterChat);
  nameInput.addEventListener('keydown', e => { if (e.key === 'Enter') enterChat(); });

  // 发送消息
  function sendMessage() {
    const text = msgInput.value.trim();
    if (!text || !myName) return;
    socket.emit('chat-message', { user: myName, text });
    msgInput.value = '';
    msgInput.focus();
  }
  sendBtn.addEventListener('click', sendMessage);
  msgInput.addEventListener('keydown', e => { if (e.key === 'Enter') sendMessage(); });

  // 接收消息
  socket.on('chat-message', (data) => {
    const div = document.createElement('div');
    const isMine = data.user === myName;
    div.className = 'msg ' + (isMine ? 'mine' : 'other');
    div.innerHTML = `
      <div class="meta">${escapeHtml(data.user)} · ${data.time}</div>
      <div>${escapeHtml(data.text)}</div>
    `;
    messagesEl.appendChild(div);
    messagesEl.scrollTop = messagesEl.scrollHeight;
  });

  // 在线人数
  socket.on('online-count', (count) => {
    onlineCount.textContent = count + ' 人在线';
  });

  function escapeHtml(str) {
    const d = document.createElement('div');
    d.textContent = str;
    return d.innerHTML;
  }
</script>
</body>
</html>
