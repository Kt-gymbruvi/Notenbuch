# Entscheidungen – Notenbuch

## 2026-12-23 – Jedes Lehrkraft-Konto hat auf dem Gerät einen eigenen Speicher (Zustimmung der Lehrkraft)
- **Grund:** Am selben PC überschrieb ein Notenbuch das andere auf dem Gerät, die zweite Lehrkraft bekam „Passwort falsch“, und mit dem Passwort der ersten konnte deren Notenbuch in das Konto der zweiten gelangen.
- **Speichernamen mit Kontokennung** (`speicherName()`); der bisherige Speicher bekommt einen Besitzer (localStorage `notenbuch-altbestand`): automatisch, wenn das Salz dem auf dem Server gleicht oder seit der Anmeldung gespeichert wurde, sonst nur über „Meinem Konto zuordnen“ mit Rückfrage. Tresorformat unverändert.
- **Beim Abmelden wird das Notenbuch nicht gelöscht:** Es ist verschlüsselt, und die automatischen Sicherungen gibt es nur auf dem Gerät. Es öffnet sich erst nach der Anmeldung mit dem richtigen Konto. Verworfen: mitlöschen wie Klassen und Tafeln.
- Abmelden gilt für die ganze Plattform (führt über `/Lehrraum/#/abmelden`).
- Anderes Salz auf dem Server und lokal nichts geändert: Der Server-Stand gilt (behebt falsches „Passwort falsch“).

## 2026-12-15 – Stundenpläne mit „gültig ab“ und Vorgänger (SPEC-auszug-namen-v2 im Lehrraum-Repo, Entscheidungen der Lehrkraft)
- Aktueller und höchstens ein kommender Plan mit Datum (Halbjahreswechsel); vergangene des Schuljahrs nur im Auszug, damit Startseite und Lehrraum jedes Datum gleich rechnen. Verworfen: Überschreiben wie bisher, beliebiger Verlauf in der Oberfläche.
- „Als neues Halbjahr kopieren“ merkt `vorgaenger` und hängt aktuellen **und** kommenden Plan um (abweichend vom ersten SPEC-Entwurf „nur den kommenden“: sonst wäre die alte, gleich archivierte Lerngruppe bis zum Wechsel aus dem Plan verschwunden).

## 2026-12-04 – Stundenplan im Auszug für die Startseite
- Die Namensliste für die Tafel (Art „namen“) enthält zusätzlich `stundenplan`: `stunden` (von/bis je Doppelstunde) und `plan` (Schlüssel „Mo-0“, „Mo-0@g“, „Mo-0@u“ → Kennung einer aktiven Lerngruppe oder '__none'). Keine Räume, keine Notizen, keine Noten. Damit hebt die Startseite in „Meine Klassen“ die laufende Klasse hervor, ohne das Notenbuch zu entschlüsseln. Schema/Version bleiben `notenbuch/namen` 1; die Tafel übernimmt nur `klassen` und übergeht das Feld. Nur mit der Freigabe „Lerngruppen und Namen für die Tafel“ (Text der Einstellung ergänzt).

