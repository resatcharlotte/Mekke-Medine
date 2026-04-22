# Mekke-Medine
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>Mekke & Medine Gezi Rehberi</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />
  <style>
    body { font-family: Arial, sans-serif; margin: 0; }
    header { background: #2c3e50; color: white; padding: 15px; text-align: center; }
    #map { height: 60vh; }
    .form { padding: 15px; }
    input, textarea { width: 100%; margin: 5px 0; padding: 8px; }
    button { padding: 10px; background: #27ae60; color: white; border: none; }
    .posts { padding: 15px; }
    .post { border-bottom: 1px solid #ccc; margin-bottom: 10px; }
  </style>
</head>
<body>

<header>
  <h1>Mekke & Medine Sokak Rehberi</h1>
  <p>Gez, işaretle, anlat</p>
</header>

<div id="map"></div>

<div class="form">
  <h3>Yeni Yer Ekle</h3>
  <input type="text" id="title" placeholder="Yer adı">
  <textarea id="desc" placeholder="Açıklama"></textarea>
  <input type="text" id="lat" placeholder="Enlem">
  <input type="text" id="lng" placeholder="Boylam">
  <button onclick="addLocation()">Ekle</button>
</div>

<div class="posts" id="posts"></div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>
  var map = L.map('map').setView([21.4225, 39.8262], 13);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap'
  }).addTo(map);

  var locations = [];

  function addLocation() {
    const title = document.getElementById('title').value;
    const desc = document.getElementById('desc').value;
    const lat = parseFloat(document.getElementById('lat').value);
    const lng = parseFloat(document.getElementById('lng').value);

    const marker = L.marker([lat, lng]).addTo(map)
      .bindPopup(`<b>${title}</b><br>${desc}<br><a href="https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}" target="_blank">Navigasyon</a>`);

    locations.push({ title, desc, lat, lng });
    renderPosts();
  }

  function renderPosts() {
    const container = document.getElementById('posts');
    container.innerHTML = '';

    locations.forEach(loc => {
      container.innerHTML += `
        <div class="post">
          <h4>${loc.title}</h4>
          <p>${loc.desc}</p>
        </div>
      `;
    });
  }
</script>

</body>
</html>
