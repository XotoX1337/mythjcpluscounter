# Mythic Plus Counter

Go-Webapp die Mythic+ Runs eines WoW-Charakters über die Raider.io API abruft und auswertet.

## Stack

- **Go** mit [Fiber](https://gofiber.io/) als Webframework
- **HTML Templates** (embedded, mit Fiber's template engine)
- **htmx** für dynamische UI ohne JS-Framework
- **Pico CSS** + eigene Styles (`public/css/styles.less`)
- **Raider.io API** als Datenquelle (kein API-Key nötig)

## Projektstruktur

```
main.go                        # Einstiegspunkt, Fiber-Setup, Routes
app/
  app.go                       # Application-Singleton, Logging
  raiderio/
    raiderio.go                # HTTP-Client für Raider.io
    runs.go                    # RunsService + Run-Structs
  routes/
    index/index.go             # Index-Handler
  views/
    base.html                  # Header/Footer-Templates
    index.html                 # Hauptseite (derzeit leer)
public/                        # Statische Assets (embedded)
```

## Was bisher funktioniert

- Fiber-App mit embedded Views und Static Files
- Raider.io HTTP-Client mit korrektem User-Agent
- `RunsService.List()` ruft `characters/mythic-plus-runs` ab
- Run-Struct mappt alle relevanten Felder (Dungeon, Level, Zeit, getimed?)

## Was noch fehlt / TODO

### 1. API-Call fixen
Aktuell wird ein undokumentierter `characterId`-Parameter verwendet (hardgecodet).
**Umstellen auf den offiziellen v1-Endpunkt:**

```
GET https://raider.io/api/v1/characters/profile
  ?region=eu
  &realm=blackrock
  &name=charactername
  &fields=mythic_plus_runs:season-tww-3
```

Gibt direkt die Runs zurück, kein characterId-Lookup nötig.
Seasons z.B.: `season-tww-3`, `season-tww-2`, etc.

### 2. Charakter-Input
Query-Parameter `?name=...&realm=...&region=...` über URL,
kein Login nötig. Formular auf der Startseite.

### 3. Frontend (index.html)
- Tabelle mit allen Runs (Dungeon, Key-Level, Zeit, getimed?)
- Summary-Block oben: Gesamtzeit in M+, Anzahl getimete Keys, Anzahl Depletes
- `num_chests > 0` = getimed, sonst depleted (Raider.io-Konvention)
- `clear_time_ms` für Zeitberechnung nutzen

### 4. Nice-to-have
- Dungeon-Filter
- Nach Season wechseln
- "Diese Woche X Stunden in M+, aber nur Y Keys getimed" 😄

## Raider.io API — wichtige Hinweise

- Kein API-Key nötig für Public Endpoints
- Raider.io ist die Datenquelle die Spieler selbst nutzen → "gut genug"
- **Nicht alle Runs sind vollständig erfasst**: Blizzard liefert max. 500 Runs
  pro Realm/Dungeon an Raider.io; auf vollen Realms fallen niedrige Keys raus
- Failed/Depleted Runs können fehlen — das ist bekannt und akzeptiert
- `clear_time_ms` = tatsächliche Laufzeit, `keystone_time_ms` = Timelimit
- `time_remaining_ms > 0` = getimed (alternativ: `num_chests > 0`)

## Entwicklung

```bash
make        # oder: go run main.go
# App läuft auf :5000
```
