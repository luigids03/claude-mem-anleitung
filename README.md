# claude-mem installieren – Anleitung auf Deutsch

claude-mem gibt Claude Code ein Gedächtnis: Die nächste Sitzung weiß, was in der letzten passiert ist.

> **Hinweis:** Das ist eine inoffizielle Anleitung. claude-mem stammt von Alex Newman (thedotmack) und steht unter der Apache-2.0-Lizenz.
> Offizielles Repository: <https://github.com/thedotmack/claude-mem> · Offizielle Doku: <https://docs.claude-mem.ai/installation>
> Stand: Dezember 2026, claude-mem 17.3.x, getestet unter Windows 11.

---

## 1. Was du brauchst

| Programm | Version | Wofür | Prüfen mit |
|---|---|---|---|
| **Claude Code** | 2.1.139 oder neuer | claude-mem ist ein Plugin dafür | `claude --version` |
| **Node.js** | 20.19+ (20er-Reihe) oder 22.12+ | für `npx`, mit dem du installierst | `node --version` |
| **Bun** | 1.2.16 oder neuer | startet den Hintergrund-Dienst (Worker) | `bun --version` |
| **uv** (mit `uvx`) | aktuell | startet die semantische Suche (Chroma) | `uvx --version` |

Laut offizieller Doku installiert `npx claude-mem install` Bun und uv selbst, wenn sie fehlen.
Bei mir hat das nicht geklappt. Wenn eins davon fehlt, installiere es selbst (siehe unten).

### Fehlende Programme installieren (Windows, PowerShell)

```powershell
winget install --id OpenJS.NodeJS.LTS -e --source winget
```

```powershell
winget install --id Oven-sh.Bun -e --source winget
```

```powershell
winget install --id astral-sh.uv -e --source winget
```

**Wichtig:** Danach **alle** Terminals und Claude Code komplett schließen und neu öffnen. Erst dann kennen sie die neuen Programme.

macOS / Linux:

```bash
curl -fsSL https://bun.sh/install | bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 2. claude-mem installieren

### Empfohlen: mit npx

In einem normalen Terminal (nicht in Claude Code):

```powershell
npx claude-mem install
```

Der Installer fragt optional nach einer E-Mail und öffnet eine Einrichtungsseite im Browser. Dort wählst du aus, für welche Programme claude-mem laufen soll (z. B. Claude Code).

Ohne Anmeldung und Browser-Einrichtung:

```powershell
npx claude-mem install --provider claude
```

### Alternative: direkt in Claude Code

In Claude Code eintippen:

```
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

Dann Claude Code neu starten. Dabei läuft der Installer nicht mit. Die erste Sitzung kann deshalb noch ohne Gedächtnis starten.

### Nicht so

`npm install -g claude-mem` installiert nur die Bibliothek, nicht das Plugin. Damit funktioniert nichts.

---

## 3. Prüfen, ob es läuft

```powershell
npx claude-mem doctor
```

Prüft Bun, uv, den Starter und den Worker. Alles sollte grün sein.

```powershell
npx claude-mem status
```

Zeigt, ob der Worker läuft und auf welchem Port. Im Browser kannst du dann `http://localhost:<Port>/` öffnen und deine gespeicherten Erinnerungen ansehen.

Weitere Befehle:

| Befehl | Was er macht |
|---|---|
| `npx claude-mem start` | Worker starten |
| `npx claude-mem restart` | Worker neu starten |
| `npx claude-mem update` | auf neue Version aktualisieren |
| `npx claude-mem uninstall` | wieder entfernen |
| `npx claude-mem telemetry disable` | anonyme Nutzungsstatistik abschalten (ist standardmäßig an) |

---

## 4. Wenn es nicht geht

Immer zuerst: `npx claude-mem doctor` ausführen und lesen, was rot ist.

| Problem | Ursache | Lösung |
|---|---|---|
| `Bun not found` | Bun fehlt oder das Terminal ist älter als die Installation | Bun installieren (siehe oben), dann Terminal **und** Claude Code komplett neu starten |
| Suche meldet `Semantic search is offline` | `uvx` fehlt, Chroma kann nicht starten | uv installieren, Claude Code komplett neu starten, ggf. `npx claude-mem restart` |
| Log zeigt `uvx executable not found` | wie oben | wie oben |
| `Executable not found in $PATH: "claude-mem"` | Starter nicht installiert | `npx claude-mem install`, danach alles neu starten |
| `Executable not found in $PATH: "node"` | Node.js fehlt | Node.js 20+ installieren |
| Claude Code hängt bei „Running SessionStart hook…“ | Antivirus blockiert den Starter | Ausnahme für `%LOCALAPPDATA%\claude-mem\bin\claude-mem.exe` anlegen |
| Port belegt | anderes Programm nutzt den Port | `CLAUDE_MEM_WORKER_PORT` in `~/.claude-mem/settings.json` ändern, dann `npx claude-mem restart` |

**Der häufigste Fehler:** Programme installieren und Claude Code nicht neu starten. Ein laufendes Programm sieht neu installierte Programme nicht. „Neu starten“ heißt: ganz beenden, nicht nur das Fenster schließen.

---

## 5. Wo die Daten liegen

- Datenbank: `~/.claude-mem/claude-mem.db` (Windows: `C:\Users\<Name>\.claude-mem\claude-mem.db`)
- Logs: `~/.claude-mem/logs/`
- Einstellungen: `~/.claude-mem/settings.json`

Alles bleibt lokal auf deinem Rechner, solange du keine Cloud-Synchronisation einrichtest.
