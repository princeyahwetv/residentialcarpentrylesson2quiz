<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ISTEPS Agrigarian Quiz</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
        body {
            box-sizing: border-box;
            font-family: 'Poppins', -apple-system, BlinkMacSystemFont, sans-serif;
        }
        
        .question-card {
            transition: all 0.3s ease;
        }
        
        .option-btn {
            transition: all 0.2s ease;
        }
        
        .option-btn:hover:not(:disabled) {
            transform: translateX(8px);
        }
        
        .correct {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            border-color: #059669;
        }
        
        .incorrect {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
            border-color: #dc2626;
        }
        
        .progress-bar {
            transition: width 0.4s ease;
        }
        
        .fade-in {
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .timer-warning {
            animation: pulse 1s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.6; }
        }

        .bonus-time {
            animation: bounce 0.5s ease;
        }

        @keyframes bounce {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }
    </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full bg-gradient-to-br from-blue-50 via-indigo-50 to-purple-50 overflow-auto">
  <div id="app-container" class="w-full min-h-full flex flex-col"><!-- Header -->
   <header class="w-full bg-gradient-to-r from-blue-600 via-indigo-600 to-purple-600 text-white py-8 px-6 shadow-lg">
    <div class="max-w-4xl mx-auto">
     <div class="text-sm font-medium mb-3 opacity-90">
      ISTEPS - Educational Platform for Students
     </div>
     <h1 id="quiz-title" class="text-4xl font-bold mb-2">ISTEPS Agrigarian Self Tutoring</h1>
     <p id="subtitle" class="text-xl opacity-90">Module 1: Residential Carpentry</p>
    </div>
   </header><!-- Main Content -->
   <main class="flex-1 w-full px-6 py-8">
    <div class="max-w-4xl mx-auto"><!-- Welcome Dashboard -->
     <div id="welcome-dashboard" class="bg-white rounded-2xl shadow-xl p-8 mb-6 fade-in">
      <div class="text-center mb-8">
       <div class="text-6xl mb-4">
        <svg xmlns="http://www.w3.org/2000/svg" viewbox="0 0 200 200" class="w-24 h-24 mx-auto"><!-- Circuit board background --> <rect width="200" height="200" fill="#2563eb" rx="30" /> <!-- Central processor/chip --> <rect x="70" y="70" width="60" height="60" fill="#ffffff" rx="5" /> <rect x="80" y="80" width="40" height="40" fill="#7c3aed" rx="3" /> <!-- Circuit lines --> <line x1="100" y1="40" x2="100" y2="70" stroke="#ffffff" stroke-width="4" /> <line x1="100" y1="130" x2="100" y2="160" stroke="#ffffff" stroke-width="4" /> <line x1="40" y1="100" x2="70" y2="100" stroke="#ffffff" stroke-width="4" /> <line x1="130" y1="100" x2="160" y2="100" stroke="#ffffff" stroke-width="4" /> <!-- Connection nodes --> <circle cx="100" cy="40" r="8" fill="#10b981" /> <circle cx="100" cy="160" r="8" fill="#10b981" /> <circle cx="40" cy="100" r="8" fill="#10b981" /> <circle cx="160" cy="100" r="8" fill="#10b981" /> <!-- ISTEPS text --> <text x="100" y="190" font-family="Arial, sans-serif" font-size="16" font-weight="bold" fill="#ffffff" text-anchor="middle">
          ISTEPS
         </text>
        </svg>
       </div>
       <h2 class="text-3xl font-bold text-gray-800 mb-2">Welcome to the Agrigarian Quiz!</h2>
       <p class="text-lg text-gray-600">Test your knowledge of Hand Tools and Power Tools</p>
      </div><!-- Motivational Quote -->
      <div class="bg-gradient-to-r from-blue-50 to-purple-50 rounded-xl p-6 mb-6 border-l-4 border-blue-500">
       <div class="flex items-start gap-3"><span class="text-3xl">💡</span>
        <p id="motivational-quote" class="text-gray-700 italic font-medium"></p>
       </div>
      </div>
      <div class="bg-blue-50 rounded-xl p-6 mb-6">
       <h3 class="font-bold text-lg text-blue-900 mb-3">📋 Quiz Rules:</h3>
       <ul class="space-y-2 text-gray-700">
        <li>⏱️ You have <strong>5 minutes</strong> to complete the quiz</li>
        <li>⭐ Earn <strong>+1 minute</strong> for every correct answer</li>
        <li>📝 20 multiple-choice questions</li>
        <li>✅ Instant feedback on each answer</li>
       </ul>
      </div>
      <div class="max-w-md mx-auto"><label for="student-name" class="block text-sm font-semibold text-gray-700 mb-2">Enter Your Name to Begin:</label> <input type="text" id="student-name" placeholder="Type your full name here..." class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-blue-500 focus:outline-none text-lg mb-4"> <button id="start-quiz-btn" class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-8 py-4 rounded-lg font-semibold text-lg hover:from-blue-700 hover:to-indigo-700 transition-all shadow-md disabled:opacity-50 disabled:cursor-not-allowed" disabled> Start Quiz → </button>
      </div>
     </div><!-- Timer Bar -->
     <div id="timer-bar" class="mb-6 bg-white rounded-lg shadow-md p-4 hidden">
      <div class="flex justify-between items-center mb-2">
       <div><span class="text-sm font-medium text-gray-700">⏱️ Time Remaining</span> <span id="bonus-notification" class="ml-2 text-xs font-bold text-green-600 hidden">+1:00 Bonus!</span>
       </div><span id="timer-display" class="text-2xl font-bold text-blue-600">5:00</span>
      </div>
      <div class="w-full bg-gray-200 rounded-full h-3 overflow-hidden">
       <div id="timer-progress" class="bg-gradient-to-r from-green-500 to-blue-500 h-3 rounded-full transition-all" style="width: 100%"></div>
      </div>
     </div><!-- Progress Bar -->
     <div id="progress-container" class="mb-8 bg-white rounded-lg shadow-md p-4 hidden">
      <div class="flex justify-between items-center mb-2"><span class="text-sm font-medium text-gray-700">Progress</span> <span id="progress-text" class="text-sm font-medium text-blue-600">Question 1 of 20</span>
      </div>
      <div class="w-full bg-gray-200 rounded-full h-3 overflow-hidden">
       <div id="progress-bar" class="progress-bar bg-gradient-to-r from-blue-500 to-purple-500 h-3 rounded-full" style="width: 0%"></div>
      </div>
     </div><!-- Quiz Container -->
     <div id="quiz-container" class="question-card bg-white rounded-2xl shadow-xl p-8 mb-6 hidden"><!-- Questions will be dynamically inserted here -->
     </div><!-- Results Container -->
     <div id="results-container" class="hidden bg-white rounded-2xl shadow-xl p-8 text-center fade-in">
      <div class="mb-6">
       <div class="text-6xl mb-4">
        🎉
       </div>
       <h2 class="text-3xl font-bold text-gray-800 mb-2">Quiz Complete!</h2>
       <p class="text-xl text-gray-600 mb-2" id="student-result-name"></p>
       <p class="text-lg text-gray-500 mb-6" id="time-taken"></p>
      </div>
      <div class="bg-gradient-to-br from-blue-100 to-purple-100 rounded-xl p-6 mb-6">
       <div class="text-5xl font-bold text-blue-600 mb-2" id="score-display">
        0/20
       </div>
       <p class="text-lg text-gray-700" id="score-message">Great effort!</p>
      </div><!-- Score Summary -->
      <div class="bg-gray-50 border border-gray-200 rounded-xl p-6 mb-6 text-left">
       <h3 class="text-lg font-bold text-gray-800 mb-4 text-center">📊 Your Score Summary</h3>
       <div class="space-y-2 text-sm" id="score-breakdown"><!-- Will be populated by JavaScript -->
       </div>
      </div>
      <div class="flex gap-3 justify-center"><button id="send-to-teacher-btn" class="bg-gradient-to-r from-green-600 to-emerald-600 text-white px-8 py-3 rounded-lg font-semibold text-lg hover:from-green-700 hover:to-emerald-700 transition-all shadow-md flex items-center gap-2"> <span>📧</span> Send to Teacher </button> <button id="restart-btn" class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-8 py-3 rounded-lg font-semibold text-lg hover:from-blue-700 hover:to-indigo-700 transition-all shadow-md"> Try Again </button>
      </div><!-- Success Message -->
      <div id="email-success" class="hidden mt-4 p-4 bg-green-50 border border-green-200 rounded-lg">
       <p class="text-green-700 font-semibold">✓ Score sent to your teacher successfully!</p>
      </div>
     </div>
    </div>
   </main><!-- Footer -->
   <footer class="w-full bg-gray-800 text-white py-4 px-6 text-center">
    <p id="footer-text" class="text-sm">© 2024 ISTEPS - Educational Platform for Students; A research study by JOEL P. RODRIGUEZ LPT MAVED</p>
   </footer>
  </div>
  <script>
        const defaultConfig = {
            quiz_title: "ISTEPS Agrigarian Self Tutoring",
            subtitle: "Module 1: Residential Carpentry",
            footer_text: "© 2024 ISTEPS - Educational Platform for Students; A research study by JOEL P. RODRIGUEZ LPT MAVED",
            background_color: "#eff6ff",
            card_color: "#ffffff",
            primary_color: "#2563eb",
            text_color: "#1f2937",
            accent_color: "#7c3aed"
        };

        const quizData = [
            {
                question: "Which tool is used to measure length accurately?",
                options: [
                    "Chisel",
                    "Hammer",
                    "Tape rule",
                    "Screwdriver"
                ],
                correct: 2
            },
            {
                question: "Which hand tool is used to check right angles?",
                options: [
                    "Square",
                    "Steel rule",
                    "Handsaw",
                    "Grinder"
                ],
                correct: 0
            },
            {
                question: "What hand tool is mainly used for cutting wood?",
                options: [
                    "Hammer",
                    "Chisel",
                    "Handsaw",
                    "Screwdriver"
                ],
                correct: 2
            },
            {
                question: "Which tool is used to shape or carve wood?",
                options: [
                    "Chisel",
                    "Tape rule",
                    "Drill",
                    "Grinder"
                ],
                correct: 0
            },
            {
                question: "Boring tools are used to:",
                options: [
                    "Measure materials",
                    "Drive fasteners",
                    "Create holes",
                    "Cut metal"
                ],
                correct: 2
            },
            {
                question: "Which is an example of a driving tool?",
                options: [
                    "Handsaw",
                    "Hammer",
                    "Square",
                    "Grinder"
                ],
                correct: 1
            },
            {
                question: "What tool is used to tighten or loosen screws?",
                options: [
                    "Chisel",
                    "Screwdriver",
                    "Tape rule",
                    "Handsaw"
                ],
                correct: 1
            },
            {
                question: "Marking tools are used to:",
                options: [
                    "Cut materials",
                    "Drill holes",
                    "Mark measurements",
                    "Drive nails"
                ],
                correct: 2
            },
            {
                question: "Which of the following is a power tool?",
                options: [
                    "Hammer",
                    "Chisel",
                    "Drill",
                    "Square"
                ],
                correct: 2
            },
            {
                question: "What portable power tool is used for straight cutting?",
                options: [
                    "Grinder",
                    "Drill",
                    "Circular saw",
                    "Screwdriver"
                ],
                correct: 2
            },
            {
                question: "Which power tool is used for grinding and polishing?",
                options: [
                    "Circular saw",
                    "Grinder",
                    "Drill",
                    "Hammer"
                ],
                correct: 1
            },
            {
                question: "Why are power tools more efficient than hand tools?",
                options: [
                    "They are lighter",
                    "They require more effort",
                    "They work faster",
                    "They are cheaper"
                ],
                correct: 2
            },
            {
                question: "What should be done before using power tools?",
                options: [
                    "Plug immediately",
                    "Inspect the tool",
                    "Remove safety guards",
                    "Ignore instructions"
                ],
                correct: 1
            },
            {
                question: "Which PPE is MOST important when using power tools?",
                options: [
                    "Slippers",
                    "Safety goggles",
                    "Jewelry",
                    "Loose clothing"
                ],
                correct: 1
            },
            {
                question: "Proper tool handling helps to:",
                options: [
                    "Increase accidents",
                    "Waste materials",
                    "Ensure safety",
                    "Damage tools"
                ],
                correct: 2
            },
            {
                question: "What should be done after using tools?",
                options: [
                    "Leave them anywhere",
                    "Clean and store them properly",
                    "Keep them dirty",
                    "Throw them away"
                ],
                correct: 1
            },
            {
                question: "Why is proper tool storage important?",
                options: [
                    "To save electricity",
                    "To avoid tool damage and accidents",
                    "To make tools heavier",
                    "To reduce usage"
                ],
                correct: 1
            },
            {
                question: "Power cords should be:",
                options: [
                    "Wet",
                    "Tangled",
                    "Properly coiled",
                    "Cut"
                ],
                correct: 2
            },
            {
                question: "Damaged tools should be:",
                options: [
                    "Continued to be used",
                    "Hidden",
                    "Repaired or reported",
                    "Ignored"
                ],
                correct: 2
            },
            {
                question: "Using the correct tool for the job results in:",
                options: [
                    "Poor work quality",
                    "Unsafe work",
                    "Efficient and accurate output",
                    "More mistakes"
                ],
                correct: 2
            }
        ];

        let studentName = "";
        let currentQuestion = 0;
        let score = 0;
        let answered = false;
        let timeRemaining = 300; // 5 minutes in seconds
        let timerInterval = null;
        let quizStartTime = null;

        // Motivational quotes
        const motivationalQuotes = [
            "Education is the most powerful weapon which you can use to change the world. - Nelson Mandela",
            "The beautiful thing about learning is that no one can take it away from you. - B.B. King",
            "An investment in knowledge pays the best interest. - Benjamin Franklin",
            "The expert in anything was once a beginner. - Helen Hayes",
            "Study hard, for the well is deep, and our brains are shallow. - Richard Baxter",
            "Learning is not attained by chance, it must be sought for with ardor. - Abigail Adams",
            "Success is no accident. It is hard work, perseverance, learning, studying. - Pele",
            "The capacity to learn is a gift; the ability to learn is a skill. - Brian Herbert",
            "Education is the passport to the future. - Malcolm X",
            "Live as if you were to die tomorrow. Learn as if you were to live forever. - Mahatma Gandhi"
        ];

        // Select random quote
        const randomQuote = motivationalQuotes[Math.floor(Math.random() * motivationalQuotes.length)];

        // Display the quote
        document.getElementById('motivational-quote').textContent = randomQuote;

        // Name input handling
        const nameInput = document.getElementById('student-name');
        const startBtn = document.getElementById('start-quiz-btn');

        nameInput.addEventListener('input', () => {
            startBtn.disabled = nameInput.value.trim().length === 0;
        });

        nameInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter' && nameInput.value.trim().length > 0) {
                startQuiz();
            }
        });

        startBtn.addEventListener('click', startQuiz);

        function startQuiz() {
            studentName = nameInput.value.trim();
            document.getElementById('welcome-dashboard').classList.add('hidden');
            document.getElementById('timer-bar').classList.remove('hidden');
            document.getElementById('progress-container').classList.remove('hidden');
            document.getElementById('quiz-container').classList.remove('hidden');
            
            quizStartTime = Date.now();
            startTimer();
            displayQuestion();
        }

        function startTimer() {
            updateTimerDisplay();
            timerInterval = setInterval(() => {
                timeRemaining--;
                updateTimerDisplay();
                
                if (timeRemaining <= 0) {
                    clearInterval(timerInterval);
                    timeUp();
                }
            }, 1000);
        }

        function updateTimerDisplay() {
            const minutes = Math.floor(timeRemaining / 60);
            const seconds = timeRemaining % 60;
            const display = `${minutes}:${seconds.toString().padStart(2, '0')}`;
            
            const timerDisplay = document.getElementById('timer-display');
            timerDisplay.textContent = display;
            
            const timerProgress = document.getElementById('timer-progress');
            const percentage = (timeRemaining / 300) * 100;
            timerProgress.style.width = percentage + '%';
            
            if (timeRemaining <= 30) {
                timerDisplay.classList.add('text-red-600', 'timer-warning');
                timerProgress.classList.remove('from-green-500', 'to-blue-500');
                timerProgress.classList.add('from-red-500', 'to-red-600');
            }
        }

        function addBonusTime() {
            timeRemaining += 60; // Add 1 minute
            const bonusNotif = document.getElementById('bonus-notification');
            bonusNotif.classList.remove('hidden');
            bonusNotif.classList.add('bonus-time');
            
            setTimeout(() => {
                bonusNotif.classList.add('hidden');
                bonusNotif.classList.remove('bonus-time');
            }, 2000);
        }

        function timeUp() {
            const container = document.getElementById('quiz-container');
            container.innerHTML = `
                <div class="text-center py-8">
                    <div class="text-6xl mb-4">⏰</div>
                    <h3 class="text-2xl font-bold text-red-600 mb-4">Time's Up!</h3>
                    <p class="text-lg text-gray-600 mb-6">The quiz has ended. Let's see your results!</p>
                    <button onclick="showResults()" class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-8 py-3 rounded-lg font-semibold text-lg hover:from-blue-700 hover:to-indigo-700 transition-all">
                        View Results
                    </button>
                </div>
            `;
        }

        function updateProgress() {
            const progress = ((currentQuestion) / quizData.length) * 100;
            document.getElementById('progress-bar').style.width = progress + '%';
            document.getElementById('progress-text').textContent = `Question ${currentQuestion + 1} of ${quizData.length}`;
        }

        function displayQuestion() {
            if (timeRemaining <= 0) return;
            
            answered = false;
            const container = document.getElementById('quiz-container');
            const data = quizData[currentQuestion];
            
            container.innerHTML = `
                <div class="mb-6">
                    <span class="inline-block bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-sm font-medium mb-4">
                        Question ${currentQuestion + 1}
                    </span>
                    <h3 class="text-2xl font-bold text-gray-800 mb-6">${data.question}</h3>
                </div>
                
                <div class="space-y-3">
                    ${data.options.map((option, index) => `
                        <button 
                            class="option-btn w-full text-left px-6 py-4 rounded-lg border-2 border-gray-200 hover:border-blue-400 hover:bg-blue-50 transition-all font-medium text-gray-700"
                            data-index="${index}"
                        >
                            <span class="inline-block w-8 h-8 rounded-full bg-gray-100 text-gray-600 text-center leading-8 mr-3 font-semibold">
                                ${String.fromCharCode(65 + index)}
                            </span>
                            ${option}
                        </button>
                    `).join('')}
                </div>
                
                <div id="feedback" class="mt-6 hidden">
                    <div class="p-4 rounded-lg">
                        <p class="font-semibold text-lg mb-2" id="feedback-text"></p>
                        <button id="next-btn" class="mt-4 bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-6 py-2 rounded-lg font-semibold hover:from-blue-700 hover:to-indigo-700 transition-all">
                            ${currentQuestion < quizData.length - 1 ? 'Next Question →' : 'View Results'}
                        </button>
                    </div>
                </div>
            `;

            const optionButtons = container.querySelectorAll('.option-btn');
            optionButtons.forEach(btn => {
                btn.addEventListener('click', () => selectAnswer(parseInt(btn.dataset.index)));
            });

            updateProgress();
        }

        function selectAnswer(selectedIndex) {
            if (answered || timeRemaining <= 0) return;
            answered = true;

            const data = quizData[currentQuestion];
            const isCorrect = selectedIndex === data.correct;
            
            if (isCorrect) {
                score++;
                addBonusTime();
            }

            const optionButtons = document.querySelectorAll('.option-btn');
            optionButtons.forEach((btn, index) => {
                btn.disabled = true;
                if (index === selectedIndex && !isCorrect) {
                    btn.classList.add('incorrect');
                    btn.classList.remove('border-gray-200', 'hover:border-blue-400', 'hover:bg-blue-50');
                    btn.classList.add('text-white', 'border-red-600');
                }
            });

            const feedback = document.getElementById('feedback');
            const feedbackText = document.getElementById('feedback-text');
            feedback.classList.remove('hidden');
            
            if (isCorrect) {
                feedback.classList.add('bg-green-50', 'border', 'border-green-200');
                feedbackText.textContent = '✓ Correct! Well done! (+1 minute bonus)';
                feedbackText.classList.add('text-green-700');
            } else {
                feedback.classList.add('bg-red-50', 'border', 'border-red-200');
                feedbackText.textContent = '✗ Incorrect. Try again next time!';
                feedbackText.classList.add('text-red-700');
            }

            const nextBtn = document.getElementById('next-btn');
            nextBtn.addEventListener('click', () => {
                currentQuestion++;
                if (currentQuestion < quizData.length) {
                    displayQuestion();
                } else {
                    showResults();
                }
            });
        }

        function showResults() {
            clearInterval(timerInterval);
            
            document.getElementById('quiz-container').classList.add('hidden');
            document.getElementById('timer-bar').classList.add('hidden');
            document.getElementById('progress-container').classList.add('hidden');
            document.getElementById('results-container').classList.remove('hidden');
            
            const percentage = (score / quizData.length) * 100;
            document.getElementById('score-display').textContent = `${score}/${quizData.length}`;
            document.getElementById('student-result-name').textContent = `Student: ${studentName}`;
            
            const timeTaken = Math.floor((Date.now() - quizStartTime) / 1000);
            const minutes = Math.floor(timeTaken / 60);
            const seconds = timeTaken % 60;
            const timeDisplay = `${minutes}:${seconds.toString().padStart(2, '0')}`;
            document.getElementById('time-taken').textContent = `Completed in ${timeDisplay}`;
            
            const scoreMessage = document.getElementById('score-message');
            if (percentage === 100) {
                scoreMessage.textContent = 'Perfect Score! Outstanding! 🌟';
            } else if (percentage >= 80) {
                scoreMessage.textContent = 'Excellent work! Keep it up! 👏';
            } else if (percentage >= 60) {
                scoreMessage.textContent = 'Good job! You\'re learning well! 👍';
            } else {
                scoreMessage.textContent = 'Keep practicing! You\'ll get better! 💪';
            }

            // Display score breakdown
            const breakdown = document.getElementById('score-breakdown');
            breakdown.innerHTML = `
                <div class="flex justify-between py-2 border-b border-gray-200">
                    <span class="font-medium text-gray-700">Student Name:</span>
                    <span class="text-gray-900">${studentName}</span>
                </div>
                <div class="flex justify-between py-2 border-b border-gray-200">
                    <span class="font-medium text-gray-700">Quiz:</span>
                    <span class="text-gray-900">Hand Tools and Power Tools</span>
                </div>
                <div class="flex justify-between py-2 border-b border-gray-200">
                    <span class="font-medium text-gray-700">Score:</span>
                    <span class="font-bold text-blue-600">${score}/${quizData.length}</span>
                </div>
                <div class="flex justify-between py-2 border-b border-gray-200">
                    <span class="font-medium text-gray-700">Percentage:</span>
                    <span class="font-bold text-blue-600">${percentage.toFixed(1)}%</span>
                </div>
                <div class="flex justify-between py-2 border-b border-gray-200">
                    <span class="font-medium text-gray-700">Time Taken:</span>
                    <span class="text-gray-900">${timeDisplay}</span>
                </div>
                <div class="flex justify-between py-2">
                    <span class="font-medium text-gray-700">Date:</span>
                    <span class="text-gray-900">${new Date().toLocaleDateString()}</span>
                </div>
            `;

            document.getElementById('progress-bar').style.width = '100%';
            document.getElementById('restart-btn').addEventListener('click', restartQuiz);
            document.getElementById('send-to-teacher-btn').addEventListener('click', sendToTeacher);
        }

        function sendToTeacher() {
            const timeTaken = Math.floor((Date.now() - quizStartTime) / 1000);
            const minutes = Math.floor(timeTaken / 60);
            const seconds = timeTaken % 60;
            const timeDisplay = `${minutes}:${seconds.toString().padStart(2, '0')}`;
            const percentage = ((score / quizData.length) * 100).toFixed(1);
            const date = new Date().toLocaleDateString();

            const subject = encodeURIComponent('ISTEPS Agrigarian Quiz Result - ' + studentName);
            const body = encodeURIComponent(
                `ISTEPS Agrigarian Self Tutoring - Quiz Results\n\n` +
                `Student Name: ${studentName}\n` +
                `Quiz: Module 1 - Residential Carpentry (Hand Tools and Power Tools)\n` +
                `Date: ${date}\n\n` +
                `=== SCORE SUMMARY ===\n` +
                `Score: ${score}/${quizData.length}\n` +
                `Percentage: ${percentage}%\n` +
                `Time Taken: ${timeDisplay}\n\n` +
                `This email was automatically generated from the ISTEPS quiz platform.`
            );

            const mailtoLink = `mailto:joel.rodriguez@deped.gov.ph?subject=${subject}&body=${body}`;
            window.open(mailtoLink, '_blank');

            // Show success message
            document.getElementById('email-success').classList.remove('hidden');
            setTimeout(() => {
                document.getElementById('email-success').classList.add('hidden');
            }, 5000);
        }

        function restartQuiz() {
            currentQuestion = 0;
            score = 0;
            answered = false;
            timeRemaining = 300;
            studentName = "";
            
            document.getElementById('results-container').classList.add('hidden');
            document.getElementById('welcome-dashboard').classList.remove('hidden');
            document.getElementById('student-name').value = '';
            document.getElementById('start-quiz-btn').disabled = true;
            document.getElementById('email-success').classList.add('hidden');
            
            const timerDisplay = document.getElementById('timer-display');
            timerDisplay.classList.remove('text-red-600', 'timer-warning');
            timerDisplay.classList.add('text-blue-600');
        }

        async function onConfigChange(config) {
            document.getElementById('quiz-title').textContent = config.quiz_title || defaultConfig.quiz_title;
            document.getElementById('subtitle').textContent = config.subtitle || defaultConfig.subtitle;
            document.getElementById('footer-text').textContent = config.footer_text || defaultConfig.footer_text;

            const backgroundColor = config.background_color || defaultConfig.background_color;
            const cardColor = config.card_color || defaultConfig.card_color;
            const primaryColor = config.primary_color || defaultConfig.primary_color;
            const textColor = config.text_color || defaultConfig.text_color;
            const accentColor = config.accent_color || defaultConfig.accent_color;

            document.body.style.background = `linear-gradient(135deg, ${backgroundColor} 0%, ${cardColor} 100%)`;
            
            const cards = document.querySelectorAll('#welcome-dashboard, #quiz-container, #results-container, #timer-bar, #progress-container');
            cards.forEach(card => {
                card.style.backgroundColor = cardColor;
            });

            const header = document.querySelector('header');
            header.style.background = `linear-gradient(135deg, ${primaryColor} 0%, ${accentColor} 100%)`;
        }

        if (window.elementSdk) {
            window.elementSdk.init({
                defaultConfig,
                onConfigChange,
                mapToCapabilities: (config) => ({
                    recolorables: [
                        {
                            get: () => config.background_color || defaultConfig.background_color,
                            set: (value) => {
                                config.background_color = value;
                                window.elementSdk.setConfig({ background_color: value });
                            }
                        },
                        {
                            get: () => config.card_color || defaultConfig.card_color,
                            set: (value) => {
                                config.card_color = value;
                                window.elementSdk.setConfig({ card_color: value });
                            }
                        },
                        {
                            get: () => config.primary_color || defaultConfig.primary_color,
                            set: (value) => {
                                config.primary_color = value;
                                window.elementSdk.setConfig({ primary_color: value });
                            }
                        },
                        {
                            get: () => config.text_color || defaultConfig.text_color,
                            set: (value) => {
                                config.text_color = value;
                                window.elementSdk.setConfig({ text_color: value });
                            }
                        },
                        {
                            get: () => config.accent_color || defaultConfig.accent_color,
                            set: (value) => {
                                config.accent_color = value;
                                window.elementSdk.setConfig({ accent_color: value });
                            }
                        }
                    ],
                    borderables: [],
                    fontEditable: undefined,
                    fontSizeable: undefined
                }),
                mapToEditPanelValues: (config) => new Map([
                    ["quiz_title", config.quiz_title || defaultConfig.quiz_title],
                    ["subtitle", config.subtitle || defaultConfig.subtitle],
                    ["footer_text", config.footer_text || defaultConfig.footer_text]
                ])
            });
        }
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9ba50ffc90f0403a',t:'MTc2NzgwNTc2Mi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
