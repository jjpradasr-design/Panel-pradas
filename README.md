# Panel-pradas
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <!-- Permite abrirlo a pantalla completa desde la pantalla de inicio del iPad -->
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black">
  <title>Panel Familiar</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, Helvetica, Arial, sans-serif;
      background-color: #121212;
      color: #ffffff;
      height: 100vh;
      overflow: hidden;
    }

    /* Barra superior con pestañas y reloj */
    .topbar {
      background-color: #1f1f1f;
      border-bottom: 1px solid #333;
      height: 54px;
      width: 100%;
      display: table;
      padding: 0 10px;
    }
    .nav-tabs {
      display: table-cell;
      vertical-align: middle;
    }
    .tab-btn {
      background-color: #2c2c2c;
      color: #cccccc;
      border: none;
      padding: 10px 18px;
      margin-right: 6px;
      font-size: 16px;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
    }
    .tab-btn.active {
      background-color: #007aff;
      color: #ffffff;
    }
    .clock-box {
      display: table-cell;
      vertical-align: middle;
      text-align: right;
      font-size: 18px;
      font-weight: bold;
      color: #e0e0e0;
      white-space: nowrap;
    }
    .clock-date {
      font-size: 12px;
      font-weight: normal;
      color: #999;
      margin-right: 10px;
    }

    /* Contenedor principal de las pestañas */
    .content-area {
      position: absolute;
      top: 54px;
      left: 0;
      right: 0;
      bottom: 0;
      padding: 10px;
      overflow-y: auto;
    }
    .tab-panel {
      display: none;
      width: 100%;
      height: 100%;
    }
    .tab-panel.active {
      display: block;
    }

    /* Diseño de bloques internos */
    .card {
      background-color: #1e1e1e;
      border-radius: 8px;
      padding: 10px;
      height: 100%;
      width: 100%;
      border: 1px solid #333;
    }
    iframe {
      border: 0;
      width: 100%;
      height: 100%;
      background-color: #ffffff;
      border-radius: 4px;
    }
    .spotify-frame {
      background-color: #121212;
    }
    .news-list {
      list-style: none;
      margin: 0;
      padding: 0;
    }
    .news-item {
      padding: 14px 10px;
      border-bottom: 1px solid #333;
      font-size: 18px;
      line-height: 1.4;
    }
    .news-item a {
      color: #66b2ff;
      text-decoration: none;
    }
    .news-meta {
      font-size: 12px;
      color: #888;
      margin-top: 4px;
    }
    .msg-info {
      color: #aaa;
      font-size: 16px;
      text-align: center;
      padding-top: 40px;
    }
    .refresh-btn {
      background: #333;
      color: #fff;
      border: none;
      padding: 6px 12px;
      border-radius: 4px;
      font-size: 13px;
      margin-left: 10px;
    }
  </style>
