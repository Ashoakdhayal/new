
<style>
  .mcq-wrap { max-width: 680px; margin: 0 auto; padding: 1.5rem 0; font-family: var(--font-sans); }
  .mcq-card { background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 1.5rem; }
  .mcq-badge { display: inline-block; font-size: 11px; font-weight: 500; background: var(--color-background-info); color: var(--color-text-info); padding: 3px 10px; border-radius: var(--border-radius-md); margin-bottom: 12px; }
  .mcq-question { font-size: 16px; font-weight: 500; color: var(--color-text-primary); line-height: 1.6; margin-bottom: 1.25rem; }
  .opt-btn { display: flex; align-items: center; gap: 12px; width: 100%; background: var(--color-background-secondary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-md); padding: 12px 14px; margin-bottom: 10px; cursor: pointer; text-align: left; font-size: 14px; color: var(--color-text-primary); transition: border-color 0.15s; }
  .opt-btn:hover:not(:disabled) { border-color: var(--color-border-primary); }
  .opt-btn.correct { background: var(--color-background-success); border-color: var(--color-border-success); color: var(--color-text-success); }
  .opt-btn.wrong { background: var(--color-background-danger); border-color: var(--color-border-danger); color: var(--color-text-danger); }
  .opt-btn.reveal { background: var(--color-background-success); border-color: var(--color-border-success); color: var(--color-text-success); }
  .opt-label { width: 26px; height: 26px; border-radius: 50%; border: 0.5px solid var(--color-border-secondary); display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 500; flex-shrink: 0; }
  .feedback { margin-top: 1rem; padding: 12px 14px; border-radius: var(--border-radius-md); font-size: 14px; line-height: 1.6; }
  .feedback.correct { background: var(--color-background-success); color: var(--color-text-success); border: 0.5px solid var(--color-border-success); }
  .feedback.wrong { background: var(--color-background-danger); color: var(--color-text-danger); border: 0.5px solid var(--color-border-danger); }
  .reset-btn { margin-top: 1rem; background: transparent; border: 0.5px solid var(--color-border-secondary); border-radius: var(--border-radius-md); padding: 8px 16px; font-size: 13px; color: var(--color-text-secondary); cursor: pointer; }
  .reset-btn:hover { background: var(--color-background-secondary); }
</style>

<div class="mcq-wrap">
  <h2 class="sr-only" style="position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0,0,0,0)">Single MCQ practice question</h2>
  <div class="mcq-card">
    <span class="mcq-badge">सामान्य विज्ञान</span>
    <p class="mcq-question" id="qText">पृथ्वी अपनी धुरी पर एक पूरा चक्कर कितने समय में लगाती है?</p>
    <div id="options"></div>
    <div id="feedback" style="display:none"></div>
    <button class="reset-btn" id="resetBtn" style="display:none" onclick="resetQ()"><i class="ti ti-refresh" aria-hidden="true"></i> फिर से प्रयास करें</button>
  </div>
</div>

<script>
const question = {
  text: "पृथ्वी अपनी धुरी पर एक पूरा चक्कर कितने समय में लगाती है?",
  options: [
    "12 घंटे",
    "24 घंटे",
    "365 दिन",
    "30 दिन"
  ],
  correct: 1,
  explanation: "पृथ्वी अपनी धुरी (Axis) पर 24 घंटे में एक पूरा चक्कर लगाती है, जिससे दिन और रात बनते हैं। 365 दिन पृथ्वी का सूर्य के चारों ओर चक्कर लगाने का समय है।"
};

const labels = ["A", "B", "C", "D"];
let answered = false;

function render() {
  const cont = document.getElementById("options");
  cont.innerHTML = "";
  question.options.forEach((opt, i) => {
    const btn = document.createElement("button");
    btn.className = "opt-btn";
    btn.id = "opt_" + i;
    btn.onclick = () => selectAnswer(i);
    btn.innerHTML = `<span class="opt-label">${labels[i]}</span><span>${opt}</span>`;
    cont.appendChild(btn);
  });
}

function selectAnswer(i) {
  if (answered) return;
  answered = true;
  const isCorrect = i === question.correct;
  document.querySelectorAll(".opt-btn").forEach((btn, idx) => {
    btn.disabled = true;
    if (idx === i && isCorrect) btn.classList.add("correct");
    else if (idx === i) btn.classList.add("wrong");
    else if (idx === question.correct) btn.classList.add("reveal");
  });
  const fb = document.getElementById("feedback");
  fb.style.display = "block";
  fb.className = "feedback " + (isCorrect ? "correct" : "wrong");
  fb.innerHTML = (isCorrect
    ? `<strong><i class="ti ti-check" aria-hidden="true"></i> सही जवाब!</strong><br>`
    : `<strong><i class="ti ti-x" aria-hidden="true"></i> गलत जवाब।</strong><br>`) 
    + question.explanation;
  document.getElementById("resetBtn").style.display = "inline-block";
}

function resetQ() {
  answered = false;
  document.getElementById("feedback").style.display = "none";
  document.getElementById("resetBtn").style.display = "none";
  render();
}

render();
</script>
