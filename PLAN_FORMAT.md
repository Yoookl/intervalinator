# Intervalinator: Plan-Format (JSON)

Mit diesem Format exportiert und importiert die App Trainingspläne: unter **Profil → Trainingsplan exportieren / importieren** oder für einen einzelnen Tag über das Menü **⋯** des Tages. Eine Datei enthält nur den Plan, keine Kontodaten und keinen Trainingsverlauf.

## Beispiel

```json
{
  "format": "intervalinator-plan",
  "version": 2,
  "exportedAt": "2026-11-05T18:30:00.000Z",
  "defaults": {
    "setPauseSeconds": 60,
    "exercisePauseSeconds": 15,
    "groupSwitchSeconds": 10,
    "strengthRestSeconds": 120
  },
  "notes": "Ziel: Muskelaufbau. Jeder Satz endet 1–2 Wiederholungen vor dem Versagen.",
  "days": [
    {
      "name": "Superset",
      "type": "interval",
      "exercises": [
        { "name": "Aufwärmen", "muscle": "warmup", "sets": 1, "seconds": 60 },
        { "name": "Bankdrücken", "muscle": "chest", "group": "A", "sets": 3, "seconds": 40 },
        { "name": "Rudern", "muscle": "back", "group": "A", "sets": 3, "seconds": 30, "setPauseSeconds": 75 },
        { "name": "Curls", "muscle": "biceps", "sets": 2, "seconds": 30, "pauseAfterSeconds": 20 }
      ]
    },
    {
      "name": "Kraft A",
      "type": "strength",
      "note": "Supersätze: A1, 60 s, A2, 60 s, wieder A1",
      "exercises": [
        { "name": "Kniebeugen", "muscle": "legs", "sets": 3, "unit": "reps", "amount": 8, "weightKg": 60 },
        { "name": "KH-Floor Press", "muscle": "chest", "group": "A", "sets": 3, "unit": "reps", "amount": 8, "amountMax": 12, "weightKg": 20,
          "warmupSet": true, "setPauseSeconds": 60, "note": "Ellbogen ca. 45° vom Körper" },
        { "name": "Einarmiges KH-Rudern", "muscle": "back", "group": "A", "sets": 3, "unit": "reps", "amount": 8, "amountMax": 12, "weightKg": 22.5,
          "perSide": true, "setPauseSeconds": 60, "pauseAfterSeconds": 90 },
        { "name": "Klimmzüge", "muscle": "back", "sets": 3, "unit": "reps", "amount": 6, "max": true, "weightKg": 0, "extraWeight": true },
        { "name": "Bankdrücken", "muscle": "chest", "sets": 3, "unit": "reps",
          "setPlan": [ { "amount": 12, "weightKg": 40 }, { "amount": 10, "weightKg": 45 }, { "amount": 8, "weightKg": 50 } ] },
        { "name": "Plank", "muscle": "abs", "sets": 2, "unit": "seconds", "amount": 45, "weightKg": 0 }
      ]
    }
  ]
}
```

## Felder

**Datei**

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `format` | ja | Immer `intervalinator-plan` |
| `version` | ja | Formatversion, aktuell `2` (Dateien mit `1` werden weiter gelesen) |
| `days` | ja | Liste der Trainingstage |
| `exportedAt` | nein | Zeitpunkt des Exports |
| `defaults` | nein | Standardpausen in Sekunden, siehe unten |
| `notes` | nein | Hinweise zum ganzen Plan als Text (Ziel, Ablauf, Steigerung, Warnzeichen), Zeilenumbrüche mit `\n` |

**Tag**

| Feld | Bedeutung |
|---|---|
| `name` | Name des Tages |
| `type` | `interval` (Timer gibt die Zeiten vor) oder `strength` (Sätze abhaken) |
| `note` | Hinweis zum Tag, steht über dem Ablauf |
| `exercises` | Übungen in der Reihenfolge des Ablaufs |

