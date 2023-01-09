# Javascript Documentation

**This documentation is intended to break down every single line of code to make it simple to explain.**

## Initializing Variables

`const body = document.getElementById("mainBody")
const mainTitle = document.getElementById("mainTitle")
const answerButton = document.getElementById("answers");
const startBtn = document.getElementById("startButton");
const questions = document.getElementById("question");
const answerOne = document.getElementById("ans-1");
const answerTwo = document.getElementById("ans-2");
const answerThree = document.getElementById("ans-3");
const answerFour = document.getElementById("ans-4");
var currentQuestion = 0;
var maxQuestion = 5;
var marks = 0;

const questionsList = [
    ["1. What does HTML stand for?", "Hypertext Preprocessor", "Hypertext Markup Link", "Hypertext Markup Language", "Hypertext Webmaker"],
    ["2. Who invented the C language?", "Dennis Ritchie", "Alan Turing", "Ken Thompson", "Terry Davis"],
    ["3. Which of the following is NOT a programming language?", "Elixir", "HTML", "Holy C", "Rust"],
    ["4. What is a prime example of an OOP language?", "Python", "C", "Javascript", "C++"],
    ["5. >++++[<+++++++>-]<+.", "Rust", "Cheese", "Brainf***", "Symbol Language"]
];
const answer = ["ans-3", "ans-1", "ans-2", "ans-4", "ans-3"];
`
