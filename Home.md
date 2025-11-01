<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BLACKPINK</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: black;
      color: white;
    }

    header {
      display: flex; 
      justify-content: space-between;
      align-items: center;
      padding: 20px;
      background: #000;
      position: fixed; 
      width: 100%;
      top: 0;
      border-bottom: 1px solid #222; 
    }

    .logo {
      font-size: 20px;
      font-weight: bold;
      border: 2px solid pink; 
      padding: 5px 10px;
      color: pink;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }

    nav a {
      text-decoration: none;
      color: white;
      font-weight: bold;
    }

    nav a:hover {
      color: pink; 
    }

    .menu-icon {
      display: none;
      font-size: 30px;
      cursor: pointer;
    }

    .hero {
      height: 100vh; 
      background: url('https://4kwallpapers.com/images/walls/thumbs_3t/19348.jpg') right 2%/cover no-repeat;
      display: flex;
      align-items: center;
      justify-content: center;
      padding-top: 70px; 
    }

    /* Footer com Instagram */
    footer {
      background: #111;
      text-align: center;
      padding: 20px;
      position: relative;
      bottom: 0;
      width: 100%;
      border-top: 1px solid #222;
    }

    footer a {
      color: pink;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    footer a:hover {
      color: white;
    }

    footer a img {
      width: 20px;
      height: 20px;
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">BLACKPINK</div>

    <nav>
      <ul>
        <li><a href="#">Inicio</a></li>
        <li><a href="#">Sobre</a></li>
        <li><a href="#">Integrantes</a></li>
        <li><a href="#">Albuns</a></li>
        <li><a href="#">Itens</a></li>
      </ul>
    </nav>

  </header>

  <section class="hero">
  </section>

  <!-- Footer -->
  <footer>
    <a href="https://www.instagram.com/blackpinkofficial/" target="_blank">
      <img src="https://upload.wikimedia.org/wikipedia/commons/e/e7/Instagram_logo_2016.svg" alt="Instagram"> @blackpinkofficial
    </a>
  </footer>

</body>
</html>

