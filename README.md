<!DOCTYPE html>
<html lang="pt-br">

<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>A Jornada do Castelinho - Jogo Educativo</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap');

  /* Fundo com textura de pontos sutil */
  body {
    font-family: 'Poppins', sans-serif;
    margin: 0;
    background: #f0f5f9 url('data:image/svg+xml;utf8,<svg width="20" height="20" xmlns="http://www.w3.org/2000/svg"><circle cx="2" cy="2" r="1" fill="%23c1d7b0"/></svg>') repeat;
    color: #222;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    align-items: center;
    justify-content: flex-start;
    transition: background-color 0.4s ease;
  }

  /* Cabeçalho com gradiente e sombra */
  header {
    background: linear-gradient(135deg, #2e7d32 0%, #81c784 100%);
    color: white;
    width: 100%;
    padding: 30px 0;
    font-size: 2.8rem;
    font-weight: 700;
    box-shadow: 0 8px 20px rgba(46, 125, 50, 0.6);
    user-select: none;
    text-align: center;
    letter-spacing: 2px;
    text-shadow: 0 2px 6px rgba(0,0,0,0.25);
  }

  main {
    flex-grow: 1;
    width: 90%;
    max-width: 720px;
    margin: 40px auto 80px;
    background: #fffefa;
    border-radius: 20px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.1);
    padding: 40px 50px;
    text-align: center;
    transition: box-shadow 0.3s ease;
  }
  main:hover {
    box-shadow: 0 25px 60px rgba(0,0,0,0.18);
  }

  h2 {
    margin-bottom: 25px;
    font-weight: 700;
    font-size: 2.2rem;
    color: #2e7d32;
    text-shadow: 0 1px 3px rgba(46,125,50,0.5);
  }
  p {
    font-size: 1.2rem;
    margin-bottom: 35px;
    line-height: 1.6;
    color: #3a3a3a;
  }

  button {
    background-color: #4caf50;
    border: none;
    border-radius: 14px;
    color: white;
    padding: 16px 32px;
    margin: 12px 10px;
    font-size: 1.25rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 6px 18px rgba(76, 175, 80, 0.5);
    transition: background-color 0.35s ease, transform 0.15s ease, box-shadow 0.3s ease;
    user-select: none;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  button svg {
    margin-right: 12px;
    width: 22px;
    height: 22px;
    fill: white;
  }
  button:hover {
    background-color: #388e3c;
    box-shadow: 0 9px 26px rgba(56, 142, 60, 0.75);
    transform: translateY(-2px);
  }
  button:active {
    transform: scale(0.95);
  }

  #answers {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 18px;
  }

  /* Cards de respostas */
  #answers button {
    min-width: 200px;
    background: linear-gradient(145deg, #66bb6a, #4caf50);
    box-shadow: 0 4px 12px rgba(38, 166, 91, 0.6);
    border: none;
    font-weight: 600;
    border-radius: 14px;
    padding: 18px 25px;
    color: white;
    text-shadow: 0 1px 2px rgba(0,0,0,0.3);
    transition: background 0.3s ease;
  }
  #answers button:hover {
    background: linear-gradient(145deg, #4caf50, #388e3c);
  }

  /* Text input estilizado */
  .player-name-input {
    font-size: 1.3rem;
    padding: 14px 18px;
    border-radius: 14px;
    border: 3px solid #4caf50;
    width: 80%;
    max-width: 420px;
    margin-bottom: 40px;
    transition: border-color 0.3s ease;
  }
  .player-name-input:focus {
    border-color: #2e7d32;
    outline: none;
    box-shadow: 0 0 10px #4caf50aa;
  }

  /* Result review */
  .question-review {
    text-align: left;
    margin-bottom: 24px;
    border-bottom: 1.5px solid #cdeccd;
    padding-bottom: 18px;
    box-shadow: inset 0 3px 7px #dff0d8aa;
    border-radius: 12px;
    background: #e8f5e9;
  }
  .correct-answer {
    color: #2e7d32;
    font-weight: 700;
  }
  .wrong-answer {
    color: #c62828;
    font-weight: 700;
  }

  /* Ranking */
  #ranking-list {
    list-style: none;
    padding: 0;
    max-width: 360px;
    margin: 30px auto 10px;
    text-align: left;
    font-size: 1.15rem;
    color: #2e7d32;
    border-radius: 12px;
    box-shadow: 0 5px 15px #a5d6a7aa;
    background: #e8f5e9;
  }
  #ranking-list li {
    padding: 12px 20px;
    border-bottom: 1px solid #a5d6a7aa;
    font-weight: 600;
  }
  #ranking-list li:last-child {
    border-bottom: none;
  }
  #ranking-list li strong {
    color: #1b5e20;
  }

  /* Página ativa */
  .page {
    display: none;
    opacity: 0;
    transform: translateY(10px);
    transition: opacity 0.4s ease, transform 0.4s ease;
  }
  .active {
    display: block;
    opacity: 1;
    transform: translateY(0);
  }

  /* Footer com textura */
  footer {
    background: #1b5e20 url('data:image/svg+xml;utf8,<svg width="15" height="15" xmlns="http://www.w3.org/2000/svg"><circle cx="3" cy="3" r="1" fill="%236bbd53"/></svg>') repeat;
    color: white;
    width: 100%;
    padding: 18px 0;
    text-align: center;
    font-size: 1rem;
    user-select: none;
    position: fixed;
    bottom: 0;
    letter-spacing: 1px;
    box-shadow: 0 -3px 15px rgba(0,0,0,0.15);
  }

  /* Canvas confetti acima de tudo */
  #confetti-canvas {
    position: fixed;
    pointer-events: none;
    top: 0; left: 0;
    width: 100vw;
    height: 100vh;
    z-index: 9999;
  }

