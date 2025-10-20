<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thiệp Chúc Mừng 20/10 🌸</title>
<style>
body {
  margin: 0;
  padding: 0;
  background: linear-gradient(to bottom right, #ffe6f0, #fff0f5);
  font-family: 'Segoe UI', sans-serif;
  overflow: hidden;
}
.container {
  text-align: center;
  padding: 50px 20px;
}
h1 {
  color: #e91e63;
  font-size: 2.5em;
  margin-bottom: 10px;
  animation: glow 2s ease-in-out infinite alternate;
}
@keyframes glow {
  from { text-shadow: 0 0 10px #ff99cc; }
  to { text-shadow: 0 0 25px #ff4da6; }
}
p {
  color: #333;
  font-size: 1.2em;
  max-width: 600px;
  margin: 10px auto 30px auto;
  line-height: 1.6;
}
img.flower {
  width: 180px;
  animation: float 4s ease-in-out infinite;
}
@keyframes float {
  0% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
  100% { transform: translateY(0); }
}
.qr {
  margin-top: 30px;
}
footer {
  color: #888;
  font-size: 0.9em;
  margin-top: 50px;
}
.falling-flowers span {
  position: absolute;
  top: -50px;
  font-size: 24px;
  animation: fall 10s linear infinite;
}
@keyframes fall {
  0% { transform: translateY(0) rotate(0); opacity: 1; }
  100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
}
</style>
</head>
<body>

<div class="falling-flowers" id="flowers"></div>

<div class="container">
  <h1>Chúc Mừng Ngày<br>Phụ Nữ Việt Nam 20/10 💐</h1>
  
  <!-- Hình bó hoa -->
  <img src="https://cdn-icons-png.flaticon.com/512/709/709496.png" class="flower" alt="Bó hoa">

  <p>
  Nhân ngày 20/10, Xin gửi đến những nàng thơ của 11A5!  
  Chúc mọi người luôn xinh đẹp, hạnh phúc, mạnh khỏe và thành công trong cuộc sống.  
  Cảm ơn vì đã là những người bạn đồng hành với tớ 🌸
  </p>

  <div class="qr">
    <p>🌷 Quét mã để xem lời chúc đặc biệt 🌷</p>
    <!-- QR thật, có thể thay link -->
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://le-tien-thiep-20-10.glitch.me" alt="QR Code">
  </div>

  <footer>— Thiệp điện tử 20/10 tặng các nàng 11A5 💕 —</footer>
</div>

<script>
// tạo hiệu ứng hoa rơi
const flowers = document.getElementById("flowers");
const emojis = ["🌸","🌺","🌼","💮","🌷"];
for(let i=0; i<25; i++){
  const span = document.createElement("span");
  span.textContent = emojis[Math.floor(Math.random()*emojis.length)];
  span.style.left = Math.random()*100 + "vw";
  span.style.animationDelay = Math.random()*5 + "s";
  flowers.appendChild(span);
}
</script>

</body>
</html>
