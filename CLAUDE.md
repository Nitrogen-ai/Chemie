
# Chemie — Unterrichtsmaterial

## Was hier liegt
- Interaktive Lern- und Übungsmaterialien als HTML.
- Gegliedert nach Schulstufe: SEK-I/, SEK-II/, darin nach Klassenstufe.

## Konventionen
- Sprache: Deutsch.
- HTML immer als einzelne, offline lauffähige Datei — keine CDN-Abhängigkeiten.
- Typst (.typ) für PDF-Dokumente, sobald welche dazukommen.
  Build-Ergebnisse (PDFs) gehören nach iCloud, nicht ins Repo.

## Öffentlich — Vorsicht
- Dieses Repo ist public. Keine Schüler-Klarnamen, Noten oder
  personenbezogenen Daten in Dateien oder Commit-Nachrichten.

## Umgezogen
Das Spektrometer-Projekt (`Spektrometer/`) lag hier bis 2026-08-30, liegt jetzt im Repo
`Nitrogen-ai/Jugend-Forscht` unter `spektrometer/` — inhaltlich ein Jugend-Forscht-Projekt.
Git-Historie bis zum Umzug bleibt hier in diesem Repo.

## Struktur SEK-II
- SEK-II/Leistungskurs/chemie-lk-kursplan.html — Kursübersicht LK. Seit 2026-10-03 mit realem
  Stundenverlauf je Einheit (`.verlauf`) und OHNE Links auf Lernpfade (Lernpfade bleiben als Dateien
  bestehen). Selbsteinschätzung: Schlüssel = Index + Textanfang der Kompetenz → Kompetenztexte und
  Reihenfolge nicht ändern; neue Kompetenzen mit `data-sa-key` (zählen nicht im Index).
  Seit 2026-12-09 ganz oben Abschnitt „Der Kurs auf einen Blick“: Feld A 16:9-Verlaufsbühne (1600×900, skaliert,
  Vollbild) + Kompetenzliste, Feld B LK/GK-Färbung (auch auf allen .competency), Feld C Experimente mit echten Stoffen.
  Daten im JSON `<script id="kursverlauf-daten">` (Sitzungen 00–27 mit Status done/next/plan, Ziel „Ich …“, Experimente,
  LK-Vertiefung; `spaeter.lk_qa` = data-qa-Präfixe der nur-LK-Kompetenzen nach Vergleich SchiC LK/GK). Keine Datumsangaben
  in Feld A. Neuer Sitzungsstand: nur `"s"` im JSON umstellen. Q2–Q4 werden aus den Semesterabschnitten gelesen.
  Direktlinks: #verlauf, #kompetenzen, #experimente, ?lk. Das JSON ist auch Quelle für die Q1-Rückmeldung der Notenzentrale.
- SEK-II/Leistungskurs/Q1/ — Lernpfade lernpfad-q1-01, 02, 04…09 (nicht mehr verlinkt).
  Lernpfad 03 Organik samt organik-build am 2026-10-03 entfernt (nicht mehr benötigt, in der Git-Historie).
- SEK-II/Leistungskurs/Q1/q1-NN-vertiefung-*.html + q1-vertiefung-und-hilfen.html (Übersicht) — Web-Fassungen
  „Vertiefung und Hilfen“ je Sitzung, verlinkt per QR-Code unten rechts auf den Aufgabenblättern. 01–09, 11 und 12 werden von
  `Q1/_Werkzeuge/hilfenseiten/build.py` (iCloud) erzeugt → dort ändern, nicht im HTML; 10 ist handgeschrieben.
  Ohne Lösungen (nur gestufte Hilfen und Vertiefungsaufgaben). URLs nicht umbenennen: sie stehen gedruckt in den QR-Codes.
- SEK-II/Leistungskurs/Q1/escape-game-q1-12-akte-e920.html — Laborterminal zum Escape Game Sitzung 12, Codes nur als Hash; Quelle in iCloud (12 …/Version 1/Werkzeuge/build_terminal.py).
- SEK-II/Leistungskurs/Q1/miniforschung-weihnachtsmarkt.html — Miniforschungsbericht zum Weihnachtsmarktbeitrag
  (Drei-Folien-Template wie Exkurs Masterarbeit Sitzung 07, Forschungsideen je Produkt). Handgeschrieben.
  Verlinkt auf laborjournal.html?vorlage=weihnachtsmarkt (Vorlage WEIHNACHTSMARKT; im LK öffnet der Direktlink
  einen vorhandenen Entwurf dieser Vorlage, statt wie in SEK-I nachzufragen).
- SEK-II/Leistungskurs/laborjournal.html — elektronisches Laborjournal (ELN):
  Speicherung in IndexedDB, Export .html/.zip (eigener ZIP-Code, Deflate-Lesen
  über DecompressionStream), Import beider Formate. Keine Schülerdaten im Repo.
  Fotos: kompakte Fassung (max. 1200 px) für Ansicht/.html/PDF, Original als `orig` in IndexedDB
  und nur in der ZIP; ZIP-Import erzeugt die kompakte Fassung neu. SEK-I/Klasse-9/laborjournal.html
  teilt diesen Code – Änderungen an beiden vornehmen.

## Was hier NIE hineingehört
- PDFs und Musterlösungen (die .gitignore blockt *.pdf).
- Typst-Quellen mit LOESUNG-Flag: eine Quelle, die per Schalter
  zwischen Lücken- und Lösungsfassung wechselt — die Lösungen
  stehen darin im Klartext. Solche Dateien bleiben in iCloud.
- Aufgabenblätter, Mitschriften, Rohmaterial → iCloud.

## Sprachregel: Lernen statt Arbeit
Bei Schülerinnen und Schülern nie „Arbeit“, „arbeiten“, „Arbeitsauftrag“, „Arbeitsblatt“ o. Ä. schreiben, sondern stets „lernen“, „Lernauftrag“, „Lernleistung“, „Lernfortschritte“, „Lernmaterial“ usw. (Nutzerwunsch, 21.12.2026). Gilt für alle Texte an oder über Lernende: Anschreiben, Lernpfade, Aufgabenblätter, Formulare, Feedback-Mails.
