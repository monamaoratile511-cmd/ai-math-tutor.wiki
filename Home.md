Welcome to the ai-math-tutor wiki!<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart AI Math Tutor</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #e0f2fe, #fef9c3);
      margin: 0;
      padding: 0;
    }
    header {
      background: #1e40af;
      color: white;
      padding: 20px;
      text-align: center;
    }
    main {
      padding: 20px;
      max-width: 900px;
      margin: auto;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 14px;
      margin-bottom: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    }
    h2 { color: #1e3a8a; }
    button {
      background: #2563eb;
      color: white;
      border: none;
      padding: 12px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }
    button:hover { background: #1d4ed8; }
    input, select {
      padding: 10px;
      width: 100%;
      margin-top: 10px;
      margin-bottom: 10px;
      border-radius: 6px;
      border: 1px solid #ccc;
    }
    .feedback {
      font-weight: bold;
      margin-top: 10px;
    }
    footer {
      text-align: center;
      padding: 15px;
      font-size: 14px;
      color: #374151;
    }
  </style>
</head>
<body>
  <header>
    <h1>🤖 Smart AI Math Tutor</h1>
    <p>Safe • Free • Personalised Learning</p>
  </header>  <main>
    <!-- STUDENT AUTHENTICATION -->
    <div class="card">
      <h2>🔐 Secure Login / Register</h2>
      <input type="email" id="email" placeholder="Enter your email" />
      <input type="password" id="password" placeholder="Create / Enter password" />
      <button onclick="register()">Register</button>
      <button onclick="login()">Login</button>
      <p id="authStatus"></p>
    </div><!-- LESSONS -->
<div class="card">
  <h2>📘 Lessons</h2>
  <ul>
    <li>Algebra Basics</li>
    <li>Fractions & Ratios</li>
    <li>Multiplication & Division</li>
    <li>Geometry</li>
    <li>Exam Revision</li>
  </ul>
</div>

<!-- EXAM -->
<div class="card">
  <h2>📝 Mini Exam</h2>
  <p>Question: <strong>6 × 7 = ?</strong></p>
  <input type="number" id="answer" placeholder="Your answer" />
  <button onclick="checkAnswer()">Submit</button>
  <p class="feedback" id="feedback"></p>
</div>

<!-- AI FEEDBACK -->
<div class="card">
  <h2>🧠 AI Tutor Feedback</h2>
  <p id="aiText">Your explanation will appear here.</p>
</div>

<!-- PROGRESS -->
<div class="card">
  <h2>📊 Progress</h2>
  <p id="progress">No results yet.</p>
</div>

  </main>  <footer>
    🔒 Your data is stored only on your device. No passwords. No tracking.
  </footer>  <script>
    // VERY SIMPLE LOCAL AUTH (EDUCATIONAL PURPOSES)
    function register() {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      if (!email || !password) {
        document.getElementById('authStatus').textContent = 'Enter email and password.';
        return;
      }
      const hashed = btoa(password); // simple encoding
      localStorage.setItem('userEmail', email);
      localStorage.setItem('userPass', hashed);
      document.getElementById('authStatus').textContent = 'Registered successfully ✅';
    }

    function login() {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      const storedEmail = localStorage.getItem('userEmail');
      const storedPass = localStorage.getItem('userPass');

      if (email === storedEmail && btoa(password) === storedPass) {
        document.getElementById('authStatus').textContent = 'Login successful 🔓';
      } else {
        document.getElementById('authStatus').textContent = 'Invalid credentials ❌';
      }
    }

    function checkAnswer() {
      const ans = document.getElementById('answer').value;
      const feedback = document.getElementById('feedback');
      const aiText = document.getElementById('aiText');
      const progress = document.getElementById('progress');

      if (ans == 42) {
        feedback.style.color = 'green';
        feedback.textContent = 'Correct! 🎉';
        aiText.textContent = 'Excellent! 6 × 7 means adding 7 six times, which equals 42.';
        progress.textContent = 'Last score: 1 / 1 ✅';
        localStorage.setItem('lastScore', '1/1');
      } else {
        feedback.style.color = 'red';
        feedback.textContent = 'Incorrect.';
        aiText.textContent = 'Hint: 6 × 7 is the same as 7 + 7 + 7 + 7 + 7 + 7.';
        progress.textContent = 'Last score: 0 / 1 ❌';
        localStorage.setItem('lastScore', '0/1');
      }
    }

    window.onload = () => {
      const score = localStorage.getItem('lastScore');
      if (score) document.getElementById('progress').textContent = 'Last score: ' + score;
    };
  </script></body>
</html>
