<!DOCTYPE html>
<html>
<head>
    <title>Your Name's Anti-Gravity Control</title>
    <style>
        body {
            margin: 0;
            background: #0f0f0f;
            color: #00ffcc;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            overflow: hidden;
        }
        h1 { margin-bottom: 10px; text-shadow: 0 0 10px #00ffcc; }
        #container { position: relative; width: 640px; height: 480px; border: 2px solid #00ffcc; border-radius: 10px; overflow: hidden; }
        video, canvas { position: absolute; width: 640px; height: 480px; transform: scaleX(-1); }
        .status { margin-top: 15px; font-weight: bold; letter-spacing: 1px; }
    </style>
</head>
<body>

    <h1>YOUR NAME'S HAND CONNECT</h1>
    <div id="container">
        <video id="webcam" autoplay playsinline></video>
        <canvas id="output_canvas"></canvas>
    </div>
    <div class="status">SYSTEM STATUS: <span id="status-text">INITIALIZING AI...</span></div>

    <!-- Loading MediaPipe Libraries -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

    <script>
        const video = document.getElementById('webcam');
        const canvasElement = document.getElementById('output_canvas');
        const canvasCtx = canvasElement.getContext('2d');
        const statusText = document.getElementById('status-text');

        function onResults(results) {
            canvasCtx.save();
            canvasCtx.clearRect(0, 0, canvasElement.width, canvasElement.height);
            
            if (results.multiHandLandmarks) {
                statusText.innerText = "GRAVITY OVERRIDE ACTIVE";
                statusText.style.color = "#ff0055";
                for (const landmarks of results.multiHandLandmarks) {
                    drawConnectors(canvasCtx, landmarks, HAND_CONNECTIONS, {color: '#00ffcc', lineWidth: 5});
                    drawLandmarks(canvasCtx, landmarks, {color: '#ffffff', lineWidth: 2});
                }
            } else {
                statusText.innerText = "WAITING FOR HAND GESTURE...";
                statusText.style.color = "#00ffcc";
            }
            canvasCtx.restore();
        }

        const hands = new Hands({
            locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
        });

        hands.setOptions({
            maxNumHands: 2,
            modelComplexity: 1,
            minDetectionConfidence: 0.5,
            minTrackingConfidence: 0.5
        });

        hands.onResults(onResults);

        navigator.mediaDevices.getUserMedia({ video: true }).then((stream) => {
            video.srcObject = stream;
            video.addEventListener('loadeddata', () => {
                canvasElement.width = video.videoWidth;
                canvasElement.height = video.videoHeight;
                statusText.innerText = "READY TO CONTROL";
                
                async function detectionFrame() {
                    await hands.send({image: video});
                    requestAnimationFrame(detectionFrame);
                }
                detectionFrame();
            });
        });
    </script>
</body>
</html>
