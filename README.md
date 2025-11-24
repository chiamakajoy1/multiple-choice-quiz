This is a simple, interactive, multiple-choice quiz application built entirely with Vanilla JavaScript, HTML, and CSS (for styling). 
The project's main goal is to demonstrate fundamental front-end logic skills, including DOM manipulation, application state management, and user input processing without relying on external libraries or server-side code
Technologies Used
HTML5: Structure of the quiz container, questions, options, and results.

Vanilla JavaScript: The core logic engine (data array, state variables, functions for rendering and scoring).

CSS: (Not shown in code snippet, but necessary for presentation).
The JavaScript logic effectively manages the quiz state and interaction flow.

1. Data Structure
The core content is stored in a clean, easily extensible array:

JavaScript

const changeQuestion = [
    {
        quiz: "1.) what is the squareroot of 36?",
        option: ["9", "8", "6", "3"],
        answer: "6"
    },
    // ... all other questions
]
2. Dynamic Rendering (DOM Manipulation)
The changequiz() function iterates through the options and uses document.createElement to generate radio button inputs for each question, demonstrating control over the user interface:

JavaScript

// ... inside changequiz() function
for (let op = 0; op < qz.option.length; op++) {
    let listOption = document.createElement("li")
    listOption.innerHTML = '<input type="radio" name="option" value="' + qz.option[op] + '">' + qz.option[op]
    noption.appendChild(listOption)
}
3. Flow Control and Scoring
The gonext() function is the application's controller, handling selection validation, scoring, and moving to the next state:

JavaScript

function gonext() {
    let answer = correctanswer();
    if (!answer) {
        alert("pick an answer");
        return;
    } 

    if (answer === changeQuestion[crquestion].answer) {
        score = score + 1; // Increment score for correct answer
    }

    crquestion = crquestion + 1; // Move to the next question index
    
    // ... either call changequiz() or finalResult()
}

Author
Chiamaka Ikebude - https://www.linkedin.com/in/chiamaka-ikebude-0a0b6260
