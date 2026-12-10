# Toy Rally

Ein Kart-Rennspiel mit Spielzeugfiguren, gebaut mit Unity 6.3 LTS (URP).
Kleine Fahrer rasen in Mini-Karts durch das Haus der Brettschneiders: über Küchentische,
Kellerregale und Kinderzimmerteppiche, mit Items, Drift-Turbos, Schanzen und Gleitschirm-Flügen.

## Download und Start

Fertige Builds liegen unter [Releases](../../releases).

**Windows (64 Bit):**
1. `ToyRally-Windows.zip` herunterladen und komplett entpacken (nicht aus dem Zip heraus starten).
2. `ToyRally.exe` starten. Fragt Windows SmartScreen nach, auf „Weitere Informationen“ und dann „Trotzdem ausführen“ klicken.

**Linux:** Der Linux-Build wird derzeit nur lokal gebaut (`Builds/Linux/ToyRally.x86_64`).
Er nutzt Vulkan; bei Grafikproblemen mit `-force-glcore` starten.

Empfohlen: aktuelle Grafikkarte mit DirectX 12/Vulkan, 8 GB RAM, Tastatur oder Gamepad.

## Spielmodi

- **Einzelrennen** gegen KI-Gegner auf einer Strecke deiner Wahl
- **Grand Prix**: Cups mit mehreren Rennen und Gesamtwertung, Pokale und Münzen als Belohnung
- **Online** (Host/Beitreten per IP, z. B. im selben Netz oder über ZeroTier, Port 7777 UDP), auch als Online-Grand-Prix
- **Streckenbaukasten** zum Bauen eigener Bahnen
- **Hilfe & Wiki** im Hauptmenü mit allen Fahrern, Klassen, Items, Kart-Teilen, Untergründen und Strecken

## Steuerung

| Aktion | Tastatur | Gamepad |
|---|---|---|
| Gas / Bremse | W / S (oder Pfeiltasten) | RT / LT |
| Lenken | A / D | linker Stick oder Steuerkreuz |
| Driften, Hüpfen, Trick in der Luft | Leertaste oder Shift | LB / RB |
| Item benutzen | E | A |
| Item nach hinten werfen | S (oder Q) halten + E | Stick nach unten + A |
| Kamera wechseln | C | Y |
| Pause | Esc oder P | Start |

## Fahrtechnik in Kürze

- **Drift:** Drift-Taste in der Kurve halten. Die Funken werden blau, orange und lila; beim Loslassen gibt es einen Turbo (0,5 / 1,0 / 1,5 s).
- **Start-Boost:** Beim Countdown Gas geben, sobald die 2 erscheint.
- **Sprünge und Tricks:** In der Luft die Drift-Taste drücken; sauber landen bringt einen kurzen Turbo.
- **Gleitschirm:** Springst du von einer Schanze über eine Lücke, klappt automatisch ein Gleitschirm auf. Gas heißt schneller sinken, Bremse heißt flacher gleiten. Aufwind-Felder heben dich leicht an.
- **Item-Boxen:** Wer hinten liegt, bekommt öfter starke Items. Jeder Fahrer hat ein eigenes Spezial-Item.

## Inhalt (Stand 10.12.2026)

- Mehrere Kart-Klassen mit eigenen Stärken (Tempo, Beschleunigung, Handling, Gewicht, Drift) und tauschbare Kart-Teile
- Strecken in Küche, Keller und Kinderzimmer plus Bonus-Strecken, darunter offene Abschnitte mit Rampen und Flugpassagen
- Wechselnde Untergründe (z. B. Teppich, Fliesen, Holz, Pfützen) mit eigenem Fahrverhalten
- Wetter in den Räumen und Comic-Optik
- KI-Gegner mit Drift und Gleitflug

## Projekt öffnen (Entwicklung)

1. Unity **6000.3 (6.3 LTS)** mit Windows- und/oder Linux-Build-Support über den Unity Hub installieren.
2. Repo mit Git LFS klonen: `git lfs install` und dann `git clone https://github.com/Blauerbarsch/Cart-Game.git`
3. Den Ordner im Unity Hub als Projekt hinzufügen und öffnen. Der erste Import dauert eine Weile.

Builds im Batchmode: `Tools/netz_build.sh linux|windows|beide` (Ausgabe in `Builds/`).

## Hinweis

Privates Hobbyprojekt, noch in Entwicklung. Fehler und Wünsche gerne als Issue.
