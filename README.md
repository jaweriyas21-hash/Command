<!DOCTYPE html>
<html>
<head>
  <title>Antigravity Hand Control</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.19.0/matter.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>
  <style>
    body { margin: 0; overflow: hidden; }
    video { position: absolute; right: 0; width: 200px; }
  </style>
</head>
<body>

<video id="video" autoplay></video>
<canvas id="canvas"></canvas>

<script>
const { Engine, Render, World, Bodies, Body } = Matter;

// Create engine
const engine = Engine.create();
const world = engine.world;

// Create renderer
const render = Render.create({
  element: document.body,
  engine: engine,
  options: {
    width: window.innerWidth,
    height: window.innerHeight,
    wireframes: false
  }
});

// Add ground
const ground = Bodies.rectangle(window.innerWidth/2, window.innerHeight, window.innerWidth, 50, { isStatic: true });
World.add(world, ground);

// Add some falling boxes
for (let i = 0; i < 5; i++) {
  let box = Bodies.rectangle(200 + i*100, 0, 80, 80);
  World.add(world, box);
}

Engine.run(engine);
Render.run(render);

// 🎥 Setup camera
const video = document.getElementById("video");

const hands = new Hands({
  locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
});

hands.setOptions({
  maxNumHands: 1,
  minDetectionConfidence: 0.7,
  minTrackingConfidence: 0.7
});

// ✋ When hand detected
hands.onResults(results => {
  if (results.multiHandLandmarks) {
    let hand = results.multiHandLandmarks[0];

    // Index finger tip
    let x = hand[8].x * window.innerWidth;
    let y = hand[8].y * window.innerHeight;

    // Apply "force" to boxes (move them)
    world.bodies.forEach(body => {
      if (!body.isStatic) {
        Body.applyForce(body, body.position, {
          x: (x - body.position.x) * 0.00001,
          y: (y - body.position.y) * 0.00001
        });
      }
    });
  }
});

// Camera start
const camera = new Camera(video, {
  onFrame: async () => {
    await hands.send({ image: video });
  },
  width: 640,
  height: 480
});
camera.start();

</script>
</body>
</html>  