## 2026-11-25 – Abgleich führt zusammen, Noten verschwinden nicht ungefragt (Wunsch der Lehrkraft)
- **Ursache verschwundener Noten:** Sperren speicherte immer und markierte so auch einen unveränderten, veralteten Stand als „geändert“. Beim nächsten Öffnen wurde dieser statt des neueren Server-Stands geladen, und die Konfliktfrage bot „Version dieses Geräts“ als hervorgehobenen Knopf an. Damit wurden die Noten des anderen Geräts überschrieben.
- **Nur echte Änderungen zählen:** `doSave()` vergleicht mit dem zuletzt verschlüsselten Stand (`GESPEICHERT`) und tut ohne Änderung nichts.
- **Zusammenführen statt wählen:** Haben beide Geräte geändert, wird Eintrag für Eintrag zusammengeführt (`Core.zusammenfuehren`, Dreiwege mit dem zuletzt abgeglichenen Stand). Dieser liegt verschlüsselt in IndexedDB `notenbuch-basis`; fehlt er, wird nichts gelöscht. „Geändert gegen gelöscht“ behält die Änderung. Noten aus Arbeiten werden danach neu gebildet, Schüler/innen mit Noten nicht entfernt. Rückfrage nur bei echten Widersprüchen, mit Angabe der Stellen; „Werte vom anderen Gerät“ ist hervorgehoben.
- **Schutzregel:** Würden beim Abgleich oder beim Öffnen eines neueren Server-Stands Noten verschwinden, fragt das Notenbuch je Lerngruppe nach („Noten behalten“ hervorgehoben). Behalten stellt alles Entfernte wieder her und schickt es an den Server.
- Tresorformat unverändert. Automatische Sicherungen: 30 statt 15 (vor jedem Zusammenführen zwei).
- Noch offen (Idee 5): Verlauf auf dem Server (eigene Tabelle, braucht Migration).

## 2026-11-15 – Passwort bei jedem Öffnen (Wunsch der Lehrkraft)
- **Das Notenbuch öffnet nicht mehr mit dem Schlüsselbund**, sondern fragt bei jedem Laden der Seite nach dem Passwort. Grund: Ein unbeaufsichtigtes, angemeldetes Gerät (z. B. am Pult) soll Schülerinnen und Schülern keinen Zugriff auf Noten geben.
- Kommt die Seite über „Zurück“ noch entsperrt aus dem Browser-Zwischenspeicher, sperrt sie sich sofort (`pageshow` mit `persisted`).
- Der Bund wird weiterhin angelegt (beim Entsperren usw.), damit Tafel und „Meine Klassen“ ohne Rückfrage öffnen – dort stehen nur Namen, keine Noten. `oeffneMitBund()` bleibt ungenutzt stehen.
- Verworfen (vorerst): Zeitsperre bei Untätigkeit – erst auf Wunsch.

## 2026-11-15 – Arbeiten unter Erfassen (Wunsch der Lehrkraft)
- Arbeiten und Tests werden dort bepunktet, also erfasst: in der Spalte unter Erfassen (nach „Note für Gruppe“), auf dem Handy als fünfter Knopf der Werkzeugreihe im Reiter Klasse. Im Überblick steht es nicht mehr.

## 2026-11-15 – Aussehen wie die Tafel (Wunsch der Lehrkraft)
- **Gleiche Farben wie Tafel und Startseite** (`gemeinsam/tokens.css`, `Lehrraum/src/index.css`): helle, kühle Flächen, Dunkelblau als Farbe des Gewählten (dunkler Modus: Türkis), Türkis als Fokus. Gelb nur noch für Hinweise (vergangener Tag, Stundenende, Planung).
- **Kopfzeile und Reiterleiste als Glas** statt dunkelblauer Balken; Klassenkopf in der Spalte hell.
- **Systemschrift statt Atkinson Hyperlegible**, wie in der Tafel (wirkt auf Apple-Geräten wie eine Apple-App). Die Schriftdateien bleiben in `schriften/`, werden aber nicht mehr geladen.
- **Symbole als SVG statt Emojis** in Spalte, Werkzeugreihe und Listen-Kennzeichen (Sportarten behalten ihre Emojis).
- **Hell/dunkel gemeinsam:** Das Notenbuch liest die Auswahl `lehrraum-design` (gleiche Herkunft wie Startseite und Tafel) und nutzt `data-design` statt des alten, nie gesetzten `data-theme`.

## 2026-11-15 – Handy: vier Reiter (Bedienung Etappe 6)
- **Plan · Klasse · Überblick · Mehr.** Klasse = Werkzeugreihe (Lehrstoff, Zufall, Liste, Gruppe), Datum, waagerecht scrollbare Modusleiste (bleibt beim Scrollen oben), Namensliste.
- **Überblick mit Unterreitern** Noten · Fehlzeiten · Arbeiten · (Sport) · (AV/SV) · Beobachtungen; der Reiter öffnet den zuletzt gesehenen Unterreiter. AV/SV und Beobachtungen wie in der iPad-Spalte, damit beide Geräte gleich gegliedert sind.
- **Mehr** auf allen Geräten nur noch klassenübergreifend.

