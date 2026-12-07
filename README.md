# 🌿 First me, then To-do

Ein einfacher Planer, bei dem du zuerst achtsam mit dir bist und dann deine To-dos erledigst.

> Mir ist wichtig, dass wir in Frieden leben und mit uns selbst zufrieden sind – auch wenn nicht immer alles Friede, Freude, Eierkuchen ist.

**Live-Version:** https://firstme-then-todo.github.io
**Modul:** Programmieren mit KI, TH Mannheim, WS 2026/27
**Autorin / Matrikelnummer:** (bei der Abgabe angegeben)

---

## Programmbeschreibung

Viele Menschen funktionieren den ganzen Tag nur noch für andere: Arbeit, Haushalt, Familie. Am Abend haben sie das Gefühl, „nichts geschafft“ und nichts für sich getan zu haben.

„First me, then To-do“ macht sichtbar, was man an einem Tag alles getan hat – für sich selbst und für andere. Die App würdigt jeden Schritt, egal wie klein, und zeigt nie, was fehlt. Leitidee: **Schon winzige Schritte machen über die Zeit einen großen Unterschied.**

### Funktionen

- **Willkommensbildschirm:** kurze Erklärung, Sprache (Deutsch/Englisch), Name, Anrede (weiblich/männlich/divers/keine Angabe) und Bildauswahl
- **Persönliche Begrüßung** passend zur Tageszeit, mit Datum und Uhrzeit
- **🌿 Für mich:** Pillen zum Antippen (z. B. Wasser getrunken, Gelernt, Sport gemacht). Über „Mehr Ideen“ weitere Gruppen: *Ganz klein*, *Mit Herz*, *Körper & Kopf*, *Aktiv & kreativ* – jede Pille mit eigenem, warmem Lob
- **🍃 Für andere & drumherum:** z. B. Gekocht, Kinder versorgt, Tier versorgt, Etwas für die Umwelt. Freiwillig: *Für wen oder was?* (Familie, Kinder, Eltern, Freunde, fremde Menschen, Natur & Umwelt, Tiere)
- **🌱 Eigene Einträge:** bis zu 10 pro Bereich, erscheinen ganz oben, dauerhaft gespeichert
- **💚 Dein Tag:** Rückblick-Satz, der zeigt, wie viel man heute getan hat – nie, was fehlt
- **💛 Dankbarkeit (freiwillig):** Pillen zum Antippen (Familie, Gesundheit, Sonne …) oder freier Satz
- **📝 To-do-Liste:** öffnet sich erst, wenn man etwas für sich getan hat (Notausgang „Heute ist es dringend“), maximal 5 Aufgaben
- **📖 Deine Woche:** Tabelle der letzten 7 Tage ohne Bewertung – Tage ohne Einträge heißen „Ruhetag – auch das ist okay“
- **🎨 Fortschrittsbild:** Der Hintergrund ist anfangs verträumt und verschwommen und wird mit jedem Schritt klarer und leuchtender (sanfter Kino-Zoom)
- **📷 Hintergründe:** eigene Fotos der Autorin, eigenes Foto vom Gerät (bleibt nur lokal) oder gemalt (Dämmerung, Sternenhimmel)
- **🌍 Zweisprachig:** Deutsch und Englisch
- **💾 Speichern:** alles im Browser; ein neuer Tag startet frisch, eigene Einträge und offene To-dos bleiben

### Grundsätze

- So einfach, dass jeder sie ohne Anleitung bedienen kann
- Nur positive Rückmeldungen, kein Druck, kein Vergleichen
- **Sprach-Leitlinie:** ausschließlich positive, wertschätzende Sprache – keine abwertenden oder beleidigenden Wörter, keine Kritik
- Ruhiges, dezentes Design mit Natur-Akzenten, das alle anspricht
- Privat: keine Anmeldung, keine Cloud – alle Daten bleiben auf dem eigenen Gerät
- Kostenlos, ohne Werbung, Open Source

### Zielgruppe

Alle Menschen – jung und alt, Lernende und Lehrende, Familien, Gesunde und Kranke, Zufriedene und Menschen, denen es gerade nicht gut geht. Erreicht wird das durch einfache Bedienung, persönliche Auswahl und eine durchweg positive, warme Sprache.

### Technik

