MicroBit Projekt: Plantage

Herzlich wilkommen zum Wiki des MicroBit Projekts: Plantage.

Ziel des Projekts ist es, eine Steuerung für eine Plantage zu entwickeln.

* Grundfunktionen:
* Lichtstärke messen (= Sonnenlicht in % 0 bis 100), je nach Lichtstärke automatisiert Deckenlamellen (= grüne LED) und Lampen (=gelbe LED) steuern. 
     - zu dunkel = Lichtstärke 0-19% = Lampen 100%, Lichtstärke 20-39% = Lampen 50% 
     - ideal = Lichtstärke 40-60% = Lampen und Deckenlammellen 0% 
     - zu hell = Lichtstärke 61-80% = Deckenlamellen 50%, Lichtstärke 81-100% = Deckenlamellen 100% 
* Temperatur messen , automatisiert eine Heizung (= rote LED) regeln oder eine Kühlung (= Ventilator) einschalten.
    - zu kalt = unter 10°C Heizung = 50% , unter 0°C Heizung = 100%
    - ideal = 10°C bis 20°C = Heizung und Ventilator 0%
    - zu heiss = über 20°C Ventilator = 50% , über 30°C Ventilator = 100%
* Gepflanzte Pflanzen in Matrix (Matrix = 5x5 Feld) auf PC anzeigen, Pflanzenname und Höhe der Pflanzen in jedem Feld anzeigen

* Zusatz:
    - Feuchtigkeit messen (= Feuchtigkeit in % 0 bis 100) , automatisiert bewässern (= blaue LED) / unter 60% = 4 Sek. , unter 80% = 2 Sek. , über 80% = 0 Sek.
    - Wachstumsprozess: Täglich (um 20:00 Uhr) ein Foto schiessen und in Datenbank legen
    - Statusanzeige der Plantage auf PC
