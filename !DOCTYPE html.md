<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Happy Birthday Hamdah 🎉</title>  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      background: linear-gradient(135deg, #ffb6c1, #ffd1dc);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-family: 'Segoe UI', sans-serif;  
      color: #fff;  
      text-align: center;  
    }  
  
    .card {  
      background: rgba(255,255,255,0.18);  
      padding: 40px;  
      border-radius: 25px;  
      box-shadow: 0 20px 40px rgba(0,0,0,0.3);  
      max-width: 420px;  
      animation: fadeIn 1.8s ease;  
    }  
  
    h1 {  
      font-size: 2.4em;  
      margin-bottom: 5px;  
    }  
  
    h2 {  
      font-size: 1.3em;  
      font-weight: normal;  
      margin-bottom: 20px;  
    }  
  
    p {  
      font-size: 1.1em;  
      line-height: 1.7;  
    }  
  
    .heart {  
      font-size: 2.6em;  
      margin: 15px 0;  
      animation: beat 1.1s infinite;  
    }  
  
    .from {  
      margin-top: 18px;  
      font-size: 0.95em;  
      opacity: 0.9;  
      font-style: italic;  
    }  
  
    button {  
      margin-top: 20px;  
      padding: 12px 26px;  
      border: none;  
      border-radius: 30px;  
      background: #fff;  
      color: #ff6f91;  
      font-size: 1em;  
      cursor: pointer;  
    }  
  
    button:hover {  
      background: #ffe6eb;  
    }  
  
    @keyframes beat {  
      0%, 100% { transform: scale(1); }  
      50% { transform: scale(1.25); }  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(25px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  </style>  
</head>  
<body>  
  
  <!-- 🎶 Background Music -->  
  <audio autoplay loop>  
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">  
  </audio>  
  
  <div class="card">  
    <h1>Happy Birthday 🎂</h1>  
    <h2>Hamdah Sayed 🌸</h2>  
  
    <p>  
      Congratulations 🎉 you leveled up again!    
      Still cute ✔️    
      Still funny ✔️    
      Still causing smiles ✔️    
      Aging gracefully… questionable 😄  
    </p>  
  
    <div class="heart">❤️</div>  
  
    <button onclick="surprise()">Click Me 😏🎁</button>  
  
    <div class="from">  
      — From Shah Faisal Khan 😎  
    </div>  
  </div>  
  
  <script>  
    function surprise() {  
      alert(  
        "Breaking News 🚨\n\n" +  
        "Hamdah Sayed is officially one year cooler 😎\n" +  
        "Cake calories don’t count today 🍰\n" +  
        "Smiling is mandatory 😄\n\n" +  
        "Happy Birthday 🎂🎉"  
      );  
    }  
  </script>  
  
</body>  
</html>  