Eine einzige HTML-Seite mit HTML, CSS und JavaScript, veröffentlicht über GitHub Pages.
- Speicherung über `localStorage` im Browser
- Texte beider Sprachen in einer Übersetzungsliste (`TEXTE`)
- Designs über CSS-Variablen, Hintergründe mit CSS-Farbverläufen bzw. eigenen Fotos
- Fortschrittseffekt über CSS-Filter (`blur`, `saturate`, `sepia`, `brightness`)
- Eigene Fotos werden per `canvas` verkleinert und lokal gespeichert

---

## Warum diese App – auch in Zeiten von KI?

KI kann heute vieles: Fragen beantworten, motivieren, sogar loben. Trotzdem ersetzt sie „First me, then To-do“ nicht:

- **Kein Formulieren nötig:** Statt etwas einzutippen, tippt man nur Pillen an – in 30 Sekunden fertig, auch abends müde.
- **Ein festes Ritual statt eines Gesprächs:** Jeden Tag derselbe ruhige Ort, dieselbe Frage. Das gibt Halt.
- **Eigene Taten statt fremdem Lob:** Die App zeigt, was man selbst getan hat, und das Bild wird mit jedem Schritt klarer. Das ist ein Beweis, kein Kompliment.
- **Privat:** Kein Konto, keine Cloud, keine Firma. Alle Daten bleiben auf dem eigenen Gerät.
- **Für alle zugänglich:** Auch für Kinder, Ältere und Menschen, die keine KI nutzen möchten.
- **Sie lässt los:** Die App hält niemanden fest, sondern schickt zurück ins echte Leben.
- **Von einem Menschen gemacht:** Entstanden aus eigener Erfahrung, nicht aus einem Algorithmus.

> KI ist ein Werkzeug für alles Mögliche. Diese App ist ein liebevoller Ort für genau eine Sache: dich selbst nicht zu vergessen.

---

## Entwicklungsschritte

