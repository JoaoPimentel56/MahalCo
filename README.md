<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mahal Co Good Girl Task</title>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=MedievalSharp&family=Poppins:wght@300;400&display=swap" rel="stylesheet">

<style>
body {
    font-family: 'Poppins', sans-serif;
    text-align: center;
    padding: 40px;
    min-height: 100vh;
    margin: 0;

    background-image: url("https://i.imgur.com/YePSO99.jpeg");
    background-size: cover;          
    background-position: center;     
    background-repeat: no-repeat;    

    color: #fff;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    z-index: -1;
}

h1 {
    font-family: 'MedievalSharp', cursive;
    color: #ff3366;
    font-size: 3em;
    margin-bottom: 20px;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}

#prompt-box {
    background: rgba(255, 255, 255, 0.15);
    padding: 20px;
    border-radius: 12px;
    backdrop-filter: blur(8px);
    font-size: 20px;
    max-width: 700px;
    margin: 20px auto;
    color: #fff;
}

textarea {
    width: 60%;
    padding: 12px;
    font-size: 16px;
    border-radius: 10px;
    border: none;
    outline: none;
    background: rgba(255, 255, 255, 0.85);
    color: #000;
    resize: vertical;
}

button {
    padding: 12px 30px;
    margin-top: 20px;
    font-size: 16px;
    cursor: pointer;
    border: none;
    border-radius: 30px;
    background: #ff3366;
    color: white;
    transition: transform 0.2s, opacity 0.2s;
}

button:hover {
    transform: scale(1.05);
    opacity: 0.9;
}

#answers {
    margin-top: 30px;
    text-align: left;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
    background: rgba(255, 255, 255, 0.15);
    backdrop-filter: blur(8px);
    padding: 20px;
    border-radius: 12px;
    color: #fff;
    box-shadow: 0 0 20px rgba(0,0,0,0.2);
}

.answer-entry {
    margin-bottom: 12px;
    font-size: 14px;
}

@media (max-width: 768px) {
    textarea, #prompt-box, #answers {
        width: 90%;
    }
}
</style>
</head>

<body>

<h1>Mahal Co Good Girl Task</h1>

<p id="prompt-box">Loading first prompt...</p>

<textarea id="answer-input" rows="4" placeholder="Type here..."></textarea>
<br>

<button id="submit-btn">Submit Answer</button>

<div id="answers">
    <h3>Recorded Answers:</h3>
    <div id="answers-list"></div>
</div>

<script>
document.addEventListener("DOMContentLoaded", function(){

    const FORM_ENDPOINT = "https://formspree.io/f/mojvdjna";

    const prompts = [
        "In order to deserve your reward follow my instructions, are you ready?",
        "The more you please me the more you will be rewarded. Set the mood in your living room. Get naked. You are going to need your phone to keep contact with me, so open your laptop, seat on the couch, type me back when you are ready.",
        "Browse an adult video website and, using only the thumbnails and titles, select one video that you find appealing. Do not watch the video. Choose something with a runtime of 30 minutes, let me know when you find it so I can tell you what to do next.",
        "You can’t use your toy yet. Press play on the video. You’re allowed to touch yourself just enough to stay aroused and wet, but not to climax. Pause the video halfway through and tell me how horny you are.",
        "Now that you’re nice and wet, I want you to describe what you saw and what made you so excited. I’ll read your description, and the more detailed and enthusiastic it is, the more extra minutes I’ll reward you with before you finally get to try your new good girl gift.",
        "That was good for a first time. You were a good girl, you made me happy. Now open the timer on your phone. You have 3 minutes to figure out how your new toy works. When the timer ends, press play. From that moment, you have 7 minutes to climax. Not a second more.",
        "Come back to me when you finish and tell me how you felt with your new friend. Paste here the link of the video for me.",
        "Good girl, I am proud of you, you completed all your tasks. I will call you soon."
    ];

    let currentPromptIndex = 0;
    const answers = [];

    function showPrompt(){
        if(currentPromptIndex < prompts.length){
            document.getElementById("prompt-box").textContent = prompts[currentPromptIndex];
            document.getElementById("answer-input").value = "";
            document.getElementById("answer-input").focus();
        } else {
            document.getElementById("prompt-box").textContent = "All prompts answered. Thank you.";
            document.getElementById("answer-input").style.display = "none";
            document.getElementById("submit-btn").style.display = "none";
        }
    }

    function submitAnswer(){
        const input = document.getElementById("answer-input").value.trim();
        if(!input){
            alert("Please type an answer before submitting.");
            return;
        }

        const data = {
            prompt: prompts[currentPromptIndex],
            answer: input,
            step: currentPromptIndex + 1
        };

        currentPromptIndex++;
        showPrompt();

        fetch(FORM_ENDPOINT, {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify(data)
        }).catch(err => console.error("Formspree error:", err));

        const div = document.createElement("div");
        div.className = "answer-entry";
        div.textContent = "Prompt: " + data.prompt + " | Answer: " + data.answer;
        document.getElementById("answers-list").appendChild(div);
    }

    document.getElementById("submit-btn").addEventListener("click", submitAnswer);

    showPrompt();
});
</script>

</body>
</html>
