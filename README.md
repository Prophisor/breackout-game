# Breakout Game

Ein klassisches Breakout-Spiel, entwickelt in C# mit Windows Forms. Zerstöre alle Blöcke, sammle Power-Ups und versuche, den Highscore zu erreichen!

## Features

- **Flüssiges Gameplay:** Steuerung des Paddles in Echtzeit.
- **Multi-Ball-System:** Unterstützung für beliebig viele Bälle gleichzeitig auf dem Spielfeld.
- **Dynamische Blöcke:** 72 Blöcke mit zufällig generierten Farben bei jedem Start.
- **Interaktive Booster:** Sammelbare Items, die das Spielgeschehen beeinflussen.

## Steuerung

- **Pfeiltaste Links / Rechts:** Paddle bewegen.
- **Enter:** Spiel nach einem "Game Over" oder "Sieg" neustarten.

## Booster-System

Während des Spiels erscheinen bei bestimmten Punktzahlen Booster-Items, die von oben herabfallen. Du musst sie mit dem Paddle auffangen, um sie zu aktivieren:

### 🔧 Balkenverlängerung (Settings-Icon)

Macht dein Paddle breiter, um den Ball einfacher zu treffen.

- **Erscheint bei Score:** 1 und 30.
- **Effekt:** Erhöht die Breite des Paddles um jeweils 60 Pixel.

### 🔴 Ball-Verdoppler (Shoot-Icon)

Bringt zusätzliche Bälle ins Spiel, damit du Blöcke schneller zerstören kannst.

- **Erscheint bei Score:** 2, 10, 40 und 50.
- **Effekt:** Erzeugt sofort 3 zusätzliche Bälle am Paddle, die in zufällige Richtungen fliegen.

## Spielregeln

- **Sieg:** Zerstöre alle 72 Blöcke.
- **Niederlage:** Das Spiel ist vorbei, wenn der letzte Ball den unteren Bildschirmrand berührt.

## Installation & Entwicklung

1. Öffne die Lösung in **Visual Studio**.
2. Stelle sicher, dass die Ressourcen (`settings.png` und `shoot3.png`) im Ordner `Properties/Resources` vorhanden sind.
3. Kompiliere das Projekt und starte es mit `F5`.

### Technische Details

- **Sprache:** C#
- **Framework:** .NET Windows Forms
- **Physik:** Individuelle Geschwindigkeitsvektoren pro Ball (gespeichert im `Tag`-Property).


