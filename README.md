# Gemeinsame Regeln und Gedächtnis für KI-Agenten

Eine gemeinsame `AGENTS.md` für mehrere KI-Agenten. Das Skript ergänzt die Regeln um lokale Systemdaten und eigene Hinweise. Du brauchst Git und eine POSIX-Shell unter macOS oder Linux.

## Einrichten

```sh
git clone https://github.com/fhatje/agents-file.git ~/.agents/source
~/.agents/source/update --local
```

Das Skript ermittelt mit Systemwerkzeugen das Rechnermodell, CPU, GPU, die RAM-Größe und die Gesamtkapazität des Dateisystems, auf dem das Home-Verzeichnis liegt.

## Agenten verbinden

Wähle die Zeile für deinen Agenten. Lege fehlende Ordner an und behalte vorhandene Anweisungen.

| Agent                                                          | Global einrichten                                                               |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [Codex](https://developers.openai.com/codex/guides/agents-md/) | `ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md`                                  |
| [Claude Code](https://code.claude.com/docs/en/memory)          | In `~/.claude/CLAUDE.md` eine eigene Zeile mit `@~/.agents/AGENTS.md` einfügen. |
| [Antigravity](https://antigravity.google/docs/rules/)          | `ln -s ~/.agents/AGENTS.md ~/.gemini/AGENTS.md`                                 |
| [Pi](https://docs.pi.dev/latest/configuration)                 | `ln -s ~/.agents/AGENTS.md ~/.pi/agent/AGENTS.md`                               |

Existiert die Zieldatei für einen Symlink schon? Ergänze dort stattdessen den folgenden Hinweis. Bei Codex und Pi hat eine vorhandene `AGENTS.override.md` im selben Ordner Vorrang.

> Lies und befolge `~/.agents/AGENTS.md` als gemeinsame Grundlage.

Starte danach eine neue Sitzung.

## Tokeneffizientes grundlegendes Gedächtnis

Agenten sind angehalten, relevante Informationen, Abläufe sowie positive und negative Erkenntnisse im Verzeichnis `.agent_notes/` des jeweiligen Projekts festzuhalten. Kurze Notizen im Telegrammstil und ein gemeinsamer Index helfen den Agenten, in späteren Sitzungen gezielt nur die benötigten Informationen zu laden.

## Aktualisieren

```sh
~/.agents/source/update          # Änderungen holen und Datei neu erzeugen
~/.agents/source/update --local  # Nur lokal neu erzeugen
```

## Lokale Anpassungen

In `~/.agents/local.md` können persönliche Vorlieben und Besonderheiten des Rechners festgehalten werden. Das Skript hängt den Inhalt bei jedem Lauf an die `AGENTS.md` an. Direkte Änderungen an der generierten Datei gehen dabei verloren.

Beispiel für `~/.agents/local.md`

```md
- Auf diesem Mac installiere ich Software bevorzugt über Homebrew.
- Für Python-Projekte verwende ich uv mit einer eigenen Umgebung pro Projekt.
```

Für eigene gemeinsame Regeln erstelle einen Fork und bearbeite dort `rules.md`.

## Datenschutz

Das Skript ermittelt Systemdaten lokal und überträgt weder diese Daten noch den Inhalt von `local.md` an das GitHub-Repository. Die eingebundenen Agenten können beides über die generierte `AGENTS.md` lesen.

Projektbezogene Notizen in `.agent_notes/` können über die Versionsverwaltung des jeweiligen Projekts mit anderen geteilt werden.

[MIT-Lizenz](LICENSE)
