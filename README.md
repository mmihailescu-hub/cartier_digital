# WebGIS - Cartier Digital (OpenLayers)

Aplicație WebGIS interactivă construită cu **OpenLayers** pentru vizualizarea și analiza spațială a clădirilor și rețelei stradale din date OpenStreetMap (exportate în format GeoJSON).

## Funcționalități principale

* **Hartă de fundal:** Integrare OpenStreetMap (OSM) cu centrare automată pe extinderea datelor încărcate.
* **Stilizare Choropleth (Clădiri):** Clasificare vizuală în 3 trepte de culoare (verde-albastru) în funcție de numărul estimat de locuitori (`nr_locuitori`).
* **Stilizare Rețea Stradală:** Reprezentare graduală (culoare și grosime) în funcție de capacitatea de trafic (`capacitate_trafic` / tipul de drum `highway`).
* **Interactivitate (Hover Pop-up):** Afișarea dinamică a atributelor (denumire, număr de locuitori, capacitate de trafic) la trecerea cursorului peste elementele vectoriale.

## Structura proiectului

```text
.
├── index.html              # Pagina principală HTML și încărcarea bibliotecii OpenLayers
├── style.css               # Stilizarea interfeței hărții și a ferestrei pop-up
├── main.js                 # Logica OpenLayers, stilizarea straturilor și interactivitatea
├── osm_buildings.geojson   # Stratul vectorial cu poligoanele clădirilor
├── osm_roads.geojson       # Stratul vectorial cu rețeaua de drumuri
├── .gitignore              # Fișierele ignorate de Git
└── README.md               # Documentația proiectului
```

## Rulare locală

Din cauza politicilor de securitate ale browserelor (CORS), fișierele `.geojson` nu pot fi încărcate direct prin deschiderea fișierului `index.html` cu dublu-click (`file://`). Pentru testare locală, pornește un server HTTP local în folderul proiectului:

* **Cu Python:**

  ```bash
  python -m http.server 8000
  ```

  Apoi accesează `http://localhost:8000` în browser.

* **Cu VS Code:** Instalează extensia **Live Server**, dă click dreapta pe `index.html` și alege **Open with Live Server**.

## Publicare pe GitHub Pages

1. Încarcă toate fișierele într-un repository public pe GitHub.
2. Accesează **Settings** → **Pages** în repository.
3. La secțiunea **Build and deployment** → **Branch**, selectează ramura `main` și folderul `/ (root)`, apoi apasă **Save**.
4. După câteva momente, aplicația WebGIS va fi disponibilă public la adresa generată de GitHub Pages.