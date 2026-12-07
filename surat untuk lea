
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Letter For Lea ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  font-family: Georgia, serif;
  background: linear-gradient(135deg, #fff0f3, #fce1e8, #fff7f0);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
  color: #71434f;
}

.container {
  width: 90%;
  max-width: 440px;
  text-align: center;
  padding: 30px 20px;
  position: relative;
  z-index: 2;
}

.small {
  font-family: Arial, sans-serif;
  font-size: 12px;
  letter-spacing: 4px;
  color: #b77a8b;
  margin-bottom: 20px;
}

h1 {
  font-size: 34px;
  margin-bottom: 12px;
  font-weight: normal;
}

.subtitle {
  font-size: 15px;
  line-height: 1.8;
  margin-bottom: 35px;
}

.envelope {
  width: 230px;
  height: 155px;
  margin: 30px auto;
  position: relative;
  background: #d98da2;
  border-radius: 5px;
  cursor: pointer;
  box-shadow: 0 15px 35px #c77c9250;
}

.envelope:before {
  content: "";
  position: absolute;
  inset: 0;
  background: #e8a7b7;
  clip-path: polygon(0 0, 50% 60%, 100% 0);
  z-index: 3;
  transform-origin: top;
  transition: transform 0.8s;
}

.envelope:after {
  content: "♥";
  position: absolute;
  top: 55px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 35px;
  color: #fff4f5;
  z-index: 4;
}

.envelope.open:before {
  transform: rotateX(180deg);
}

button {
  border: none;
  background: #b96f86;
  color: white;
  padding: 14px 32px;
  border-radius: 30px;
  font-size: 14px;
  cursor: pointer;
  box-shadow: 0 6px 18px #b96f8640;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-3px);
  background: #a85b74;
}

.letter {
  display: none;
  background: #fffaf7;
  padding: 30px 24px;
  border-radius: 15px;
  margin-top: 25px;
  text-align: left;
  line-height: 1.9;
  box-shadow: 0 10px 35px #9f637020;
  animation: appear 1s ease;
}

.letter h2 {
  text-align: center;
  font-weight: normal;
  margin-bottom: 20px;
  color: #ad657b;
}

.letter p {
  font-size: 15px;
  margin-bottom: 15px;
}

.signature {
  text-align: right;
  margin-top: 25px;
  font-style: italic;
}

.footer {
  margin-top: 30px;
  font-size: 12px;
  color: #b77a8b;
}

.heart {
  position: fixed;
  bottom: -30px;
  animation: float 7s linear infinite;
  opacity: 0.5;
  pointer-events: none;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
</head>

<body>

<div class="container">

  <div class="small">A LITTLE SURPRISE FOR YOU</div>

  <h1>For You, Lea ❤️</h1>

  <p class="subtitle">
    Ada sesuatu yang ingin aku sampaikan.<br>
    Bukalah surat kecil ini.
  </p>

  <div class="envelope" id="envelope"></div>

  <button onclick="openLetter()">
    Buka Surat ❤️
  </button>

  <div class="letter" id="letter">

    <h2>Dear Lea,</h2>

    <p>
      Hai Lea...
    </p>

    <p>
     Gimana harimu? Sukacita atau dukacita?
     aku SA mu ga tau ya keadaanmu tapi aku percaya kamu
     baik baik aja, selama ada Tuhan yang belakangmu, dan
     selama kamu mengandalkan Tuhan, pasti hal hal baik akan
     datang padamu. Allah itu kasih demikian juga aku mengasihimu
     Semangat ya, jangan sampe kamu patah semangat, tetep maju terus!
    </p>

    <p>
      Terima kasih sudah bisa bertahan sejauh ini di keadaan yang
      mungkin kamu sulit hadapi, kamu mungkin mengeluh, marah, kecewa
      but That’s very meaningful for your life lessons.
    </p>

    <p>
      Aku tidak tahu bagaimana hari-harimu ke depan,
      tetapi aku berharap kamu selalu menemukan
      kebahagiaan, ketenangan, dan alasan untuk tersenyum.
    </p>

    <p>
      Semoga kamu selalu baik-baik saja, Lea.
      Jangan lupa sukacita, ya. ❤️
    </p>

    <div class="signature">
      With love,<br>
      Someone who cares ❤️
    </div>

  </div>

  <div class="footer">
    Made with love, just for you.
  </div>

</div>

<script>
function openLetter() {
  document.getElementById("letter").style.display = "block";
  document.getElementById("envelope").classList.add("open");

  document.querySelector("button").style.display = "none";

  document.getElementById("letter").scrollIntoView({
    behavior: "smooth",
    block: "center"
  });
}

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "♥";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (15 + Math.random() * 20) + "px";
  heart.style.animationDuration = (5 + Math.random() * 5) + "s";

  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 10000);
}

setInterval(createHeart, 700);
</script>

</body>
</html>
