# Changelog

## 0.2.14

- Eine Fehlauslösung bei Gesprächen kostet nur noch 1 statt 5 Punkte beim Gesamtwert. Bisher war 1 mehr als beim Netz im Betrieb zwar erlaubt, führte über den Gesamtwert aber fast immer zur Ablehnung. Mehr als 1 zusätzliche bleibt verboten

## 0.2.13

- Ähnlich klingende Wörter zählen nicht mehr zum Gesamtwert. Es sind künstliche Stimmen, und zwei einzelne Aufnahmen konnten den Wert um mehr als 5 Punkte senken. Alle Gesamtwerte werden dadurch etwas höher, auch die früheren Trainings
- Ähnliche Wörter haben weiter eine eigene Grenze: höchstens 1 Auslösung mehr als beim Netz im Betrieb, 2, wenn echte Aufrufe besser erkannt werden. Gegen das ausgelieferte Netz bleibt es bei höchstens 1 mehr

## 0.2.12

- Ein neues Netz muss nicht mehr deutlich besser sein. Es wird übernommen, wenn es aus mehr Aufrufen gelernt hat und der Gesamtwert nicht niedriger ist als beim Netz im Betrieb, bei mindestens 10 Aufrufen mehr höchstens 1 Punkt. Ohne zusätzliche Aufrufe muss der Gesamtwert höher sein
- Die Grenzen für verlorene Aufrufe und Fehlauslösungen gelten weiter. Nur bei künstlichen Stimmen darf doppelt so viel verloren gehen, wenn echte Aufrufe dafür besser erkannt werden
- Geprüft wird nur noch das gemittelte Netz, das auch verwendet wird, nicht mehr jeder einzelne Lauf

## 0.2.11

- Das Protokoll vergleicht das neue Netz mit dem Netz im Betrieb, denn danach wird entschieden. Die Zahl des ausgelieferten Netzes steht dahinter. Bisher stand nur diese dort
- Ist ein Netz nicht deutlich besser, steht im Protokoll, was dafür gefehlt hat

## 0.2.10

- Verwendet wird das Mittel aus den drei trainierten Netzen statt eines davon. So hängt das Ergebnis weniger vom Zufall beim Training ab. Das gemittelte Netz muss dieselbe Prüfung bestehen

## 0.2.9

- Das Training geht schneller: Aufnahmen, die schon im Lernvorrat liegen, werden nicht noch einmal vorbereitet
- Im Protokoll steht nach jedem Training die Rechenzeit für Vorbereiten, Lernen und Prüfen

## 0.2.8

- Jedes Wake Word lässt sich einzeln auf das ausgelieferte Netz zurücksetzen, auf Wunsch auch mit seinen Aufnahmen. Die Schaltfläche dafür kommt mit einer neuen Version von Smart Hub
- Zurücksetzen löscht auch die Statistik der bisherigen und der verworfenen Netze

## 0.2.7

- Das Training vergisst ältere Aufnahmen nicht mehr: Nach 90 Tagen wird das Audio-Signal gelöscht, ein Lernvorrat aus Merkmalen bleibt, je Wake Word bis zu 300 Aufrufe und 300 Störgeräusche
- Ein neues Netz besteht auch dann, wenn es etwa genauso gut ist wie das bisherige (höchstens 1 Punkt weniger beim Gesamtwert) und aus mindestens 10 Aufrufen mehr gelernt hat. Die Grenzen für verlorene Aufrufe und Fehlauslösungen gelten weiter

## 0.2.6

- Die Prüfung ist fairer: Ein Aufruf zählt auch dann als erkannt, wenn ein Netz einen Moment später auslöst als das Netz, das ihn aufgenommen hat. Bisher sah das ausgelieferte Netz deshalb schlechter aus, als es ist
- Aus demselben Grund wurden gute Aufrufe aussortiert. Das Training verwendet sie jetzt
- Gesamtwerte früherer Trainings bleiben, wie sie sind, und sind mit neuen nur ungefähr vergleichbar