1. GitHub-Repository angelegt (öffentlich, README, Lizenz GNU GPLv3)
2. HTML-Grundgerüst selbst Zeile für Zeile eingetippt (DOCTYPE, head, body, Überschrift)
3. Seite über GitHub Pages online gestellt
4. CSS ergänzt: ruhige Farben und erste Kacheln
5. JavaScript ergänzt: Kacheln werden beim Antippen markiert, Lob und Zähler erscheinen
6. To-do-Liste ergänzt: gesperrt, bis man etwas für sich getan hat; Notausgang; max. 5 Aufgaben
7. Layout überarbeitet: Karten nebeneinander (am Handy untereinander)
8. Farben auf gedämpfte Naturtöne umgestellt, damit die App alle anspricht
9. Zwei Bereiche „Für mich“ und „Für andere & drumherum“, Tagesrückblick, Begrüßung mit Namen, Speichern mit `localStorage`
10. Auswahl „Für wen?“ ergänzt (Familie, Kinder, Eltern, Freunde, fremde Menschen)
11. „Mehr Ideen“ mit Gruppen und eigenen Lob-Sätzen pro Pille
12. „Gelernt“ zu „Für mich“ verschoben – Lernen ist Selbstfürsorge
13. Moderner Look: Milchglas-Karten, schlanke Pillen ohne Emojis, mehrere Designs zum Testen
14. Eigene Fotos der Autorin hochgeladen (Ordner `Bilder`) und als Hintergrund-Galerie eingebaut
15. Hintergrund-Effekt „Vom Traum zur Klarheit“ mit sanftem Kino-Zoom; eigenes Foto als Standard
16. Neue Gewichtung: „Für mich“ und „Dein Tag“ groß, „Für andere“ und „To-dos“ kleiner
17. Eigene Einträge (bis zu 10 pro Bereich), dauerhaft gespeichert, mit × entfernbar
18. Natur-Akzente: gezeichnete Zweige (SVG) in den Ecken, kleine Natur-Zeichen in den Pillen
19. Link ohne persönlichen Namen: Organisation `firstme-then-todo`, Repository umbenannt in `firstme-then-todo.github.io`
20. Willkommensbildschirm mit Erklärung, Name, Anrede und Bildauswahl
21. Datum und Uhrzeit in der Kopfzeile
22. Wochen-Rückblick als Tabelle ohne Bewertung (Ruhetage), inkl. Dankbarkeit
23. Freiwillige Dankbarkeit in „Dein Tag“, mit Pillen zum Antippen
24. „Natur & Umwelt“ und „Tiere“; neue Pillen für alle (Sport, Ein Spiel gespielt, Etwas gebaut, Tier versorgt …); sanfte und kraftvolle Lob-Sätze je nach Anrede
25. Leitidee „kleine Schritte“ in Texten verankert
26. Zweisprachig (Deutsch/Englisch) mit Übersetzungsliste
27. Eigenes Foto vom Gerät als Hintergrund (verkleinert, nur lokal gespeichert)
28. Hintergrund-Auswahl aufgeräumt (eigene Fotos, eigenes Foto, Dämmerung, Sternenhimmel); „Herbstallee“ entfernt; „Gezockt“ ersetzt durch „Ein Spiel gespielt“
29. Dankbarkeit: Zusätzlich zum Textfeld gibt es anklickbare Kacheln (z. B. Familie, Gesundheit, Freunde, Sonne, Ruhe), damit man nicht immer schreiben muss.
30. Eigene Reihenfolge: Über „↕ Reihenfolge ändern“ kann jede Person ihre Kacheln selbst sortieren. Die Reihenfolge wird gespeichert, und es gibt keine automatische Sortierung, die Druck erzeugt.
31. „Hilfe & Notruf“ im Fußbereich: kostenlose Nummern (112, Telefonseelsorge, Nummer gegen Kummer, Elterntelefon) und der Hinweis, dass die App keine Therapie und keine ärztliche Beratung ersetzt.
32. Akku-Anzeige „Dein Akku“: Sie füllt sich mit jedem Moment für mich (nach 5 Momenten 100 %), dazu ein motivierender Text. So wird der Nutzen der App greifbarer.
33. Wochen-Bilanz „Deine Top 3 diese Woche“ unter der Wochentabelle: zeigt, was ich in den letzten 7 Tagen am häufigsten angetippt habe.
34. Angetippte Kacheln leuchten kurz auf, damit man sieht, dass etwas passiert.
35. Foto „Abend am Meer“ aus der Auswahl entfernt.
36. Fehlersuche: Durch das Einfügen ganzer Dateien waren ältere Ergänzungen (Hilfe & Notruf, eigene Reihenfolge) verloren gegangen, außerdem verhinderte ein doppeltes Anführungszeichen, dass die Seite lädt. Mit KI gefunden und behoben.
37. Controller-Emoji bei „Ein Spiel gespielt 🎮“ ergänzt.
38. Texte angepasst: „Für andere & die Welt“ statt „drumherum“, „Mitmenschen“ statt „Fremde Menschen“.
39. Im Fußbereich Name und Bildnachweis ergänzt: „Alle Fotos: © Rabiye Saygili (eigene Aufnahmen)“ und „© 2026 Rabiye Saygili · Studienprojekt TH Mannheim · Open Source (GPLv3)“.
40. Selbst eingetragene Momente zählen sofort für den heutigen Tag (Akku, Woche, Top 3), ohne sie extra antippen zu müssen.
41. Freiwilliges Gedanken-Feld „Kopf frei machen“ unter den To-dos: zum Aufschreiben von Ideen, Terminen und Sorgen. Es speichert automatisch, wird nicht täglich zurückgesetzt und bleibt nur auf dem eigenen Gerät.
42. Statt des Titels steht oben bei jedem Öffnen ein neuer Spruch: alte Lebensweisheiten (Laozi, Seneca, Rousseau, Sprichwörter – gemeinfrei) und selbst geschriebene Motivationssätze. Der App-Name bleibt klein darüber stehen.

---

## Verwendete Prompts (Claude, sinngemäß)

