<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#70c5ce">
  <title>Voo Livre - Jogo</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    :root { font-family: Arial, Helvetica, sans-serif; color: #17324d; }
    body {
      min-height: 100vh; display: grid; place-items: center; padding: 18px;
      background: linear-gradient(160deg, #1e293b, #334155);
    }
    .app { width: min(100%, 430px); text-align: center; }
    h1 { color: #fff; margin-bottom: 12px; font-size: 2rem; letter-spacing: 1px; }
    .panel {
      background: #fff; border: 3px solid #17324d; border-radius: 16px;
      padding: 18px; box-shadow: 0 8px 0 rgba(0,0,0,.2);
    }
    .subtitle { color: #526477; margin: 7px 0 15px; line-height: 1.4; }
    form { display: grid; gap: 11px; text-align: left; }
    label { display: grid; gap: 5px; font-weight: bold; font-size: .92rem; }
    input, select {
      width: 100%; padding: 11px 12px; border: 2px solid #b8c8d5;
      border-radius: 8px; font: inherit; background: #f8fafc;
    }
    input:focus, select:focus { outline: 3px solid #facc15; border-color: #17324d; }
    button {
      border: 2px solid #17324d; border-radius: 9px; padding: 11px 16px;
      font-size: 1rem; font-weight: bold; cursor: pointer; color: #17324d;
      background: #facc15; box-shadow: 0 4px 0 #b7791f;
    }
    button:active { transform: translateY(2px); box-shadow: 0 2px 0 #b7791f; }
    button.secondary { background: #dbeafe; box-shadow: 0 4px 0 #7c9ab8; }
    button:disabled { opacity: .55; cursor: not-allowed; }
    .button-row { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-top: 12px; }
    .hidden { display: none !important; }
    .stats { color: #fff; display: flex; justify-content: space-between; gap: 10px; margin: 10px 4px; font-weight: bold; }
    canvas {
      display: block; width: 100%; max-width: 360px; height: auto; margin: 0 auto;
      border: 3px solid #17324d; border-radius: 9px; background: #70c5ce;
      touch-action: manipulation;
    }
    .hint { color: #e2e8f0; font-size: .88rem; margin-top: 12px; line-height: 1.45; }
    .message { min-height: 20px; color: #b91c1c; font-size: .88rem; }
    .player-info { color: #fff; margin: 0 0 8px; font-size: .92rem; }
    @media (max-width: 420px) {
      body { padding: 10px; }
      .panel { padding: 14px; }
      h1 { font-size: 1.7rem; }
      canvas { max-height: 68vh; }
    }
  </style>
</head>
<body>
  <main class="app">
    <h1>🐤 VOO LIVRE</h1>

    <section id="registerScreen" class="panel">
      <h2>Cadastro do jogador</h2>
      <p class="subtitle">Preencha seus dados para começar sua aventura.</p>
      <form id="playerForm">
        <label for="playerName">Nome
          <input id="playerName" name="playerName" type="text" minlength="2" maxlength="30"
                 placeholder="Seu nome" autocomplete="name" required>
        </label>
        <label for="playerEmail">E-mail
          <input id="playerEmail" name="playerEmail" type="email" placeholder="voce@email.com"
                 autocomplete="email" required>
        </label>
        <label for="playerAge">Idade
          <input id="playerAge" name="playerAge" type="number" min="5" max="120" placeholder="Sua idade" required>
        </label>
        <label for="difficulty">Dificuldade preferida
          <select id="difficulty" name="difficulty" required>
            <option value="">Selecione</option>
            <option value="easy">Fácil</option>
            <option value="normal">Normal</option>
            <option value="hard">Difícil</option>
          </select>
        </label>
        <p id="formMessage" class="message" aria-live="polite"></p>
        <button type="submit">Salvar cadastro e continuar</button>
      </form>
    </section>

    <section id="menuScreen" class="panel hidden">
      <h2>Pronto para voar?</h2>
      <p id="welcomeText" class="subtitle"></p>
      <p id="menuRecord" class="subtitle"></p>
      <button id="playButton">JOGAR</button>
      <div class="button-row">
        <button id="soundButton" class="secondary" type="button">Som: ligado</button>
        <button id="changePlayerButton" class="secondary" type="button">Trocar jogador</button>
      </div>
    </section>

    <section id="gameScreen" class="hidden">
      <p id="playerInfo" class="player-info"></p>
      <div class="stats">
        <span>Pontos: <span id="score">0</span></span>
        <span>Recorde: <span id="record">0</span></span>
      </div>
      <canvas id="game" width="360" height="540" aria-label="Jogo Voo Livre"></canvas>
      <div class="button-row">
        <button id="pauseButton" type="button">Pausar</button>
        <button id="gameSoundButton" class="secondary" type="button">Som: ligado</button>
      </div>
      <p class="hint">Use Espaço, ↑, clique ou toque para voar. Evite os canos e o chão.</p>
    </section>

    <section id="pauseScreen" class="panel hidden">
      <h2>Jogo pausado</h2>
      <p class="subtitle">Descanse um pouco e continue quando quiser.</p>
      <button id="continueButton">CONTINUAR</button>
      <div class="button-row"><button id="quitButton" class="secondary">Voltar ao menu</button></div>
    </section>

    <section id="overScreen" class="panel hidden">
      <h2>Fim de jogo!</h2>
      <p id="finalScore" class="subtitle"></p>
      <p id="newRecordText" class="subtitle"></p>
      <button id="retryButton">JOGAR NOVAMENTE</button>
      <div class="button-row"><button id="overMenuButton" class="secondary">Menu inicial</button></div>
    </section>

    <p class="hint">Voo Livre é um jogo independente de navegador, criado para atividade escolar.</p>
  </main>

  <script>
    // -------------------- ELEMENTOS E CONFIGURAÇÕES --------------------
    const $ = (id) => document.getElementById(id);
    const canvas = $("game");
    const ctx = canvas.getContext("2d");

    const screens = ["registerScreen", "menuScreen", "gameScreen", "pauseScreen", "overScreen"];
    function showScreen(id) {
      screens.forEach(screen => $(screen).classList.toggle("hidden", screen !== id));
    }

    // A imagem é opcional. Se "neguin.jpg" não existir, o personagem amarelo será desenhado.
    const birdImage = new Image();
    let imageLoaded = false;
    birdImage.onload = () => { imageLoaded = true; };
    birdImage.onerror = () => { imageLoaded = false; };
    birdImage.src = "neguin.jpg";

    let player = null;
    let soundOn = true;
    let audioContext = null;
    let animationId = null;
    let state = "menu";
    let score = 0;
    let record = Number(localStorage.getItem("vooLivreRecord") || 0);
    let frame = 0;
    let pipes = [];
    let difficulty = "normal";

    const bird = { x: 82, y: 245, radius: 18, velocity: 0 };
    const settings = {
      easy:   { gravity: 0.37, jump: -7.0, speed: 2.0, gap: 166, interval: 112 },
      normal: { gravity: 0.43, jump: -7.5, speed: 2.35, gap: 150, interval: 100 },
      hard:   { gravity: 0.48, jump: -7.9, speed: 2.7, gap: 137, interval: 92 }
    };
    const pipeWidth = 55;
    const groundHeight = 42;

    // -------------------- CADASTRO E VALIDAÇÃO --------------------
    $("playerForm").addEventListener("submit", (event) => {
      event.preventDefault();
      const name = $("playerName").value.trim();
      const email = $("playerEmail").value.trim();
      const age = Number($("playerAge").value);
      const chosenDifficulty = $("difficulty").value;

      if (name.length < 2) {
        $("formMessage").textContent = "Digite um nome com pelo menos 2 caracteres.";
        return;
      }
      if (!$("playerEmail").checkValidity()) {
        $("formMessage").textContent = "Digite um e-mail válido.";
        return;
      }
      if (!Number.isInteger(age) || age < 5 || age > 120) {
        $("formMessage").textContent = "A idade deve ser um número entre 5 e 120.";
        return;
      }
      if (!chosenDifficulty) {
        $("formMessage").textContent = "Escolha uma dificuldade.";
        return;
      }

      player = { name, email, age, difficulty: chosenDifficulty };
      difficulty = chosenDifficulty;
      // O cadastro fica salvo apenas neste navegador, para facilitar o uso no trabalho.
      localStorage.setItem("vooLivrePlayer", JSON.stringify(player));
      $("formMessage").textContent = "";
      updateMenu();
      showScreen("menuScreen");
    });

    function updateMenu() {
      $("welcomeText").textContent = `Olá, ${player.name}! Dificuldade: ${difficultyName(difficulty)}.`;
      $("menuRecord").textContent = `Seu recorde neste navegador: ${record} ponto(s).`;
    }

    function difficultyName(value) {
      return value === "easy" ? "Fácil" : value === "hard" ? "Difícil" : "Normal";
    }

    $("changePlayerButton").addEventListener("click", () => showScreen("registerScreen"));

    // Recupera o cadastro anterior, se existir.
    try {
      const savedPlayer = JSON.parse(localStorage.getItem("vooLivrePlayer") || "null");
      if (savedPlayer && savedPlayer.name && savedPlayer.email) {
        player = savedPlayer;
        difficulty = savedPlayer.difficulty || "normal";
        $("playerName").value = savedPlayer.name;
        $("playerEmail").value = savedPlayer.email;
        $("playerAge").value = savedPlayer.age || "";
        $("difficulty").value = difficulty;
        updateMenu();
        showScreen("menuScreen");
      }
    } catch (error) {
      localStorage.removeItem("vooLivrePlayer");
    }

    // -------------------- SOM --------------------
    function playTone(frequency = 500, duration = 0.08, type = "sine") {
      if (!soundOn) return;
      try {
        audioContext = audioContext || new (window.AudioContext || window.webkitAudioContext)();
        if (audioContext.state === "suspended") audioContext.resume();
        const oscillator = audioContext.createOscillator();
        const gain = audioContext.createGain();
        oscillator.type = type;
        oscillator.frequency.value = frequency;
        gain.gain.setValueAtTime(0.07, audioContext.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioContext.currentTime + duration);
        oscillator.connect(gain);
        gain.connect(audioContext.destination);
        oscillator.start();
        oscillator.stop(audioContext.currentTime + duration);
      } catch (error) {
        // Se o navegador bloquear áudio, o jogo continua normalmente.
      }
    }

    function updateSoundButtons() {
      const label = `Som: ${soundOn ? "ligado" : "desligado"}`;
      $("soundButton").textContent = label;
      $("gameSoundButton").textContent = label;
    }
    function toggleSound() { soundOn = !soundOn; updateSoundButtons(); }
    $("soundButton").addEventListener("click", toggleSound);
    $("gameSoundButton").addEventListener("click", toggleSound);
    updateSoundButtons();

    // -------------------- CONTROLE DO JOGO --------------------
    function startGame() {
      cancelAnimationFrame(animationId);
      score = 0;
      frame = 0;
      pipes = [];
      bird.y = 245;
      bird.velocity = 0;
      state = "playing";
      $("score").textContent = score;
      $("record").textContent = record;
      $("playerInfo").textContent = `Jogador: ${player ? player.name : "Visitante"}`;
      showScreen("gameScreen");
      draw();
      animationId = requestAnimationFrame(gameLoop);
    }

    function flap() {
      if (state !== "playing") return;
      bird.velocity = settings[difficulty].jump;
      playTone(620, 0.06, "square");
    }

    function pauseGame() {
      if (state !== "playing") return;
      state = "paused";
      cancelAnimationFrame(animationId);
      showScreen("pauseScreen");
    }

    function resumeGame() {
      if (state !== "paused") return;
      state = "playing";
      showScreen("gameScreen");
      animationId = requestAnimationFrame(gameLoop);
    }

    function endGame() {
      if (state !== "playing") return;
      state = "over";
      cancelAnimationFrame(animationId);
      playTone(170, 0.25, "sawtooth");
      const previousRecord = record;
      if (score > record) {
        record = score;
        localStorage.setItem("vooLivreRecord", String(record));
      }
      $("finalScore").textContent = `Você fez ${score} ponto(s).`;
      $("newRecordText").textContent = score > previousRecord ? "Novo recorde! Muito bem!" : `Recorde atual: ${record}.`;
      showScreen("overScreen");
    }

    function spawnPipe() {
      const config = settings[difficulty];
      // A abertura diminui um pouco conforme a pontuação aumenta.
      const gap = Math.max(112, config.gap - Math.floor(score / 5) * 4);
      const minTop = 55;
      const maxTop = canvas.height - groundHeight - gap - 65;
      const top = Math.floor(Math.random() * (maxTop - minTop + 1)) + minTop;
      pipes.push({ x: canvas.width + 5, top, bottom: top + gap, passed: false });
    }

    function update() {
      frame++;
      const config = settings[difficulty];
      const speed = config.speed + Math.min(1.6, Math.floor(score / 4) * 0.12);
      bird.velocity += config.gravity;
      bird.y += bird.velocity;

      const interval = Math.max(65, config.interval - Math.floor(score / 6) * 3);
      if (frame % interval === 0) spawnPipe();

      for (let i = pipes.length - 1; i >= 0; i--) {
        const pipe = pipes[i];
        pipe.x -= speed;

        const overlapsX = bird.x + bird.radius - 4 > pipe.x &&
                          bird.x - bird.radius + 4 < pipe.x + pipeWidth;
        const hitsOpening = bird.y - bird.radius + 3 < pipe.top ||
                            bird.y + bird.radius - 3 > pipe.bottom;
        if (overlapsX && hitsOpening) { endGame(); return; }

        if (!pipe.passed && pipe.x + pipeWidth < bird.x) {
          pipe.passed = true;
          score++;
          $("score").textContent = score;
          playTone(850, 0.07, "sine");
        }
        if (pipe.x + pipeWidth < 0) pipes.splice(i, 1);
      }

      if (bird.y - bird.radius < 0 || bird.y + bird.radius > canvas.height - groundHeight) {
        endGame();
      }
    }

    // -------------------- DESENHO --------------------
    function drawBackground() {
      ctx.fillStyle = "#70c5ce";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // Nuvens simples
      ctx.fillStyle = "rgba(255,255,255,.75)";
      drawCloud(65, 95); drawCloud(260, 165); drawCloud(180, 55);

      // Chão
      ctx.fillStyle = "#ded895";
      ctx.fillRect(0, canvas.height - groundHeight, canvas.width, groundHeight);
      ctx.fillStyle = "#83c34a";
      ctx.fillRect(0, canvas.height - groundHeight, canvas.width, 8);
      ctx.strokeStyle = "#b8a96b";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(0, canvas.height - groundHeight + 10);
      ctx.lineTo(canvas.width, canvas.height - groundHeight + 10);
      ctx.stroke();
    }

    function drawCloud(x, y) {
      ctx.beginPath();
      ctx.arc(x, y, 14, 0, Math.PI * 2);
      ctx.arc(x + 17, y - 7, 18, 0, Math.PI * 2);
      ctx.arc(x + 36, y, 14, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawPipes() {
      for (const pipe of pipes) {
        const gradient = ctx.createLinearGradient(pipe.x, 0, pipe.x + pipeWidth, 0);
        gradient.addColorStop(0, "#168a35");
        gradient.addColorStop(.5, "#48c94b");
        gradient.addColorStop(1, "#147a2d");
        ctx.fillStyle = gradient;
        ctx.strokeStyle = "#14532d";
        ctx.lineWidth = 2;

        ctx.fillRect(pipe.x, 0, pipeWidth, pipe.top);
        ctx.strokeRect(pipe.x, -2, pipeWidth, pipe.top + 2);
        ctx.fillRect(pipe.x - 4, pipe.top - 19, pipeWidth + 8, 19);
        ctx.strokeRect(pipe.x - 4, pipe.top - 19, pipeWidth + 8, 19);

        const lowerHeight = canvas.height - groundHeight - pipe.bottom;
        ctx.fillRect(pipe.x, pipe.bottom, pipeWidth, lowerHeight);
        ctx.strokeRect(pipe.x, pipe.bottom, pipeWidth, lowerHeight);
        ctx.fillRect(pipe.x - 4, pipe.bottom, pipeWidth + 8, 19);
        ctx.strokeRect(pipe.x - 4, pipe.bottom, pipeWidth + 8, 19);
      }
    }

    function drawBird() {
      const wingAngle = Math.sin(frame * (bird.velocity < 0 ? .42 : .22)) * .55;
      ctx.save();
      ctx.translate(bird.x, bird.y);
      ctx.rotate(Math.min(.45, Math.max(-.45, bird.velocity * .045)));

      // Asa de trás animada
      ctx.save();
      ctx.rotate(-wingAngle - .25);
      ctx.fillStyle = "#f8fafc";
      ctx.strokeStyle = "#475569";
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.ellipse(-7, -9, 14, 7, -.35, 0, Math.PI * 2);
      ctx.fill(); ctx.stroke();
      ctx.restore();

      // Personagem personalizado em círculo; fallback amarelo se a foto não existir
      ctx.save();
      ctx.beginPath();
      ctx.arc(0, 0, bird.radius, 0, Math.PI * 2);
      ctx.clip();
      if (imageLoaded) {
        ctx.drawImage(birdImage, -bird.radius, -bird.radius, bird.radius * 2, bird.radius * 2);
      } else {
        ctx.fillStyle = "#facc15";
        ctx.fill();
        ctx.fillStyle = "#f59e0b";
        ctx.beginPath();
        ctx.ellipse(-4, 7, 10, 6, -.3, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();

      ctx.beginPath();
      ctx.arc(0, 0, bird.radius, 0, Math.PI * 2);
      ctx.strokeStyle = "#17324d";
      ctx.lineWidth = 2;
      ctx.stroke();

      // Olho e bico para o personagem alternativo
      if (!imageLoaded) {
        ctx.fillStyle = "#fff";
        ctx.beginPath(); ctx.arc(8, -6, 5, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#172554";
        ctx.beginPath(); ctx.arc(10, -6, 2, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#f97316";
        ctx.beginPath(); ctx.moveTo(15, 1); ctx.lineTo(27, 5); ctx.lineTo(15, 9); ctx.closePath(); ctx.fill();
      }

      // Asa da frente animada
      ctx.save();
      ctx.rotate(wingAngle);
      ctx.fillStyle = "#fff";
      ctx.strokeStyle = "#475569";
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.ellipse(-8, 5, 14, 7, -.2, 0, Math.PI * 2);
      ctx.fill(); ctx.stroke();
      ctx.restore();
      ctx.restore();
    }

    function draw() {
      drawBackground();
      drawPipes();
      drawBird();
      ctx.fillStyle = "#fff";
      ctx.strokeStyle = "#17324d";
      ctx.lineWidth = 3;
      ctx.font = "bold 30px Arial";
      ctx.textAlign = "center";
      ctx.strokeText(score, canvas.width / 2, 48);
      ctx.fillText(score, canvas.width / 2, 48);
      ctx.textAlign = "left";
    }

    function gameLoop() {
      if (state !== "playing") return;
      update();
      if (state === "playing") {
        draw();
        animationId = requestAnimationFrame(gameLoop);
      }
    }

    // -------------------- BOTÕES E TECLADO --------------------
    $("playButton").addEventListener("click", startGame);
    $("pauseButton").addEventListener("click", pauseGame);
    $("continueButton").addEventListener("click", resumeGame);
    $("retryButton").addEventListener("click", startGame);
    $("quitButton").addEventListener("click", () => { state = "menu"; updateMenu(); showScreen("menuScreen"); });
    $("overMenuButton").addEventListener("click", () => { state = "menu"; updateMenu(); showScreen("menuScreen"); });

    canvas.addEventListener("pointerdown", (event) => {
      event.preventDefault();
      flap();
    });

    document.addEventListener("keydown", (event) => {
      if (event.code === "Space" || event.code === "ArrowUp") {
        if (state === "playing") { event.preventDefault(); flap(); }
      }
      if (event.code === "Escape" && state === "playing") pauseGame();
      else if (event.code === "Escape" && state === "paused") resumeGame();
    });

    // Atualiza o recorde mostrado no menu quando a página é aberta.
    $("record").textContent = record;
    $("menuRecord").textContent = `Recorde neste navegador: ${record} ponto(s).`;
  </script>
</body>
</html>
