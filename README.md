# 20-11-th-y-Giang
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mini Quiz 20/11</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f0f8ff;
      margin: 0;
      padding: 0;
      text-align: center;
      overflow-x: hidden;
    }
    h1 {
      margin-top: 20px;
      color: #333;
    }
    .quiz-container, .animation-container {
      max-width: 700px;
      margin: 20px auto;
      padding: 20px;
      background: #fff8dc;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .question {
      font-size: 1.2em;
      margin-bottom: 15px;
    }
    .answers button {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 10px;
      font-size: 1em;
      border: none;
      border-radius: 5px;
      background: #87cefa;
      cursor: pointer;
      transition: 0.3s;
    }
    .answers button:hover {
      background: #4682b4;
      color: white;
    }
    .feedback {
      font-size: 1em;
      margin-top: 10px;
      color: #d2691e;
      min-height: 1.2em;
    }
    /* Animation */
    #fireworks, #flowers {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      pointer-events: none;
      z-index: 999;
    }
    #present-container {
      margin-top: 20px;
      position: relative;
      display: inline-block;
    }
    #present {
      width: 150px;
      height: 150px;
      background: #ff4500;
      border-radius: 10px;
      position: relative;
      animation: popIn 1s ease-out forwards;
      cursor: pointer;
    }
    #lid {
      width: 150px;
      height: 30px;
      background: #ff6347;
      position: absolute;
      top: -30px;
      left: 0;
      border-radius: 10px 10px 0 0;
      transform-origin: top center;
      transition: 0.5s;
    }
    #letter {
      display: none;
      margin-top: 20px;
      background: #fffacd;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
      font-size: 1.1em;
      line-height: 1.4em;
      white-space: pre-wrap;
      text-align: left;
    }
    @keyframes popIn {
      0% { transform: scale(0); }
      100% { transform: scale(1); }
    }
  </style>
</head>
<body>

  <audio id="bg-music" src="YOUR_LINK_TO_BOHEMIAN_RHAPSODY.mp3" loop autoplay></audio>

  <h1>🎵 Mini Quiz 20/11 🎵</h1>

  <div class="quiz-container" id="quiz"></div>

  <div class="animation-container" id="animation" style="display:none;">
    <canvas id="fireworks"></canvas>
    <canvas id="flowers"></canvas>
    <div id="present-container">
      <div id="lid"></div>
      <div id="present"></div>
    </div>
    <div id="letter">
Nhân ngày Nhà Giáo Việt Nam 20/11, con xin chúc thầy luôn mạnh khỏe, vui vẻ và lúc nào cũng giữ được năng lượng tích cực như mọi hôm.

Con cảm ơn thầy vì đã luôn giúp con tiến bộ sau những năm vừa qua ! (Con đã vào đc Bọn Trẻ !!!!)

Thầy là người đã làm cho âm nhạc trở nên đặc biệt hơn đối với con — không chỉ là âm nhạc mà còn là niềm vui và những khoảnh khắc cười ngất vì joke của thầy và Ken.

Và nhân đây… con xin gửi gắm một điều ước nhỏ thôi:

Chúc thầy 20/11 thật hạnh phúc, và hy vọng đến ngày 1/6… thầy sẽ “trả ơn” con bằng một bữa no căng bụng vs band.

