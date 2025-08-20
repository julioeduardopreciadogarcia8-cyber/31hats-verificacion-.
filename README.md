[verify.html](https://github.com/user-attachments/files/21886182/verify.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>31 Hats - Authentic Hat</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #1c1c1c, #2e2e2e);
            font-family: 'Roboto', sans-serif;
            overflow: hidden;
            color: #fff;
        }

        .container {
            text-align: center;
            background: #111;
            padding: 50px 40px;
            border-radius: 25px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.7);
            position: relative;
            overflow: hidden;
            width: 300px;
        }

        .logo {
            width: 180px;
            margin-bottom: 30px;
            animation: bounce 1s ease;
        }

        @keyframes bounce {
            0% { transform: scale(0); }
            60% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }

        .scanner {
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, transparent, #00ff99, transparent);
            position: absolute;
            top: 0;
            left: 0;
            animation: scan 2s linear infinite;
        }

        @keyframes scan {
            0% { top: 0%; }
            50% { top: 100%; }
            100% { top: 0%; }
        }

        .checkmark {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            display: inline-block;
            border: 5px solid #00ff99;
            position: relative;
            margin-bottom: 20px;
            animation: glow 1.5s ease infinite;
        }

        .checkmark::after {
            content: '';
            position: absolute;
            left: 25px;
            top: 45px;
            width: 25px;
            height: 12px;
            border-left: 5px solid #00ff99;
            border-bottom: 5px solid #00ff99;
            transform: rotate(-45deg);
            opacity: 0;
            animation: draw 0.5s 1s forwards;
        }

        @keyframes draw {
            0% { opacity: 0; transform: rotate(-45deg) scale(0); }
            100% { opacity: 1; transform: rotate(-45deg) scale(1); }
        }

        @keyframes glow {
            0%, 100% { box-shadow: 0 0 15px #00ff99; }
            50% { box-shadow: 0 0 35px #00ff99; }
        }

        h1 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        p {
            font-size: 16px;
            color: #ccc;
        }

        .shine {
            position: absolute;
            width: 200%;
            height: 200%;
            top: -50%;
            left: -50%;
            background: radial-gradient(circle, rgba(255,255,255,0.4) 0%, rgba(255,255,255,0) 60%);
            transform: rotate(45deg);
            animation: shine 2s linear infinite;
            pointer-events: none;
        }

        @keyframes shine {
            0% { transform: rotate(45deg) translateX(-200%); }
            100% { transform: rotate(45deg) translateX(200%); }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="shine"></div>
        <div class="scanner"></div>
        <img src="logo.png" alt="31 Hats Logo" class="logo">
        <div class="checkmark"></div>
        <h1>Authentic Product</h1>
        <p>This 31 Hats cap is <strong>original</strong> and <strong>authentic</strong>.</p>
    </div>
</body>
</html>
