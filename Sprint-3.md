[Milestone zu Sprint 3](https://github.com/sweIhm-ws2018-19/skillproject-fr-12/milestone/5)

## Sprint-Ziel:
Ziel dieses Sprintes ist es, die noch zu implementierenden User Storages fertig zu stellen, die Grammatik anzupassen und einzelne Fehler zu beheben, um das Projekt bestmöglich abzuschließen. Weitere Umsetzungen sind die Möglichkeit sich einzelne Textpassagen des ausgewählten Rezeptes ausgeben zu lassen und diese über die Befehle "weiter" und "zurück" auszuführen. Desweiteren ist es nun möglich, das Rezept bei unzureichenden Zutaten, zu wechseln, sich weitere Rezepte vorzuschlagen zu lassen, unabgeschlossene Rezepte nach dem Verlassen wieder fort zu setzten und das Rezept abzuschließen. 

## User Stories:
**Ausgabefluss steuern:**  
- Äußerung enthält eine eindeutige Anweisung
- Schritte der Zubereitung werden der Reihe nach vorgelesen
- Der nächste Schritt wird durch den Befehl "weiter" vorgelesen
- Der vorherige Schritt wird durch den Befehl "zurück" vorgelesen

**Rezept wiederaufnehmen:**
- Offene Rezepte werden nach dem start automatisch fortgesetzt
- Fortsetzen des Rezeptes an der gespeicherten Stelle

**Rezept Suche Anpassen:**
- Der User kann sich bei der Rezeptauswahl weitere Rezepte vorschlagen lassen

**Rezept Wechseln:**
- Auswahlmöglichkeiten für den User, nachdem ihm die benötigten Zutaten genannt wurden
- Der User werden anschließend weitere Rezepte vorgeschlagen, mit den Zutaten, die er zuvor gennant hatte
- Falls er sich umentschieden hat kann er auch neue Zutaten nennen

**Formulierung m/w und Einzahl/Mehrzahl:**
- Das geschlecht der einzelnen Zutaten und Einheiten wurde in einem json gespeichert
- Die Zutaten wurden mit Einzahl und Mehrzahl abgespeichert

**Mengenangabe korrekt formatieren:**
- Die Mengenangaben werden bei Zahlen kleiner eins gerundet
- Die Mengenangaben werden anschließend in vorm von text umgewandelt und als Brüche ausgegeben
- Die einzelnen Brüche werden abhängig vom Geschlecht der Einheit und Zutat mit dem passenden Bindewort versehen

**DynamoDB:**
- Möglichkeit zur verwendung von DynamoDB in den einzelnen User Stories

**Last intent Handling:**
- Überprüfen
- Fehler/reduzieren eliminieren
- Regeln def. Priorität der einzelnen Intents

**Rezept abschließen:**
- Äußerung enthält eine eindeutige Anweisung
- Variierende Antwort möglichkeiten implementieren
- Zustand "kein Rezept ausgewählt" über DynamoDB herstellen

## UML Diagramme
[[Hier geht's zu den UML Diagrammen. | UML Diagramme]]