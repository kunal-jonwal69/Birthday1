<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday 🎉</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ffe6f0, #e6f7ff);
      overflow-x: hidden;
      text-align: center;
    }

    h1 {
      font-size: 3rem;
      margin-top: 20px;
      color: #ff66a3;
      animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    /* Cake */
    .cake {
      position: relative;
      margin: 40px auto;
      width: 180px;
      height: 160px;
    }
    .layer {
      position: absolute;
      width: 100%;
      height: 50px;
      background: #ffb3d9;
      border-radius: 10px;
      box-shadow: inset 0 -10px #ff80bf;
    }
    .layer:nth-child(1) { bottom: 0; }
    .layer:nth-child(2) { bottom: 55px; width: 85%; left: 7.5%; }
    .layer:nth-child(3) { bottom: 110px; width: 70%; left: 15%; }

    .icing {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 15px;
      background: #fff0f5;
      border-radius: 10px;
    }

    .candle {
      position: absolute;
      width: 10px;
      height: 30px;
      background: #ffff99;
      top: -30px;
      left: calc(50% - 5px);
    }
    .flame {
      position: absolute;
      top: -15px;
      left: -3px;
      width: 16px;
      height: 16px;
      background: radial-gradient(circle, #ffcc00 40%, transparent 70%);
      border-radius: 50%;
      animation: flicker 0.2s infinite;
    }

    @keyframes flicker {
      0% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.2); opacity: 0.8; }
      100% { transform: scale(1); opacity: 1; }
    }

    /* Quotes */
    .quote {
      font-size: 1.2rem;
      margin: 20px auto;
      color: #444;
    }

    /* Gallery */
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      margin: 30px;
    }
    .gallery img {
      width: 100%;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      cursor: pointer;
      transition: transform 0.3s;
    }
    .gallery img:hover {
      transform: scale(1.05);
    }

    /* Image Popup */
    .img-popup {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.7);
      display: flex;
      justify-content: center;
      align-items: center;
      visibility: hidden;
      opacity: 0;
      transition: opacity 0.3s ease, visibility 0.3s ease;
    }
    .img-popup.show {
      visibility: visible;
      opacity: 1;
    }
    .img-popup img {
      max-width: 90%;
      max-height: 80%;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.5);
      animation: popIn 0.4s ease;
    }
    @keyframes popIn {
      from { transform: scale(0.5); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    /* Surprise Popup */
    .popup {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.6);
      display: flex;
      justify-content: center;
      align-items: center;
      visibility: hidden;
      opacity: 0;
      transition: opacity 0.3s ease;
    }
    .popup-content {
      background: white;
      padding: 20px;
      border-radius: 20px;
      text-align: center;
      width: 80%;
      max-width: 400px;
      animation: popIn 0.4s ease;
    }
    .popup.show {
      visibility: visible;
      opacity: 1;
    }

    /* Confetti */
    .confetti {
      position: fixed;
      width: 8px; height: 14px;
      top: -20px;
      border-radius: 2px;
      animation: fall linear forwards;
    }
    @keyframes fall {
      to { transform: translateY(110vh) rotate(360deg); }
    }

    /* Special Message Section */
    .special-message {
      background: #fff;
      margin: 40px auto;
      padding: 20px;
      border-radius: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      width: 85%;
      max-width: 600px;
    }
    .special-message h2 {
      color: #ff66a3;
      margin-bottom: 10px;
    }
    .special-message p {
      font-size: 1rem;
      color: #555;
    }
  </style>
</head>
<body>
  <h1>🎂 Happy Birthday 🎉</h1>
  <div class="cake">
    <div class="layer"><div class="icing"></div></div>
    <div class="layer"><div class="icing"></div></div>
    <div class="layer"><div class="icing"></div></div>
    <div class="candle"><div class="flame"></div></div>
  </div>

  <div class="quote" id="quote">Wishing you lots of joy! ✨</div>

  <button onclick="openPopup()">🎁 Open Surprise</button>

  <!-- Surprise Popup -->
  <div class="popup" id="popup">
    <div class="popup-content">
      <h2>🎉 Happy Birthday! 🎉</h2>
      <p>May your day be as special as you are 💖</p>
      <button onclick="closePopup()">Close</button>
    </div>
  </div>

  <!-- Special Messages -->
  <div class="special-message">
    <h2>💌 Special Message</h2>
    <p>You bring happiness everywhere you go. On your birthday, may your heart be filled with endless joy and love. 🥳💖</p>
  </div>

   <!-- Gallery -->
  <h2>📸 Memories Gallery</h2>
  <div class="gallery">
    <img src="https://instagram.fdel27-3.fna.fbcdn.net/v/t1.15752-9/551797136_696043822754830_1079707584719301755_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=0024fc&_nc_ohc=h7wFh6l3nF8Q7kNvwEIYt4L&_nc_oc=AdkTSnXXTddGUEKLybLsBz3nJq3Hsbvicvbky8rtJ9ZKbwD42tXv5FS9gtTg3g5Ugs0&_nc_zt=23&_nc_ht=instagram.fdel27-3.fna&oh=03_Q7cD3QGHBYVADyhbz7LaWAYKiRbu-dkx_F5dld4TCehv-Swfyg&oe=68F79AAE" alt="Photo 1" />
    <img src="https://instagram.fdel27-5.fna.fbcdn.net/v/t1.15752-9/550891404_1493168368803417_4834923696875596860_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=0024fc&_nc_ohc=2ZqxAmJJkwYQ7kNvwGplALX&_nc_oc=AdnJKJv5ZdXrLFocDbftw75YuocGk4yrUpJOI3EmM8QD-8_FeCjVv42vXu0B9hNGx3A&_nc_zt=23&_nc_ht=instagram.fdel27-5.fna&oh=03_Q7cD3QFe1CHXem0eGbto4Ck6QXUReV9-PPNDXdAx13KgJxUuTQ&oe=68F77BF1" alt="Photo 2" />
    <img src="https://instagram.fdel27-3.fna.fbcdn.net/v/t1.15752-9/551711273_1827099772021336_5227009141552026148_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=0024fc&_nc_ohc=Tx-QL3t3CZQQ7kNvwERpIr5&_nc_oc=AdmNdfETbDAZbLlcW-hZqMUtbQpeAyxcmbZnZ12nZicATwMxscYM41UHN8Yeks6lTm8&_nc_zt=23&_nc_ht=instagram.fdel27-3.fna&oh=03_Q7cD3QEiLXC3HrB2Fq3sBblfwbhsFJBqy6Xq7ltjzVC72uZ9cA&oe=68F78138" alt="Photo 3" />
    <img src="https://instagram.fdel27-8.fna.fbcdn.net/v/t1.15752-9/551050333_1123507295957190_6185549130417131633_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=0024fc&_nc_ohc=oGQWMhrutQ4Q7kNvwH5NdTB&_nc_oc=AdnyNHJAFNxh2tGXe7EDYd9iVrynTBtsRiIJAh-Qz6f2wPu1ReZp_ZxVoguHeCqy2wE&_nc_zt=23&_nc_ht=instagram.fdel27-8.fna&oh=03_Q7cD3QGtmphkLIIFXIhkpMkwtrEbVbhZE12GxyiL2o_IcsGCWQ&oe=68F7A1B8" alt="Photo 4" />
    <img src="https://instagram.fdel27-5.fna.fbcdn.net/v/t1.15752-9/552691338_1312301586425259_2663964862886517599_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=0024fc&_nc_ohc=pCqx4X8lVHkQ7kNvwFuHiNn&_nc_oc=AdkGfMg6xNrdhwwxdonKV2bcme-jGEUGRVml5dBdX4zW1JKbcwADhRk5OvkbboNHbNU&_nc_zt=23&_nc_ht=instagram.fdel27-5.fna&oh=03_Q7cD3QGUQVkMCHcCz4ahyHPgP-onlCBWI47_hn_2WKB9Im9R-A&oe=68F777FA" alt="photo 5 " /> 
    <img src="https://instagram.fdel27-6.fna.fbcdn.net/v/t1.15752-9/551974670_1454816039140768_1038598030979068330_n.jpg?_nc_cat=106&ccb=1-7&_nc_sid=0024fc&_nc_ohc=hquUdQtPMU8Q7kNvwFQnUWC&_nc_oc=AdnGrJeSiWZYHecUMSbFGXSM0Ytbpx3erZefNbFQKpw1crBVi60lBhXavR_Ab648QMQ&_nc_zt=23&_nc_ht=instagram.fdel27-6.fna&oh=03_Q7cD3QECpLTinnMeiDNhueb5HG2KDfZ6KzRWEwl_VxyQjd1fFg&oe=68F79D35" alt="photo 6 " />
  </div>
  <!-- Image Popup -->
  <div class="img-popup" id="imgPopup">
    <img id="popupImg" src="" alt="Popup Photo" />
  </div>

  <audio autoplay loop>
    <source src="song.mp3" type="audio/mpeg">
  </audio>

  <script>
    // Surprise popup controls
    function openPopup() {
      document.getElementById('popup').classList.add('show');
      launchConfetti();
    }
    function closePopup() {
      document.getElementById('popup').classList.remove('show');
    }

    // Rotating quotes
    const quotes = [
      "Wishing you laughter & happiness! 🎉",
      "May all your dreams come true 💫",
      "Cheers to your special day 🥳",
      "Keep shining always 🌟"
    ];
    let quoteIndex = 0;
    setInterval(() => {
      document.getElementById('quote').innerText = quotes[quoteIndex];
      quoteIndex = (quoteIndex + 1) % quotes.length;
    }, 3000);

    // Confetti generator
    function launchConfetti() {
      for (let i = 0; i < 80; i++) {
        let conf = document.createElement('div');
        conf.className = 'confetti';
        conf.style.left = Math.random() * 100 + 'vw';
        conf.style.backgroundColor = `hsl(${Math.random()*360},100%,50%)`;
        conf.style.animationDuration = (2 + Math.random()*3) + 's';
        conf.style.animationDelay = (Math.random()*2) + 's';
        document.body.appendChild(conf);
        setTimeout(() => conf.remove(), 6000);
      }
    }
    window.onload = launchConfetti;
    // Confetti generator (pure code, no images)
    function launchConfetti() {
      for (let i = 0; i < 80; i++) {
        let conf = document.createElement('div');
        conf.className = 'confetti';
        conf.style.left = Math.random() * 100 + 'vw';
        conf.style.backgroundColor = `hsl(${Math.random()*360},100%,50%)`;
        conf.style.animationDuration = (2 + Math.random()*3) + 's';
        conf.style.animationDelay = (Math.random()*2) + 's';
        document.body.appendChild(conf);
        setTimeout(() => conf.remove(), 6000);
      }
    }

    // Auto-launch confetti on load
    window.onload = launchConfetti;

    // Gallery popup controls
    function showImage(src) {
      document.getElementById('popupImg').src = src;
      document.getElementById('imgPopup').classList.add('show');
    }
    document.getElementById('imgPopup').addEventListener('click', () => {
      document.getElementById('imgPopup').classList.remove('show');
    });
  </script>
</body>
</html>
