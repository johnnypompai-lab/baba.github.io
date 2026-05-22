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
        }

        h1 {
            color: #ff4d6d;
            font-size: 1.8rem;
            margin-bottom: 30px;
            line-height: 1.4;
        }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            position: relative;
            height: 60px;
            align-items: center;
        }

        button {
            padding: 12px 35px;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }

        #yesBtn:hover {
            transform: scale(1.1);
            background-color: #ff758f;
        }

        #noBtn {
            background-color: #a2a2a2;
            color: white;
            position: absolute;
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
        <h1 id="question">Hey Baba, will you do me the honor of going on a date with me? 🌹</h1>
        <div class="buttons">
            <button id="yesBtn" onclick="celebrate()">Yes!</button>
            <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">No</button>
        </div>
    </div>

    <script>
        // Make the "No" button run away on hover or click
        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 40) + 20;
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 40) + 20;
            
            noBtn.style.position = 'fixed';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        // What happens when she clicks YES
        function celebrate() {
            const card = document.getElementById('card');
            const gif = document.getElementById('cuteGif');
            const question = document.getElementById('question');
            const buttons = document.querySelector('.buttons');

            // Change content to happy dancing bears hug GIF
            gif.src = "https://media.tenor.com/gU_Nf6f7y9UAAAAi/goma-happy.gif"; 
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