**Übung**

| Feld | Gilt für | Bedeutung |
|---|---|---|
| `name` | alle | Name der Übung |
| `muscle` | alle | `warmup`, `chest`, `back`, `shoulders`, `biceps`, `triceps`, `legs`, `abs`, `fullbody`, `cardio`, `stretch` oder `other` |
| `sets` | alle | Sätze, in einer Gruppe die Runden (1–20) |
| `group` | alle | Beliebige Kennung, zum Beispiel `A`. Direkt aufeinanderfolgende Übungen mit gleicher Kennung laufen im Wechsel (a-b-a-b) |
| `setPauseSeconds` | alle | Eigene Pause nach einem Satz. In einer Gruppe: Pause nach dieser Übung innerhalb der Runde, bei der letzten Übung nach der Runde |
| `note` | alle | Hinweis zur Übung, steht im Ablauf und beim Training |
| `seconds` | Intervall | Dauer pro Satz |
| `pauseAfterSeconds` | alle | Eigene Pause nach der Übung, bei Gruppen an der letzten Übung. Im Krafttraining: Pause nach dem letzten Satz bis zum nächsten Block |
| `unit` | Kraft | `reps` (Wiederholungen) oder `seconds` |
| `amount` | Kraft | Wiederholungen oder Sekunden pro Satz, bei einer Spanne das untere Ende |
| `amountMax` | Kraft | Oberes Ende einer Spanne, z. B. `amount` 8 und `amountMax` 12 für 8–12. Wer in allen Sätzen das obere Ende schafft, bekommt mehr Gewicht vorgeschlagen |
| `max` | Kraft | `true`: so viele Wiederholungen wie möglich (1–2 vor dem Versagen). `amount` ist dann nur der Startwert für das erste Training |
| `weightKg` | Kraft | Gewicht in kg, `0` für ohne Gewicht. Bleibt es `0`, wird das im ersten Training genutzte Gewicht zum Plangewicht |
| `extraWeight` | Kraft | `true`: `weightKg` ist Zusatzgewicht (Rucksack, Weste) und steht als „+5 kg“ da |
| `perSide` | Kraft | `true`: die Wiederholungen gelten je Seite |
| `warmupSet` | Kraft | `true`: vor dem ersten Satz ein Aufwärmsatz mit etwa halbem Gewicht, zählt nicht mit |
| `setPlan` | Kraft | Statt `amount` und `weightKg`: eigene Werte pro Satz. Die Länge bestimmt die Anzahl der Sätze |

**Standardpausen (`defaults`)**

| Feld | Bedeutung |
|---|---|
| `setPauseSeconds` | Zwischen zwei Sätzen, auch nach einer Gruppen-Runde |
| `exercisePauseSeconds` | Zwischen zwei Übungen |
| `groupSwitchSeconds` | Zwischen zwei Übungen einer Gruppe |
| `strengthRestSeconds` | Pausen-Empfehlung im Krafttraining |

## Import

- **Als neue Tage hinzufügen:** Der bestehende Plan bleibt erhalten. Tage mit gleichem Namen bekommen einen Zusatz wie „(2)“. Weichen die Standardpausen der Datei von den eigenen ab, werden sie an den importierten Übungen als eigene Werte festgehalten. Die Hinweise der Datei werden nur übernommen, wenn der eigene Plan noch keine hat.
- **Aktuellen Plan ersetzen:** Tage, Standardpausen und Hinweise werden überschrieben, eine leichte Woche endet. Das lässt sich nicht rückgängig machen.

Die leichte Woche (höchstens 2 Sätze pro Übung) ist ein Schalter unter **Plan & Hinweise** und gehört nicht in die Datei.

Beim Import prüft die App jede Datei: Werte außerhalb der Grenzen werden angepasst, eine unbekannte Muskelgruppe wird zu `other`, und in einer Gruppe gilt die Rundenzahl der ersten Übung.