1. „Ich möchte eine Webseite entwickeln, in der man notieren kann, was man für sich getan hat – Selbstliebe, Me-Time, und auch to dos erstellt und trotzdem Aufgaben und Haushalt zu schaffen. Wie erstelle ich eine Webseite und wie gehe ich vor?“ z.B. soll die Seite helfen, dass man auch sieht, dass kleine Schritte sichtbar und wertvoll sind. 
2. „Die Achtsamkeit soll im Vordergrund stehen.“
3. „Die App soll so simpel sein, dass jeder sie bedienen kann, auch ältere Menschen und auch Menschen, die sich mit Technik nicht auskennen.“
4. „Bevor man die To-do-Liste macht, soll man erst etwas für sich tun.“
5. „Gib Tipps, was man für sich tun kann, wenn man keine Idee hat.“
6. „Wie könnte ich meine App nennen?“
7. „Wie fangen wir an?“ (Schritt-für-Schritt-Anleitung für GitHub und HTML)
8. „Gib mir den Code nicht gleich vor sondern wir gehen einzeln den Code durch und du erklärst mir, was geschieht.“
9. „Als Nächstes die To-do-Liste.“
10. „Mir fehlen Farben und Überblick, alles soll auf den Bildschirm passen.“
11. „Die Farben sollen auch männliche User ansprechen, nicht knallig oder grell.“
12. „Ich möchte das Projekt ergänzen: speichern, Name, zwei Bereiche.“
13. „Eine Auswahl, für wen man etwas macht: Familie, Kinder, Eltern, Freunde, Fremde.“
14. „Lass uns die Liste mit der Achtsamkeit erweitern.“
15. „Arbeiten und Lernen sollen getrennt sein – Lernen ist etwas für sich tun.“
16. „Die App soll weder zu einfach noch zu kindisch wirken.“ / „Zu hell und zu einfach.“
17. „Kacheln kleiner, ohne Emojis.“
18. „Wie kann ich meine Fotos hochladen?“ / „Den Hintergrund mit eigenen Bildern gestalten.“
19. „Der Hintergrund wirkt mit den Grautönen langweilig, bitte anspruchsvoller.“
20. „Nicht alles gleich groß – im Vordergrund das Erst-ich und der Tatenspruch.“
21. „Es soll ein Eingabefeld geben, falls die Auswahl nicht anspricht.“
22. „Entspannte Bilder statt Emojis – Zweige, Blätter.“
23. „Ich möchte nicht, dass mein Name im Link steht – der Link soll first me then to do heißen.“
24. „Datum und Uhrzeit und eine Rückblick-Tabelle ohne Bewertung, nur motivierend.“
25. „Für Natur, Umwelt und Tiere auch.“ / „alle User ansprechen evtl. ergänzende Tools“
26. „Die App soll zwischen weiblich, männlich und divers unterscheiden.“
27. „Beim ersten Öffnen soll mehr stehen als nur der Name.“
28. „Dankbarkeitseingabe, aber freiwillig.“ / „Bei der Dankbarkeit auch anklickbare Kacheln.“
29. „Die Seite soll helfen, auch ganz kleine Schritte wertvoll zu sehen.“
30. „Deutsch und Englisch als Sprache.“
31. „Kann man auch selbst ein Foto vom eigenen Rechner hochladen?“
32. „Keine unschönen oder beleidigenden Wörter, nur positiv eingestellt.“
33. „README aktualisiert.“
34.  „Kacheln, die angetippt werden, sollen oben erscheinen, also keine feste Reihenfolge.“ – „Es soll veränderbar sein, wenn ich z. B. nicht lerne, sollte es nicht oben erscheinen.“ – „Ich möchte als User meine eigene Reihenfolge haben.“
35. „Nicht vergessen, noch bei Hilfe eine Notrufnummer angeben. Es soll ja keine Therapie ersetzen. Falls jemand sich wirklich mental nicht wohl fühlt und alleine ist.“
36. „Meinen Namen unten stehen haben.“ – „Fotos sind von mir.“
47. „Statt ‚drumherum und Statt ‚Fremde Menschen‘ etwas anderes, wie Umfeld oder was anderes, Mitmenschen oder ähnliches.“
48. - Eine Zeile für Gedanken haben, freiwillig wie Brainstorming, um den Kopf freier zu bekommen, dass es da steht und nicht mehr im Kopf.
49. - „Anstelle ‚First me, then To-do‘ möchte ich einen schönen motivierenden Spruch oben stehen haben, jedes Mal ein neuer, am besten Lebensweisheiten oder Motivationssprüche.“
---

## Geplante Erweiterungen

- Lockerer Ton / Jugendsprache als Auswahl (nur freundliche Ausdrücke)
- Abendmodus: „Das habe ich heute geschafft“ und max. 3 Punkte für morgen
- Knopf „Ich habe keine Idee“ mit Tipps in kleinen Schritten
- Täglicher Satz zum Selbstwert
- Nachricht an sich selbst, die an einem anderen Tag wieder auftaucht
- Tageszusammenfassung optional mit einem lieben Menschen teilen
- Stufen: Kind / Ohne Schnickschnack / Fortgeschritten
- Persönlicher Text „Über diese App“ von der Autorin
- Dezenter Hinweis auf die Telefonseelsorge (0800 111 0 111)
- Weitere Sprachen (z. B. Türkisch, Spanisch, Fransözisch)
- Daten sichern und auf ein anderes Gerät übertragen
- Installierbare App, auch offline (PWA)
- Spruch des Tages: Beim Öffnen erscheint jeden Tag ein anderer selbst geschriebener, positiver Satz (Deutsch und Englisch)