## 0.2.5

- Bei Auslösungen ohne Befehl steht zusätzlich fest, wie oft ein Text erkannt wurde

## 0.2.4

- Der früheste nächste Lauf und die nötigen zurückgehaltenen Aufrufe stehen für jedes Wake Word einzeln fest

## 0.2.3

- Jedes geprüfte Netz bekommt einen Gesamtwert aus Erkennung und Ruhe, auch die bisherigen
- Je Art von Aufnahme steht zusätzlich fest, wie viele seit dem letzten Training dazugekommen sind
- Für das Netz im Betrieb gibt es Zahlen aus dem Alltag: verstandene Befehle und Auslösungen ohne Befehl

## 0.2.2

- Für das nächste Training zählen alle neuen Aufnahmen, aus denen es lernt, also auch Störgeräusche und wiederholte Aufrufe. Bisher zählten nur neue Aufrufe

## 0.2.1

- „Kein Aufruf“ wird schon etwa eine Minute nach dem Geräusch angezeigt. Ein Training verwendet solche Aufnahmen weiter erst nach 15 Minuten
- Auch leise Geräusche, die knapp nicht ausgelöst haben, zählen als „Kein Aufruf“. Die bisherige Lautstärkegrenze hat sie auf manchen Geräten fast alle verworfen

## 0.2.0

- Neue Aufnahmen werden nach wenigen Sekunden gezählt, auch während eines Trainings. Bisher dauerte es bis zu 10 Minuten
- Auch ein Netz, das seit einer Version vor 0.1.8 nur mitläuft, wird nach dem Update sofort verwendet. Das bisherige läuft zur Kontrolle mit

## 0.1.9

- Nach einem verworfenen Netz beginnt das nächste Training einmal schon ab 10 neuen Aufrufen und ohne die Woche Abstand
- Das Training lernt auch aus Aufnahmen, bei denen nur das neue oder nur das bisherige Netz reagiert hat
- Das Training verwendet nur noch Aufnahmen mit vollständigem Audio-Signal. Ältere Versionen von Smart Controller Touch haben rund 12 % des Audio-Signals verloren. Die Zählung der Aufrufe beginnt deshalb neu, gelöscht wird nichts

## 0.1.8

- Ein neues Netz besteht die Prüfung, wenn es Aufrufe oder Störungen deutlich besser erkennt und das andere nicht wesentlich schlechter wird. Bisher durfte kein einziger Aufruf verloren gehen, eine Verbesserung war aber nicht nötig
- Verglichen wird mit dem Netz, das gerade entscheidet
- Ein bestandenes Netz wird sofort verwendet, das bisherige läuft zur Kontrolle mit. Das braucht neue Versionen von Integration und Smart Controller Touch; bis dahin bleibt es beim Mitlaufen und Aktivieren

## 0.1.7

- Jedes geprüfte Netz hat eine fortlaufende Nummer je Monat, zum Beispiel 2026-12-02. Sie steht auch im Protokoll
- „Jetzt trainieren“ kann für ein bestimmtes Wake Word gelten
- In den Texten heißt es jetzt „Aufruf“ statt „Ruf“
- Der Stand nennt, welche Laufzeit ein mitlaufendes Netz zur Bereitschaft braucht

## 0.1.6

- Zu kurze Aufnahmen zählen nicht mehr mit. Bisher konnte ein Training deshalb beginnen und mangels brauchbarer Rufe scheitern

## 0.1.5

- Störgeräusche zählen beim Training dreimal so viel, damit neue Netze seltener falsch auslösen

## 0.1.4

- Nach einer Pause wegen Hitze geht das Training weiter, sobald der Raspberry Pi abgekühlt ist, statt immer 2 Minuten zu warten
- Gleiche Pausen stehen höchstens alle 10 Minuten im Protokoll

## 0.1.3

- Ältere Aufnahmen ohne Angabe des Netzes lassen ein Training nicht mehr fälschlich scheitern

## 0.1.2

- Erste veröffentlichte Fassung, experimentell
