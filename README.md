# Javascript
Prompt Quizzer – A Simple Browser Console Quiz Game
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
This project is a lightweight JavaScript quiz game that runs directly in the browser using prompt(), alert(), and confirm() dialogs.
Open the webpage, check your browser console, and start playing!
.
├── lab4.html        # Main HTML file that loads the game
└── quiz.js          # Quiz logic and game loop

🚀 How to Run the Quiz

Open lab4.html in any browser.

The game automatically starts as soon as the page loads.

You will see prompts asking quiz questions one by one.

Type your answer in the prompt dialog.

After finishing, you’ll get your final score.

The game asks whether you want to play again.

💡 The quiz runs entirely through prompt() dialogs — nothing appears on the webpage itself.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🧠 How It Works
1. Questions Array

All questions are stored in an array in quiz.js:
const quizQuestions = [
    { question: "What is 12 * 4?", answer: "48" }
];

You can add more questions by expanding this array.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2. Core Quiz Function

The runQuiz() function:

Loops through every question

Prompts the user for an answer

Compares it with the correct answer

Increases score if correct

Shows feedback using alerts
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
3. Game Loop

The startGame() function:

Runs the quiz

Asks if the player wants to play again using confirm()

Stops when the user chooses "Cancel"

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