---

## Erfahrungsbericht

**Was gut lief:**
- Ich habe meine erste Webseite gebaut und online gestellt, obwohl ich vorher noch nie eine erstellt hatte.
- Die Webseite erfüllt meine Anforderungen, so wie ich selbst als User die nutzen würde.
- Ich konnte einige meiner Urlaubsfotos als Hintergrund verwenden. Dadurch ist die Seite persönlich geworden und rechtlich sauber.
- Die Seite ist in kurzer Zeit gewachsen: von einer einfachen Liste zu einer App mit Willkommensbildschirm, Akku, Wochenrückblick, Dankbarkeit, eigener Reihenfolge und zwei Sprachen.
- Fehler konnte ich mit Hilfe der KI schnell finden und beheben, zum Beispiel ein falsches Anführungszeichen oder einen falschen Ordnernamen.
- Die Seite funktioniert am Laptop und am Handy und bleibt privat, weil alle Daten nur auf dem eigenen Gerät gespeichert werden.

**Was schwierig war:**
- Die vielen einzelnen Schritte so einzubauen, dass die Seite am Ende schöner und professioneller aussieht und nicht wie ein Flickenteppich.
- Meine eigenen Ansprüche: Ich wollte, dass die Webseite sehr viel kann, und musste lernen, mich auf das Wichtigste zu beschränken.
- Zweifel, ob die Webseite überhaupt genutzt wird und ob sie wirklich einen Nutzen hat.
- Die Frage, ob die Seite alle anspricht – jung und alt, Frauen und Männer – und ob sie motiviert, sie auch langfristig zu nutzen.
- Beim Wechsel zwischen kompletten Dateien und kleinen Ergänzungen sind ältere Änderungen verloren gegangen, und ein einziges Anführungszeichen zu viel hat die ganze Seite lahmgelegt. Daraus habe ich gelernt, nach jeder Änderung die Live-Seite zu prüfen.
  
**Was ich gelernt habe:**
- Mir ist bewusst geworden, wie anspruchsvoll Programmieren ist und wie viel Arbeit in einer scheinbar einfachen Webseite steckt.
- Mit KI geht vieles schneller und leichter. Ohne diese Unterstützung wäre es mir aber nicht möglich gewesen, in so kurzer Zeit so viel entstehen zu lassen. Gleichzeitig habe ich gemerkt, dass die KI nur so gut hilft, wie ich meine Wünsche klar beschreibe.
- Der größte Teil der Arbeit war das **Denken**, nicht das Tippen. Ich musste mich immer wieder fragen:
  - *Wer nutzt die App?* Junge und alte Menschen, Frauen, Männer und diverse Menschen, Menschen mit wenig Technikwissen.
  - *Wie fühlt sich jemand dabei?* Die App soll entlasten, nicht unter Druck setzen. Deshalb gibt es kein „nichts geschafft“, sondern einen „Ruhetag“, keine Vergleiche und nur positive Sprache.
  - *Was ist wirklich wertvoll?* Auch ganz kleine Schritte wie Aufstehen oder ein Glas Wasser zählen. Kleine Schritte summieren sich.
  - *Was bleibt privat?* Alle Daten bleiben auf dem eigenen Gerät, ohne Anmeldung und ohne Werbung.
- Ich habe gelernt, eigene Entscheidungen zu treffen und zu begründen: zum Beispiel bei der Lizenz (GNU GPLv3), beim Namen der App, beim Link ohne meinen Namen, bei Farben, die alle ansprechen, und bei den Sprachen.
- Ich habe gemerkt, wie wichtig es ist, die App aus der Sicht der Nutzer zu betrachten und immer wieder zu testen, statt nur aus meiner eigenen Sicht zu denken.
- Die Ideen und Entscheidungen kamen von mir, die KI hat mir geholfen, sie umzusetzen. Diese Zusammenarbeit war für mich eine wertvolle neue Erfahrung.
- Ich habe gelernt, mit GitHub zu arbeiten: Dateien hochladen, Code bearbeiten, Änderungen speichern und die Seite online stellen. 

---

## Lizenz

Der Code steht unter der **GNU General Public License v3.0**.
Die Fotos im Ordner `Bilder` sind eigene Aufnahmen der Autorin und dürfen nur innerhalb dieser App verwendet werden.
