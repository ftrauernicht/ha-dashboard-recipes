# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Gerichteliste für eine Dashboard-Karte, kein Produkt mit
Bereitschaftsdienst. Eine Antwort kann ein paar Tage dauern. Ein Dankeschön
gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release. Wer die Daten über die
`raw`-Adresse zieht, zieht `main` — siehe unten.

## Angriffsfläche

Dieses Repository ist unter allen hier das einzige, dessen Inhalt **in fremde
Home-Assistant-Installationen fließt**. Das ist der Zweck: die Karte holt
[`recipes/recipes.json`](recipes/recipes.json) über
`raw.githubusercontent.com`, damit die Liste ohne Eingriff in die
Home-Assistant-Konfiguration erweiterbar ist. Daraus folgt:

- **Ein gemergter Pull Request erreicht alle Leser.** Wer hier etwas einträgt,
  trägt es in jedes Dashboard ein, das diese Adresse abfragt. Deshalb wird
  jeder Beitrag gegen
  [`schema/recipes.schema.json`](schema/recipes.schema.json) geprüft, und
  deshalb wird jeder Pull Request gelesen, bevor er zusammengeführt wird.
- **Wer `main` zieht, zieht den jeweils letzten Stand.** Es gibt keine
  Freigabestufe dazwischen. Wer das nicht möchte, zeigt auf ein Release-Tag
  statt auf `main`.
- **Es sind nur Zeichenketten.** Die Karte zeigt Namen von Gerichten an. Es
  wird kein Code ausgeliefert, kein Template ausgeführt und keine Adresse
  nachgeladen. Wenn Sie einen Weg finden, über einen Eintrag in dieser Datei
  in einer Home-Assistant-Oberfläche etwas auszuführen, ist das eine echte
  Lücke — bitte melden.

Ein unpassendes oder albernes Gericht ist **keine** Sicherheitsmeldung. Dafür
genügt ein Issue oder ein Pull Request.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Jeder Beitrag wird gegen ein JSON-Schema geprüft | `schema/recipes.schema.json`, `.github/workflows/validate.yml` |
| Kein Pull Request wird ungelesen zusammengeführt | Branch-Schutz auf `main` |
| Nur Daten, kein Code und keine Templates in der Datei | `recipes/recipes.json` |
| Abhängigkeiten der Workflows: Dependabot wöchentlich | `.github/dependabot.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
