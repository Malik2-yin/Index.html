# Index.html
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Happy Birthday Winda ❤️</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
  :root{
    --accent:#ff4f81;
    --bg1:#ffdde1;
    --bg2:#ee9ca7;
  }
  body{
    background:linear-gradient(135deg,var(--bg1),var(--bg2));
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden; /* decorative elements animate outside viewport */
  }

  .card{
    width:90%;
    max-width:520px;
    background:rgba(255,255,255,0.98);
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 15px 40px rgba(0,0,0,.18);
    position:relative;
    z-index:20; /* keep above balloons/hearts */
  }
  h1{color:var(--accent);margin-bottom:8px;font-size:1.6rem}
  h2{color:var(--accent);margin-bottom:16px;font-size:1.15rem;font-weight:600}
  p{color:#555;line-height:1.6;margin-bottom:18px}
  .btn{
    background:var(--accent);
    color:white;
    border:none;
    padding:10px 18px;
    border-radius:28px;
    cursor:pointer;
    font-size:15px;
    margin:6px;
    transition:transform .18s ease;
  }
  .btn:focus{outline:3px solid rgba(255,79,129,.18);outline-offset:3px}
  .btn:hover{transform:scale(1.04)}
  #surprise{
    display:none;
    margin-top:18px;
    color:var(--accent);
    font-weight:700;
  }

  /* Decorative elements */
  .decorative{position:fixed;left:0;top:0;right:0;bottom:0;pointer-events:none;z-index:10}
  .balloon{
    position:absolute;
    bottom:-160px;
    width:64px;
    height:84px;
    border-radius:42% 58% 50% 50%;
    transform-origin:center;
    will-change:transform;
    filter:drop-shadow(0 6px 12px rgba(0,0,0,.12));
  }
  .balloon::after{
    content:"";
    position:absolute;
    left:50%;
    top:84px;
    width:2px;
    height:70px;
    background:rgba(0,0,0,.12);
    transform:translateX(-50%);
    border-radius:1px;
  }
  @keyframes floatUp{
    0%{ transform: translateY(0) rotate(-6deg) }
    50%{ transform: translateY(-35vh) rotate(6deg) }
    100%{ transform: translateY(-120vh) rotate(-6deg) }
  }

  .heart{
    position:absolute;
    font-size:20px;
    will-change:transform,opacity;
    filter:drop-shadow(0 4px 8px rgba(0,0,0,.08));
  }
  @keyframes fall{
    0%{ transform: translateY(-8vh) scale(.9); opacity:1 }
    100%{ transform: translateY(120vh) scale(1.1); opacity:0.06 }
  }

  /* Respect user motion preference */
  @media (prefers-reduced-motion: reduce){
    .balloon,.heart{animation:none;transition:none}
  }
</style>
</head>
<body>
  <main class="card" role="region" aria-labelledby="title">
    <h1 id="title">🎂 Selamat Ulang Tahun 🎂</h1>
    <h2>Winda Cantiku Sayangku ❤️</h2>

    <p>
      Di hari spesialmu ini, aku hanya ingin mengucapkan terima kasih
      karena sudah hadir dalam hidupku. Semoga semua impianmu tercapai,
      selalu sehat, bahagia, dan sukses dalam setiap langkahmu. Aku sayang
      kamu hari ini, besok, dan selamanya. ❤️
    </p>

    <div>
      <button class="btn" id="openBtn" aria-controls="surprise" aria-expanded="false">
        🎁 Buka Kejutan
      </button>
      <button class="btn" id="musicBtn" aria-pressed="false" aria-label="Putar musik">
        🎵 Putar Musik
      </button>
    </div>

    <div id="surprise" aria-live="polite" aria-hidden="true">
      💖 Aku bersyukur memiliki kamu. Selamat ulang tahun cintaku, Winda! 💖
    </div>
  </main>

  <!-- decorative container (aria-hidden) -->
  <div class="decorative" aria-hidden="true" id="decor">
    <!-- JS will append balloons and hearts here -->
  </div>

  <audio id="music" loop preload="metadata">
    <source src="music.mp3" type="audio/mpeg">
    <!-- fallback text for non-supporting browsers -->
  </audio>

