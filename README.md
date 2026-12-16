# Sudeyetik
My Personal Web Site
<!DOCTYPE html>

<html lang="tr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Sude Yetik ♡</title>

<style>

* {

  margin: 0;

  padding: 0;

  box-sizing: border-box;

}

body {

  background: #fff8fb;

  color: #684b59;

  font-family: 'Georgia', serif;

}

header {

  text-align: center;

  padding: 55px 15px 35px;

  background: #ffe5ef;

}

header h1 {

  font-size: 43px;

  font-weight: normal;

  letter-spacing: 4px;

  color: #b66e8d;

}

header p {

  margin-top: 14px;

  font-size: 12px;

  letter-spacing: 3px;

  color: #a77a8c;

}

nav {

  background: white;

  padding: 18px 5px;

  text-align: center;

  position: sticky;

  top: 0;

  z-index: 10;

  box-shadow: 0 3px 12px #f5e2eb;

}

nav a {

  text-decoration: none;

  color: #bd7894;

  margin: 0 12px;

  font-size: 13px;

}

.hero {

  text-align: center;

  padding: 90px 20px;

  background: linear-gradient(135deg, #ffe5ef, #fff4f8, #f9e6ff);

}

.hero h2 {

  font-size: 35px;

  font-weight: normal;

  margin-bottom: 20px;

  color: #a85e7d;

}

.hero p {

  font-size: 15px;

  line-height: 2;

}

button {

  background: #e9a9c3;

  color: white;

  border: none;

  padding: 14px 27px;

  border-radius: 30px;

  margin-top: 25px;

  font-size: 14px;

  cursor: pointer;

}

button:hover {

  background: #d58aa9;

}

section {

  padding: 65px 20px;

  max-width: 950px;

  margin: auto;

}

.title {

  text-align: center;

  font-size: 28px;

  font-weight: normal;

  color: #bd7894;

  margin-bottom: 30px;

}

.about {

  background: white;

  border-radius: 25px;

  padding: 35px;

  text-align: center;

  line-height: 2;

  box-shadow: 0 5px 20px #f4e2eb;

}

.favorites {

  display: flex;

  flex-wrap: wrap;

  justify-content: center;

  gap: 14px;

}

.favorite {

  background: #ffe5ef;

  padding: 17px 24px;

  border-radius: 25px;

  font-size: 14px;

}

.gallery {

  columns: 2;

  column-gap: 15px;

}

.photo {

  background: linear-gradient(135deg, #ffd6e6, #f4dfff);

  min-height: 170px;

  margin-bottom: 15px;

  border-radius: 18px;

  display: flex;

  align-items: center;

  justify-content: center;

  color: #b66e8d;

  font-size: 30px;

  break-inside: avoid;

}

.contact {

  background: #ffe5ef;

  padding: 45px 20px;

  border-radius: 25px;

  text-align: center;

  line-height: 2;

}

footer {

  text-align: center;

  padding: 25px;

  color: #bd7894;

  font-size: 12px;

}

@media (min-width: 700px) {

  .gallery {

    columns: 3;

  }

}

@media (max-width: 480px) {

  header h1 {

    font-size: 34px;

  }

  nav a {

    margin: 0 6px;

    font-size: 11px;

  }

  .hero h2 {

    font-size: 27px;

  }

}

</style>

</head>

<body>

<header>

  <h1>Sude Yetik</h1>

  <p>WELCOME TO MY LITTLE WORLD ♡</p>

</header>

<nav>

  <a href="#home">Home</a>

  <a href="#about">About me</a>

  <a href="#favorites">Favorites</a>

  <a href="#gallery">Gallery</a>

</nav>

<div class="hero" id="home">

  <h2>Hello, lovely! 🌷</h2>

  <p>

    Welcome to my little world.<br>

    A place full of dreams, memories and happiness.

  </p>

  <button onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">

    Get to know me ♡

  </button>

</div>

<section id="about">

  <h2 class="title">♡ About me ♡</h2>

  <div class="about">

    <p>

      Hello! I'm Sude. 🎀<br><br>

      This is my own little corner of the internet.

      Here you can discover my favorite things,

      inspirations, memories and dreams.<br><br>

      So happy to have you here! ♡

    </p>

  </div>

</section>

<section id="favorites">

  <h2 class="title">Things I love</h2>

  <div class="favorites">

    <div class="favorite">🎧 Music</div>

    <div class="favorite">💗 Pink</div>

    <div class="favorite">📸 Photography</div>

    <div class="favorite">💃 Dancing</div>

    <div class="favorite">🌷 Flowers</div>

    <div class="favorite">🎬 Movies</div>

  </div>

</section>

<section id="gallery">

  <h2 class="title">My Gallery ✨</h2>

  <div class="gallery">

    <div class="photo">🌸</div>

    <div class="photo">🎀</div>

    <div class="photo">🦢</div>

    <div class="photo">🩰</div>

    <div class="photo">☁️</div>

    <div class="photo">♡</div>

  </div>

</section>

<section>

  <div class="contact">

    <h2 class="title">Thank you for visiting!</h2>

    <p>Sending you lots of pink happiness ♡</p>

    <p>With love, Sude.</p>

  </div>

</section>

<footer>

  Made with ♡ by Sude Yetik

  <br><br>

  © 2026 Sude Yetik

</footer>

</body>

</html>
