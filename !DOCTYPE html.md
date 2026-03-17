<!DOCTYPE html>  
<html>  
<head>  
  <title>最強 数字当てゲーム</title>  
  <style>  
    body {  
      background: black;  
      color: #00ffcc;  
      font-family: monospace;  
      text-align: center;  
      padding-top: 50px;  
    }  
    input, button {  
      padding: 10px;  
      margin: 10px;  
      font-size: 16px;  
    }  
    .life {  
      color: red;  
      font-size: 20px;  
    }  
  </style>  
</head>  
  
<body>  
  
<h1>💻 SYSTEM HACK GAME</h1>  
<p>1〜100のコードを解除しろ</p>  
  
<p>⏱ 残り時間: <span id="time">30</span></p>  
<p class="life">❤️ ライフ: <span id="life">5</span></p>  
  
<input id="guess" type="number">  
<button onclick="check()">送信</button>  
  
<p id="result"></p>  
<button onclick="reset()">🔄 リスタート</button>  
  
<script>  
let answer, life, time, timer;  
  
function start() {  
  answer = Math.floor(Math.random() * 100) + 1;  
  life = 5;  
  time = 30;  
  document.getElementById("life").textContent = life;  
  document.getElementById("time").textContent = time;  
  document.getElementById("result").textContent = "";  
  
  timer = setInterval(() => {  
    time--;  
    document.getElementById("time").textContent = time;  
    if (time <= 0) {  
      clearInterval(timer);  
      document.getElementById("result").textContent = "💀 時間切れ...";  
    }  
  }, 1000);  
}  
  
function check() {  
  let guess = Number(document.getElementById("guess").value);  
  let result = document.getElementById("result");  
  
  if (life <= 0 || time <= 0) return;  
  
  if (guess === answer) {  
    result.textContent = "🎉 HACK成功！";  
    clearInterval(timer);  
  } else {  
    life--;  
    document.getElementById("life").textContent = life;  
  
    if (guess < answer) {  
      result.textContent = "↑ もっと上だ";  
    } else {  
      result.textContent = "↓ もっと下だ";  
    }  
  
    if (life <= 0) {  
      result.textContent = "💀 アクセス拒否...";  
      clearInterval(timer);  
    }  
  }  
}  
  
function reset() {  
  clearInterval(timer);  
  start();  
}  
  
start();  
</script>  
  
</body>  
</html>  
