
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Esfera Roja AR</title>

  <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
</head>

<body>

  <a-scene
    xr-mode-ui="XRMode: xr"
    webxr="optionalFeatures: hit-test">

    <!-- Cámara -->
    <a-camera position="0 0 0"></a-camera>

    <!-- Esfera roja -->
    <a-sphere
      position="0 1.2 -1.5"
      radius="0.35"
      color="#ff1744"
      material="roughness: 0.3"
      animation="
        property: rotation;
        to: 0 360 0;
        loop: true;
        dur: 8000;
        easing: linear">
    </a-sphere>

    <!-- Iluminación -->
    <a-light type="ambient" intensity="1.5"></a-light>

    <a-light
      type="directional"
      position="1 3 2"
      intensity="1">
    </a-light>

  </a-scene>

</body>
</html>
