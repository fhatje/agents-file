# agents-file

Erzeugt `~/.agents/AGENTS.md` aus gemeinsamen Regeln, Systemdaten und optionalen lokalen Hinweisen. Benötigt Git und eine POSIX-Shell unter macOS oder Linux.

## Einrichten

Ersetze `<Repo-URL>` durch die Klon-URL dieses Repositorys.

```sh
git clone <Repo-URL> ~/.agents/source
~/.agents/source/update --local
```

Füge diese Zeile in die Anweisungen deines Agenten ein.

> Lies und befolge `~/.agents/AGENTS.md` als gemeinsame Grundlage.

## Aktualisieren

```sh
~/.agents/source/update          # Änderungen holen und Datei neu erzeugen
~/.agents/source/update --local  # Nur lokal neu erzeugen
```

Schreibe eigene Hinweise in `~/.agents/local.md`. Sie bleiben auf diesem Rechner. Änderungen an der generierten Datei gehen beim nächsten Lauf verloren.

Für eigene gemeinsame Regeln erstelle einen Fork und bearbeite dort `rules.md`.

[MIT-Lizenz](LICENSE)
