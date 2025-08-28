<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
</head>
<title>"Casamento Gabriella & Marcos"</title>
<body>
    <header>
        <h1>"Casamento Marcos & Gabriella"</h1>
        <img src="WhatsApp Image 2025-08-28 at 11.02.23.jpeg" alt="logo casamento">
        <nav>
         <a href="#cerimonia">Cerimônia</a>
         <a href="#presentes">Presentes</a>
         <a href="#local">Local</a>
         <a href="#confirmacao">Confirmação</a>
        </nav>
    </header>
    <section id="cerimonia">
        <h2>Cerimônia</h2>
        <p>Detalhes sobre a cerimônia</p>
    </section>
    <section id="presentes">
        <h2>Presentes</h2>
        <p>Escolha qual presente deseja dar aos noivos e faça o pagamento no próprio site</p>
        <button onclick="alert('Redirecionar para pagamento do presente')">Presentear</button>
    </section>
    <section id="local">
    <h2>Local</h2>
    <p>Endereço do local da cerimônia e recepção.</p>
    <iframe src="https://www.google.com/maps/embed?..." width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
  </section>
   <section id="confirmacao">
    <h2>Confirmação de Presença</h2>
    <form onsubmit="confirmar(event)">
      <input type="text"
             id="nome"
             placeholder="Seu nome" required>
      <input type="number"
             id="quantidade"
             placeholder="Nº de acompanhantes" required>
      <button type="submit">Confirmar</button>
    </form>
    <p id="resposta"></p>
  </section>
  <footer>
    <p>Com carinho, Gabriella & Marcos ❤️</p>
  </footer>

</body>
