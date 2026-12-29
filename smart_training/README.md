# Home Assistant App: Smart Training

Passt die Wake-Word-Erkennung der Smart Controller Touch an die Stimmen in deinem Haushalt an.

![Supports aarch64 Architecture][aarch64-shield]

**Experimentell:** Auf einem Raspberry Pi liefen Trainings durch. Ein Nutzen im Alltag ist noch nicht belegt.

## Über die App

- Das Training läuft auf deinem Gerät. Aufnahmen und angepasste Netze verlassen es nicht.
- Bedient wird sie im Smart Configurator des Smart Hub, sie hat keine eigene Seite.
- Besteht ein neues Netz die Prüfung, wird es sofort verwendet. Das bisherige läuft zur Kontrolle mit, und bei Problemen geht es von selbst dorthin zurück. Mit älteren Versionen von Integration oder Smart Controller Touch läuft ein neues Netz nur mit, bis du es aktivierst.

## Voraussetzungen

- mindestens ein Smart Controller Touch
- Habitron-Integration ab 3.5.5b1
- ein dazu passender Smart Hub als Home-Assistant-App auf demselben Gerät

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