</style>
</head>

<body>
<header>A Jornada do Castelinho</header>

<main>
  <!-- Tela inicial: Nome do jogador -->
  <section id="home-page" class="page active">
    <h2>Bem-vindo ao Jogo!</h2>
    <p>Digite seu nome para começar a aventura e descobrir curiosidades sobre o Castelinho de Erechim.</p>
    <input type="text" id="player-name" class="player-name-input" placeholder="Seu nome aqui..." maxlength="30" />
    <button id="start-btn" disabled>
      <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg> Iniciar Jogo
    </button>
  </section>

  <!-- Tela do jogo -->
  <section id="game-page" class="page">
    <h2 id="question-text"></h2>
    <div id="answers"></div>
  </section>

  <!-- Tela de resultado -->
  <section id="result-page" class="page">
    <h2>Parabéns, <span id="display-player-name"></span>! Você concluiu o jogo!</h2>
    <p>Sua pontuação final foi: <strong id="final-score"></strong> / 10</p>

    <div id="review-container">
      <h3>Revisão das respostas:</h3>
      <div id="review-list"></div>
    </div>

    <div id="ranking-container">
      <h3>Ranking dos Top Jogadores</h3>
      <ol id="ranking-list"></ol>
    </div>

    <button id="restart-btn">
      <svg viewBox="0 0 24 24"><path d="M12 4V1L8 5l4 4V6c3.31 0 6 2.69 6 6 0 .35-.03.69-.08 1.02l1.53 1.22c.23-.66.36-1.37.36-2.07 0-4.42-3.58-8-8-8z"/></svg> Jogar Novamente
    </button>
  </section>
</main>

<footer>
  Criado por Eduarda Carteri e Sophia Dezordi - 2025
</footer>

<canvas id="confetti-canvas"></canvas>

