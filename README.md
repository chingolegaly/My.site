<!DOCTYPE html>
<html>
<head>
  <title>Chingo sayti</title>
  <style>
    body { text-align: center; font-family: Arial; }
    button {
      padding: 10px 20px; 
      font-size: 20px; 
      border-radius: 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h1>Salom, Chingo!</h1>
  <button onclick="rang()">Rangni o'zgartir</button>

  <script>
    function rang() {
      let ranglar = ["red", "blue", "green", "purple", "orange"];
      document.body.style.background = ranglar[Math.floor(Math.random()*ranglar.length)];
    }
  </script>
</body>
</html><!DOCTYPE html>
<html>
<head>
  <title>Mening Saytim</title>
  <style>
    body { background: black; color: lime; text-align: center; }
    h1 { animation: yur 2s infinite alternate; }
    @keyframes yur {
      from { transform: translateX(0px); }
      to { transform: translateX(100px); }
    }
  </style>
</head>
<body>
  <h1>Salom, Chingo!</h1>
  <p>Bu mening birinchi sayt sahifam 😎</p>
  <script>
    alert("Sayting ishladi, brat!");
  </script>
</body>
</html>
