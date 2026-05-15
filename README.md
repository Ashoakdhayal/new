<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>MCQ Quiz</title>

  <style>
    body{
      font-family: Arial, sans-serif;
      background:#f4f4f4;
      display:flex;
      justify-content:center;
      align-items:center;
      height:100vh;
    }

    .quiz-box{
      background:white;
      padding:25px;
      border-radius:10px;
      width:350px;
      box-shadow:0 0 10px rgba(0,0,0,0.2);
    }

    h2{
      margin-bottom:20px;
    }

    .option{
      display:block;
      margin:10px 0;
      padding:10px;
      background:#eee;
      border-radius:5px;
      cursor:pointer;
    }

    .option:hover{
      background:#ddd;
    }

    button{
      margin-top:15px;
      padding:10px 15px;
      border:none;
      background:#007bff;
      color:white;
      border-radius:5px;
      cursor:pointer;
    }

    #result{
      margin-top:15px;
      font-weight:bold;
    }
  </style>
</head>

<body>

<div class="quiz-box">
  <h2>MCQ Question</h2>

  <p>GitHub kis kaam ke liye use hota hai?</p>

  <label class="option">
    <input type="radio" name="q1" value="A"> Video Editing
  </label>

  <label class="option">
    <input type="radio" name="q1" value="B"> Code Hosting
  </label>

  <label class="option">
    <input type="radio" name="q1" value="C"> Photo Designing
  </label>

  <label class="option">
    <input type="radio" name="q1" value="D"> Music Playing
  </label>

  <button onclick="checkAnswer()">Submit</button>

  <div id="result"></div>
</div>

<script>
  function checkAnswer() {
    let answer = document.querySelector('input[name="q1"]:checked');

    if(!answer){
      document.getElementById("result").innerHTML = "Please select an answer.";
      return;
    }

    if(answer.value === "B"){
      document.getElementById("result").innerHTML = "✅ Correct Answer!";
    } else {
      document.getElementById("result").innerHTML = "❌ Wrong Answer!";
    }
  }
</script>

</body>
</html>
