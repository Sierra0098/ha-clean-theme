# HA Clean

Ein ruhiges Theme für Home Assistant: Kacheln ohne Rand, runde Ecken, weiche Schatten und eine Akzentfarbe. Hell und dunkel, auch für Seitenleiste, Dialoge und Eingabefelder.

![Dashboard im hellen Modus](images/desktop-hell.webp)

![Dashboard im dunklen Modus](images/desktop-dunkel.webp)

## Auf dem Handy

Von links: Dashboard mit Navbar Card, Popup mit Bubble Card, Dialog eines Thermostats.

![HA Clean auf dem Handy im hellen Modus](images/handy-hell.webp)

![HA Clean auf dem Handy im dunklen Modus](images/handy-dunkel.webp)

## Vergleich mit dem Standard-Theme

| Standard | HA Clean |
| --- | --- |
| ![Dashboard mit dem Standard-Theme](images/vergleich-standard.webp) | ![Dashboard mit HA Clean](images/desktop-hell.webp) |

Die Bilder zeigen ein Testsystem mit Beispieldaten.

## Installation

1. In HACS oben rechts auf die drei Punkte tippen, dann „Benutzerdefinierte Repositories“.
2. `https://github.com/Sierra0098/ha-clean-theme` eintragen, Typ „Theme“.
3. „HA Clean“ herunterladen.
4. Das Theme im Benutzerprofil auswählen oder in den Einstellungen einer einzelnen Dashboard-Ansicht.

In der `configuration.yaml` muss der Ordner für Themes eingebunden sein:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Farben ändern

Alle Farben stehen in `themes/ha-clean-theme.yaml` unter `modes`, einmal für hell und einmal für dunkel. Die wichtigsten:

| Variable | Bedeutung |
| --- | --- |
| `primary-color` | Akzentfarbe |
| `primary-background-color` | Fläche hinter den Kacheln |
| `card-background-color` | Kacheln |
| `clean-fill-color` | Eingabefelder und kleine Tasten |
| `clean-shadow-color` | Schatten der Kacheln |

## Zusätzlich abgestimmt

[Bubble Card](https://github.com/Clooos/Bubble-Card), [Navbar Card](https://github.com/joseluis9595/lovelace-navbar-card), [REWE-Lieferung](https://github.com/Sierra0098/rewe-lieferung-card) und [Bambuddy-Drucker](https://github.com/Sierra0098/bambuddy-printer-card).

Der schlichte Kopf mit großem Titel in Bubble-Popups und die runde Navbar brauchen [card-mod](https://github.com/thomasloven/lovelace-card-mod). Ohne card-mod funktioniert das Theme auch, beides sieht dann aus wie im Original.
