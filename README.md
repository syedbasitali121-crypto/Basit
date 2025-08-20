<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday My Love!</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial Rounded MT Bold', 'Arial', sans-serif;
            background: linear-gradient(to bottom, #ff9ecb, #ffd3e0);
            height: 100vh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: #d3397a;
            text-align: center;
        }
        
        .container {
            position: relative;
            width: 100%;
            height: 100%;
        }
        
        /* Balloon styles */
        .balloon {
            position: absolute;
            width: 50px;
            height: 60px;
            border-radius: 50%;
            bottom: -100px;
            animation: floatUp 15s infinite;
            opacity: 0;
        }
        
        .balloon::before {
            content: "";
            position: absolute;
            width: 2px;
            height: 40px;
            background: rgba(0, 0, 0, 0.2);
            bottom: -38px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        /* Different balloon colors */
        .balloon:nth-child(1) { background: #ff5252; left: 5%; animation-delay: 0.5s; }
        .balloon:nth-child(2) { background: #ff4081; left: 10%; animation-delay: 1.5s; }
        .balloon:nth-child(3) { background: #e040fb; left: 15%; animation-delay: 2.5s; }
        .balloon:nth-child(4) { background: #7c4dff; left: 20%; animation-delay: 3.5s; }
        .balloon:nth-child(5) { background: #536dfe; left: 25%; animation-delay: 4.5s; }
        .balloon:nth-child(6) { background: #448aff; left: 30%; animation-delay: 5.5s; }
        .balloon:nth-child(7) { background: #40c4ff; left: 35%; animation-delay: 6.5s; }
        .balloon:nth-child(8) { background: #18ffff; left: 40%; animation-delay: 7.5s; }
        .balloon:nth-child(9) { background: #64ffda; left: 45%; animation-delay: 8.5s; }
        .balloon:nth-child(10) { background: #69f0ae; left: 50%; animation-delay: 9.5s; }
        .balloon:nth-child(11) { background: #b2ff59; left: 55%; animation-delay: 10.5s; }
        .balloon:nth-child(12) { background: #eeff41; left: 60%; animation-delay: 11.5s; }
        .balloon:nth-child(13) { background: #ffeb3b; left: 65%; animation-delay: 12.5s; }
        .balloon:nth-child(14) { background: #ffc107; left: 70%; animation-delay: 13.5s; }
        .balloon:nth-child(15) { background: #ff9800; left: 75%; animation-delay: 14.5s; }
        .balloon:nth-child(16) { background: #ff5722; left: 80%; animation-delay: 15.5s; }
        .balloon:nth-child(17) { background: #f50057; left: 85%; animation-delay: 16.5s; }
        .balloon:nth-child(18) { background: #d500f9; left: 90%; animation-delay: 17.5s; }
        .balloon:nth-child(19) { background: #651fff; left: 95%; animation-delay: 18.5s; }
        
        @keyframes floatUp {
            0% {
                bottom: -100px;
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                bottom: 100vh;
                opacity: 0;
            }
        }
        
        /* Cake container */
        .cake-container {
            position: absolute;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%);
            opacity: 0;
            transition: opacity 2s;
            z-index: 10;
        }
        
        .cake {
            width: 250px;
            height: 200px;
            position: relative;
        }
        
        .cake-base {
            position: absolute;
            bottom: 0;
            width: 250px;
            height: 100px;
            background: #f8bbd0;
            border-radius: 10px;
        }
        
        .cake-middle {
            position: absolute;
            bottom: 100px;
            width: 200px;
            height: 70px;
            background: #f48fb1;
            border-radius: 10px;
            left: 25px;
        }
        
        .cake-top {
            position: absolute;
            bottom: 170px;
            width: 150px;
            height: 60px;
            background: #f06292;
            border-radius: 10px;
            left: 50px;
        }
        
        .candle {
            position: absolute;
            width: 8px;
            height: 50px;
            background: linear-gradient(to bottom, #fff9c4, #ffeb3b);
            bottom: 230px;
            border-radius: 4px;
            cursor: pointer;
            transition: transform 0.3s;
        }
        
        .candle:hover {
            transform: scale(1.1);
        }
        
        .flame {
            position: absolute;
            width: 15px;
            height: 30px;
            background: linear-gradient(to bottom, #ff9800, #ffeb3b);
            border-radius: 50% 50% 20% 20%;
            bottom: 280px;
            opacity: 1;
            transition: opacity 0.5s;
            box-shadow: 0 0 15px 5px rgba(255, 152, 0, 0.6);
        }
        
        /* Position the 19 candles */
        .candle:nth-child(1), .flame:nth-child(1) { left: 55px; }
        .candle:nth-child(2), .flame:nth-child(2) { left: 70px; }
        .candle:nth-child(3), .flame:nth-child(3) { left: 85px; }
        .candle:nth-child(4), .flame:nth-child(4) { left: 100px; }
        .candle:nth-child(5), .flame:nth-child(5) { left: 115px; }
        .candle:nth-child(6), .flame:nth-child(6) { left: 130px; }
        .candle:nth-child(7), .flame:nth-child(7) { left: 145px; }
        .candle:nth-child(8), .flame:nth-child(8) { left: 160px; }
        .candle:nth-child(9), .flame:nth-child(9) { left: 175px; }
        .candle:nth-child(10), .flame:nth-child(10) { left: 190px; }
        .candle:nth-child(11), .flame:nth-child(11) { left: 60px; }
        .candle:nth-child(12), .flame:nth-child(12) { left: 75px; }
        .candle:nth-child(13), .flame:nth-child(13) { left: 90px; }
        .candle:nth-child(14), .flame:nth-child(14) { left: 105px; }
        .candle:nth-child(15), .flame:nth-child(15) { left: 120px; }
        .candle:nth-child(16), .flame:nth-child(16) { left: 135px; }
        .candle:nth-child(17), .flame:nth-child(17) { left: 150px; }
        .candle:nth-child(18), .flame:nth-child(18) { left: 165px; }
        .candle:nth-child(19), .flame:nth-child(19) { left: 180px; }
        
        /* Message styling */
        .message {
            position: absolute;
            top: 50px;
            width: 80%;
            max-width: 600px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            opacity: 0;
            transform: translateY(50px);
            transition: opacity 2s, transform 2s;
            z-index: 20;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: #d3397a;
        }
        
        p {
            font-size: 1.2rem;
            line-height: 1.6;
            margin-bottom: 15px;
        }
        
        .hearts {
            font-size: 2rem;
            margin-top: 10px;
            letter-spacing: 10px;
        }
        
        /* Controls */
        .controls {
            position: absolute;
            bottom: 20px;
            z-index: 30;
        }
        
        button {
            background: #d3397a;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 30px;
            font-size: 1rem;
            cursor: pointer;
            transition: background 0.3s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        button:hover {
            background: #b03060;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Balloons will be added by JavaScript -->
        
        <div class="cake-container" id="cakeContainer">
            <div class="cake">
                <div class="cake-base"></div>
                <div class="cake-middle"></div>
                <div class="cake-top"></div>
                <!-- Candles and flames will be added by JavaScript -->
            </div>
        </div>
        
        <div class="message" id="message">
            <h1>Happy birthday to my love!</h1>
            <p>Every day with you is a gift, and today is extra special because it's yours. I'm so lucky to have you in my life.</p>
            <p>Happy birthday, sweetheart! Loving you is a journey of endless happiness and wondrous love.</p>
            <div class="hearts">💓💖😚🤭❤️💟</div>
        </div>
        
        <div class="controls">
            <button id="replayBtn">Replay Animation</button>
        </div>
    </div>
    
    <audio id="birthdayAudio" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const container = document.querySelector('.container');
            const cakeContainer = document.getElementById('cakeContainer');
            const message = document.getElementById('message');
            const replayBtn = document.getElementById('replayBtn');
            const audio = document.getElementById('birthdayAudio');
            
            // Create 19 balloons
            for (let i = 0; i < 19; i++) {
                const balloon = document.createElement('div');
                balloon.className = 'balloon';
                container.appendChild(balloon);
            }
            
            // Create 19 candles and flames
            for (let i = 0; i < 19; i++) {
                const candle = document.createElement('div');
                candle.className = 'candle';
                candle.addEventListener('click', blowCandle);
                
                const flame = document.createElement('div');
                flame.className = 'flame';
                flame.dataset.candle = i;
                
                cakeContainer.querySelector('.cake').appendChild(candle);
                cakeContainer.querySelector('.cake').appendChild(flame);
            }
            
            let candlesBlown = 0;
            
            // Function to blow out a candle
            function blowCandle(e) {
                const candleIndex = Array.from(document.querySelectorAll('.candle')).indexOf(e.target);
                const flame = document.querySelectorAll('.flame')[candleIndex];
                
                if (flame.style.opacity !== '0') {
                    flame.style.opacity = '0';
                    candlesBlown++;
                    
                    // Check if all candles are blown
                    if (candlesBlown === 19) {
                        setTimeout(() => {
                            message.style.opacity = '1';
                            message.style.transform = 'translateY(0)';
                        }, 1000);
                    }
                }
            }
            
            // Start the animation sequence
            setTimeout(() => {
                cakeContainer.style.opacity = '1';
                audio.play();
            }, 19000); // After balloons animation
            
            // Replay button functionality
            replayBtn.addEventListener('click', function() {
                // Reset candles
                document.querySelectorAll('.flame').forEach(flame => {
                    flame.style.opacity = '1';
                });
                candlesBlown = 0;
                
                // Hide message
                message.style.opacity = '0';
                message.style.transform = 'translateY(50px)';
                
                // Restart balloons animation
                document.querySelectorAll('.balloon').forEach(balloon => {
                    balloon.style.animation = 'none';
                    void balloon.offsetWidth; // Trigger reflow
                    balloon.style.animation = null;
                });
                
                // Restart audio
                audio.currentTime = 0;
                audio.play();
            });
        });
    </script>
</body>
</html>
