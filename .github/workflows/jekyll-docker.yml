<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>AI Colorimetric Cortisol Detector</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 20px;
    }
    h1 {
      color: #333;
    }
    .container {
      max-width: 700px;
      margin: auto;
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    input[type="file"] {
      margin: 15px 0;
    }
    canvas {
      border: 1px solid #ccc;
      margin-top: 10px;
      max-width: 100%;
    }
    button {
      margin-top: 15px;
      padding: 10px 15px;
      background: #0066cc;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #004c99;
    }
    .result {
      margin-top: 20px;
      padding: 15px;
      background: #eef2f5;
      border-radius: 5px;
    }
    .note {
      font-size: 0.85em;
      color: #666;
      margin-top: 10px;
    }
  </style>
</head>
<body>

<div class="container">
  <h1>AI Colorimetric Cortisol Analysis</h1>

  <p>
    This prototype website analyzes cortisol test strips using image-based
    colorimetric calibration.
  </p>

  <input type="file" id="imageInput" accept="image/*">

  <canvas id="canvas"></canvas>

  <button onclick="analyze()">Analyze Cortisol Level</button>

  <div class="result" id="result"></div>

  <div class="note">
    * This system is a research prototype. Results are for demonstration only.
  </div>
</div>

<script>
  const imageInput = document.getElementById("imageInput");
  const canvas = document.getElementById("canvas");
  const ctx = canvas.getContext("2d");

  let img = new Image();

  imageInput.addEventListener("change", (e) => {
    const file = e.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function(event) {
      img.onload = function() {
        canvas.width = img.width;
        canvas.height = img.height;
        ctx.drawImage(img, 0, 0);
      }
      img.src = event.target.result;
    }
    reader.readAsDataURL(file);
  });

  function getAverageIntensity(x, y, w, h) {
    const data = ctx.getImageData(x, y, w, h).data;
    let sum = 0;
    for (let i = 0; i < data.length; i += 4) {
      const r = data[i];
      const g = data[i + 1];
      const b = data[i + 2];
      const gray = (r + g + b) / 3;
      sum += gray;
    }
    return sum / (data.length / 4);
  }

  function analyze() {
    if (!img.src) {
      alert("Please upload a test strip image first.");
      return;
    }

    // Example regions (assumed positions)
    const controlLine = getAverageIntensity(50, 50, 100, 20);
    const testLine = getAverageIntensity(50, 100, 100, 20);

    // AI-inspired calibration (normalized by control line)
    const normalizedValue = testLine / controlLine;

    // Simulated cortisol estimation
    let cortisolLevel;
    if (normalizedValue > 0.9) {
      cortisolLevel = "High";
    } else if (normalizedValue > 0.7) {
      cortisolLevel = "Normal";
    } else {
      cortisolLevel = "Low";
    }

    document.getElementById("result").innerHTML = `
      <strong>Analysis Result</strong><br>
      Control Line Intensity: ${controlLine.toFixed(2)}<br>
      Test Line Intensity: ${testLine.toFixed(2)}<br>
      Normalized Value: ${normalizedValue.toFixed(2)}<br><br>
      <strong>Estimated Cortisol Level:</strong> ${cortisolLevel}
    `;
  }
</script>

</body>
</html>
