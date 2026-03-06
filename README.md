# Competitive-quiz
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>Competitive MCQ Quiz Portal</title> 
    <style> 
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; } 
        .container { max-width: 900px; margin: 20px auto; background: white; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); overflow: hidden; } 
        header { background-color: #007bff; color: white; padding: 15px; text-align: center; } 
        .instructions { background-color: #e9ecef; padding: 15px; border-bottom: 1px solid #dee2e6; } 
        .timer { float: right; font-size: 1.2em; color: #dc3545; } 
        .section-title { background-color: #28a745; color: white; padding: 10px; margin: 0; } 
        .question-container { padding: 15px; border-bottom: 1px solid #eee; } 
        .options { display: flex; flex-direction: column; gap: 5px; margin-top: 10px; } 
        .option { cursor: pointer; padding: 8px 12px; border: 1px solid #ccc; background: #fff; border-radius: 4px; transition: background 0.3s ease; } 
        .option:hover { background: #f0f0f0; } 
        .feedback { margin-top: 10px; font-weight: bold; color: green; min-height: 20px; } 
        .submit-btn { background-color: #28a745; color: white; padding: 10px 20px; border: none; cursor: pointer; font-size: 1.1em; margin: 10px 0; } 
        .results { background-color: #f8f9fa; padding: 20px; text-align: center; display: none; } 
        @media (max-width: 600px) { .options { flex-direction: column; } } 
    </style> 
</head> 
<body> 
    <div class="container"> 
        <header><h1>Competitive MCQ Quiz Portal</h1></header> 
         
        <!-- Instructions --> 
        <div class="instructions"> 
            <h2>Instructions</h2> 
            <ul> 
                <li>Total Questions: 75 (Part 1: 10 IQ ; Part 2: 15 Physics, 15 Chem, 15 Bio, 20 Math )</li> 
                <li>Duration: 60 minutes (auto-timer starts now)</li> 
                <li>Select radio buttons for answers; feedback appears instantly.</li> 
                <li>No negatives for IQ; calculate final score manually if needed.</li> 
            </ul> 
            <div class="timer">Time Remaining: <span id="time">60:00</span></div> 
        </div> 
 
        <!-- Quiz Sections --> 
        <form id="quizForm"> 
            <!-- Part 1: IQ --> 
            <div class="section-title">Part 1: IQ (Questions 1-10) - No Negative Marking</div> 
            <div class="question-container"> 
                <label>1. Identify the odd one out in the series: 1, 4, 9, 16, 25, 36, 49, 64, 81, 100.</label> 
                <div class="options"> 
                    <input type="radio" name="q1" value="A"><label>A) 1</label><br> 
                    <input type="radio" name="q1" value="B"><label>B) 4</label><br> 
                    <input type="radio" name="q1" value="C"><label>C) 9</label><br> 
                    <input type="radio" name="q1" value="D"><label>D) None (all perfect squares)</label> 
                </div> 
                <div class="feedback"></div> 
            </div> 
            <!-- ... Repeat for all 75 questions (abbreviated for brevity; full version below) ... --> 
 
            <!-- Submit Button --> 
            <button type="button" onclick="calculateScore()" class="submit-btn">Submit Quiz</button> 
        </form> 
 
        <!-- Results Section --> 
        <div id="results" class="results"> 
            <h2>Your Results</h2> 
            <p>Total Correct: <span id="correctCount">0</span>/75</p> 
            <p>Percentage: <span id="percentage">0%</span></p> 
            <p>Raw Score: <span id="rawScore">0</span>/300</p> 
            <div id="breakdown"></div> 
        </div> 
    </div> 
 
    <script> 
        // Timer Functionality 
        const startTime = Date.now(); 
        const totalTimeMs = 60 * 60 * 1000; // 60 minutes 
        setInterval(() => { 
            const elapsed = Date.now() - startTime; 
            const remaining = totalTimeMs - elapsed; 
            if (remaining <= 0) { 
                document.getElementById('time').textContent = "Expired!"; 
                alert("Quiz time expired!"); 
                return; 
            } 
            const mins = Math.floor((remaining / 1000 / 60)); 
            const secs = Math.floor((remaining / 1000) % 60); 
            document.getElementById('time').textContent = `${mins.toString().padStart(2,'0')}:${secs.toString().padStart(2,'0')}`; 
        }, 1000); 
 
        // Auto-Correction for Options 
        document.querySelectorAll('.options input').forEach(radio => { 
            radio.addEventListener('change', function(e) { 
                const questionId = e.target.name; 
                const selectedValue = e.target.value; 
                const feedbackDiv = e.target.closest('.question-container').querySelector('.feedback'); 
                 
                // Simple Answer Key Matching (Full key below) 
                const correctAnswers = { 
                    'q1': 'D', 
                    'q2': 'A', 'q3': 'A', 'q4': 'C', 'q5': 'B', 'q6': 'A', 'q7': 'B', 'q8': 'A', 'q9': 'A', 'q10': 'A', 
                    // Physics: 11-25 
                    'q11': 'C', 'q12': 'B', 'q13': 'C', 'q14': 'B', 'q15': 'A', 'q16': 'B', 'q17': 'A', 'q18': 'B', 'q19': 'A', 'q20': 'C', 
                    'q21': 'A', 'q22': 'A', 'q23': 'A', 'q24': 'A', 'q25': 'A', 
                    // Chemistry: 26-40 
                    'q26': 'B', 'q27': 'A', 'q28': 'B', 'q29': 'A', 'q30': 'A', 'q31': 'B', 'q32': 'B', 'q33': 'B', 'q34': 'B', 'q35': 'C', 
                    'q36': 'B', 'q37': 'A', 'q38': 'A', 'q39': 'A', 'q40': 'B', 
                    // Biology: 41-55 
                    'q41': 'B', 'q42': 'A', 'q43': 'A', 'q44': 'A', 'q45': 'A', 'q46': 'B', 'q47': 'A', 'q48': 'A', 'q49': 'B', 'q50': 'C', 
                    'q51': 'A', 'q52': 'A', 'q53': 'A', 'q54': 'A', 'q55': 'A', 
                    // Maths: 56-75 
                    'q56': 'A', 'q57': 'B', 'q58': 'A', 'q59': 'A', 'q60': 'A', 'q61': 'A', 'q62': 'A', 'q63': 'C', 'q64': 'A', 'q65': 'A', 
                    'q66': 'A', 'q67': 'A', 'q68': 'A', 'q69': 'A', 'q70': 'A', 'q71': 'A', 'q72': 'A', 'q73': 'A', 'q74': 'A', 'q75': 'A' 
                }; 
                 
                if (selectedValue === correctAnswers) { 
                    feedbackDiv.textContent = "✅ Correct! Explanation: "; 
                } else { 
                    feedbackDiv.textContent = "❌ Wrong. Correct answer: " + correctAnswers; 
                } 
            }); 
        }); 
 
        // Full Quiz Questions (Add to HTML for completeness) 
        const questionsData = [ 
            { section: "IQ", num: 1, text: "Identify the odd one out...", options:  }, 
            { section: "IQ", num: 2, text: "If A=1, B=2,..., what is 20-8-5?", options:  }, 
            // ... Add all 75 entries similarly ... 
            { section: "Maths", num: 75, text: "Stochastic process Markov chain...", options:  } 
        ]; 
 
        // Generate Dynamic Questions (Optional Enhancement) 
        // Uncomment below to auto-generate from questionsData array 
        /* 
        const container = document.querySelector('#quizForm'); 
        questionsData.forEach(q => { 
            const div = document.createElement('div'); 
            div.classList.add('question-container'); 
            div.innerHTML = ` 
                <label>${q.section}: ${q.num}. ${q.text}</label> 
                <div class="options">${q.options.map(opt => `<input type="radio" name="q${q.num}" value="${opt.charAt(0)}"><label>${opt}</label><br>`).join('')}</div> 
                <div class="feedback"></div> 
            `; 
            container.appendChild(div); 
        }); 
        */ 
 
        // Scoring Logic 
        function calculateScore() { 
            const formData = new FormData(document.getElementById('quizForm')); 
            let correctCount = 0; 
            let rawScore = 0; 
 
            for (let entry of formData.entries()) { 
                const questionName = entry; 
                const selectedOption = entry; 
                const correctKey = { 
                    'q1': 'D', 'q2': 'A', 'q3': 'A', 'q4': 'C', 'q5': 'B', 'q6': 'A', 'q7': 'B', 'q8': 'A', 'q9': 'A', 'q10': 'A', 
                    'q11': 'C', 'q12': 'B', 'q13': 'C', 'q14': 'B', 'q15': 'A', 'q16': 'B', 'q17': 'A', 'q18': 'B', 'q19': 'A', 'q20': 'C', 
                    'q21': 'A', 'q22': 'A', 'q23': 'A', 'q24': 'A', 'q25': 'A', 
                    'q26': 'B', 'q27': 'A', 'q28': 'B', 'q29': 'A', 'q30': 'A', 'q31': 'B', 'q32': 'B', 'q33': 'B', 'q34': 'B', 'q35': 'C', 
                    'q36': 'B', 'q37': 'A', 'q38': 'A', 'q39': 'A', 'q40': 'B', 
                    'q41': 'B', 'q42': 'A', 'q43': 'A', 'q44': 'A', 'q45': 'A', 'q46': 'B', 'q47': 'A', 'q48': 'A', 'q49': 'B', 'q50': 'C', 
                    'q51': 'A', 'q52': 'A', 'q53': 'A', 'q54': 'A', 'q55': 'A', 
                    'q56': 'A', 'q57': 'B', 'q58': 'A', 'q59': 'A', 'q60': 'A', 'q61': 'A', 'q62': 'A', 'q63': 'C', 'q64': 'A', 'q65': 'A', 
                    'q66': 'A', 'q67': 'A', 'q68': 'A', 'q69': 'A', 'q70': 'A', 'q71': 'A', 'q72': 'A', 'q73': 'A', 'q74': 'A', 'q75': 'A' 
                }; 
                if (selectedOption === correctKey) { 
                    correctCount++; 
                    if (.includes(questionName)) { 
                        rawScore += 4; // IQ 
                    } else { 
                        rawScore += 4; // Science/Maths 
                    } 
                } else { 
                    if (!['q1','q2','q3','q4','q5','q6','q7','q8','q9','q10'].includes(questionName)) { 
                        rawScore -= 1; // Penalty for wrong science/math 
                    } 
                } 
            } 
 
            document.getElementById('correctCount').textContent = correctCount; 
            document.getElementById('percentage').textContent = ((correctCount / 75) * 100).toFixed(1) + '%'; 
            document.getElementById('rawScore').textContent = rawScore; 
             
            // Breakdown 
            const breakdown = document.getElementById('breakdown'); 
            breakdown.innerHTML = '<p>IQ: ' + (.filter(q => formData.get(q)).length) + '/10 correct</p>' + 
                                '<p>Physics: ' + (.filter(q => formData.get(q)).length) + '/15 correct</p>' + 
                                '<p>Chemistry: ' + (.filter(q => formData.get(q)).length) + '/15 correct</p>' + 
                                '<p>Biology: ' + (.filter(q => formData.get(q)).length) + '/15 correct</p>' + 
                                '<p>Maths: ' + (.filter(q => formData.get(q)).length) + '/20 correct</p>'; 
             
            document.getElementById('results').style.display = 'block'; 
            document.getElementById('quizForm').style.display = 'none'; 
        } 
    </script> 
</body> 
</html> 


