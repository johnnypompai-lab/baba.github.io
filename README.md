<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I Have a Question... 💖</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background: linear-gradient(135deg, #ffe5ec, #ffc2d1);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            text-align: center;
        }

        .container {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            border: 2px solid #ffb3c6;
            max-width: 90%;
            width: 450px;
            position: relative;
            z-index: 10;
        }

        .gif-container img {
            width: 180px;
            height: 180px;
            margin-bottom: 20px;
            border-radius: 15px;
            transition: all 0.3s ease;
        }

        h1 {
            color: #ff4d6d;
            font-size: 1.8rem;
            margin-bottom: 30px;
            line-height: 1.4;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            align-items: center;
            min-height: 150px; /* Space for growing button */
        }

        button {
            padding: 12px 35px;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
            z-index: 5;
        }

        #yesBtn:hover {
            background-color: #ff758f;
        }

        #noBtn {
            background-color: #a2a2a2;
            color: white;
        }

        /* Floating hearts animation */
        .heart {
            position: absolute;
            color: #ff85a1;
            font-size: 20px;
            animation: float 4s linear infinite;
            bottom: -20px;
            opacity: 0;
            z-index: 1;
        }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="container" id="card">
        <div class="gif-container">
            <!-- Cute shy waiting bear GIF -->
            <img id="cuteGif" src="https://media.tenor.com/w28_SWhfS7IAAAAi/tkthao219-bubududu.gif" alt="Cute shy bear">
        </div>
        <h1 id="question">Hey beautiful, will you do me the honor of going on a date with me? 🌹</h1>
        <div class="buttons">
            <button id="yesBtn" onclick="celebrate()">Yes!</button>
            <button id="noBtn" onclick="handleNoClick()">No</button>
        </div>
    </div>

    <script>
        let noClickCount = 0;

        // Messages that show up on the button and heading as she clicks No
        const noButtonTexts = ["No", "Are you sure?", "Are you very sure??", "Think about it again...", "Yes! ❤️"];
        const questionTexts = [
            "Hey beautiful, will you do me the honor of going on a date with me? 🌹",
            "Wait... are you really sure? 🥺",
            "Are you absolutely, 100% positive?? 💔",
            "Please? I'll buy you snacks! 🧸✨",
            "Okay, look at your choices now! 😉"
        ];

        function handleNoClick() {
            noClickCount++;
            
            const yesBtn = document.getElementById('yesBtn');
            const noBtn = document.getElementById('noBtn');
            const question = document.getElementById('question');
            const gif = document.getElementById('cuteGif');

            // 1. If she clicks the final transformed "Yes" button
            if (noClickCount >= 4) {
                celebrate();
                return;
            }

            // 2. Change the question and button texts based on how many clicks
            question.innerHTML = questionTexts[noClickCount];
            noBtn.innerHTML = noButtonTexts[noClickCount];

            // 3. Update the GIF to look sadder as she says no
            if (noClickCount === 1) {
                gif.src = "https://media.tenor.com/7b77S9b7X3MAAAAi/bubu-bubu-dudu.gif"; // Sad pleading bear
            } else if (noClickCount === 2) {
                gif.src = "https://media.tenor.com/Y7F7g-v8_68AAAAi/bubu-dudu-sad.gif"; // Crying bear
            }

            // 4. Make the "Yes" button grow massive, and the "No" button shrink
            let yesScale = 1 + (noClickCount * 0.4); 
            let noScale = 1 - (noClickCount * 0.15);

            yesBtn.style.transform = `scale(${yesScale})`;
            noBtn.style.transform = `scale(${noScale})`;

            // 5. Turn the No button into a pink YES button on the final stage
            if (noClickCount === 3) {
                setTimeout(() => {
                    noBtn.innerHTML = "Yes! ❤️";
                    noBtn.style.backgroundColor = "#ff4d6d";
                    noBtn.style.transform = "scale(1.2)";
                    question.innerHTML = "Okay, look at your choices now! 😉";
                }, 1000);
            }
        }

        // What happens when she clicks YES (or the forced alternative)
        function celebrate() {
            const gif = document.getElementById('cuteGif');
            const question = document.getElementById('question');
            const buttons = document.querySelector('.buttons');

            // Change content to happy dancing bears hug GIF
            gif.src = "https://media.tenor.com/gU_Nf6f7y9UAAAAi/goma-happy.gif"; 
            gif.style.transform = "scale(1)";
            question.innerHTML = "Yay! 🎉 I can't wait! I'll text you the details. ❤️";
            buttons.style.display = 'none';

            // Start continuous heart explosion
            setInterval(createHeart, 150);
        }

        // Create floating background hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 2 + 2) + 's';
            heart.style.fontSize = (Math.random() * 20 + 15) + 'px';
            document.body.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 4000);
        }

        // Create initial background ambiance hearts
        setInterval(createHeart, 800);
    </script>
</body>
</html>
