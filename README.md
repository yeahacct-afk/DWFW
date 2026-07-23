<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Services Ticker</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    padding: 0;
    background: #f5f3f4;
  }

  .ticker {
    width: 100%;
    overflow: hidden;
    background: #f5f3f4;
    padding: 18px 0;
    white-space: nowrap;
  }

  .ticker-track {
    display: inline-flex;
    align-items: center;
    animation: scroll-left var(--duration, 26s) linear infinite;
    will-change: transform;
  }

  .ticker-item {
    display: inline-flex;
    align-items: center;
    font-family: 'Archivo Black', sans-serif;
    font-size: 28px;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    padding: 0 22px;
  }

  .ticker-item.red  { color: #c1272d; }
  .ticker-item.black{ color: #111111; }

  .star {
    width: 20px;
    height: 20px;
    margin-left: 22px;
    flex-shrink: 0;
    fill: #c1272d;
  }

  @keyframes scroll-left {
    from { transform: translateX(0); }
    to   { transform: translateX(-50%); }
  }
</style>
</head>
<body>

<div class="ticker">
  <div class="ticker-track" id="tickerTrack"></div>
</div>

<script>
  const phrases = [
    "VIRTUAL ASSISTANCE",
    "SOCIAL MEDIA MANAGEMENT",
    "GRAPHIC DESIGN",
    "ADMINISTRATIVE MANAGEMENT",
    "CONTENT CREATION",
    "DATA MANAGEMENT",
    "DIGITAL MARKETING",
    "ARTIST MANAGEMENT"
  ];

  const starSVG = `
    <svg class="star" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path d="M12 0 C12 6, 18 12, 24 12 C18 12, 12 18, 12 24 C12 18, 6 12, 0 12 C6 12, 12 6, 12 0 Z"/>
    </svg>`;

  function buildSet() {
    return phrases.map((text, i) => `
      <span class="ticker-item ${i % 2 === 0 ? 'red' : 'black'}">
        ${text}
        ${starSVG}
      </span>
    `).join('');
  }

  const track = document.getElementById('tickerTrack');
  // duplicate the sequence twice so the loop (translateX -50%) is seamless
  track.innerHTML = buildSet() + buildSet();

  // Speed-match the source recording (~40px per second) regardless of
  // however wide the text ends up being on this screen.
  const PIXELS_PER_SECOND = 40;

  function setSpeed() {
    const fullWidth = track.scrollWidth / 2; // width of a single (non-duplicated) set
    const duration = fullWidth / PIXELS_PER_SECOND;
    track.style.setProperty('--duration', duration + 's');
  }

  window.addEventListener('load', setSpeed);
  window.addEventListener('resize', setSpeed);
</script>

</body>
</html>