## 2026-11-14 – Gemeinsamer Schlüsselbund, keine Zeitsperre (Tafel-SPEC Etappe B)
- Das Passwort gilt einmal je Gerät für Notenbuch, Tafel und Startseite; abgelegt wird nur ein nicht exportierbarer PBKDF2-Grundschlüssel (IndexedDB `lehrraum-schluessel`). Tresorformat unverändert. Die Zeitsperre entfällt auf Wunsch der Lehrkraft; gesperrt wird bewusst („Auf diesem Gerät sperren“) oder durch Abmelden. Begründung ausführlich in `../Lehrraum/docs/DECISIONS.md`.

## 2026-11-14 – Namensliste für die Tafel (Etappe 2)
- **Eigene Liste statt Zugriff aufs Notenbuch:** Die Tafel soll nie Noten sehen; sie bekommt nur, was sie für Zufall und Gruppen braucht.
- **Gleiches Passwort, eigenes Salz:** ein Passwort für die Lehrkraft, aber ein anderer Schlüssel. Wer die Namensliste entschlüsselt, kann damit das Notenbuch nicht öffnen. Das Salz liegt im (verschlüsselten) Notenbuch, damit alle Geräte dasselbe verwenden und die Tafel nicht immer wieder nach dem Passwort fragt.
- **Immer ganz neu gebildet, neuester Stand gewinnt:** Die Liste wird aus dem Notenbuch abgeleitet, daher keine Rückfrage bei gleichzeitigem Speichern.
- **Standard: freigegeben**, abschaltbar unter Mehr → Daten (dann wird sie auf dem Server gelöscht).

## 2026-11-14 – Umzug vom Claude-Artefakt auf die Plattform (Etappe 1)
- **Warum:** Die Tafel (Lehrraum) soll die Klassen und Namen aus dem Notenbuch automatisch bekommen. Ein Artefakt auf claude.ai und eine Seite auf kt-gymbruvi.github.io können ihre Speicher nicht gegenseitig lesen. Entschieden von der Lehrkraft am 14.11.2026, mit demselben Passwort für Notenbuch und Namen.
- **Eigenes Repo `Notenbuch`**, reines HTML ohne Build – so bleibt die Einzeldatei des Artefakts erhalten und lässt sich weiter pflegen.
- **Verschlüsselung unverändert** (PBKDF2 250 000 Runden, AES-256-GCM, Format von Backup und `nb_vault_v1` gleich). So lassen sich Backups aus dem Artefakt direkt einspielen.
- **Ein Tresor je Lehrkraft in `lr_tresore`** (statt Aufteilung in Stücke wie beim Claude-Speicher). Gespeichert wird über `lr_tresor_speichern` nur, wenn die erwartete Fassung noch stimmt – sonst Rückfrage wie bisher. Dieselbe Tabelle dient später für die Namensliste (`namen`) und die Lehrraum-Klassen (`klassen`).
- **Anmeldung mit supabase-js** (im Repo), gleicher Speicherort wie Quizzo und Tafel – eine Anmeldung gilt überall. Ohne Anmeldung arbeitet das Notenbuch nur auf dem Gerät.
- **Änderungen anderer Geräte durch Nachsehen** (alle 30 s, beim Zurückkehren) statt Echtzeit-Kanal: einfacher, keine Freigabe der Tabelle für Echtzeit nötig.
- **Bibliotheken im Repo** statt CDN (Plattformregel). Texterkennung mit dem kleineren deutschen Modell (best_int, 1,3 MB) und nur den LSTM-Kernen.
- **Aussehen vorerst unverändert** (Dunkelblau/Gelb des Artefakts), damit der Umzug nichts an der Bedienung ändert.
