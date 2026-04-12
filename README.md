# typing-speed-test
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Typing Speed Test</title>
<link href="https://fonts.googleapis.com/css2?family=Special+Elite&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --ink: #1a1208;
    --paper: #f5f0e8;
    --paper-dark: #e8e0d0;
    --ribbon: #2a1f0a;
    --key: #3d2f10;
    --accent: #8b4513;
    --accent-light: #c4783a;
    --rust: #a0330a;
    --sage: #4a6741;
    --error-bg: #ffd4c4;
    --correct-bg: #d4f0c4;
    --shadow: rgba(26,18,8,0.18);
    --font-main: 'Share Tech Mono', 'Courier New', monospace;
    --font-title: 'Special Elite', 'Courier New', serif;
  }

  body {
    background-color: #c9b99a;
    background-image:
      repeating-linear-gradient(0deg, transparent, transparent 28px, rgba(139,69,19,0.06) 28px, rgba(139,69,19,0.06) 29px),
      repeating-linear-gradient(90deg, transparent, transparent 28px, rgba(139,69,19,0.04) 28px, rgba(139,69,19,0.04) 29px);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem 1rem;
    font-family: var(--font-main);
  }

  .machine {
    width: 100%;
    max-width: 720px;
    background: var(--ribbon);
    border-radius: 14px 14px 18px 18px;
    box-shadow:
      0 2px 0 #5a3f1a,
      0 4px 0 #3d2a0f,
      0 8px 24px rgba(0,0,0,0.45),
      inset 0 1px 0 rgba(255,220,140,0.12);
    overflow: hidden;
  }

  .machine-top {
    background: linear-gradient(180deg, #4a3520 0%, #3a2710 100%);
    padding: 14px 24px 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 2px solid #1a0f04;
  }

  .brand {
    font-family: var(--font-title);
    font-size: 13px;
    color: rgba(255,220,140,0.55);
    letter-spacing: 3px;
    text-transform: uppercase;
  }

  .spool {
    display: flex;
    gap: 10px;
    align-items: center;
  }

  .spool-circle {
    width: 18px;
    height: 18px;
    border-radius: 50%;
    border: 2px solid rgba(255,200,100,0.3);
    background: radial-gradient(circle at 40% 40%, rgba(255,200,100,0.2), transparent 60%);
    position: relative;
  }
  .spool-circle::after {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%,-50%);
    width: 5px; height: 5px;
    border-radius: 50%;
    background: rgba(255,200,100,0.4);
  }

  .paper-feed {
    background: var(--paper);
    margin: 0 20px;
    border-radius: 0 0 2px 2px;
    box-shadow: 0 -1px 0 #e0d5c0, inset 0 2px 6px rgba(0,0,0,0.08);
    padding: 28px 32px 24px;
    min-height: 520px;
    position: relative;
    overflow: hidden;
  }

  .paper-lines {
    position: absolute;
    inset: 0;
    background-image: repeating-linear-gradient(
      180deg, transparent, transparent 31px, rgba(139,69,19,0.08) 31px, rgba(139,69,19,0.08) 32px
    );
    pointer-events: none;
  }

  .paper-margin {
    position: absolute;
    left: 56px; top: 0; bottom: 0;
    width: 1px;
    background: rgba(200,100,100,0.2);
    pointer-events: none;
  }

  .content {
    position: relative;
    z-index: 1;
    padding-left: 12px;
  }

  .app-title {
    font-family: var(--font-title);
    font-size: 26px;
    color: var(--accent);
    margin-bottom: 4px;
    letter-spacing: 1px;
  }

  .app-subtitle {
    font-size: 11px;
    color: #a08060;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 28px;
    border-bottom: 1px dashed rgba(139,69,19,0.2);
    padding-bottom: 16px;
  }

  .label {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #a08060;
    margin-bottom: 8px;
  }

  .prompt-box {
    background: rgba(139,69,19,0.06);
    border: 1px solid rgba(139,69,19,0.15);
    border-left: 3px solid var(--accent);
    border-radius: 0 4px 4px 0;
    padding: 14px 16px;
    font-size: 18px;
    line-height: 1.7;
    color: var(--ink);
    margin-bottom: 20px;
    font-family: var(--font-title);
    letter-spacing: 0.5px;
    min-height: 64px;
  }

  .char-display {
    display: inline;
    white-space: pre-wrap;
    word-break: break-word;
  }

  .char { display: inline; }
  .char.correct { background: var(--correct-bg); color: var(--sage); border-radius: 2px; }
  .char.wrong   { background: var(--error-bg);   color: var(--rust); border-radius: 2px; text-decoration: underline; }
  .char.pending { color: var(--ink); }
  .char.cursor  { border-bottom: 2px solid var(--accent); }

  textarea {
    width: 100%;
    padding: 12px 14px;
    font-family: var(--font-main);
    font-size: 15px;
    line-height: 1.7;
    color: var(--ink);
    background: rgba(255,255,255,0.7);
    border: 1px solid rgba(139,69,19,0.25);
    border-radius: 4px;
    resize: none;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    min-height: 90px;
    box-shadow: inset 0 1px 4px rgba(0,0,0,0.06);
    caret-color: var(--accent);
  }

  textarea:focus {
    border-color: var(--accent);
    box-shadow: inset 0 1px 4px rgba(0,0,0,0.06), 0 0 0 3px rgba(139,69,19,0.1);
  }

  textarea:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .timer-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
  }

  .live-timer {
    font-size: 13px;
    color: var(--accent-light);
    font-family: var(--font-main);
  }

  .live-timer span {
    font-size: 17px;
    font-weight: bold;
    color: var(--accent);
  }

  .char-count {
    font-size: 12px;
    color: #a08060;
  }

  button {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 9px 20px;
    font-family: var(--font-main);
    font-size: 13px;
    letter-spacing: 1px;
    text-transform: uppercase;
    border-radius: 3px;
    border: none;
    cursor: pointer;
    transition: all 0.15s;
  }

  .btn-primary {
    background: var(--accent);
    color: var(--paper);
    box-shadow: 0 2px 0 #5a2a08, 0 3px 8px rgba(0,0,0,0.2);
  }

  .btn-primary:hover { background: var(--accent-light); transform: translateY(-1px); box-shadow: 0 3px 0 #5a2a08, 0 5px 12px rgba(0,0,0,0.2); }
  .btn-primary:active { transform: translateY(1px); box-shadow: 0 1px 0 #5a2a08; }

  .btn-secondary {
    background: transparent;
    color: var(--accent);
    border: 1px solid rgba(139,69,19,0.35);
    box-shadow: 0 1px 0 rgba(139,69,19,0.2);
  }

  .btn-secondary:hover { background: rgba(139,69,19,0.07); }
  .btn-secondary:active { transform: scale(0.98); }

  .btn-danger {
    background: transparent;
    color: var(--rust);
    border: 1px solid rgba(160,51,10,0.35);
  }
  .btn-danger:hover { background: rgba(160,51,10,0.07); }

  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 16px;
    flex-wrap: wrap;
  }

  .results-card {
    background: rgba(139,69,19,0.05);
    border: 1px solid rgba(139,69,19,0.14);
    border-radius: 4px;
    padding: 20px;
    margin: 20px 0 16px;
  }

  .results-title {
    font-family: var(--font-title);
    font-size: 15px;
    color: var(--accent);
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 14px;
    padding-bottom: 10px;
    border-bottom: 1px dashed rgba(139,69,19,0.2);
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin-bottom: 0;
  }

  .stat {
    text-align: center;
    padding: 10px 8px;
    background: rgba(255,255,255,0.6);
    border: 1px solid rgba(139,69,19,0.1);
    border-radius: 3px;
  }

  .stat-value {
    font-size: 22px;
    font-family: var(--font-title);
    color: var(--ink);
    font-weight: bold;
    line-height: 1.2;
  }

  .stat-value.good  { color: var(--sage); }
  .stat-value.warn  { color: #b07a20; }
  .stat-value.bad   { color: var(--rust); }

  .stat-label {
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: #a08060;
    margin-top: 3px;
  }

  .replay-question {
    font-family: var(--font-title);
    font-size: 15px;
    color: var(--ink);
    margin-bottom: 12px;
  }

  .thanks-msg {
    text-align: center;
    padding: 40px 20px;
  }

  .thanks-big {
    font-family: var(--font-title);
    font-size: 32px;
    color: var(--accent);
    margin-bottom: 10px;
  }

  .thanks-sub {
    font-size: 12px;
    color: #a08060;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 24px;
  }

  .cursor-blink {
    display: inline-block;
    width: 9px;
    height: 18px;
    background: var(--accent);
    margin-left: 2px;
    vertical-align: text-bottom;
    animation: blink 1s step-end infinite;
  }

  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

  .state-ready .typing-section { display: none; }
  .state-ready .results-section { display: none; }
  .state-ready .thanks-section { display: none; }

  .state-typing .ready-section { display: none; }
  .state-typing .results-section { display: none; }
  .state-typing .thanks-section { display: none; }

  .state-results .ready-section { display: none; }
  .state-results .typing-section { display: none; }
  .state-results .thanks-section { display: none; }

  .state-goodbye .ready-section { display: none; }
  .state-goodbye .typing-section { display: none; }
  .state-goodbye .results-section { display: none; }

  .tape {
    height: 12px;
    background: linear-gradient(180deg, rgba(0,0,0,0.18) 0%, rgba(0,0,0,0.05) 100%);
    margin: 0 20px;
  }

  .machine-bottom {
    background: linear-gradient(180deg, #3a2710 0%, #2a1f0a 100%);
    padding: 10px 24px 14px;
    display: flex;
    justify-content: center;
    gap: 6px;
  }

  .key-row {
    display: flex;
    gap: 5px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .key {
    width: 22px;
    height: 16px;
    background: var(--key);
    border-radius: 3px 3px 4px 4px;
    border-bottom: 2px solid #1a0f04;
    box-shadow: 0 1px 0 rgba(255,200,100,0.08);
    opacity: 0.7;
  }

  .key.wide { width: 36px; }
  .key.space { width: 80px; }

  .tape-roll {
    display: flex;
    align-items: center;
    gap: 3px;
  }

  .tape-hole {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: rgba(0,0,0,0.4);
    border: 1px solid rgba(255,200,100,0.1);
  }

  @media (max-width: 500px) {
    .paper-feed { padding: 20px 18px 20px; }
    .stats-grid { grid-template-columns: 1fr 1fr; }
    .stats-grid .stat:last-child { grid-column: 1 / -1; }
    .app-title { font-size: 21px; }
    .btn-primary, .btn-secondary { font-size: 12px; padding: 8px 14px; }
  }
</style>
</head>
<body>
<div class="machine">
  <div class="machine-top">
    <div class="brand">TypeMaster Pro</div>
    <div class="spool">
      <div class="tape-roll">
        <div class="tape-hole"></div><div class="tape-hole"></div><div class="tape-hole"></div>
      </div>
      <div class="spool-circle"></div>
      <div class="spool-circle"></div>
    </div>
  </div>

  <div class="tape"></div>

  <div class="paper-feed">
    <div class="paper-lines"></div>
    <div class="paper-margin"></div>
    <div class="content" id="app">

      <div class="app-title">Typing Speed Test<span class="cursor-blink" id="titleCursor"></span></div>
      <div class="app-subtitle">Measure your keystrokes per second</div>

      <!-- READY STATE -->
      <div class="ready-section">
        <div class="label">Instructions</div>
        <div class="prompt-box" style="font-size:14px; color:#7a6040; font-family: var(--font-main);">
          A sentence will appear on screen. Type it as fast and accurately as you can,<br>
          then press <strong>Submit</strong>. Your speed and mistakes will be calculated.<br><br>
          Missing characters count as errors — every character matters!
        </div>
        <div class="btn-row">
          <button class="btn-primary" onclick="startTest()">&#9654; Start Test</button>
        </div>
      </div>

      <!-- TYPING STATE -->
      <div class="typing-section">
        <div class="label">Your sentence</div>
        <div class="prompt-box" id="promptDisplay">
          <span class="char-display" id="charDisplay"></span>
        </div>

        <div class="timer-row">
          <div class="live-timer">Time: <span id="timerDisplay">0.00</span>s</div>
          <div class="char-count" id="charCountDisplay">0 / 0 chars</div>
        </div>

        <div class="label">Type here</div>
        <textarea
          id="userInput"
          placeholder="Start typing..."
          rows="3"
          oninput="onType()"
          autocomplete="off"
          autocorrect="off"
          autocapitalize="off"
          spellcheck="false"
        ></textarea>

        <div class="btn-row">
          <button class="btn-primary" onclick="submitTyping()">&#10003; Submit</button>
          <button class="btn-secondary" onclick="startTest()">&#8635; New Sentence</button>
        </div>
      </div>

      <!-- RESULTS STATE -->
      <div class="results-section">
        <div class="label">Your sentence was</div>
        <div class="prompt-box" id="resultPrompt"></div>

        <div class="results-card">
          <div class="results-title">&#9998; Results</div>
          <div class="stats-grid">
            <div class="stat">
              <div class="stat-value" id="resSpeed">—</div>
              <div class="stat-label">Chars / sec</div>
            </div>
            <div class="stat">
              <div class="stat-value" id="resTime">—</div>
              <div class="stat-label">Seconds</div>
            </div>
            <div class="stat">
              <div class="stat-value" id="resMistakes">—</div>
              <div class="stat-label">Mistakes</div>
            </div>
          </div>
        </div>

        <div class="replay-question">Ready to test again?</div>
        <div class="btn-row">
          <button class="btn-primary" onclick="startTest()">&#9654; Yes, play again</button>
          <button class="btn-danger" onclick="sayGoodbye()">&#215; No, I'm done</button>
        </div>
      </div>

      <!-- GOODBYE STATE -->
      <div class="thanks-section">
        <div class="thanks-msg">
          <div class="thanks-big">Thank You!</div>
          <div class="thanks-sub">Thanks for using TypeMaster</div>
          <p style="color:#7a6040; font-size:13px; max-width:300px; margin:0 auto 24px; line-height:1.7;">
            Practice daily to improve your speed and accuracy. Happy typing!
          </p>
          <button class="btn-primary" onclick="resetToReady()">&#8635; Try Again</button>
        </div>
      </div>

    </div>
  </div>

  <div class="machine-bottom">
    <div class="key-row">
      <div class="key"></div><div class="key"></div><div class="key"></div><div class="key"></div>
      <div class="key"></div><div class="key"></div><div class="key"></div><div class="key"></div>
      <div class="key"></div><div class="key"></div><div class="key wide"></div>
    </div>
  </div>
</div>

<script>
  // ── 1. SENTENCES LIST (Python equivalent: predefined list) ──────────────────
  const SENTENCES = [
    "Welcome to WsCube Tech Jodhpur",
    "My name is Gaurav",
    "The quick brown fox jumps over the lazy dog",
    "Practice makes a man perfect in every task",
    "Typing fast requires both speed and accuracy",
    "Python is a versatile and beginner friendly language",
    "Every keystroke brings you closer to mastery",
    "JavaScript runs natively in every modern browser",
    "Hard work and dedication lead to great success",
    "Never stop learning because life never stops teaching",
    "Consistency is the key to long term improvement",
    "The best way to predict the future is to create it"
  ];

  // ── App state ─────────────────────────────────────────────────────────────
  let currentSentence = "";
  let startTime       = null;
  let timerInterval   = null;
  let testActive      = false;

  // ── DOM refs ──────────────────────────────────────────────────────────────
  const app            = document.getElementById('app');
  const charDisplay    = document.getElementById('charDisplay');
  const resultPrompt   = document.getElementById('resultPrompt');
  const userInputEl    = document.getElementById('userInput');
  const timerDisplay   = document.getElementById('timerDisplay');
  const charCountDisp  = document.getElementById('charCountDisplay');
  const titleCursor    = document.getElementById('titleCursor');

  // ── State switcher ────────────────────────────────────────────────────────
  function setState(s) {
    app.parentElement.parentElement.className = app.parentElement.parentElement.className
      .replace(/\bstate-\w+\b/g, '').trim();
    document.querySelector('.paper-feed').classList.remove('state-ready','state-typing','state-results','state-goodbye');
    document.querySelector('.paper-feed').classList.add('state-' + s);
  }

  // ── 1. RANDOM SENTENCE SELECTION ─────────────────────────────────────────
  function pickRandomSentence() {
    // Python: random.choice(sentences)
    const idx = Math.floor(Math.random() * SENTENCES.length);
    return SENTENCES[idx];
  }

  // ── 2. START TEST (display prompt + begin time tracking) ──────────────────
  function startTest() {
    clearTimerInterval();
    testActive      = false;
    currentSentence = pickRandomSentence();

    userInputEl.value = '';
    timerDisplay.textContent = '0.00';
    charCountDisp.textContent = `0 / ${currentSentence.length} chars`;
    renderCharDisplay('');

    setState('typing');
    titleCursor.style.display = 'none';

    // Time starts when the prompt is displayed (Python: start = time.time() before input())
    startTime = performance.now();
    testActive = true;

    timerInterval = setInterval(() => {
      if (!testActive) return;
      const elapsed = ((performance.now() - startTime) / 1000).toFixed(2);
      timerDisplay.textContent = elapsed;
    }, 50);

    userInputEl.disabled = false;
    userInputEl.focus();
  }

  // ── Live character highlighting ────────────────────────────────────────────
  function renderCharDisplay(typed) {
    let html = '';
    for (let i = 0; i < currentSentence.length; i++) {
      const orig = currentSentence[i];
      const display = orig === ' ' ? '&nbsp;' : orig;
      if (i < typed.length) {
        const cls = orig === typed[i] ? 'correct' : 'wrong';
        html += `<span class="char ${cls}">${display}</span>`;
      } else if (i === typed.length) {
        html += `<span class="char cursor">${display}</span>`;
      } else {
        html += `<span class="char pending">${display}</span>`;
      }
    }
    charDisplay.innerHTML = html;
  }

  function onType() {
    if (!testActive) return;
    const typed = userInputEl.value;
    renderCharDisplay(typed);
    charCountDisp.textContent = `${typed.length} / ${currentSentence.length} chars`;
  }

  // ── 3. ERROR CALCULATION (strict Python try-except port) ──────────────────
  //
  //   Python original:
  //     errors = 0
  //     for i in range(len(original)):
  //       try:
  //         if original[i] != user_input[i]:
  //           errors += 1
  //       except IndexError:
  //         errors += 1
  //
  function countErrors(original, typed) {
    let errors = 0;
    for (let i = 0; i < original.length; i++) {
      // Emulate Python's try-except IndexError:
      // If typed[i] is undefined, the character is "missing" → error
      if (typed[i] === undefined) {
        errors += 1;            // Python: except IndexError → errors += 1
      } else if (original[i] !== typed[i]) {
        errors += 1;            // Python: if original[i] != user_input[i]
      }
    }
    return errors;
  }

  // ── 4. SUBMIT & CALCULATE ─────────────────────────────────────────────────
  function submitTyping() {
    if (!testActive) return;

    // Stop timer — Python: end = time.time() right after input()
    const endTime  = performance.now();
    const delay    = parseFloat(((endTime - startTime) / 1000).toFixed(2));

    testActive = false;
    clearTimerInterval();
    userInputEl.disabled = true;

    const typed    = userInputEl.value;
    const mistakes = countErrors(currentSentence, typed);

    // Python: speed = round(len(user_input) / delay, 2)
    const speed = delay > 0 ? parseFloat((typed.length / delay).toFixed(2)) : 0;

    showResults(delay, mistakes, speed);
  }

  // ── 5. RESULTS + REPLAY SYSTEM ────────────────────────────────────────────
  function showResults(delay, mistakes, speed) {
    resultPrompt.textContent = currentSentence;

    const speedEl    = document.getElementById('resSpeed');
    const timeEl     = document.getElementById('resTime');
    const mistakesEl = document.getElementById('resMistakes');

    speedEl.textContent    = speed;
    timeEl.textContent     = delay + 's';
    mistakesEl.textContent = mistakes;

    // Colour-code speed
    speedEl.className = 'stat-value ' + (speed >= 4 ? 'good' : speed >= 2 ? 'warn' : 'bad');
    // Colour-code mistakes
    mistakesEl.className = 'stat-value ' + (mistakes === 0 ? 'good' : mistakes <= 3 ? 'warn' : 'bad');

    setState('results');
  }

  // Python: if replay == 'no' → print("Thank you")
  function sayGoodbye() {
    clearTimerInterval();
    testActive = false;
    setState('goodbye');
    titleCursor.style.display = '';
  }

  function resetToReady() {
    setState('ready');
    titleCursor.style.display = '';
  }

  function clearTimerInterval() {
    if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
  }

  // ── Allow Enter key to submit ─────────────────────────────────────────────
  userInputEl.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); submitTyping(); }
  });

  // ── Init ──────────────────────────────────────────────────────────────────
  setState('ready');
</script>
</body>
</html>
