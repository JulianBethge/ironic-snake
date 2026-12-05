# Change Log

## [fix] Bug Fixes Session 1 (15.05.2026)

- **B1** `index.html` — Doppeltes `class`-Attribut auf `.sides`-Div gefixt (`class="sides" class="flex"` → `class="sides flex"`). `flex: 1` zu `.sides` in CSS hinzugefügt damit das Board zentriert bleibt.
- **B2** `main.js` — OK-Button Event Listener von `showSettings()` nach `setupHud()` verschoben. Verhindert dass bei jedem Pausieren ein neuer Listener gestapelt wird.
- **B5** `main.js` — Reihenfolge im Game Loop korrigiert: Richtung einlesen → Bewegen → Fruit-Collision → Status prüfen. Vorher wurde die Frucht mit 1-Tick-Verzögerung gefressen.

## [fix] Bug Fixes Session 2 (05.12.2026)

- **B3** `main.js` — `evaluateGameStatus` prüft die Niederlage nur noch per `else if`, wenn nicht gewonnen wurde. Vorher konnten Win und Loss im selben Tick beide auslösen (zwei Sounds, Meldung überschrieben).
- **B4** `main.css` — Feste `width: 100px` und `height: 100px` aus `.blur` entfernt. Segmente und Frucht behalten beim Game Over ihre Feldgröße.
- **B6** `index.html` / `main.js` — Anzeige startet mit „5%“ passend zum Slider. `Settings` setzt den Text beim Start zusätzlich über `updateVolumeDisplay()`, damit Anzeige und Startwert nicht wieder auseinanderlaufen.

## [refactor] Code-Qualität (05.12.2026)

- **Q1** `main.js` — `handleFruitCollision` nutzt `document.getElementById("score")` statt der impliziten globalen Variable `score`.
- **Q2** `main.js` — `detectSnakeCollision` nutzt `some()` statt `forEach` mit Flag.
- **Q3** `main.js` — Tastenlogik in `detectArrowKeys` zusammengefasst: Tasten werden über `KEY_DIRECTIONS` einer Richtung zugeordnet, eine Richtung wird gepuffert, wenn sie senkrecht zur vorherigen steht (max. 2 im Puffer). Verhalten unverändert (alle 1.470 Kombinationen aus letzter Richtung, Pufferinhalt und Taste gegen die alte Version geprüft).
