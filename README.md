# QUESTIONARIO-PR2-GINECO-
Vem revisar para a pr2 de saúde da mulher - feito pela monitora Mariana Araújo!🩷
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Questionário: Saúde da Mulher</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background-color: #f4f7f9;
            color: #333;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .quiz-container {
            background-color: #ffffff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            width: 100%;
            max-width: 800px;
        }

        h1 {
            color: #d81b60;
            text-align: center;
            border-bottom: 2px solid #ffc1e3;
            padding-bottom: 10px;
            margin-bottom: 30px;
        }

        .question {
            margin-bottom: 25px;
            padding: 15px;
            border: 1px solid #ffc1e3;
            border-radius: 8px;
            background-color: #fff9fc;
        }

        .question-title {
            font-size: 1.1em;
            font-weight: bold;
            margin-bottom: 15px;
            line-height: 1.5;
            color: #4a4a4a;
        }

        .option-label {
            display: block;
            margin-bottom: 10px;
            padding: 12px;
            border-radius: 6px;
            cursor: pointer;
            transition: background-color 0.3s, border-color 0.3s;
            border: 1px solid #ddd;
        }

        .option-label:hover {
            background-color: #fce4ec;
            border-color: #d81b60;
        }

        input[type="radio"] {
            margin-right: 10px;
            accent-color: #d81b60;
        }

        .submit-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background-color: #d81b60;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1.2em;
            cursor: pointer;
            transition: background-color 0.3s;
            margin-top: 30px;
        }

        .submit-btn:hover {
            background-color: #b71550;
        }

        .result-container {
            margin-top: 30px;
            padding: 20px;
            border-radius: 8px;
            background-color: #e8f5e9;
            border: 2px solid #4caf50;
            text-align: center;
        }

        .result-container h2 {
            color: #2e7d32;
            margin-bottom: 15px;
        }

        .result-container p {
            font-size: 1.1em;
        }

        .feedback.correct {
            background-color: #e8f5e9; /* Green tint */
            border-color: #4caf50;
            font-weight: bold;
            color: #2e7d32;
        }

        .feedback.incorrect {
            background-color: #ffebee; /* Red tint */
            border-color: #d32f2f;
            color: #d32f2f;
        }

        .feedback.explanation {
            margin-top: 5px;
            font-style: italic;
            font-size: 0.9em;
            padding: 5px 10px;
            border-left: 3px solid #6c757d;
            background-color: #f8f9fa;
        }

        .hide {
            display: none;
        }

        /* Styling for the list of questions to review */
        .review-list {
            list-style: none;
            padding: 0;
            text-align: left;
        }

        .review-list li {
            margin-bottom: 8px;
            font-weight: bold;
        }

        .review-list a {
            color: #d81b60;
            text-decoration: none;
        }

        .review-list a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

    <div class="quiz-container">
        <h1>Questionário: Saúde da Mulher (50 Questões Objetivas)</h1>
        
        <form id="quizForm">
            </form>

        <button class="submit-btn" onclick="submitQuiz()">Finalizar Questionário e Ver Resultados</button>

        <div id="results" class="result-container hide">
            <h2>Resultados</h2>
            <p id="scoreText"></p>
        </div>

    </div>

    <script>
        // Data for the 50 questions (simplified for brevity, including the first 10 questions)
        // **NOTE**: For the actual 50-question quiz, you must paste the full JSON object data here.
        const quizData = {
          "questions": [
            {
              "questionNumber": 1,
              "question": "De acordo com a Sociedade Internacional de Continência (SIC), qual é a definição de Incontinência Urinária de Esforço (IUE)?",
              "answerOptions": [
                {"text": "Perda involuntária de urina, decorrente de aumento súbito da pressão vesical, sem relação com esforço.", "isCorrect": false},
                {"text": "Toda perda urinária involuntária, decorrente de algum esforço, como pular, correr ou tossir, em ausência de hiperatividade do detrusor.", "isCorrect": true},
                {"text": "Perda involuntária de urina noturna, não relacionada a traumas ou doenças neurológicas.", "isCorrect": false},
                {"text": "Perda urinária constante devido ao enchimento excessivo da bexiga (retenção urinária).", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 2,
              "question": "Qual dos seguintes fatores de risco está diretamente relacionado ao mecanismo de aumento da pressão intra-abdominal e pode predispor à Incontinência Urinária de Esforço (IUE)?",
              "answerOptions": [
                {"text": "Envelhecimento tecidual, que leva apenas à bexiga hiperativa.", "isCorrect": false},
                {"text": "Uso de diuréticos de alça, que aumentam o volume urinário.", "isCorrect": false},
                {"text": "Tosse crônica em pacientes com Doença Pulmonar Obstrutiva Crônica (DPOC).", "isCorrect": true},
                {"text": "Sinais de hipoestrogenismo isolado na pós-menopausa.", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 3,
              "question": "O diagnóstico da Incontinência Urinária de Esforço (IUE) pode envolver o Teste do Cotonete (Q-tip test). Qual é o principal objetivo desse teste no contexto da IUE?",
              "answerOptions": [
                {"text": "Avaliar o volume de perda urinária em 24 horas para quantificar a gravidade.", "isCorrect": false},
                {"text": "Detectar a presença de infecção do trato urinário (ITU) associada aos sintomas.", "isCorrect": false},
                {"text": "Medir o resíduo urinário pós-miccional para afastar a incontinência por transbordamento.", "isCorrect": false},
                {"text": "Avaliar a mobilidade do colo vesical e da uretra proximal, indicando hipermobilidade uretral.", "isCorrect": true}
              ]
            },
            {
              "questionNumber": 4,
              "question": "No tratamento da Incontinência Urinária de Esforço (IUE), qual modalidade terapêutica é recomendada pela Sociedade Internacional de Continência (SIC) como a primeira linha de tratamento para a maioria das pacientes?",
              "answerOptions": [
                {"text": "Cirurgia de Sling Retropúbico, por oferecer alta taxa de cura imediata.", "isCorrect": false},
                {"text": "Uso contínuo do antidepressivo Duloxetina, um inibidor da recaptação de serotonina e noradrenalina.", "isCorrect": false},
                {"text": "Fisioterapia do assoalho pélvico, incluindo exercícios perineais, biofeedback e cones vaginais.", "isCorrect": true},
                {"text": "Injeção periuretral com agente de preenchimento, por ser minimamente invasivo.", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 5,
              "question": "O mecanismo fisiopatológico da Incontinência Urinária de Esforço (IUE) está relacionado a dois principais fatores. Quais são eles?",
              "answerOptions": [
                {"text": "Hipoatividade do músculo detrusor e obstrução uretral.", "isCorrect": false},
                {"text": "Hiperatividade do esfíncter uretral externo e bexiga neurogênica.", "isCorrect": false},
                {"text": "Hipermobilidade da uretra e/ou deficiência do esfíncter uretral intrínseco.", "isCorrect": true},
                {"text": "Diminuição da capacidade vesical e aumento da frequência miccional.", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 6,
              "question": "A classificação POP-Q é uma ferramenta padronizada para o Prolapso de Órgãos Pélvicos (POP). Qual das seguintes alternativas define corretamente o Estágio 2 dessa classificação?",
              "answerOptions": [
                {"text": "O ponto mais distal do prolapso está a pelo menos 1 cm acima do hímen, mas não mais que isso.", "isCorrect": false},
                {"text": "Ausência de prolapso genital, com todos os pontos de referência em suas posições normais.", "isCorrect": false},
                {"text": "O ponto mais distal do prolapso se localiza mais que 1 cm abaixo do hímen, sendo parcial ou total.", "isCorrect": false},
                {"text": "O ponto mais distal do prolapso se localiza entre 1 cm acima e 1 cm abaixo do hímen (de -1 a +1 cm).", "isCorrect": true}
              ]
            },
            {
              "questionNumber": 7,
              "question": "Uma paciente de 65 anos relata “sensação de bola na vagina” e dificuldade em esvaziar a bexiga completamente, necessitando de redução manual do prolapso para conseguir urinar. Qual compartimento do assoalho pélvico está envolvido na queixa de dificuldade de esvaziamento vesical?",
              "answerOptions": [
                {"text": "Compartimento apical (Prolapso Uterino ou de Cúpula Vaginal).", "isCorrect": false},
                {"text": "Compartimento anterior (Cistocele, prolapso de parede vaginal anterior).", "isCorrect": true},
                {"text": "Compartimento posterior (Retocele, prolapso de parede vaginal posterior).", "isCorrect": false},
                {"text": "Defeito do compartimento distal (Insuficiência do compartimento posterior).", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 8,
              "question": "Qual dos seguintes é um importante fator de risco para o desenvolvimento do Prolapso de Órgãos Pélvicos (POP), atuando por meio da alteração da qualidade do tecido de sustentação?",
              "answerOptions": [
                {"text": "Diabetes Mellitus descontrolado.", "isCorrect": false},
                {"text": "Doenças genéticas que causam alteração do colágeno (ex: Síndrome de Ehlers-Danlos).", "isCorrect": true},
                {"text": "Uso de terapia de reposição hormonal (TRH) na menopausa.", "isCorrect": false},
                {"text": "Primeiro parto vaginal antes dos 20 anos de idade.", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 9,
              "question": "Em relação à conduta no Prolapso de Órgãos Pélvicos (POP), qual das seguintes opções representa uma modalidade de tratamento conservador?",
              "answerOptions": [
                {"text": "Colpocleise.", "isCorrect": false},
                {"text": "Fixação sacroespinhal vaginal.", "isCorrect": false},
                {"text": "Uso de pessários vaginais, associado à terapia de estrogênio tópico.", "isCorrect": true},
                {"text": "Sacrocolpopexia abdominal com uso de tela.", "isCorrect": false}
              ]
            },
            {
              "questionNumber": 10,
              "question": "Qual das classificações de Prolapso de Órgãos Pélvicos (POP) utiliza a **carúncula himenal** como ponto de referência, e descreve o grau do prolapso de forma subjetiva, mas clinicamente relevante?",
              "answerOptions": [
                {"text": "Classificação POP-Q.", "isCorrect": false},
                {"text": "Sistema de Estadiamento FIGO.", "isCorrect": false},
                {"text": "Classificação de Baden-Walker.", "isCorrect": true},
                {"text": "Sistema de Classificação de Oxford.", "isCorrect": false}
              ]
            }
          ]
        }; // **End of quizData (Placeholder)**

        const quizForm = document.getElementById('quizForm');
        const resultsDiv = document.getElementById('results');
        const scoreText = document.getElementById('scoreText');

        // Function to shuffle array elements (Fisher-Yates)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Function to render the quiz
        function renderQuiz() {
            quizData.questions.forEach((q, index) => {
                const questionElement = document.createElement('div');
                questionElement.className = 'question';
                questionElement.id = `q-${index + 1}`;

                const title = document.createElement('div');
                title.className = 'question-title';
                title.textContent = `${q.questionNumber}. ${q.question}`;
                questionElement.appendChild(title);

                // Clone and shuffle options to avoid answer predictability
                const shuffledOptions = shuffleArray([...q.answerOptions]);
                
                shuffledOptions.forEach((option, optionIndex) => {
                    const label = document.createElement('label');
                    label.className = 'option-label';
                    
                    const radio = document.createElement('input');
                    radio.type = 'radio';
                    radio.name = `question${q.questionNumber}`;
                    radio.value = optionIndex;
                    radio.setAttribute('data-is-correct', option.isCorrect);

                    label.appendChild(radio);
                    label.appendChild(document.createTextNode(option.text));
                    questionElement.appendChild(label);
                });

                quizForm.appendChild(questionElement);
            });
        }

        // Function to submit and grade the quiz
        function submitQuiz() {
            let score = 0;
            const totalQuestions = quizData.questions.length;
            const formElements = quizForm.elements;

            quizData.questions.forEach((q, index) => {
                const questionNumber = q.questionNumber;
                const selectedOption = formElements[`question${questionNumber}`];
                const questionElement = document.getElementById(`q-${questionNumber}`);
                
                // Reset previous feedback
                questionElement.querySelectorAll('.option-label').forEach(label => {
                    label.classList.remove('feedback', 'correct', 'incorrect');
                    label.style.pointerEvents = 'none'; // Disable further clicking after submission
                });
                
                if (selectedOption) {
                    const selectedValue = selectedOption.value;
                    const selectedInput = questionElement.querySelector(`input[value="${selectedValue}"]`);
                    const selectedLabel = selectedInput.closest('label');

                    if (selectedInput.getAttribute('data-is-correct') === 'true') {
                        score++;
                        selectedLabel.classList.add('feedback', 'correct');
                    } else {
                        selectedLabel.classList.add('feedback', 'incorrect');
                    }
                }

                // Highlight the correct answer for review
                questionElement.querySelectorAll('input').forEach(input => {
                    if (input.getAttribute('data-is-correct') === 'true') {
                        input.closest('label').classList.add('feedback', 'correct');
                    }
                });
            });

            // Display results
            resultsDiv.classList.remove('hide');
            scoreText.innerHTML = `Você acertou **${score}** de **${totalQuestions}** questões.`;

            // Scroll to results
            resultsDiv.scrollIntoView({ behavior: 'smooth' });
        }

        // Initialize the quiz when the page loads
        document.addEventListener('DOMContentLoaded', renderQuiz);
    </script>

</body>
</html>
