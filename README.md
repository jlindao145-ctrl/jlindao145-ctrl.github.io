<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Flappy Bird com Foto e Asas</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: #1e293b;
      font-family: Arial, sans-serif;
    }
    canvas {
      background: #70c5ce;
      border: 2px solid #0f172a;
      border-radius: 6px;
      display: block;
    }
  </style>
</head>
<body>
  <canvas id="game" width="360" height="540"></canvas>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");

    // --- CONFIGURAÇÃO DA FOTO ---
    const birdImg = new Image();
    // Coloque aqui o caminho da sua foto (ex: "minha-foto.jpg" ou um link da internet)
    birdImg.src = "neguin.jpg"; 
    let imgLoaded = false;
    birdImg.onload = () => { imgLoaded = true; };

    const bird = { x: 80, y: 220, radius: 18, velocity: 0 };
    const gravity = 0.45;
    const jump = -7.8;
    const pipeWidth = 52;
    const pipeGap = 145;
    const pipeSpeed = 2.2;

    let pipes = [];
    let frame = 0;
    let score = 0;
    let gameOver = false;

    function resetGame() {
      bird.y = 220;
      bird.velocity = 0;
      pipes = [];
      frame = 0;
      score = 0;
      gameOver = false;
      loop();
    }

    function flap() {
      if (gameOver) {
        resetGame();
        return;
      }
      bird.velocity = jump;
    }

    document.addEventListener("keydown", (e) => {
      if (e.code === "Space" || e.code === "ArrowUp") {
        e.preventDefault();
        flap();
      }
    });
    canvas.addEventListener("pointerdown", flap);

    function spawnPipe() {
      const minTop = 50;
      const maxTop = canvas.height - pipeGap - 90;
      const topHeight = Math.floor(Math.random() * (maxTop - minTop + 1)) + minTop;
      pipes.push({
        x: canvas.width,
        top: topHeight,
        bottom: topHeight + pipeGap,
        passed: false
      });
    }

    function update() {
      frame++;
      bird.velocity += gravity;
      bird.y += bird.velocity;

      if (frame % 95 === 0) spawnPipe();

      for (let i = pipes.length - 1; i >= 0; i--) {
        const p = pipes[i];
        p.x -= pipeSpeed;

        const hitX = bird.x + bird.radius - 3 > p.x && bird.x - bird.radius + 3 < p.x + pipeWidth;
        const hitTop = bird.y - bird.radius + 3 < p.top;
        const hitBottom = bird.y + bird.radius - 3 > p.bottom;

        if (hitX && (hitTop || hitBottom)) {
          gameOver = true;
        }

        if (!p.passed && p.x + pipeWidth < bird.x) {
          p.passed = true;
          score++;
        }

        if (p.x + pipeWidth < 0) {
          pipes.splice(i, 1);
        }
      }

      const groundY = canvas.height - 40;
      if (bird.y + bird.radius >= groundY || bird.y - bird.radius <= 0) {
        gameOver = true;
      }
    }

    function drawBirdWithWings() {
      // Calcula o movimento de bater asas
      const flapSpeed = bird.velocity < 0 ? 0.45 : 0.15;
      const wingAngle = Math.sin(frame * flapSpeed) * 0.6;

      ctx.save();
      ctx.translate(bird.x, bird.y);

      // 1. Asa de trás
      ctx.save();
      ctx.rotate(-wingAngle - 0.3);
      ctx.fillStyle = "#e2e8f0";
      ctx.strokeStyle = "#475569";
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.ellipse(-6, -10, 14, 7, -0.4, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
      ctx.restore();

      // 2. Foto ou bolinha amarela (caso a foto não carregue)
      ctx.save();
      ctx.beginPath();
      ctx.arc(0, 0, bird.radius, 0, Math.PI * 2);
      ctx.clip();

      if (imgLoaded) {
        ctx.drawImage(birdImg, -bird.radius, -bird.radius, bird.radius * 2, bird.radius * 2);
      } else {
        ctx.fillStyle = "#facc15";
        ctx.fill();
      }
      ctx.restore();

      // Borda da foto
      ctx.beginPath();
      ctx.arc(0, 0, bird.radius, 0, Math.PI * 2);
      ctx.strokeStyle = "#0f172a";
      ctx.lineWidth = 2;
      ctx.stroke();

      // 3. Asa da frente
      ctx.save();
      ctx.rotate(wingAngle);
      ctx.fillStyle = "#ffffff";
      ctx.strokeStyle = "#334155";
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.ellipse(-8, 4, 15, 8, -0.2, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
      ctx.restore();

      ctx.restore();
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Canos
      ctx.fillStyle = "#22c55e";
      for (const p of pipes) {
        ctx.fillRect(p.x, 0, pipeWidth, p.top);
        ctx.fillRect(p.x, p.bottom, pipeWidth, canvas.height - p.bottom - 40);
      }

      // Chão
      ctx.fillStyle = "#ded895";
      ctx.fillRect(0, canvas.height - 40, canvas.width, 40);

      // Pássaro com foto e asas
      drawBirdWithWings();

      // Pontuação
      ctx.fillStyle = "#ffffff";
      ctx.font = "bold 28px Arial";
      ctx.fillText(score, 18, 42);

      if (gameOver) {
        ctx.fillStyle = "rgba(0, 0, 0, 0.55)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "#ffffff";
        ctx.font = "bold 32px Arial";
        ctx.textAlign = "center";
        ctx.fillText("Game Over", canvas.width / 2, canvas.height / 2 - 15);
        ctx.font = "18px Arial";
        ctx.fillText("Clique ou aperte Espaço para reiniciar", canvas.width / 2, canvas.height / 2 + 22);
        ctx.textAlign = "left";
      }
    }

    function loop() {
      update();
      draw();
      if (!gameOver) {
        requestAnimationFrame(loop);
      }
    }

    loop();
  </script>
</body>
</html>