<script>
  // Elements
  const openBtn = document.getElementById('openBtn');
  const surprise = document.getElementById('surprise');
  const musicBtn = document.getElementById('musicBtn');
  const music = document.getElementById('music');
  const decor = document.getElementById('decor');

  // Show surprise (accessible)
  function showMessage(){
    const isShown = surprise.style.display === 'block';
    if(!isShown){
      surprise.style.display = 'block';
      surprise.setAttribute('aria-hidden','false');
      openBtn.setAttribute('aria-expanded','true');
      // brief fade-in using inline style (accessible fallback)
      surprise.style.opacity = 0;
      surprise.style.transition = 'opacity .6s ease';
      requestAnimationFrame(()=> surprise.style.opacity = 1);
    } else {
      surprise.style.display = 'none';
      surprise.setAttribute('aria-hidden','true');
      openBtn.setAttribute('aria-expanded','false');
    }
  }
  openBtn.addEventListener('click', showMessage);

  // Toggle music and update button text/aria
  function updateMusicBtn(){
    if(music.paused){
      musicBtn.textContent = '🎵 Putar Musik';
      musicBtn.setAttribute('aria-pressed','false');
      musicBtn.setAttribute('aria-label','Putar musik');
    } else {
      musicBtn.textContent = '⏸️ Jeda Musik';
      musicBtn.setAttribute('aria-pressed','true');
      musicBtn.setAttribute('aria-label','Jeda musik');
    }
  }
  function toggleMusic(){
    if(music.paused){
      // user gesture enabled by button click -> play attempt
      music.play().catch(()=> {
        // autoplay policy may prevent play; button remains meaningful
      }).finally(updateMusicBtn);
    } else {
      music.pause();
      updateMusicBtn();
    }
  }
  musicBtn.addEventListener('click', toggleMusic);

  // Pause music when page hidden to be polite
  document.addEventListener('visibilitychange', () => {
    if(document.hidden && !music.paused){
      music.pause();
      updateMusicBtn();
    }
  });

  // Create decorative balloons and hearts
  const balloonColors = ['#ff6b81','#ff9ff3','#feca57','#1dd1a1','#54a0ff'];
  const rand = (min,max) => min + Math.random()*(max-min);

  // Balloons
  for(let i=0;i<12;i++){
    const b = document.createElement('div');
    b.className = 'balloon';
    b.style.left = Math.round(Math.random()*90) + '%';
    b.style.width = `${Math.round(rand(46,78))}px`;
    b.style.height = `${Math.round(rand(58,106))}px`;
    b.style.background = balloonColors[Math.floor(Math.random()*balloonColors.length)];
    const dur = rand(8,16).toFixed(2) + 's';
    b.style.animation = `floatUp ${dur} linear ${-rand(0,6).toFixed(2)}s infinite`;
    b.setAttribute('aria-hidden','true');
    decor.appendChild(b);
  }

  // Hearts
  for(let i=0;i<20;i++){
    const h = document.createElement('div');
    h.className = 'heart';
    h.innerText = '❤️';
    h.style.left = Math.round(Math.random()*92) + '%';
    h.style.fontSize = `${Math.round(rand(12,26))}px`;
    h.style.animation = `fall ${rand(4,9).toFixed(2)}s linear ${rand(0,6).toFixed(2)}s infinite`;
    h.setAttribute('aria-hidden','true');
    decor.appendChild(h);
  }

  // Initial button states
  updateMusicBtn();

  // Keyboard: buttons are native <button>, so Enter/Space work by default.
  // Optional: close surprise on Escape
  document.addEventListener('keydown', (e) => {
    if(e.key === 'Escape' && surprise.style.display === 'block'){
      showMessage();
    }
  });

  // If user prefers reduced motion, remove animations
  const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
  if(mq.matches){
    document.querySelectorAll('.balloon, .heart').forEach(el => {
      el.style.animation = 'none';
    });
  }
</script>
</body>
</html>