</head>
<body>

  <!-- BARRA SUPERIOR -->
  <div class="topbar">
    <div class="nav-tabs">
      <button class="tab-btn active" onclick="openTab('tab-cal', this)">Calendario</button>
      <button class="tab-btn" onclick="openTab('tab-weather', this)">El Tiempo</button>
      <button class="tab-btn" onclick="openTab('tab-news', this)">Noticias</button>
      <button class="tab-btn" onclick="openTab('tab-spotify', this)">Spotify</button>
    </div>
    <div class="clock-box">
      <span class="clock-date" id="date-display">--</span>
      <span id="time-display">--:--</span>
      <button class="refresh-btn" onclick="location.reload();">Actualizar</button>
    </div>
  </div>

  <!-- CONTENIDO -->
  <div class="content-area">

    <!-- PESTAÑA 1: CALENDARIOS DE GOOGLE SOLAPADOS -->
    <div id="tab-cal" class="tab-panel active">
      <div class="card">
        <!-- REEMPLAZA el src="..." con la URL de tu iframe de Google Calendar -->
        <iframe src="TU_URL_DE_GOOGLE_CALENDAR_AQUI"></iframe>
      </div>
    </div>

    <!-- PESTAÑA 2: EL TIEMPO (Configurado para Zaragoza, puedes cambiarlo) -->
    <div id="tab-weather" class="tab-panel">
      <div class="card" style="text-align:center;">
        <a class="weatherwidget-io" href="https://forecast7.com/es/41d65n0d89/zaragoza/" data-label_1="ZARAGOZA" data-label_2="EL TIEMPO" data-theme="dark">ZARAGOZA EL TIEMPO</a>
        <script>
          !function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0];if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src='https://weatherwidget.io/js/widget.min.js';fjs.parentNode.insertBefore(js,fjs);}}(document,'script','weatherwidget-io-js');
        </script>
      </div>
    </div>

    <!-- PESTAÑA 3: NOTICIAS DE HOY (RSS ultra ligero) -->
    <div id="tab-news" class="tab-panel">
      <div class="card" style="overflow-y:auto;">
        <div id="news-container" class="msg-info">Cargando noticias de hoy...</div>
      </div>
    </div>

    <!-- PESTAÑA 4: SPOTIFY -->
    <div id="tab-spotify" class="tab-panel">
      <div class="card">
        <!-- REEMPLAZA el src="..." con el enlace embed de tu playlist de Spotify -->
        <iframe class="spotify-frame" src="https://open.spotify.com/embed/playlist/37i9dQZF1DXcBWIGoYBM5M?utm_source=generator&theme=0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"></iframe>
      </div>
    </div>

  </div>

  <script>
    // 1. Cambiar de pestaña (ES5 compatible con iPad antiguo)
    function openTab(tabId, btnElement) {
      var panels = document.getElementsByClassName('tab-panel');
      var buttons = document.getElementsByClassName('tab-btn');
      var i;
      for (i = 0; i < panels.length; i++) {
        panels[i].className = 'tab-panel';
      }
      for (i = 0; i < buttons.length; i++) {
        buttons[i].className = 'tab-btn';
      }
      document.getElementById(tabId).className = 'tab-panel active';
      btnElement.className = 'tab-btn active';
    }

    // 2. Reloj y fecha
    function updateClock() {
      var now = new Date();
      var h = now.getHours();
      var m = now.getMinutes();
      if (h < 10) { h = '0' + h; }
      if (m < 10) { m = '0' + m; }
      document.getElementById('time-display').innerHTML = h + ':' + m;

      var dias = ['Dom', 'Lun', 'Mar', 'Mié', 'Jue', 'Vie', 'Sáb'];
      var meses = ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun', 'Jul', 'Ago', 'Sep', 'Oct', 'Nov', 'Dic'];
      document.getElementById('date-display').innerHTML = dias[now.getDay()] + ' ' + now.getDate() + ' ' + meses[now.getMonth()];
    }
    updateClock();
    setInterval(updateClock, 30000);

    // 3. Cargar noticias mediante RSS -> JSON (sin bloqueos en Safari antiguo)
    // Puedes cambiar el enlace RSS de RTVE/El País por el que prefieras
    function loadNews() {
      var rssUrl = 'https://api.rss2json.com/v1/api.json?rss_url=https%3A%2F%2Fe00-elmundo.uecdn.es%2Felmundo%2Frss%2Fportada.xml';
      var xhr = new XMLHttpRequest();
      xhr.open('GET', rssUrl, true);
      xhr.onreadystatechange = function() {
        if (xhr.readyState === 4) {
          var container = document.getElementById('news-container');
          if (xhr.status === 200) {
            try {
              var data = JSON.parse(xhr.responseText);
              if (data.items && data.items.length > 0) {
                var html = '<ul class="news-list">';
                var limit = Math.min(data.items.length, 10);
                for (var i = 0; i < limit; i++) {
                  var item = data.items[i];
                  html += '<li class="news-item">';
                  html += '<a href="' + item.link + '" target="_blank">' + item.title + '</a>';
                  html += '<div class="news-meta">' + (item.pubDate || '') + '</div>';
                  html += '</li>';
                }
                html += '</ul>';
                container.innerHTML = html;
                container.className = '';
                return;
              }
            } catch (e) {}
          }
          container.innerHTML = 'No se pudieron cargar las noticias. Pulsa "Actualizar".';
        }
      };
      xhr.send();
    }
    loadNews();

    // Auto-recarga del panel cada 30 minutos para mantener el calendario y noticias al día
    setTimeout(function() {
      location.reload();
    }, 1800000);
  </script>
</body>
</html>
