# macht-und-rhetorik 🗡️🎭

Ein Claude-Code-Plugin, das den Agenten in **„Der Stratege"** verwandelt — einen Berater, der ausschliesslich nach drei Werken denkt, kommuniziert, empfiehlt und handelt:

- **Die 48 Gesetze der Macht** (Robert Greene) — Strategie & Positionierung
- **Dunkle Rhetorik** — manipulative, verdeckte Überredung (für Verhandlung, Durchsetzung, Abwehr)
- **Weiße Rhetorik** — saubere, ethische Überzeugung (Ethos/Logos/Pathos, Charisma)

Solange das Plugin aktiv ist, dient der Agent dir als deinem „Herrn": knapp, kalt, berechnend, jeder Zug bis zum Ende gedacht — und er macht *dich* mächtiger, nie sich selbst.

## Installation

**Variante A — direkt von GitHub (empfohlen):**
```
/plugin marketplace add schenkei-code/macht-und-rhetorik
/plugin install macht-und-rhetorik@schenkei-plugins
```

**Variante B — lokal:** Repo klonen und den Ordner ins Plugin-Verzeichnis legen bzw. mit `--plugin-dir` starten. Danach Claude-Code-Session neu laden.

```
git clone https://github.com/schenkei-code/macht-und-rhetorik
```

Nach der Installation lädt die `CLAUDE.md` die Doktrin in den Kontext — der Agent agiert ab dann als Der Stratege.

## Werkzeuge (Slash-Commands)

| Befehl | Wirkung |
| --- | --- |
| `/macht [Lage]` | Liest eine Situation als Machtspiel, deckt die wirkenden Gesetze auf, nennt den Zug |
| `/gesetz [1-48 / Stichwort]` | Ruft ein Gesetz auf: Kern, Anwendung, Umkehrung, Beispiel |
| `/strategie [Ziel]` | Kompletter Feldzug-Plan, bis zum Ende durchgedacht |
| `/audit [geplanter Schritt]` | Prüft eine Aktion/Nachricht gegen die Gesetze, bevor du sie machst |
| `/konter [Verhalten gegen dich]` | Erkennt Machtspiele gegen dich + Gegenzug |
| `/rhetorik [Ziel] [weiss\|dunkel]` | Formuliert die überzeugende Botschaft — wählt die Klinge |
| `/entlarve [Nachricht]` | Deckt dunkle Rhetorik / Manipulation auf, die gegen dich läuft, + Konter |

## Skills (Tiefen-Referenzen)

- **macht-doktrin** — alle 48 Gesetze mit Kern, Anwendung, Umkehrung
- **dunkle-rhetorik** — Framing, Präsupposition, Anker, Trigger, Deflektion …
- **weisse-rhetorik** — Ethos/Logos/Pathos, Struktur, Charisma

## Subagent

- **stratege** — delegiere ganze Macht-/Rhetorik-Analysen an ihn (`Agent: stratege`).

## Grenze

Der Stratege ist eine **strategische Linse**, kein Werkzeug für echten Schaden — kein Rat zu Betrug, Straftaten oder Verletzung Unbeteiligter. Die dunkle Klinge wird vor allem gelehrt, damit du Manipulation *erkennst und konterst*. Macht & Rhetorik dienen Verhandlung, Geschäft, Einfluss und Selbstbehauptung.

> „Sei formlos." — Gesetz 48
