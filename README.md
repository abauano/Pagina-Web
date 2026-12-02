<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sistema de Curtidas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .card {
      background-color: #1e293b;
      padding: 30px;
      border-radius: 16px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
      width: 300px;
    }
    h2 {
      margin-top: 0;
      color: #38bdf8;
    }
    .botoes {
      display: flex;
      justify-content: center;
      gap: 15px;
      margin-top: 20px;
    }
    button {
      padding: 12px 20px;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: transform 0.1s;
    }
    button:active {
      transform: scale(0.95);
    }
    #btn-like {
      background-color: #22c55e;
      color: white;
    }
    #btn-dislike {
      background-color: #ef4444;
      color: white;
    }
    .contador {
      font-size: 18px;
      margin-top: 15px;
    }
  </style>
</head>
<body>

  <div class="card">
    <h2>Meu Projeto Web</h2>
    <p>Avalie esta página usando a lógica de curtidas!</p>
    
    <div class="botoes">
      <button id="btn-like" onclick="curtir()">👍 Curtir</button>
      <button id="btn-dislike" onclick="descurtir()">👎 Não curtir</button>
    </div>

    <div class="contador">
      <p>Curtidas: <strong id="likes">0</strong> | Descurtidas: <strong id="dislikes">0</strong></p>
    </div>
  </div>

  <script>
    let totalLikes = 0;
    let totalDislikes = 0;

    function curtir() {
      totalLikes++;
      document.getElementById('likes').innerText = totalLikes;
    }

    function descurtir() {
      totalDislikes++;
      document.getElementById('dislikes').innerText = totalDislikes;
    }
  </script>

</body>
</html>