<script>
  // Perguntas e respostas
  const questions = [
    {
      question: "Em que ano começou a construção do Castelinho em Erechim?",
      options: ["1910", "1912", "1915", "1920"],
      answer: 1
    },
    {
      question: "Qual foi o principal propósito da Comissão de Terras que funcionava no Castelinho?",
      options: [
        "Demarcar e vender lotes rurais e urbanos",
        "Hospedar turistas",
        "Servir como hospital para chimangos",
        "Abrir comércio local"
      ],
      answer: 0
    },
    {
      question: "Qual o material predominante usado na construção do Castelinho?",
      options: ["Concreto", "Tijolo", "Madeira de lei", "Aço"],
      answer: 2
    },
    {
      question: "Em que ano o Castelinho foi tombado como patrimônio histórico e cultural do RS?",
      options: ["1980", "1992", "2000", "2010"],
      answer: 1
    },
    {
      question: "Quantos pavimentos tem o Castelinho, contando os subsolos?",
      options: ["3", "4", "5", "6"],
      answer: 2
    },
    {
      question: "De onde vieram as pedras usadas nos alicerces do Castelinho?",
      options: [
        "Cabeceiras do Rio Dourado",
        "Pedreiras de Erechim",
        "Região de Porto Alegre",
        "Montanhas do Paraná"
      ],
      answer: 0
    },
    {
      question: "Para que serviu o Castelinho em 1923?",
      options: [
        "Centro cultural",
        "Hospital para chimangos feridos no Combate do Desvio Giaretta",
        "Biblioteca municipal",
        "Prefeitura temporária"
      ],
      answer: 1
    },
    {
      question: "Quem foi o responsável pela execução da construção do Castelinho?",
      options: [
        "Guilherme Franzmann",
        "Olinto Zambonatto",
        "Germano Müssig",
        "Borges de Medeiros"
      ],
      answer: 2
    },
    {
      question: "Qual o tamanho total da área construída do Castelinho?",
      options: [
        "500 metros quadrados",
        "750 metros quadrados",
        "904 metros quadrados",
        "1200 metros quadrados"
      ],
      answer: 2
    },
    {
      question: "Em que ano o Castelinho foi inaugurado oficialmente?",
      options: ["1912", "1915", "1916", "1920"],
      answer: 2
    }
  ];

  // Elementos do DOM
  const homePage = document.getElementById('home-page');
  const gamePage = document.getElementById('game-page');
  const resultPage = document.getElementById('result-page');
  const startBtn = document.getElementById('start-btn');
  const restartBtn = document.getElementById('restart-btn');
  const playerNameInput = document.getElementById('player-name');
  const questionText = document.getElementById('question-text');
  const answersDiv = document.getElementById('answers');
  const finalScoreSpan = document.getElementById('final-score');
  const displayPlayerName = document.getElementById('display-player-name');
  const reviewList = document.getElementById('review-list');
  const rankingList = document.getElementById('ranking-list');

  let currentQuestionIndex = 0;
  let score = 0;
  let playerName = '';
  let playerAnswers = [];

  function showPage(page) {
    [homePage, gamePage, resultPage].forEach(p => p.classList.remove('active'));
    page.classList.add('active');
  }

  // Exibir pergunta atual
  function showQuestion() {
    const q = questions[currentQuestionIndex];
    questionText.textContent = `${currentQuestionIndex + 1}. ${q.question}`;
    answersDiv.innerHTML = '';

    q.options.forEach((opt, i) => {
      const btn = document.createElement('button');
      btn.innerHTML = `
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M12 2L1 21h22L12 2z"/>
        </svg> 
        ${opt}
      `;
      btn.onclick = () => selectAnswer(i);
      answersDiv.appendChild(btn);
    });
  }

  // Ao selecionar resposta
  function selectAnswer(selectedIndex) {
    const correctIndex = questions[currentQuestionIndex].answer;
    playerAnswers[currentQuestionIndex] = selectedIndex;

    if (selectedIndex === correctIndex) {
      score++;
    }

    currentQuestionIndex++;
    if (currentQuestionIndex < questions.length) {
      showQuestion();
    } else {
      showResults();
    }
  }

  // Mostrar resultados finais
  function showResults() {
    showPage(resultPage);
    displayPlayerName.textContent = playerName;
    finalScoreSpan.textContent = score;

    // Mostrar review detalhado
    reviewList.innerHTML = '';
    questions.forEach((q, idx) => {
      const userAnswerIndex = playerAnswers[idx];
      const isCorrect = userAnswerIndex === q.answer;
      const div = document.createElement('div');
      div.className = 'question-review';
      div.innerHTML = `
        <strong>Q${idx + 1}:</strong> ${q.question} <br />
        Sua resposta: <span class="${isCorrect ? 'correct-answer' : 'wrong-answer'}">
          ${userAnswerIndex !== undefined ? q.options[userAnswerIndex] : '<em>Sem resposta</em>'}
        </span> <br />
        Resposta correta: <span class="correct-answer">${q.options[q.answer]}</span>
      `;
      reviewList.appendChild(div);
    });

    updateRanking();
    startConfetti();
  }

  // Ranking simples no localStorage
  function updateRanking() {
    const rankingKey = 'castelinho_ranking';
    let ranking = JSON.parse(localStorage.getItem(rankingKey)) || [];
    ranking.push({ name: playerName, score: score });
    ranking.sort((a, b) => b.score - a.score);
    if (ranking.length > 5) ranking = ranking.slice(0, 5);
    localStorage.setItem(rankingKey, JSON.stringify(ranking));

    rankingList.innerHTML = '';
    ranking.forEach((player, i) => {
      rankingList.innerHTML += `<li><strong>#${i + 1}</strong> - ${player.name}: ${player.score}/10</li>`;
    });
  }

  // Começar jogo
  function startGame() {
    playerName = playerNameInput.value.trim();
    if (!playerName) return;
    currentQuestionIndex = 0;
    score = 0;
    playerAnswers = [];
    showPage(gamePage);
    showQuestion();
  }

  // Reiniciar jogo
  function restartGame() {
    stopConfetti();
    playerNameInput.value = '';
    startBtn.disabled = true;
    showPage(homePage);
  }

  // Habilitar botão iniciar somente se nome preenchido
  playerNameInput.addEventListener('input', () => {
    startBtn.disabled = playerNameInput.value.trim().length === 0;
  });

  startBtn.addEventListener('click', startGame);
  restartBtn.addEventListener('click', restartGame);

  // Confetti simples usando canvas
  const confettiCanvas = document.getElementById('confetti-canvas');
  const ctx = confettiCanvas.getContext('2d');
  let confettiPieces = [];
  let confettiInterval;
  let confettiRunning = false;

  function resizeCanvas() {
    confettiCanvas.width = window.innerWidth;
    confettiCanvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  function createConfetti() {
    confettiPieces = [];
    const colors = ['#4caf50', '#81c784', '#a5d6a7', '#2e7d32', '#66bb6a'];
    for (let i = 0; i < 150; i++) {
      confettiPieces.push({
        x: Math.random() * confettiCanvas.width,
        y: Math.random() * confettiCanvas.height - confettiCanvas.height,
        r: Math.random() * 6 + 4,
        d: Math.random() * 20 + 10,
        color: colors[Math.floor(Math.random() * colors.length)],
        tilt: Math.floor(Math.random() * 10) - 10,
        tiltAngle: 0,
        tiltAngleIncrement: (Math.random() * 0.07) + 0.05
      });
    }
  }

  function drawConfetti() {
    ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
    confettiPieces.forEach(p => {
      ctx.beginPath();
      ctx.lineWidth = p.r / 2;
      ctx.strokeStyle = p.color;
      ctx.moveTo(p.x + p.tilt + p.r / 4, p.y);
      ctx.lineTo(p.x + p.tilt, p.y + p.tilt + p.r / 4);
      ctx.stroke();
    });
    updateConfetti();
  }

  function updateConfetti() {
    confettiPieces.forEach(p => {
      p.tiltAngle += p.tiltAngleIncrement;
      p.y += (Math.cos(p.d) + 3 + p.r / 2) / 2;
      p.x += Math.sin(p.d);
      p.tilt = Math.sin(p.tiltAngle) * 15;

      if (p.y > confettiCanvas.height) {
        p.x = Math.random() * confettiCanvas.width;
        p.y = -20;
        p.tilt = Math.floor(Math.random() * 10) - 10;
      }
    });
  }

  function runConfetti() {
    confettiInterval = setInterval(drawConfetti, 20);
  }

  function startConfetti() {
    if (confettiRunning) return;
    confettiRunning = true;
    createConfetti();
    runConfetti();
    setTimeout(stopConfetti, 7000);
  }

  function stopConfetti() {
    confettiRunning = false;
    clearInterval(confettiInterval);
    ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
  }

</script>
</body>

</html>
