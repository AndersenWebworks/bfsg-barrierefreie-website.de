# Arbeitsregeln – bfsg-andersen.de (BFSG Webcheck)

Statische Landingpage für das gemeinsame BFSG-Angebot von Erik (Technik) und Annemarie (Sprache) unter Andersen Webworks.

## Quellen

- `docs/konzept.md`: einzige Quelle für Positionierung, Struktur und Preise.
- `docs/recherche.md`: belegte Rechtsangaben (Fristen, Bußgelder, Schwellen, Förderquoten).

## Technik

- Statisches HTML/CSS/JS, kein CMS, kein Build-Werkzeug.
- Deployment über GitHub Pages.
- Schriften selbst gehostet in `assets/fonts/`, keine Google Fonts (DSGVO).
- Struktur: `index.html`, `css/`, `assets/`, `ai/`, `barrierefreiheit/`.

## Verbindliche Regeln

- Die Seite muss selbst barrierefrei sein (WCAG 2.2 AA orientiert, manuell getestet), denn sie ist das Schaufenster des Angebots.
- Keine Aussage in der Erklärung zur Barrierefreiheit, die der Code nicht belegt.
- Jede Rechtsangabe gegen `docs/recherche.md` prüfen, keine erfundenen Zahlen.
- Sprache: Duden-Niveau, echte Umlaute, deutsche Anführungszeichen „…“, Halbgeviertstrich mit Leerzeichen, nie Geviertstrich. Annemarie liest Korrektur.
- BFSG fordert technische Barrierefreiheit, nicht Leichte Sprache (die verlangt nur die BITV 2.0 für die öffentliche Hand). Diese Abgrenzung nicht verwischen.
- Kein „zertifiziert“ und kein „compliant“; ehrlich formulieren: „WCAG-2.2-AA-orientiert und manuell getestet“.
- Kein Live-Versand: Das Kontaktformular wird nur vorbereitet, nichts automatisch abgesendet.
