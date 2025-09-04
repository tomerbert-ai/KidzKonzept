# Kidz Konzept – Mini-Website (editierbar)

Dies ist eine **fertige, manuell bearbeitbare** Landingpage für „Mein Zukunftsplan“.
Du kannst die Dateien auf jeden Hoster laden (z. B. All-Inkl, Netlify, Uberspace) – oder lokal öffnen.

## Struktur
- `index.html` – Inhalt/Markup der Seite
- `styles.css` – Farben/Abstände/Schriften
- `assets/` – Platzhalter-Bilder & Icons

## Wichtige Stellen zum Anpassen
1) **WhatsApp-Link ändern**  
   Suche in `index.html` nach `wa.me/4915175448718` und ersetze bei Bedarf die Nummer.

2) **Bilder ersetzen**  
   - Ersetze `assets/hero.svg` und `assets/family.svg` durch eigene Fotos (gleichnamig lassen oder Pfad im HTML anpassen).
   - Du kannst auch JPG/PNG nutzen – achte dann auf den Pfad.

3) **Farben (Rot/Gold/Weiß)**  
   In `styles.css` definieren die Variablen im `:root`-Block die Farben:
   ```css
   --red: #B10000;
   --gold: #D4AF37;
   --gold-2: #F2D16D;
   --ink: #161616;
   --bg: #FFFFFF;
   ```

4) **Texte**  
   - Überschrift/Subline im `header.hero`
   - Benefits/FAQ im `<main>`
   - Footer-Hinweis

## Lokale Vorschau
- Doppelklick auf `index.html` (öffnet im Browser).
- Für saubere Pfade empfiehlt sich ein kleiner lokaler Server (optional).

## Hosten
- Alle Dateien als ZIP auf deinen Webspace laden.
- Achte darauf, dass die Ordnerstruktur erhalten bleibt.

Viel Erfolg & gute Conversions! 🚀
