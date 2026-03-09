# quiz-page
#This project is a simple quiz application built using HTML, CSS, and JavaScript. It presents multiple-choice questions to the user, allows them to select answers by clicking buttons, and automatically moves to the next question. At the end of the quiz, the total score is displayed. The project demonstrates basic JavaScript concepts such as arrays, functions, DOM manipulation, and event handling.
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Quiz</title>
<style>
body {
font-family: Arial, sans-serif;
background-color: #eef2f3;
text-align: center;
}

.quiz-container {
background: white;
width: 350px;
margin: 100px auto;
padding: 20px;
border-radius: 10px;
}

button {
width: 100%;
padding: 10px;
margin: 6px 0;
font-size: 16px;
cursor: pointer;
}
</style>
</head>

<body>

<div class="quiz-container">
<h2 id="q">Question</h2>

<button onclick="check(0)" id="o1"></button>
<button onclick="check(1)" id="o2"></button>
<button onclick="check(2)" id="o3"></button>
<button onclick="check(3)" id="o4"></button>

<p id="info"></p>
</div>

<script>
var i = 0;
var score = 0;

var quiz = [
["Which keyword is used to declare variable?", "var", "int", "float", "char", 0],
["Symbol for single-line comment?", "//", "#", "<!--", "**", 0],
["JavaScript file extension?", ".html", ".css", ".js", ".java", 2],
["Function to show message box?", "msg()", "alert()", "show()", "box()", 1],
["JavaScript is a ___ language", "Markup", "Programming", "Database", "Styling", 1]
];

function load() {
document.getElementById("q").innerHTML = quiz[i][0];
document.getElementById("o1").innerHTML = quiz[i][1];

document.getElementById("o2").innerHTML = quiz[i][2];
document.getElementById("o3").innerHTML = quiz[i][3];
document.getElementById("o4").innerHTML = quiz[i][4];

document.getElementById("info").innerHTML =
"Question " + (i + 1) + " of 5";
}

function check(ans) {
if (ans == quiz[i][5]) {
score++;
}

i++;

if (i < quiz.length) {
load();
} else {
document.querySelector(".quiz-container").innerHTML =
"<h2>Quiz Finished</h2>" +
"<p>Your Score: " + score + " / 5</p>";
}
}

load();
</script>

</body>

</html>
