<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Be My Valentine 💖</title>

  <style>
    * {
      box-sizing: border-box;
      font-family: 'Comic Sans MS', 'Poppins', sans-serif;
    }

    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 20px;
      width: 90%;
      max-width: 400px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }

    h1 {
      font-size: 1.6rem;
      margin-bottom: 10px;
    }

    p {
      font-size: 1rem;
      color: #555;
    }

    .buttons {
      margin-top: 25px;
      position: relative;
      height: 120px;
    }

    button {
      padding: 12px 20px;
      border: none;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    #yesBtn {
      background: #ff4d6d;
      color: white;
    }

    #noBtn {
      background: #ddd;
      color: #333;
      position: absolute;
      right: 0;
    }

    #funnyText {
      margin-top: 10px;
      font-size: 0.9rem;
      color: #888;
    }

    .hidden {
      display: none;
    }

    .final {
      animation: pop 0.6s ease;
    }

    @keyframes pop {
      0% { transform: scale(0.5); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
  </style>
</head>

<body>

  <div class="card" id="mainCard">
    <h1>Hey you 💖</h1>
    <p>Important question. Please think carefully.</p>

    <h1>Will you be my Valentine? 🌹</h1>

    <div class="buttons">
      <button id="yesBtn">Yes 🥰</button>
      <button id="noBtn">No 🙃</button>
    </div>

    <p id="funnyText">👀 The “No” button looks nervous…</p>
  </div>

  <div class="card hidden final" id="finalCard">
    <h1>YAYYYYY 💕</h1>
    <p>
      I knew it 😌  
      <br><br>
      Thank you for being my Valentine.
      <br>
      You just made my day brighter 💖
    </p>
    <h2>🥰🌹🍫</h2>
  </div>

  <script>
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.getElementById("yesBtn");
    const mainCard = document.getElementById("mainCard");
    const finalCard = document.getElementById("finalCard");
    const funnyText = document.getElementById("funnyText");

    const messages = [
      "🏃 Nope nope nope!",
      "😳 Why are you chasing me?",
      "😂 That was close!",
      "😌 You wouldn’t click no anyway",
      "🙃 This button is scared",
      "🐱 Even the cat said no for me"
    ];

    let moveCount = 0;

    noBtn.addEventListener("mouseover", moveButton);
    noBtn.addEventListener("click", moveButton);

    function moveButton() {
      const x = Math.random() * 200 - 100;
      const y = Math.random() * 100 - 50;
      noBtn.style.transform = `translate(${x}px, ${y}px)`;

      moveCount++;
      funnyText.innerText =
        messages[Math.floor(Math.random() * messages.length)];

      if (moveCount > 4) {
        noBtn.innerText = "STOP 😭";
      }
    }

    yesBtn.addEventListener("click", () => {
      mainCard.classList.add("hidden");
      finalCard.classList.remove("hidden");
    });
  </script>

</body>
</html>