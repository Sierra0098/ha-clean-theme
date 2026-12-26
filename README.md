# HA Clean

Ein ruhiges Theme für Home Assistant: helle Fläche, weiße Kacheln, runde Ecken, weiche Schatten. Mit hellem und dunklem Modus.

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

Bubble Card, Navbar Card, [REWE-Lieferung](https://github.com/Sierra0098/rewe-lieferung-card) und [Bambuddy-Drucker](https://github.com/Sierra0098/bambuddy-printer-card).

Der schlichte Kopf mit großem Titel in Bubble-Popups und die runde Navbar brauchen [card-mod](https://github.com/thomasloven/lovelace-card-mod). Ohne card-mod funktioniert das Theme auch, beides sieht dann aus wie im Original.