Chúc thầy luôn thành công trên con đường dạy nhạc, luôn có tiền “nuôi” và cho c Giang ăn, mong tụi con sẽ tiếp tục được nghe những màn “thả joke” huyền thoại của thầy trong những năm tiếp theo!
    </div>
  </div>

  <audio id="drumroll" src="https://www.soundjay.com/button/beep-07.mp3"></audio>

  <script>
    const quizData = [
      {
        question: "Con hay bị mắng vì gì nhất?",
        answers: ["Đánh sai", "Ko ngân", "Ko giữ nhịp", "Dễ nhưng ko đánh đc"],
        correctIndex: 3,
        feedback: {
          correct: "Đúng là thầy đẳng cấp nhất!",
          wrong: "Con biết thầy cố tình làm sai mà."
        }
      },
      {
        question: "Ai được mời vào band?",
        answers: ["Con", "Ken", "Ấu", "Trung", "Hoàng"],
        correctIndex: 4,
        feedback: {
          correct: "Hoan hô 👏👏👏!",
          wrong: "Thầy lại cố tình 🤨."
        }
      },
      {
        question: "Ai làm quà đẳng cấp nhất 🤩🤩?",
        answers: ["Ken", "Nam", "Con"],
        correctIndex: 2,
        feedback: {
          correct: "Thầy quá khen 😊😃😁😁!",
          wrong: "Thế ai viết cái này nhỉ? Chắc thầy cố tình tiếp ấy mà…"
        }
      },
      {
        question: "Vậy ai là người đẳng cấp nhất band?",
        answers: [
          "Ken 🥱🥱🥱🥱",
          "Ấu 🤛🏿👎",
          "Trung 🍗🥩🥓",
          "Nam ❌❌❌❌",
          "Hoàng 👎👎👎",
          "Con 👈👈👈🤩🥳💪✅✅✅✅"
        ],
        correctIndex: 5,
        feedback: {
          correct: "YE! CON ĐÃ ĐƯỢC CÔNG NHẬN!",
          wrong: "Thầy có gợi ý thế cơ mà?! Thứ 7 con sẽ đánh sai bét tè lè nhè để thầy có ác mộng, dù sao thì…"
        }
      }
    ];

    let currentQuestion = 0;

    function showQuestion() {
      const quizDiv = document.getElementById("quiz");
      quizDiv.innerHTML = "";
      if (currentQuestion >= quizData.length) {
        startAnimation();
        return;
      }
      const q = quizData[currentQuestion];
      const questionEl = document.createElement("div");
      questionEl.className = "question";
      questionEl.innerText = q.question;
      quizDiv.appendChild(questionEl);
      const answersDiv = document.createElement("div");
      answersDiv.className = "answers";
      q.answers.forEach((ans, i) => {
        const btn = document.createElement("button");
        btn.innerText = ans;
        btn.onclick = () => checkAnswer(i);
        answersDiv.appendChild(btn);
      });
      quizDiv.appendChild(answersDiv);
      const feedbackDiv = document.createElement("div");
      feedbackDiv.className = "feedback";
      feedbackDiv.id = "feedback";
      quizDiv.appendChild(feedbackDiv);
    }

    function checkAnswer(i) {
      const q = quizData[currentQuestion];
      const feedbackDiv = document.getElementById("feedback");
      if (i === q.correctIndex) {
        feedbackDiv.innerText = q.feedback.correct;
      } else {
        feedbackDiv.innerText = q.feedback.wrong;
      }
      setTimeout(() => {
        currentQuestion++;
        showQuestion();
      }, 1200);
    }

    function startAnimation() {
      document.getElementById("quiz").style.display = "none";
      const anim = document.getElementById("animation");
      anim.style.display = "block";
      startFireworks();
      startFlowers();
      playDrumroll();
      setTimeout(() => {
        document.getElementById("lid").style.transform = "rotateX(-120deg)";
        setTimeout(() => {
          document.getElementById("letter").style.display = "block";
        }, 1000);
      }, 2000);
    }

    function startFireworks() {
      const canvas = document.getElementById("fireworks");
      const ctx = canvas.getContext("2d");
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      let particles = [];
      for (let i = 0; i < 100; i++) {
        particles.push({
          x: Math.random()*canvas.width,
          y: Math.random()*canvas.height/2,
          dx: (Math.random()-0.5)*4,
          dy: (Math.random()-0.5)*4,
          color: `hsl(${Math.random()*360},100%,50%)`,
          size: Math.random()*3+1
        });
      }
      function animate() {
        ctx.clearRect(0,0,canvas.width,canvas.height);
        particles.forEach(p => {
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
          ctx.fillStyle = p.color;
          ctx.fill();
          p.x += p.dx;
          p.y += p.dy;
          if (p.x < 0 || p.x > canvas.width) p.dx *= -1;
          if (p.y < 0 || p.y > canvas.height) p.dy *= -1;
        });
        requestAnimationFrame(animate);
      }
      animate();
    }

    function startFlowers() {
      const canvas = document.getElementById("flowers");
      const ctx = canvas.getContext("2d");
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      let flowers = [];
      for (let i = 0; i < 50; i++) {
        flowers.push({
          x: Math.random()*canvas.width,
          y: Math.random()*canvas.height,
          dy: Math.random()*2 + 1,
          color: `hsl(${Math.random()*360},80%,70%)`,
          size: Math.random()*5 + 5
        });
      }
      function animate() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        flowers.forEach(f => {
          ctx.beginPath();
          ctx.arc(f.x, f.y, f.size, 0, Math.PI*2);
          ctx.fillStyle = f.color;
          ctx.fill();
          f.y += f.dy;
          if (f.y > canvas.height) {
            f.y = 0;
            f.x = Math.random()*canvas.width;
          }
        });
        requestAnimationFrame(animate);
      }
      animate();
    }

    function playDrumroll() {
      const audio = document.getElementById("drumroll");
      audio.play();
    }

    showQuestion();
  </script>

</body>
</html>
