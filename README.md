# education-quest-game
A responsive education quiz game featuring Bangladesh and general knowledge questions.
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 64 64%22><rect width=%2264%22 height=%2264%22 rx=%2216%22 fill=%22%232f9d69%22/><text x=%2232%22 y=%2244%22 text-anchor=%22middle%22 font-size=%2236%22 fill=%22white%22>✦</text></svg>" />
  <title>Education Quest — Bangladesh</title>
  <style>
    :root {
      --ink: #18304f;
      --muted: #68768a;
      --green: #2f9d69;
      --green-dark: #18734a;
      --yellow: #f6bd2f;
      --cream: #fbfaf5;
      --line: #e8e9e4;
      --red: #dc5d4b;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Blinkers, "Segoe UI", sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 8% 12%, rgba(246, 189, 47, .12), transparent 22rem),
        radial-gradient(circle at 92% 85%, rgba(47, 157, 105, .10), transparent 24rem),
        var(--cream);
    }

    button { font: inherit; }

    .shell {
      width: min(1180px, calc(100% - 48px));
      margin: 0 auto;
      min-height: 100vh;
      display: grid;
      grid-template-rows: 84px 1fr 56px;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid rgba(24, 48, 79, .08);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 850;
      letter-spacing: -.02em;
    }

    .brand-mark {
      width: 44px;
      height: 44px;
      border-radius: 14px;
      display: grid;
      place-items: center;
      color: white;
      background: var(--green);
      box-shadow: 0 8px 22px rgba(47, 157, 105, .22);
      font-size: 22px;
    }

    .header-actions { display: flex; align-items: center; gap: 10px; }

    .icon-btn {
      width: 42px;
      height: 42px;
      border: 1px solid var(--line);
      border-radius: 50%;
      background: white;
      color: var(--ink);
      cursor: pointer;
      display: grid;
      place-items: center;
    }

    .icon-btn:hover { border-color: #ccd4d9; transform: translateY(-1px); }

    main {
      display: grid;
      grid-template-columns: 280px minmax(0, 1fr) 220px;
      align-items: center;
      gap: 28px;
      padding: 28px 0;
    }

    .profile {
      align-self: end;
      height: 420px;
      border-radius: 28px 28px 12px 12px;
      position: relative;
      overflow: hidden;
      background:
        linear-gradient(180deg, rgba(248, 215, 117, .16), transparent 44%),
        linear-gradient(135deg, #edf6ef, #dcecdf);
      border: 1px solid rgba(47, 157, 105, .10);
    }

    .profile::before {
      content: "";
      position: absolute;
      width: 260px;
      height: 260px;
      left: 10px;
      bottom: -106px;
      border-radius: 50%;
      background: rgba(47, 157, 105, .10);
    }

    .portrait {
      position: absolute;
      inset: 22px 22px 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
    }

    .avatar {
      width: 190px;
      height: 260px;
      position: relative;
      margin-bottom: -2px;
    }

    .hair {
      position: absolute;
      z-index: 1;
      width: 132px;
      height: 118px;
      left: 29px;
      top: 18px;
      border-radius: 48% 48% 38% 38%;
      background: #4a3a31;
      box-shadow:
        -18px 20px 0 -7px #4a3a31,
        18px 20px 0 -7px #4a3a31;
    }

    .face {
      position: absolute;
      z-index: 2;
      width: 112px;
      height: 138px;
      left: 39px;
      top: 45px;
      border-radius: 46% 46% 48% 48%;
      background: #c99572;
      box-shadow: inset 0 -8px 16px rgba(111, 69, 51, .10);
    }

    .face::before, .face::after {
      content: "";
      position: absolute;
      width: 20px;
      height: 10px;
      top: 54px;
      border-top: 3px solid #4a3a31;
      border-radius: 50%;
    }
    .face::before { left: 19px; transform: rotate(-4deg); }
    .face::after { right: 19px; transform: rotate(4deg); }

    .nose {
      position: absolute;
      z-index: 3;
      width: 12px;
      height: 24px;
      left: 89px;
      top: 112px;
      border-right: 2px solid rgba(111,69,51,.24);
      border-bottom: 2px solid rgba(111,69,51,.18);
      border-radius: 50%;
    }

    .mouth {
      position: absolute;
      z-index: 3;
      width: 30px;
      height: 12px;
      left: 80px;
      top: 151px;
      border-bottom: 3px solid #9d5d55;
      border-radius: 50%;
    }

    .saree {
      position: absolute;
      z-index: 1;
      width: 180px;
      height: 130px;
      left: 5px;
      bottom: 0;
      background: linear-gradient(135deg, #f3eee4 0 65%, #58a77d 66%);
      border-radius: 48% 48% 8px 8px;
      box-shadow: inset 0 12px 0 rgba(255,255,255,.5);
    }

    .profile-name {
      position: absolute;
      z-index: 5;
      left: 18px;
      right: 18px;
      bottom: 16px;
      background: rgba(255,255,255,.92);
      backdrop-filter: blur(8px);
      border-radius: 14px;
      padding: 12px 14px;
      box-shadow: 0 8px 24px rgba(24,48,79,.08);
    }

    .profile-name strong { display: block; font-size: 17px; }
    .profile-name span { color: var(--muted); font-size: 12px; }

    .game-card {
      min-height: 520px;
      background: rgba(255,255,255,.86);
      border: 1px solid rgba(24,48,79,.07);
      border-radius: 30px;
      padding: 30px 36px 26px;
      box-shadow: 0 24px 60px rgba(24,48,79,.08);
      position: relative;
    }

    .quiz-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 24px;
    }

    .eyebrow {
      color: var(--green-dark);
      font-size: 12px;
      font-weight: 850;
      letter-spacing: .14em;
      text-transform: uppercase;
    }

    .progress-wrap { display: flex; align-items: center; gap: 10px; }
    .progress {
      width: 180px;
      height: 8px;
      background: #edf0ec;
      border-radius: 99px;
      overflow: hidden;
    }
    .progress-bar {
      height: 100%;
      width: 20%;
      background: linear-gradient(90deg, var(--green), #55b88a);
      border-radius: 99px;
      transition: width .35s ease;
    }
    .question-count { color: var(--muted); font-size: 13px; font-weight: 700; }

    .score-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background: #fff8df;
      color: #8b6711;
      border-radius: 99px;
      padding: 8px 12px;
      font-size: 13px;
      font-weight: 800;
    }

    .category {
      display: inline-flex;
      margin: 10px 0 14px;
      padding: 7px 10px;
      border-radius: 8px;
      background: #edf7f1;
      color: var(--green-dark);
      font-size: 12px;
      font-weight: 800;
    }

    h1 {
      max-width: 620px;
      margin: 0 0 24px;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(30px, 3vw, 44px);
      line-height: 1.08;
      letter-spacing: -.035em;
    }

    .answers {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .answer {
      min-height: 74px;
      border: 1.5px solid var(--line);
      border-radius: 16px;
      background: white;
      color: var(--ink);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      text-align: left;
      transition: .18s ease;
    }

    .answer:hover { border-color: #b9c9bf; transform: translateY(-2px); box-shadow: 0 8px 18px rgba(24,48,79,.06); }
    .answer:disabled { cursor: default; }
    .answer.correct { border-color: var(--green); background: #edf8f1; color: var(--green-dark); }
    .answer.wrong { border-color: var(--red); background: #fff2ef; color: #9e4437; }

    .letter {
      flex: 0 0 auto;
      width: 38px;
      height: 38px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      background: #f4f5f1;
      font-weight: 850;
    }
    .answer.correct .letter { background: var(--green); color: white; }
    .answer.wrong .letter { background: var(--red); color: white; }
    .answer-text { font-weight: 760; line-height: 1.25; }

    .card-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 22px;
      min-height: 48px;
    }

    .feedback { color: var(--muted); font-size: 14px; }
    .feedback strong { color: var(--ink); }

    .next-btn {
      border: none;
      border-radius: 12px;
      background: var(--ink);
      color: white;
      height: 48px;
      padding: 0 18px;
      font-weight: 850;
      cursor: pointer;
      opacity: 0;
      transform: translateX(8px);
      pointer-events: none;
      transition: .2s ease;
    }
    .next-btn.show { opacity: 1; transform: none; pointer-events: auto; }

    .side { align-self: stretch; display: flex; flex-direction: column; justify-content: center; gap: 14px; }

    .stat-card {
      border: 1px solid var(--line);
      border-radius: 18px;
      background: rgba(255,255,255,.75);
      padding: 16px;
    }

    .stat-label { color: var(--muted); font-size: 12px; font-weight: 700; margin-bottom: 8px; }
    .stat-value { display: flex; align-items: center; gap: 8px; font-size: 22px; font-weight: 850; }
    .stat-value .dot { width: 10px; height: 10px; border-radius: 50%; background: var(--yellow); }

    .streak-track { display: flex; gap: 6px; margin-top: 12px; }
    .streak-track i {
      flex: 1;
      height: 7px;
      border-radius: 99px;
      background: #e8ebe7;
    }
    .streak-track i.active { background: var(--yellow); }

    footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: var(--muted);
      font-size: 12px;
      border-top: 1px solid rgba(24,48,79,.08);
    }

    .result {
      display: none;
      min-height: 370px;
      place-items: center;
      text-align: center;
    }
    .result.show { display: grid; }
    .result-inner { max-width: 460px; }
    .trophy {
      width: 92px;
      height: 92px;
      border-radius: 28px;
      display: grid;
      place-items: center;
      margin: 0 auto 18px;
      background: #fff4bd;
      font-size: 44px;
      transform: rotate(-3deg);
    }
    .result h2 { font-family: Georgia, serif; font-size: 38px; margin: 0 0 8px; }
    .result p { color: var(--muted); margin: 0 0 20px; }
    .restart-btn {
      height: 48px;
      border: none;
      border-radius: 12px;
      padding: 0 20px;
      background: var(--green);
      color: white;
      font-weight: 850;
      cursor: pointer;
    }

    @media (max-width: 980px) {
      .shell { width: min(760px, calc(100% - 32px)); grid-template-rows: 72px 1fr 48px; }
      main { grid-template-columns: 170px minmax(0, 1fr); }
      .side { display: none; }
      .profile { height: 390px; }
    }

    @media (max-width: 680px) {
      .shell { width: calc(100% - 24px); display: block; }
      header { height: 70px; }
      main { display: block; padding: 16px 0 28px; }
      .profile { display: none; }
      .game-card { min-height: 510px; padding: 22px 18px; border-radius: 22px; }
      .quiz-top { align-items: flex-start; }
      .progress { width: 100px; }
      h1 { font-size: 29px; }
      .answers { grid-template-columns: 1fr; }
      .answer { min-height: 62px; }
      footer { height: 48px; }
    }
  </style>
</head>
<body>
  <div class="shell">
    <header>
      <div class="brand">
        <div class="brand-mark">✦</div>
        <span>Education Quest</span>
      </div>
      <div class="header-actions">
        <button class="icon-btn" id="soundBtn" aria-label="Toggle sound">♪</button>
      </div>
    </header>

    <main>
      <aside class="profile" aria-label="Game guide">
        <div class="portrait">
          <div class="avatar" aria-hidden="true">
            <div class="hair"></div>
            <div class="face"></div>
            <div class="nose"></div>
            <div class="mouth"></div>
            <div class="saree"></div>
          </div>
        </div>
        <div class="profile-name">
          <strong>Sheikh Hasina</strong>
          <span>Former Prime Minister of Bangladesh</span>
        </div>
      </aside>

      <section class="game-card">
        <div id="quiz">
          <div class="quiz-top">
            <div>
              <div class="eyebrow">Education Challenge</div>
              <div class="progress-wrap" style="margin-top:8px">
                <div class="progress"><div class="progress-bar" id="progressBar"></div></div>
                <span class="question-count" id="questionCount">1 / 5</span>
              </div>
            </div>
            <div class="score-pill">★ <span id="score">0</span> pts</div>
          </div>

          <div class="category" id="category">Bangladesh</div>
          <h1 id="question">Which river is known as the lifeline of Bangladesh?</h1>
          <div class="answers" id="answers"></div>
          <div class="card-footer">
            <div class="feedback" id="feedback">Choose one answer</div>
            <button class="next-btn" id="nextBtn">Next question →</button>
          </div>
        </div>

        <div class="result" id="result">
          <div class="result-inner">
            <div class="trophy">🏆</div>
            <h2 id="resultTitle">Great work!</h2>
            <p id="resultText">You scored 0 out of 5.</p>
            <button class="restart-btn" id="restartBtn">Play again</button>
          </div>
        </div>
      </section>

      <aside class="side" aria-label="Game stats">
        <div class="stat-card">
          <div class="stat-label">Current streak</div>
          <div class="stat-value"><span class="dot"></span><span id="streak">0</span> correct</div>
          <div class="streak-track" id="streakTrack">
            <i></i><i></i><i></i><i></i><i></i>
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-label">High score</div>
          <div class="stat-value">★ <span id="highScore">0</span></div>
        </div>
      </aside>
    </main>

    <footer>
      <span>Learn • Grow • Lead</span>
      <span>Bangladesh Education Challenge</span>
    </footer>
  </div>

  <script>
    const questions = [
      {
        category: "Bangladesh",
        question: "Which river is known as the lifeline of Bangladesh?",
        answers: ["Padma", "Thames", "Nile", "Amazon"],
        correct: 0
      },
      {
        category: "Science",
        question: "What is the largest organ in the human body?",
        answers: ["Heart", "Liver", "Skin", "Brain"],
        correct: 2
      },
      {
        category: "History",
        question: "In which year did Bangladesh gain independence?",
        answers: ["1947", "1971", "1952", "1965"],
        correct: 1
      },
      {
        category: "World",
        question: "What is the capital city of Japan?",
        answers: ["Seoul", "Beijing", "Kyoto", "Tokyo"],
        correct: 3
      },
      {
        category: "Literature",
        question: "Who wrote the poem 'Where the Mind is Without Fear'?",
        answers: ["Kazi Nazrul Islam", "Rabindranath Tagore", "Jibanananda Das", "Sukumar Roy"],
        correct: 1
      }
    ];

    let current = 0;
    let score = 0;
    let streak = 0;
    let locked = false;
    let soundOn = true;
    let highScore = Number(localStorage.getItem("educationQuestHighScore") || 0);

    const qEl = document.getElementById("question");
    const catEl = document.getElementById("category");
    const answersEl = document.getElementById("answers");
    const countEl = document.getElementById("questionCount");
    const progressEl = document.getElementById("progressBar");
    const scoreEl = document.getElementById("score");
    const streakEl = document.getElementById("streak");
    const highScoreEl = document.getElementById("highScore");
    const feedbackEl = document.getElementById("feedback");
    const nextBtn = document.getElementById("nextBtn");
    const streakTrack = [...document.querySelectorAll("#streakTrack i")];

    highScoreEl.textContent = highScore;

    function render() {
      locked = false;
      const item = questions[current];
      catEl.textContent = item.category;
      qEl.textContent = item.question;
      countEl.textContent = `${current + 1} / ${questions.length}`;
      progressEl.style.width = `${((current + 1) / questions.length) * 100}%`;
      feedbackEl.textContent = "Choose one answer";
      nextBtn.classList.remove("show");
      answersEl.innerHTML = "";

      item.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.className = "answer";
        button.innerHTML = `<span class="letter">${String.fromCharCode(65 + index)}</span><span class="answer-text">${answer}</span>`;
        button.addEventListener("click", () => chooseAnswer(index, button));
        answersEl.appendChild(button);
      });
    }

    function chooseAnswer(index, button) {
      if (locked) return;
      locked = true;
      const item = questions[current];
      const buttons = [...answersEl.children];

      buttons.forEach((btn) => btn.disabled = true);

      if (index === item.correct) {
        button.classList.add("correct");
        score += 100;
        streak += 1;
        feedbackEl.innerHTML = "<strong>Correct!</strong> Nicely done.";
        scoreEl.textContent = score;
        streakEl.textContent = streak;
        streakTrack.forEach((bar, i) => bar.classList.toggle("active", i < streak));
        playTone(660, 0.08);
      } else {
        button.classList.add("wrong");
        buttons[item.correct].classList.add("correct");
        streak = 0;
        streakEl.textContent = streak;
        streakTrack.forEach((bar) => bar.classList.remove("active"));
        feedbackEl.innerHTML = "<strong>Not quite.</strong> The answer is highlighted.";
        playTone(220, 0.12);
      }

      nextBtn.textContent = current === questions.length - 1 ? "See results →" : "Next question →";
      nextBtn.classList.add("show");
    }

    function finish() {
      if (score > highScore) {
        highScore = score;
        localStorage.setItem("educationQuestHighScore", highScore);
        highScoreEl.textContent = highScore;
      }
      document.getElementById("quiz").style.display = "none";
      const result = document.getElementById("result");
      result.classList.add("show");
      document.getElementById("resultTitle").textContent =
        score >= 400 ? "Outstanding!" : score >= 200 ? "Great work!" : "Keep learning!";
      document.getElementById("resultText").textContent =
        `You scored ${score} out of ${questions.length * 100} points.`;
    }

    nextBtn.addEventListener("click", () => {
      if (current < questions.length - 1) {
        current += 1;
        render();
      } else {
        finish();
      }
    });

    document.getElementById("restartBtn").addEventListener("click", () => {
      current = 0;
      score = 0;
      streak = 0;
      scoreEl.textContent = "0";
      streakEl.textContent = "0";
      streakTrack.forEach((bar) => bar.classList.remove("active"));
      document.getElementById("quiz").style.display = "";
      document.getElementById("result").classList.remove("show");
      render();
    });

    document.getElementById("soundBtn").addEventListener("click", (event) => {
      soundOn = !soundOn;
      event.currentTarget.textContent = soundOn ? "♪" : "×";
      event.currentTarget.setAttribute("aria-label", soundOn ? "Mute sound" : "Turn sound on");
    });

    function playTone(frequency, duration) {
      if (!soundOn) return;
      try {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioContext();
        const oscillator = ctx.createOscillator();
        const gain = ctx.createGain();
        oscillator.frequency.value = frequency;
        gain.gain.setValueAtTime(0.035, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
        oscillator.connect(gain);
        gain.connect(ctx.destination);
        oscillator.start();
        oscillator.stop(ctx.currentTime + duration);
      } catch (_) {}
    }

    render();
  </script>
</body>
</html>
