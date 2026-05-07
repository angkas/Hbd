<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Happy Birthday ✨</title>

  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Great+Vibes&display=swap" rel="stylesheet">

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:'Poppins',sans-serif;
    }

    body{
      overflow:hidden;
      height:100vh;
      background:
      radial-gradient(circle at top left,#ff4ecd33,transparent 30%),
      radial-gradient(circle at bottom right,#7c3aed44,transparent 30%),
      linear-gradient(135deg,#050816,#0f172a,#111827);
      display:flex;
      justify-content:center;
      align-items:center;
      color:white;
      position:relative;
    }

    /* Animated stars */
    .stars{
      position:absolute;
      width:100%;
      height:100%;
      overflow:hidden;
      z-index:0;
    }

    .star{
      position:absolute;
      width:2px;
      height:2px;
      background:white;
      border-radius:50%;
      animation:twinkle 3s infinite ease-in-out;
    }

    @keyframes twinkle{
      0%,100%{
        opacity:0.2;
        transform:scale(1);
      }
      50%{
        opacity:1;
        transform:scale(1.8);
      }
    }

    /* Floating glow */
    .glow{
      position:absolute;
      border-radius:50%;
      filter:blur(100px);
      opacity:0.4;
      animation:float 8s ease-in-out infinite;
    }

    .g1{
      width:300px;
      height:300px;
      background:#ff4ecd;
      top:-80px;
      left:-80px;
    }

    .g2{
      width:350px;
      height:350px;
      background:#7c3aed;
      bottom:-100px;
      right:-100px;
      animation-delay:2s;
    }

    .g3{
      width:250px;
      height:250px;
      background:#38bdf8;
      top:40%;
      left:60%;
      animation-delay:4s;
    }

    @keyframes float{
      0%,100%{
        transform:translateY(0);
      }
      50%{
        transform:translateY(-30px);
      }
    }

    /* Card */
    .card{
      position:relative;
      z-index:2;
      width:90%;
      max-width:600px;
      padding:50px 40px;
      border-radius:35px;
      background:rgba(255,255,255,0.08);
      border:1px solid rgba(255,255,255,0.12);
      backdrop-filter:blur(25px);
      box-shadow:0 10px 50px rgba(0,0,0,0.45);
      text-align:center;
      animation:fadeUp 1.5s ease;
    }

    @keyframes fadeUp{
      from{
        opacity:0;
        transform:translateY(30px);
      }
      to{
        opacity:1;
        transform:translateY(0);
      }
    }

    .top-text{
      letter-spacing:4px;
      color:#d1d5db;
      margin-bottom:10px;
      font-size:14px;
    }

    h1{
      font-size:4rem;
      font-family:'Great Vibes',cursive;
      background:linear-gradient(to right,#ff4ecd,#ffffff,#7c3aed);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
      margin-bottom:10px;
    }

    .name{
      font-size:2.3rem;
      font-weight:700;
      margin-bottom:20px;
      color:white;
      text-shadow:0 0 20px rgba(255,255,255,0.3);
    }

    .message{
      color:#e5e7eb;
      line-height:1.9;
      font-size:1rem;
      margin-bottom:30px;
    }

    /* Button */
    .btn{
      position:relative;
      display:inline-block;
      padding:15px 35px;
      border-radius:50px;
      background:linear-gradient(45deg,#ff4ecd,#7c3aed);
      color:white;
      font-weight:600;
      text-decoration:none;
      overflow:hidden;
      transition:.4s;
      box-shadow:0 10px 25px rgba(255,78,205,.35);
    }

    .btn:hover{
      transform:translateY(-4px) scale(1.03);
    }

    /* Music bar */
    .music{
      margin-top:35px;
      display:flex;
      justify-content:center;
      gap:5px;
      align-items:flex-end;
      height:30px;
    }

    .bar{
      width:5px;
      background:white;
      border-radius:10px;
      animation:bounce 1s infinite ease-in-out;
    }

    .bar:nth-child(2){animation-delay:.2s;}
    .bar:nth-child(3){animation-delay:.4s;}
    .bar:nth-child(4){animation-delay:.6s;}
    .bar:nth-child(5){animation-delay:.8s;}

    @keyframes bounce{
      0%,100%{
        height:8px;
        opacity:.5;
      }
      50%{
        height:28px;
        opacity:1;
      }
    }

    .footer{
      margin-top:25px;
      color:#9ca3af;
      font-size:.9rem;
    }

    /* Floating hearts */
    .heart{
      position:absolute;
      color:#ff4ecd;
      animation:rise 10s linear infinite;
      opacity:0.5;
    }

    @keyframes rise{
      from{
        transform:translateY(100vh) scale(0.5);
      }
      to{
        transform:translateY(-120vh) scale(1.5);
      }
    }

    @media(max-width:600px){
      h1{
        font-size:3rem;
      }

      .name{
        font-size:1.8rem;
      }

      .card{
        padding:40px 25px;
      }
    }

  </style>
</head>
<body>

  <!-- Stars -->
  <div class="stars">
    <div class="star" style="top:10%;left:20%"></div>
    <div class="star" style="top:20%;left:80%"></div>
    <div class="star" style="top:70%;left:40%"></div>
    <div class="star" style="top:50%;left:90%"></div>
    <div class="star" style="top:80%;left:15%"></div>
    <div class="star" style="top:35%;left:55%"></div>
  </div>

  <!-- Glow -->
  <div class="glow g1"></div>
  <div class="glow g2"></div>
  <div class="glow g3"></div>

  <!-- Hearts -->
  <div class="heart" style="left:10%;font-size:20px;">❤</div>
  <div class="heart" style="left:50%;font-size:30px;animation-delay:3s;">❤</div>
  <div class="heart" style="left:80%;font-size:25px;animation-delay:6s;">❤</div>

  <!-- Card -->
  <div class="card">

    <div class="top-text">SPECIAL DAY ✨</div>

    <h1>Happy Birthday</h1>

    <div class="name">Yuyu 🎂</div>

    <div class="message">
      Selamat ulang tahun 🥳<br><br>

      Semoga semua hal baik selalu datang menghampirimu,
      langkahmu dipenuhi keberuntungan,
      hatimu dipenuhi kebahagiaan,
      dan semua impianmu bisa tercapai satu per satu ✨
      <br><br>
      Tetap jadi pribadi yang kuat, keren,
      dan selalu bersinar seperti sekarang 💜
    </div>
<button class="btn" onclick="showMessage()">
  Make A Wish ✨
</button>
    

    <!-- Music Animation -->
    <div class="music">
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
    </div>

    <div class="footer">
      Made with love 
    </div>

  </div>
<script>
  function showMessage() {
    alert("✨ Semoga semua impianmu segera tercapai! Happy Birthday 🎂");
  }
</script>
</body>
</html>
