[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · **DE**

# Installation

## Das Binärpaket

Das Binärpaket für **Slackware64-current (x86_64)** liegt im Repository von **conraid**, mit slacker und slacker-gui:

<https://slackers.it/repository/slackware64-current>

Installiere es von dort mit `installpkg`. Aktiviere danach die Zeile `conraid` in `/etc/slacker/repos` (sie steht schon dort, auskommentiert); jede neue Version von slacker kommt dann mit `slacker update` und `slacker upgrade-all`.

Für **aarch64** enthalten die Releases unter <https://forge.slackware.nl/rizitis/slacker/releases> manchmal Binärpakete.

> HINWEIS: Die aarch64-Pakete werden von [@n4t3r](https://forge.slackware.nl/n4t3r) gebaut und signiert, dem wir herzlich danken.

Für **Slackware stable** wird slacker ab Slackware 16.0 ein SlackBuild auf [SlackBuilds.org](https://slackbuilds.org) haben. **Slackware 15.0 wird nicht unterstützt.**

## Oder baue dein eigenes Paket

Für eine andere Architektur, oder wenn du es lieber selbst baust, lade einen Quell-Tarball des **neuesten Releases** von <https://forge.slackware.nl/rizitis/slacker/releases> herunter, mit seiner `.md5`:

| Tarball | Baut |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | nur slacker |
| `slacker-VERSION-source.tar.gz` | slacker und slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui und slacker-flatpak |

**Wähle einen.** Alle drei erzeugen dasselbe Paket `slacker`, sie ersetzen sich also gegenseitig und lassen sich nicht nebeneinander installieren. Dann, als root:

```sh
md5sum slacker-VERSION-source.tar.gz      # mit der .md5-Datei vergleichen
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Jeder Tarball entpackt sich nach `slacker-VERSION-source/`. Das SlackBuild fragt vor dem Start nach einer Bestätigung, prüft, ob dein Rust neu genug ist, lädt die Rust-Crates aus dem Netz und baut den Inhalt des Tarballs zu einem Paket in `/tmp`.

Ein Tarball mit den Crates (vendored) wird ebenfalls bereitgestellt, für Builds ohne Netz. **Wir empfehlen den Online-Build**: Die Crates kommen direkt von crates.io, geprüft gegen die `Cargo.lock` im Quellcode.

## Was das Paket installiert

- die ausführbare Datei `slacker` (`/usr/bin/slacker`),
- die Handbuchseite (`man slacker`),
- die Klartext-Konfigurationsdateien unter `/etc/slacker/`,
- Shell-Vervollständigungen für bash, zsh und fish,
- **slacker-gui** (`/usr/bin/slacker-gui`) mit Desktop-Eintrag, Icons und der polkit-Richtlinie, über die es Änderungen als root ausführt, wenn es enthalten ist,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), wenn es enthalten ist.

**Du kopierst nichts.** Nach der Installation des Pakets besteht die einzige Einrichtung darin, zwei Dateien zu bearbeiten (einen Spiegel in `mirrors` wählen und die Repository-Prioritäten in `repos` setzen) und dann `slacker status` (prüft die Einrichtung und sagt dir, was als Nächstes kommt), `slacker update gpg` und `slacker update` auszuführen. Siehe [[Quick Start]].

> Bei Upgrades liefert Slackware geänderte Konfigurationsdateien als `*.new`, damit deine Änderungen nie überschrieben werden; `slacker new-config` hilft dir, sie abzugleichen.

## Was slacker vom System braucht

slacker greift auf die Werkzeuge zurück, die Slackware bereits mitbringt:

- `installpkg` / `upgradepkg` / `removepkg` für die eigentlichen Paketoperationen,
- `gpg2` (sonst `gpg`) für die Signaturprüfung,
- `bzip2` für das MANIFEST,
- `sha256sum` für SHA-Prüfsummen,
- `diff` für `new-config`.

TLS wird prozessintern von **rustls** behandelt, und SQLite wird mit einkompiliert; slacker linkt daher **weder System-OpenSSL noch System-SQLite**.

**slacker-gui** linkt **GTK4** und **libadwaita (>= 1.5)** und benötigt **polkit** (`pkexec`) mit einem Authentifizierungsagenten in der Sitzung für die Aktionen, die das System verändern. slacker selbst hängt nicht davon ab.

**slacker-flatpak** linkt **GTK4** und **libadwaita (>= 1.5)** und benötigt **flatpak**, das nicht Teil des Pakets ist. Es führt flatpak als Benutzer aus, nie als root; bei Änderungen an der systemweiten Installation fragt flatpak selbst über polkit nach, daher ist ein Authentifizierungsagent nur dafür nötig.

## Für Entwickler

Bauen, Testen, die minimale Rust-Version und das Einfrieren der Abhängigkeiten für ein Distributionspaket stehen in [[Contributing]] und [[Building and Releasing]].

## Prüfen, ob es funktioniert

```sh
slacker --version
slacker status        # Gesundheitsprüfung der gesamten Einrichtung
```

Weiter: [[Quick Start]].
