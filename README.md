# lajedu

Auf [lajedu.de](https://lajedu.de/) üben Schülerinnen und Schüler mit interaktiven H5P-Aufgaben. Gib deinen vierstelligen Lerncode ein und wähle **Los geht’s**.

## Lerncodes und Ordner

Die erste Ziffer steht für den Bereich. Die übrigen drei Ziffern nummerieren die Aufgaben fortlaufend.

| Bereich | Lerncodes | Ordner |
| --- | --- | --- |
| Vorlagen und Tests | 0001–0999 | `aufgaben/Vorlagen/` |
| Geografie | 1001–1999 | `aufgaben/Geografie/` |
| Informatik | 2001–2999 | `aufgaben/Informatik/` |
| Sport | 3001–3999 | `aufgaben/Sport/` |

## Neue Aufgabe veröffentlichen

1. Die Aufgabe in Lumi als `.h5p` speichern und in den passenden Ordner hochladen.
2. In [quizcodes.json](quizcodes.json) den nächsten freien Code des Bereichs ergänzen. Den Code in Anführungszeichen setzen, damit führende Nullen erhalten bleiben.
3. Änderungen speichern und den Code nach der Veröffentlichung über GitHub Pages auf [lajedu.de](https://lajedu.de/) testen.

Beispiel für einen neuen Eintrag in Sport

```json
"3001": "aufgaben/Sport/volleyball.h5p"
```

Zwischen zwei Einträgen steht ein Komma. Die Groß- und Kleinschreibung im Pfad muss genau mit den Ordner- und Dateinamen übereinstimmen.

> **Hinweis zum Datenschutz**  
> Lerncodes dienen der Navigation. Die veröffentlichten Aufgaben und Lösungen sind öffentlich zugänglich. Hier gehören nur freigegebene Materialien ohne personenbezogene Daten hinein.
