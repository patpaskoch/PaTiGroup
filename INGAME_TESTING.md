# Ingame Testing – PaTiGroup

World of Warcraft: Forever
Interface: 16001

Diese Datei dokumentiert ausschließlich Tests im echten WoW-Client.

Automatisierte Tests, CI und Code Review zählen NICHT als Ingame-Verifikation.
Regeln und Eintragen von Ergebnissen: [PaTiAdmin/docs/TESTING.md](https://github.com/patpaskoch/PaTiAdmin/blob/main/docs/TESTING.md#in-game-test-files).

Neues PaTiGroup (Party Awareness, 2026-10-02). Die IDs `PT-GROUP-001…199` gehörten der früheren PaTiGroup-Implementierung
(heute PaTiLead, dort als RETIRED archiviert) und werden nie wiederverwendet. Neue Tests beginnen bei `PT-GROUP-200`.

## Legende

- [ ] offen / noch nicht bestätigt
- [x] vom Owner im echten Client bestätigt
- ❌ FAIL = im echten Client fehlgeschlagen
- 🔧 FIX IMPLEMENTED = Codefix vorhanden, Retest noch offen
- ✅ VERIFIED = erfolgreich im echten Client bestätigt
- MANUAL RETEST REQUIRED = erneuter Test notwendig

## Installation / Laden

- [x] PT-GROUP-200 Fresh Install aus dem Release-ZIP: genau ein Ordner `PaTiGroup/`, Addon lädt allein
  - ✅ VERIFIED 2026-11-24
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-201 Alten Ordner `PaTiGroup/` (Marker-Addon) vollständig ersetzt: kein Lua-Fehler, Standard-Einstellungen,
  keine alten Marker-Buttons
  - ✅ VERIFIED 2026-11-24
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-202 PaTiGroup erscheint in der AddOn-Liste mit Beschreibung („Gruppe im Blick: …“)
  - ✅ VERIFIED 2026-11-24
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-203 Icon in der AddOn-Liste korrekt (Gruppenmotiv), keine weiße oder fehlende Textur
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-204 Login und `/reload` ohne Lua-Fehler
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [ ] PT-GROUP-205 `/pg debug`: APIs und pro Gruppenmitglied Rolle, Zustand und Ziel-Token (Ausgabe melden)

## Fenster

- [x] PT-GROUP-210 `/pg`, `/ptg`, `/patigroup` und `/pg toggle` blenden das Fenster ein und aus; `/pg show`, `/pg hide`
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-211 Am Header verschieben; Position bleibt nach `/reload`
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-212 Lock/Unlock (••• und `/pg lock` / `unlock`): gesperrt nicht verschiebbar
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-213 Größe (Scale) und Panel-Deckkraft 30–100 % wirken (Deckkraft: nur der Hintergrund)
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- ~~PT-GROUP-214 ••• → Einklappen: nur der Header bleibt; Ausklappen; bleibt nach `/reload`~~
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
  - RETIRED 2026-11-29 – Owner: Einklappen/Ausklappen nicht mehr im •••-Menü, nur über den Pfeil oben rechts (seit 2026-11-25); geprüft durch PT-SUITE-170
- [ ] PT-GROUP-215 Testmodus: `/pg test` eingeben. Im PaTiGroup-Fenster steht oben „TEST“, als Tank „Patrick“, als
  Heiler „Stefanie“; darunter „Tankziel“ mit Totenkopf-Zeichen, dem Namen „Dunkler Kultist“ und einem kleinen Bild (im
  Test das Gesicht deiner eigenen Figur). Nochmal `/pg test` beendet den Test
  - Owner 2026-11-25: auf der Testseite „Verstehe ich nicht“ → in einfachen Schritten neu formuliert.
- [x] PT-GROUP-216 `/pg reset` setzt die Position zurück; „Standard wiederherstellen“ setzt Einstellungen zurück
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-217 deDE: alle Texte deutsch, keine Schlüsselnamen, nichts abgeschnitten (auch lange Namen); enUS nach
  Sprachwahl
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Gruppe

- [x] PT-GROUP-220 Solo: „Nicht in einer Gruppe“, sonst nichts
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [ ] PT-GROUP-221 Gruppe beitreten / verlassen: Anzeige wechselt ohne `/reload`
- [ ] PT-GROUP-222 Tank wird mit Namen erkannt (Rolle über Rollencheck/Gruppensuche gesetzt)
- [ ] PT-GROUP-223 Heiler wird mit Namen erkannt
- ~~PT-GROUP-224 Rollenzeile stimmt (Tank / Heal / DD) und ändert sich bei Rollenwechsel~~
  - RETIRED 2026-10-17 – Rollenzeile entfernt (Owner: unnötig)
- ~~PT-GROUP-225 Ohne zugewiesene Rollen: „niemand mit dieser Rolle“ und „n ohne Rolle“ — keine geratene Rolle~~
  - RETIRED 2026-10-17 – Rollenzeile entfernt (Owner: unnötig); ersetzt durch PT-GROUP-229
- [ ] PT-GROUP-226 Heiler tot → „tot“ (rot); wiederbelebt → verschwindet
- [ ] PT-GROUP-227 Heiler offline → „offline“ (rot)
- [ ] PT-GROUP-228 Schlachtzug: Tank und Heiler stimmen (falls verfügbar)
- [x] PT-GROUP-229 Tank und Heiler stehen in einer Zeile („Tank Name   Heiler Name“); ohne Rolle „-“ (grau), keine geratene Rolle; lange Namen werden abgeschnitten, nichts überlappt; tot/offline rechts in Rot
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert

## Tankziel

- [ ] PT-GROUP-230 Du bist Tank: dein Ziel erscheint als Tankziel
- [ ] PT-GROUP-231 Anderer Spieler ist Tank: sein Ziel erscheint als Tankziel
- [ ] PT-GROUP-232 Tank ohne Ziel: „kein Ziel“
- [ ] PT-GROUP-233 Tankziel wechselt → Anzeige wechselt sofort (ohne `/reload`)
- [ ] PT-GROUP-234 Tankziel mit Raidmarker: das Marker-Icon steht vor dem Namen; Marker ändern/entfernen → Anzeige folgt
- [ ] PT-GROUP-235 Kein Tank in der Gruppe: „kein Tank in der Gruppe“
- [ ] PT-GROUP-236 Zeile „Tankziel“ anklicken (anderer Spieler ist Tank): genau dieser Gegner wird dein Ziel; Maus-Hover
  hebt die Zeile hervor, Tooltip „Klick: ins Ziel nehmen“
  - Owner 2026-10-14: Tankziel war nicht anklickbar → Klick eingebaut
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
- [ ] PT-GROUP-237 Im Kampf: Tank wechselt das Ziel → Klick nimmt das neue Ziel; kein Lua-Fehler, kein „Aktion blockiert“;
  Fenster lässt sich im Kampf nicht verschieben/einklappen/ausblenden (Hinweis „im Kampf nicht verfügbar“)
  - MANUAL RETEST REQUIRED
- [ ] PT-GROUP-238 Du bist selbst Tank, solo, Test-Modus oder eingeklappt: nichts anklickbar; Fenster verschieben oder
  Größe ändern: Klickfläche liegt danach wieder genau über der Zeile; Makro `/click PaTiGroupTankTargetButton` wirkt
  - MANUAL RETEST REQUIRED
- [x] PT-GROUP-239 Tankziel steht unter der Tank/Heiler-Zeile (mit kleinem Abstand), auf eigenem helleren Feld mit Akzentstreifen, Name und Zielmarkierung
  größer – in der Gruppe auf einen Blick erkennbar; Klickfläche deckt die ganze (höhere) Zeile ab; alle drei Themes
  - Owner 2026-10-14: Tankziel hätte er gern besser gesehen → hervorgehoben
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - Owner 2026-10-17: Tank und Heiler über das Tankziel → Reihenfolge getauscht
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert

## Combat / Sicherheit

- [ ] PT-GROUP-240 Im Kampf: Anzeige aktualisiert sich (Tankziel, Heiler tot), kein Lua-Fehler
- [ ] PT-GROUP-241 Keine `ADDON_ACTION_BLOCKED` / `ADDON_ACTION_FORBIDDEN`; `taint.log` ohne PaTiGroup-Eintrag
- [ ] PT-GROUP-242 PaTiGroup wählt, markiert oder zaubert nie etwas
- [ ] PT-GROUP-243 Tankziel zeigt das Bild (Porträt) des Gegners, darüber steht klein „Tankziel“; Markierung und Name rechts neben dem Bild, auf einer Höhe; Zielwechsel → Bild wechselt sofort; kein Ziel → kein Bild; die Zeile wirkt dadurch klickbar
  - ❌ FAIL 2026-10-18
  - Owner: in der Abhak-Liste „Geht nicht“, ohne Notiz → Nachfrage
- [x] PT-GROUP-244 Tank tot → „tot“ (rot) hinter dem Tanknamen; wiederbelebt → verschwindet; Tank offline → „offline“ (rot)
  - ✅ VERIFIED 2026-10-17
  - Owner: „tank tot funktioniert“
- ~~PT-GROUP-245 Linksklick aufs Tankziel: Gegner wird dein Ziel und du greifst an (Nahkampf/Automatischer Angriff startet); Rechtsklick: nur ins Ziel nehmen, kein Angriff; auch im Kampf, kein „Aktion blockiert“; Tooltip nennt beides~~
  - Owner 2026-10-17: Klick aufs Tankziel soll angreifen, nicht nur auswählen
  - ✅ VERIFIED 2026-10-17
  - Owner: „das klick vom tank ziel … funktioniert wie ne eins“
  - Owner: „ich kann links und rechts klick aufs tank ziel“
  - RETIRED 2026-10-17 – Belegung getauscht (Owner: links nur anwählen, rechts angreifen), ersetzt durch PT-GROUP-246
- [x] PT-GROUP-246 Linksklick aufs Tankziel: nur ins Ziel nehmen, kein Angriff; Rechtsklick: Gegner wird dein Ziel und
  du greifst an (Automatischer Angriff startet); auch im Kampf, kein „Aktion blockiert“; Tooltip nennt beides
  - Owner 2026-10-17: links nur anwählen, rechts angreifen
  - ✅ VERIFIED 2026-10-17
  - Owner: „links und rechts klick aufs tank ziel geht auch gut“
- [x] PT-GROUP-247 Klick auf den Tanknamen: der Tank wird dein Ziel; Klick auf den Heilernamen: der Heiler wird dein Ziel;
  Maus-Hover hebt die Hälfte hervor, Tooltip „Klick: diesen Spieler ins Ziel nehmen“; auch im Kampf, kein „Aktion blockiert“
  - Owner 2026-10-18: Tank und Heiler sollen zum Auswählen klickbar sein
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert
- [ ] PT-GROUP-248 Kein Tank bzw. kein Heiler („-“), solo, Test-Modus oder eingeklappt: diese Hälfte ist nicht klickbar;
  du selbst bist Tank/Heiler: Klick wählt dich; Fenster verschieben: Klickflächen liegen danach wieder genau über den Namen
- [ ] PT-GROUP-249 Gruppe ändert sich (jemand kommt/geht, Rollen neu): Klick trifft danach den angezeigten Spieler;
  ändert sie sich im Kampf, stimmt es spätestens nach dem Kampf wieder
- [ ] PT-GROUP-252 „Tankziel“ steht über dem hellen Feld, nicht darin; Klick auf das Wort tut nichts, Klick auf Bild/Name
  wählt wie gewohnt (links Ziel, rechts angreifen); mehr Abstand zwischen Tank/Heiler-Zeile und Tankziel
  - Owner 2026-10-18: das Wort soll über dem Button stehen, etwas mehr Abstand zu Tank und Heiler
- [ ] PT-GROUP-253 Tankziel hat einen Lebensbalken unter Bild und Name: sinkt sichtbar, während die Gruppe den Gegner
  angreift (auch wenn er nicht dein Ziel ist); ohne Tankziel kein Balken; Testmodus zeigt einen Beispielbalken;
  Klick auf die Zeile wählt weiterhin (links Ziel, rechts angreifen); kein Lua-Fehler
  - Owner 2026-11-17: Tankziel soll einen Lebensbalken haben
  - 🔧 FIX IMPLEMENTED 2026-11-17
  - MANUAL RETEST REQUIRED

## Combined

- [x] PT-GROUP-250 Zusammen mit allen PaTi-Addons geladen (auch PaTiLead): kein Lua-Fehler, `/pg` antwortet nur PaTiGroup
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-GROUP-251 PaTiSuite: „Group“ erscheint getrennt von „Lead“; Ein-/Ausblenden wirkt nur auf PaTiGroup; Zustand
  bleibt nach `/reload`
  - ✅ VERIFIED 2026-11-25
  - Owner: auf der Testseite mit „Geht“ bestätigt.
