# for-samistha
website for my valentine's
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy Valentine's Day ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Comic Sans MS', cursive, sans-serif;
            background: linear-gradient(to bottom right, #ff9ec4, #ffd6e8);
            text-align: center;
            overflow: hidden;
        }

        h1 {
            margin-top: 60px;
            font-size: 3em;
            color: #fff;
            text-shadow: 2px 2px 5px #ff4d88;
        }

        p {
            font-size: 1.5em;
            color: white;
        }

        .heart {
            font-size: 50px;
            animation: float 2s infinite ease-in-out;
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }

        .btn {
            margin: 20px;
            padding: 15px 30px;
            font-size: 1.2em;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            transition: 0.3s;
        }

        .yes-btn {
            background-color: #ff4d88;
            color: white;
        }

        .yes-btn:hover {
            background-color: #ff1a66;
            transform: scale(1.1);
        }

        .no-btn {
            background-color: white;
            color: #ff4d88;
        }

        .no-btn:hover {
            transform: translateX(100px);
        }

        #hiddenMessage {
            display: none;
            margin-top: 30px;
            font-size: 1.8em;
            color: white;
            animation: fadeIn 2s forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .footer {
            position: absolute;
            bottom: 20px;
            width: 100%;
            color: white;
            font-size: 1em;
        }
    </style>
</head>
<body>

    <h1>Happy Valentine's Day 💖</h1>
    <div class="heart">❤️</div>

    <p>To the most beautiful girl in the world...</p>
    <p>You make my heart smile every single day 💕</p>

    <h2>Will you be my Valentine? 💌</h2>

    <button class="btn yes-btn" onclick="showLove()">Yes 💖</button>
    <button class="btn no-btn">No 😜</button>

    <div id="hiddenMessage">
        I love you more than words can say 🥰💞 <br>
        You are my forever and always 💍✨
    </div>

    <div class="footer">
        Made with ❤️ just for you
    </div>

    <script>
        function showLove() {
            document.getElementById("hiddenMessage").style.display = "block";
        }
    </script>

</body>
</html>
