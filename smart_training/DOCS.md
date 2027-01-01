# Smart Training

Smart Training kann die Wake-Word-Erkennung deiner Raumcontroller an die Stimmen in deinem Haushalt anpassen. Du bedienst es im
Smart Configurator des Smart Hub, nicht hier.

**Experimentell:** Auf einem Raspberry Pi liefen Trainings durch, sie dauerten etwas über eine Stunde. Ein Nutzen im Alltag ist noch nicht belegt.

## Voraussetzungen

- mindestens ein Smart Controller Touch
- Habitron-Integration ab 3.5.5b1 und ein dazu passender Smart Hub als App auf demselben Gerät
- in der App der Raumcontroller eingeschaltet: Aufnahmen für das Training senden
- mindestens 1 GB freier Arbeitsspeicher und genug freier Speicherplatz (bis 9 GB, danach müssen 5 GB frei bleiben)

## Was passiert

1. Die Raumcontroller speichern kurze Aufnahmen rund um das Wake Word. Verwendet werden nur Aufnahmen mit vollständigem Audio-Signal; ältere Versionen von
   Smart Controller Touch haben einen Teil des Audio-Signals verloren.
   Auch ein knapp nicht erkannter Aufruf zählt, wenn du ihn gleich danach mit Erfolg wiederholst.
2. Sind 30 neue Aufnahmen da, beginnt höchstens einmal pro Woche ein Training. Es zählen alle, aus denen es lernt: Aufrufe und Störgeräusche. Bei Last, Hitze oder Sprachbefehlen pausiert es.
   Nach einem verworfenen Netz geht es einmal schneller: Dann genügen 10 neue Aufnahmen, ohne die Woche Abstand.
3. Ein neues Netz wird nur übernommen, wenn es Aufrufe deutlich besser erkennt oder deutlich seltener auf Störungen anspringt und das
   andere dabei nicht wesentlich schlechter wird. Etwa genauso gut genügt, wenn es aus mindestens 10 Aufrufen mehr gelernt hat. Verglichen wird mit dem Netz, das gerade entscheidet.
4. Besteht ein neues Netz die Prüfung, wird es sofort verwendet. Das bisherige läuft mindestens 7 Tage und 100 Stunden zur Kontrolle mit. War es deutlich
   besser, schaltet der Raumcontroller von selbst dorthin zurück. Die Aufnahmen werden beim nächsten Training wieder verwendet.

   Dafür müssen auch Habitron-Integration und Smart Controller Touch dazu passen. Mit älteren läuft das neue Netz nur mit. Bereit ist es dann
   nach derselben Zeit, wenn es keinen Aufruf verloren, mindestens einen zusätzlich erkannt und nicht öfter falsch ausgelöst hätte. Du aktivierst es selbst.

## Starten und Stoppen

Die Habitron-Integration startet die App, wenn ein Smart Controller Touch zur Anlage gehört. Hast du sie von Hand gestoppt, bleibt sie aus, bis du
sie selbst wieder startest.

## Entwicklung verfolgen

Der Smart Configurator zeigt, wie sich Netz und Erkennung entwickeln. Im Protokoll der App steht nach jedem Training ein kurzer
Bericht: links das heutige Netz, rechts das neue. Ist schon ein nachtrainiertes Netz im Betrieb, steht die Zahl des ausgelieferten
dahinter. Wurde ein Netz abgelehnt, weil es nicht deutlich besser ist, steht darunter, was gefehlt hat.

Jedes geprüfte Netz bekommt eine fortlaufende Nummer je Monat, auch ein abgelehntes: `2027-01-02` ist das zweite Netz im Januar 2027.
Dahinter steht der technische Name.

```
hallo_habitron: net 2027-01-02 accepted, p19b-h20270104031500
  real_calls           40 -> 45    of 50      80.0 % -> 90.0 % (+5)
  false_triggers        2 -> 2     of 50       4.0 % -> 4.0 % (+0)
```

Bei `false_triggers` und `confusers` ist weniger besser. Die Zahlen im Beispiel sind erfunden.

## Datenschutz

- Aufnahmen, Training und angepasste Netze bleiben auf deinem Gerät.
- Aufnahmen werden nach 90 Tagen gelöscht. Was das Training daraus gelernt hat, bleibt als Lernvorrat aus Merkmalen erhalten, ohne Audio-Signal, damit es ältere Stimmen nicht vergisst. „Zurücksetzen“ mit „Aufnahmen löschen“ entfernt beides sofort.
- Die Aufnahmen liegen im Ordner `share`. **Sie können deshalb in deinen Home-Assistant-Backups enthalten sein.**

## Geschwindigkeit messen

„Geschwindigkeit messen“ einschalten und die App neu starten. Das Ergebnis steht nach einigen Minuten im Protokoll und in
`share/habitron_training/benchmark.json`. Dafür muss das Basispaket schon geladen sein.
