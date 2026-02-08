# Purpose-
Click the button darling and see the suprise 😘🧿
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For You ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(120deg, #ff758c, #ff7eb3);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      color: white;
      text-align: center;
    }
    .box {
      background: rgba(255,255,255,0.2);
      padding: 40px;
      border-radius: 20px;
      backdrop-filter: blur(10px);
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }
    button {
      margin-top: 20px;
      padding: 12px 30px;
      border: none;
      border-radius: 30px;
      font-size: 1.1rem;
      cursor: pointer;
      background: #fff;
      color: #ff4f81;
      font-weight: bold;
    }
    .heart {
      position: absolute;
      font-size: 22px;
      animation: float 5s linear infinite;
    }
    @keyframes float {
      0% { transform: translateY(100vh); opacity: 1; }
      100% { transform: translateY(-10vh); opacity: 0; }
    }
  </style>
</head>
<body>

<div class="box">
  <h1 id="title"></h1>
  <p>I have something special for you 💖</p>
  <button onclick="propose()">Click Here 💌</button>
  <h2 id="msg"></h2>
</div>

<script>
  const params = new URLSearchParams(window.location.search);
  const name = params.get("name") || "My Love";

  document.getElementById("title").innerHTML = `Hey ${name} ❤️`;

  function propose() {
    document.getElementById("msg").innerHTML =
      `Will you be my Valentine, ${name}? 💍💖<br>I want to celebrate every moment with you!`;
    for (let i = 0; i < 35; i++) {
      let heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 5000);
    }
  }
</script>

</body>
</html>
