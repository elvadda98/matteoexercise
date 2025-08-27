<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Multiple Choice Quiz</title>
  <style>
    body { font-family: Arial; text-align: center; padding: 20px; }
    .question { font-size: 20px; margin: 20px; }
    .option { display: block; margin: 10px; padding: 10px; border: 1px solid #444; cursor: pointer; }
    .correct { background: #c8e6c9; }
    .wrong { background: #ffcdd2; }
  </style>
</head>
<body>
  <h1>Multiple Choice Quiz</h1>
  <div id="question" class="question"></div>
  <div id="options"></div>

  <script>
    const words = ["sunrise","rent","expensive","savory","buy","foreign","well","mistake","sunset",
    "behave","came to mind","came up","moan","hard","roommate","rooted","beginning","same","main",
    "train","amount","hold back","quick","screen","middle","replacement","improvement","busy","keep",
    "usual","staff","find","basically","brake up"];

    function randomWord() { return words[Math.floor(Math.random()*words.length)]; }

    function newQuestion() {
      const answer = randomWord();
      document.getElementById("question").innerText = "Which word fits here? → I need to " + (answer === "buy" ? "____ some food." : "____");
      const options = [answer, randomWord(), randomWord(), randomWord()];
      shuffle(options);
      const optDiv = document.getElementById("options");
      optDiv.innerHTML = "";
      options.forEach(opt => {
        const div = document.createElement("div");
        div.className = "option";
        div.innerText = opt;
        div.onclick = () => {
          if(opt === answer) div.classList.add("correct"); else div.classList.add("wrong");
          setTimeout(newQuestion, 1000);
        }
        optDiv.appendChild(div);
      });
    }
    function shuffle(a){ for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];} }
    newQuestion();
  </script>
</body>
</html>
