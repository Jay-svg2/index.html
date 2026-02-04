<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Be My Valentine 💘</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      margin: 0;
    }

    h1, h2 {
      color: #fff;
      margin-bottom: 10px;
      opacity: 0;
      transition: opacity 1s ease;
    }

    h1 {
      font-size: 3rem;
    }

    h2 {
      font-weight: normal;
      font-size: 2rem;
      margin-bottom: 30px;
    }

    .buttons {
      position: relative;
      height: 150px;
      width: 100%;
      opacity: 0;
      transition: opacity 1s ease 1.5s;
    }

    button {
      font-size: 1.2rem;
      padding: 12px 25px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.2s ease;
    }

    #yes {
      background-color: #ff4d6d;
      color: white;
      left: 50%;
      transform: translateX(-50%);
      z-index: 2;
    }

    #no {
      background-color: #fff;
      color: #ff4d6d;
      top: 60px;
      left: 20%;
    }

    #message {
      color: white;
      font-size: 2rem;
      margin-top: 30px;
      display: none;
    }

    .heart {
      position: absolute;
      bottom: -20px;
      animation: floatUp 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity: 0; }
    }
  </style>
</head>
<body>

  <div>
    <h2 id="intro">Mommyyyy, this is for you 🥰</h2>
    <h1 id="valentine">Can you be my Valentine? 💘</h1>

    <div class="buttons">
      <button id="yes" onclick="yesClicked()">Yes 💖</button>
      <button id="no" onmouseover="runAway()">No 😢</button>
    </div>

    <div id="message">
      Yayyy! 💐💖<br>
      I’m so happy you said yes, Mommyyyy 🥰<br>
      Happy Valentine’s 💘
    </div>
  </div>

  <script>
    const yesButton = document.getElementById("yes");
    const noButton = document.getElementById("no");
    const intro = document.getElementById("intro");
    const valentine = document.getElementById("valentine");
    const buttons = document.querySelector(".buttons");
    let scale = 1;

    // Fade in sequence
    window.onload = () => {
      intro.style.opacity = 1;
      setTimeout(() => {
        valentine.style.opacity = 1;
        buttons.style.opacity = 1;
      }, 1500);
    };

    function runAway() {
      scale += 0.15;
      yesButton.style.transform = `translateX(-50%) scale(${scale})`;

      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 100);
      noButton.style.left = x + "px";
      noButton.style.top = y + "px";
    }

    function yesClicked() {
      buttons.style.display = "none";
      document.getElementById("message").style.display = "block";
    }

    function createHeart() {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "💖";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.fontSize = Math.random() * 20 + 15 + "px";
      heart.style.animationDuration = Math.random() * 3 + 4 + "s";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 7000);
    }

    setInterval(createHeart, 300);
  </script>

</body>
</html>
