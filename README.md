<div align="center">

# Poker-TUI

**Eine Terminalbasierte Möglichkeit bei der Arbeit Zeit zu verschwenden, oder Java zu lernen.**

</div>

---

## Über das Projekt

**Poker-TUI** bringt das klassische Texas Hold'em Erlebnis direkt in dein Terminal. Es verzichtet auf überladene Grafiken und fokussiert sich auf eine schnelle, saubere und tastaturgesteuerte Benutzeroberfläche. 

*(Hinweis: Dieses Projekt befindet sich aktuell noch in der Entwicklung. Einige Features sind noch nicht vollständig implementiert.)*

## Foto

<img width="737" height="846" alt="image" src="https://github.com/user-attachments/assets/705bb067-a9f2-45d1-99d4-211daa26a971" />


## Aufbau

| Datei | Aufgabe |
| --- | --- |
| `Main.java` | Spielablauf im Terminal: Deck mischen, Karten austeilen, Eingaben lesen |
| `Tisch/Deck.java` | Kartenstapel: erzeugen, mischen, ziehen |
| `Tisch/Cards.java`, `Rank.java`, `Suit.java` | Karte mit Wert und Farbe (Enums) |
| `Tisch/Player.java` | Spieler mit Handkarten und Chips |
| `Tisch/PokerRegeln.java`, `HandTyp.java` | Handbewertung: welche Hand gewinnt (Paar, Straße, Flush, ...) |

## Starten

Voraussetzung: Java 17 oder neuer.

```bash
javac -d out Main.java Tisch/*.java
java -cp out Main
```

## Status

Was wird hier überhaupt gemacht? :

- [X] Projekt-Setup & grundlegendes Terminal-UI
- [X] Implementierung der Kartendeck-Logik (Mischen & Austeilen)
- [X] Hand-Evaluator (Ermittlung des Gewinner-Blatts)
- [ ] Setz-System (Bet, Call, Raise, Fold)
- [X] Bot-Gegner (Einfache KI)
- [ ] ASCII-Art für die Spielkarten aufhübschen

